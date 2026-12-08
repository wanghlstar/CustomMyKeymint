<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { MiuixButton, MiuixIcon, MiuixIconButton, MiuixProgressIndicator } from 'miuix-vue'
import { Close } from 'miuix-vue/icons'
import MiuixBottomSheet from './StableBottomSheet.vue'
import type { Cli } from '../cli'
import { i18n } from '../i18n'

const REPO_ORIGIN = 'https://keybox.kowx712.cc'
const HANDSHAKE_INTERVAL_MS = 500
const HANDSHAKE_TIMEOUT_MS = 15_000

const props = defineProps<{ modelValue: boolean, cli: Cli }>()
const emit = defineEmits<{
  'update:modelValue': [open: boolean]
  notify: [message: string, isError?: boolean]
  installed: []
}>()

const frame = ref<HTMLIFrameElement | null>(null)
const loading = ref(true)
const downloading = ref(false)
const installing = ref(false)
const repoError = ref('')
const pending = ref<{ name: string, contents: Uint8Array } | null>(null)
let handshakeTimer: number | null = null
let handshakeTimeout: number | null = null
let generation = 0

const busy = computed(() => downloading.value || installing.value)
const locale = computed(() => {
  const lang = i18n.lang
  if (lang === 'zh-TW' || lang === 'zh-HK') return 'zh-TW'
  if (lang.startsWith('zh')) return 'zh-CN'
  return 'en'
})
const repoUrl = computed(() => `${REPO_ORIGIN}/${locale.value}`)

function tr(key: string, fallback: string): string {
  const value = i18n.t(key)
  return value === key ? fallback : value
}

function stopHandshake(): void {
  if (handshakeTimer !== null) {
    window.clearInterval(handshakeTimer)
    handshakeTimer = null
  }
  if (handshakeTimeout !== null) {
    window.clearTimeout(handshakeTimeout)
    handshakeTimeout = null
  }
}

function sendHandshake(): void {
  frame.value?.contentWindow?.postMessage({ type: 'handshake' }, REPO_ORIGIN)
}

function startHandshake(): void {
  stopHandshake()
  const current = generation
  sendHandshake()
  handshakeTimer = window.setInterval(sendHandshake, HANDSHAKE_INTERVAL_MS)
  handshakeTimeout = window.setTimeout(() => {
    if (current !== generation || !props.modelValue || handshakeTimer === null) return
    stopHandshake()
    repoError.value = tr('keybox_repo_handshake_timeout', 'The keybox repository did not respond. Check your network and try again.')
  }, HANDSHAKE_TIMEOUT_MS)
}

function isRepoDownloadUrl(value: string): boolean {
  try {
    const url = new URL(value)
    return url.protocol === 'https:'
      && url.hostname === 'keybox.kowx712.cc'
      && url.pathname.startsWith('/api/')
  } catch {
    return false
  }
}

function fileNameForUrl(value: string): string {
  try {
    const name = new URL(value).pathname.split('/').filter(Boolean).pop()
    return name && name.endsWith('.xml') ? name : 'keybox.xml'
  } catch {
    return 'keybox.xml'
  }
}

function onMessage(event: MessageEvent): void {
  if (event.origin !== REPO_ORIGIN || event.source !== frame.value?.contentWindow) return
  if (!event.data || typeof event.data !== 'object') return
  const message = event.data as { type?: unknown, url?: unknown }
  if (message.type === 'handshake_ack') {
    stopHandshake()
    return
  }
  if (message.type !== 'download' || typeof message.url !== 'string' || busy.value) return
  if (!isRepoDownloadUrl(message.url)) {
    repoError.value = tr('keybox_repo_invalid_url', 'The repository returned an unexpected download URL.')
    return
  }
  void downloadKeybox(message.url)
}

async function downloadKeybox(url: string): Promise<void> {
  downloading.value = true
  repoError.value = ''
  try {
    const contents = await props.cli.downloadKeybox(url)
    pending.value = { name: fileNameForUrl(url), contents }
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    repoError.value = message
    emit('notify', message, true)
  } finally {
    downloading.value = false
  }
}

async function installPending(): Promise<void> {
  const selected = pending.value
  if (!selected || busy.value) return
  installing.value = true
  repoError.value = ''
  let installed = false
  try {
    await props.cli.installKeybox(selected.contents)
    pending.value = null
    installed = true
    emit('installed')
    emit('notify', tr('prompt_keybox_replaced', 'Keybox was changed and will reload automatically.'))
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    repoError.value = message
    emit('notify', message, true)
  } finally {
    installing.value = false
    if (installed) close()
  }
}

function close(): void {
  if (busy.value) return
  stopHandshake()
  pending.value = null
  repoError.value = ''
  emit('update:modelValue', false)
}

function onOpenChange(open: boolean): void {
  if (open) return
  close()
}

function onFrameLoad(): void {
  loading.value = false
  if (props.modelValue) startHandshake()
}

watch(() => props.modelValue, open => {
  generation++
  stopHandshake()
  if (!open) {
    pending.value = null
    repoError.value = ''
    loading.value = true
    return
  }
  loading.value = true
  repoError.value = ''
  pending.value = null
})

onMounted(() => {
  window.addEventListener('message', onMessage)
  if (props.modelValue) startHandshake()
})

onBeforeUnmount(() => {
  generation++
  stopHandshake()
  window.removeEventListener('message', onMessage)
})
</script>

<template>
  <MiuixBottomSheet
    :model-value="modelValue"
    :title="tr('keybox_repo_title', 'Keybox repository')"
    :allow-dismiss="!busy"
    :close-on-click-modal="!busy"
    @update:model-value="onOpenChange"
  >
    <template #end-action>
      <MiuixIconButton :disabled="busy" :aria-label="tr('functional_button_cancel', 'Cancel')" @click="close">
        <MiuixIcon :icon="Close" :size="22" />
      </MiuixIconButton>
    </template>

    <div class="keybox-repo" :aria-busy="busy">
      <div v-if="repoError" class="keybox-repo-error" role="alert">{{ repoError }}</div>
      <div class="keybox-repo-frame">
        <iframe
          ref="frame"
          :src="repoUrl"
          :title="tr('keybox_repo_title', 'Keybox repository')"
          allow="clipboard-read; clipboard-write"
          referrerpolicy="no-referrer"
          @load="onFrameLoad"
        />
        <div v-if="loading" class="keybox-repo-overlay" role="status">
          <MiuixProgressIndicator type="circular" :size="28" :stroke-width="2.5" />
          <span>{{ tr('keybox_repo_loading', 'Loading repository…') }}</span>
        </div>
        <div v-else-if="downloading" class="keybox-repo-overlay" role="status">
          <MiuixProgressIndicator type="circular" :size="28" :stroke-width="2.5" />
          <span>{{ tr('keybox_repo_downloading', 'Downloading selected Keybox…') }}</span>
        </div>
        <div v-else-if="pending" class="keybox-repo-confirm" role="dialog" aria-modal="true">
          <strong>{{ tr('keybox_repo_install_title', 'Install selected Keybox?') }}</strong>
          <p>{{ tr('keybox_repo_install_summary', 'This replaces the current Keybox and may sign out apps that use its keys.') }}</p>
          <code>{{ pending.name }}</code>
          <div class="keybox-repo-actions">
            <MiuixButton :disabled="installing" @click="pending = null">
              {{ tr('functional_button_cancel', 'Cancel') }}
            </MiuixButton>
            <MiuixButton type="primary" :disabled="installing" @click="installPending">
              <MiuixProgressIndicator v-if="installing" type="circular" :size="18" />
              {{ tr('keybox_repo_install', 'Install') }}
            </MiuixButton>
          </div>
        </div>
      </div>
      <p class="keybox-repo-hint">
        {{ tr('keybox_repo_hint', 'Keyboxes are supplied by a third-party repository. Check the certificate status and expiry before installing.') }}
      </p>
    </div>
  </MiuixBottomSheet>
</template>

<style scoped>
.keybox-repo {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-bottom: max(18px, env(safe-area-inset-bottom));
}
.keybox-repo-frame {
  position: relative;
  width: 100%;
  height: min(70vh, 620px);
  min-height: 360px;
  overflow: hidden;
  border: 1px solid var(--m-color-outline);
  border-radius: 16px;
  background: var(--m-color-surface-container);
}
.keybox-repo-frame iframe {
  width: 100%;
  height: 100%;
  border: 0;
  background: transparent;
}
.keybox-repo-overlay,
.keybox-repo-confirm {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 24px;
  background: color-mix(in srgb, var(--m-color-surface-container) 92%, transparent);
  text-align: center;
}
.keybox-repo-confirm {
  justify-content: flex-end;
  align-items: stretch;
  text-align: start;
  background: color-mix(in srgb, var(--m-color-surface-container) 96%, transparent);
}
.keybox-repo-confirm code {
  overflow-wrap: anywhere;
  color: var(--m-color-on-surface-variant-summary);
}
.keybox-repo-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 8px;
}
.keybox-repo-actions :deep(.m-button) {
  min-width: 88px;
}
.keybox-repo-error {
  color: var(--m-color-error);
  font-size: var(--m-text-body2-size);
}
.keybox-repo-hint {
  margin: 0;
  color: var(--m-color-on-surface-variant-summary);
  font-size: var(--m-text-body2-size);
  line-height: 1.5;
}
</style>
