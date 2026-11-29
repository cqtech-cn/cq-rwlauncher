<script setup lang="ts">
import { ref, computed } from 'vue'
import { ElMessage } from 'element-plus'
import { resourceApi, type ResourceItem } from '@/api/pywebview'
import { useDownloadsStore, fmt } from '@/stores/downloads'
import { useToastStore } from '@/stores/toast'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const props = defineProps<{
  item: ResourceItem
}>()

const dlStore = useDownloadsStore()
const toast = useToastStore()

// 当前卡片自己的 task_id（点击下载后填入）
const taskId = ref<string | null>(null)

const liveState = computed(() => (taskId.value ? dlStore.get(taskId.value) : null))

const hasTotal = computed(() => {
  const s = liveState.value
  return !!s && s.total > 0
})

const progressPct = computed(() => {
  const s = liveState.value
  if (!s || s.total <= 0) return 0
  return Math.min(100, Math.round((s.downloaded / s.total) * 100))
})

const downloadedText = computed(() => {
  const s = liveState.value
  if (!s) return ''
  const dl = fmt.bytes(s.downloaded || 0)
  if (hasTotal.value) {
    return `${dl} / ${fmt.bytes(s.total)}`
  }
  const sp = s.speed && s.speed > 0 ? ` · ${fmt.speed(s.speed)}` : ''
  return `${dl}${sp}`
})

const status = computed(() => liveState.value?.status ?? 'idle')

const onDownload = async () => {
  if (props.item.installed) return
  try {
    const res = await resourceApi.download(props.item.kind, props.item.title, props.item.downurl)
    if (!res.ok) {
      if (res.installed) {
        toast.push(t('resourceCard.msg.alreadyExists'), 'info')
      } else {
        ElMessage.error(res.error || t('resourceCard.msg.dlFailed'))
      }
      return
    }
    if (res.task_id) {
      taskId.value = res.task_id
      dlStore.add(res.task_id)
      toast.push(t('resourceCard.msg.started', { title: props.item.title }), 'info')
    }
  } catch (e: any) {
    ElMessage.error(t('resourceCard.msg.dlFailedErr', { err: e?.message || t('common.unknownError') }))
  }
}

const onCancel = async () => {
  if (!taskId.value) return
  try {
    await resourceApi.cancel(taskId.value)
    toast.push(t('resourceCard.msg.canceled'), 'info')
  } catch (e: any) {
    ElMessage.error(t('resourceCard.msg.cancelFailed', { err: e?.message || t('common.unknownError') }))
  }
}

const onOpenBBS = () => {
  if (!props.item.bbsurl) return
  void loadBBS()
}

const bbsOpen = ref(false)
const bbsHtml = ref('')
const bbsLoading = ref(false)
const bbsError = ref('')

const loadBBS = async () => {
  bbsOpen.value = true
  bbsHtml.value = ''
  bbsError.value = ''
  bbsLoading.value = true
  try {
    const res = await resourceApi.getBbsPost(props.item.bbsurl)
    if (res.ok && res.html) {
      bbsHtml.value = res.html
    } else {
      bbsError.value = res.error || t('resourceCard.msg.postLoadFailed')
    }
  } catch (e: any) {
    bbsError.value = t('resourceCard.msg.postLoadFailedErr', { err: e?.message || t('common.unknownError') })
  } finally {
    bbsLoading.value = false
  }
}

/** 拦截原贴内容里的外链点击，避免跳转外部浏览器 */
const onBbsContentClick = (e: MouseEvent) => {
  const link = (e.target as HTMLElement).closest?.('a')
  if (!link) return
  e.preventDefault()
  ElMessage.info(t('resourceCard.msg.externalBlocked'))
}

</script>

<template>
  <div class="res-card" :class="{ 'res-card--installed': item.installed }">
    <div class="res-card__thumb">
      <img
        v-if="item.img"
        :src="item.img"
        :alt="item.title"
        loading="lazy"
        referrerpolicy="no-referrer"
        @error="($event.target as HTMLImageElement).style.display='none'"
      />
      <div v-else class="res-card__placeholder">
        <span>{{ item.kind === 'mod' ? 'MOD' : 'MAP' }}</span>
      </div>
    </div>
    <div class="res-card__body">
      <div class="res-card__title" :title="item.title">{{ item.title }}</div>
      <div v-if="item.version" class="res-card__version">{{ item.version }}</div>
      <div class="res-card__meta">
        <el-tag v-if="item.installed" type="success" size="small">{{ t('resourceCard.installed') }}</el-tag>
        <el-tag
          v-else-if="status === 'downloading' || status === 'extracting' || status === 'pending'"
          type="info"
          size="small"
        >{{ t('resourceCard.downloading') }}</el-tag>
        <el-tag v-else-if="status === 'failed'" type="danger" size="small">{{ t('resourceCard.failed') }}</el-tag>
        <el-tag v-else-if="status === 'completed'" type="success" size="small">{{ t('resourceCard.completed') }}</el-tag>
        <el-tag v-else type="info" size="small">{{ t('resourceCard.notDownloaded') }}</el-tag>
        <a v-if="item.bbsurl" class="res-card__bbs" @click.prevent="onOpenBBS">{{ t('resourceCard.viewThread') }}</a>
      </div>
      <div
        v-if="status === 'downloading' || status === 'extracting'"
        class="res-card__progress"
      >
        <el-progress
          :percentage="status === 'extracting' ? 100 : (hasTotal ? progressPct : 0)"
          :indeterminate="status === 'downloading' && !hasTotal"
          :stroke-width="4"
          :show-text="false"
          :status="status === 'extracting' ? 'success' : undefined"
        />
        <div class="res-card__progress-text">
          <span v-if="status === 'extracting'">{{ t('resourceCard.extracting') }}</span>
          <span v-else>{{ downloadedText }}</span>
        </div>
      </div>
    </div>
    <div class="res-card__action">
      <el-button
        v-if="status === 'downloading' || status === 'extracting' || status === 'pending'"
        size="small"
        @click="onCancel"
      >{{ t('resourceCard.cancel') }}</el-button>
      <el-button
        v-else
        size="small"
        type="primary"
        :disabled="item.installed"
        @click="onDownload"
      >{{ item.installed ? t('resourceCard.installed') : t('resourceCard.download') }}</el-button>
    </div>

    <el-dialog
      v-model="bbsOpen"
      :title="t('resourceCard.viewThread') + ' · ' + item.title"
      width="820px"
      append-to-body
      class="bbs-dialog"
    >
      <div v-if="bbsLoading" class="bbs-state">{{ t('resourceCard.loading') }}</div>
      <div v-else-if="bbsError" class="bbs-state bbs-state--err">{{ bbsError }}</div>
      <article v-else class="bbs-content" v-html="bbsHtml" @click="onBbsContentClick"></article>
    </el-dialog>
  </div>
</template>

<style scoped>
.res-card {
  display: flex;
  gap: var(--sp-3);
  padding: var(--sp-3);
  border: 1px solid var(--border);
  border-radius: var(--r-md);
  background: var(--panel-solid);
  box-shadow: var(--shadow-1);
  align-items: stretch;
  transition: box-shadow var(--dur-2) var(--ease), transform var(--dur-2) var(--ease),
    border-color var(--dur-2) var(--ease);
}

/* 悬浮轻微浮起，克制使用 */
.res-card:hover {
  box-shadow: var(--shadow-2);
  border-color: color-mix(in srgb, var(--accent) 34%, var(--border));
  transform: translateY(-1px);
}

.res-card:active {
  transform: translateY(0);
  box-shadow: var(--shadow-1);
}

.res-card--installed {
  background: var(--bg-soft-solid);
}

.res-card__thumb {
  width: 96px;
  height: 64px;
  background: var(--border-soft);
  flex-shrink: 0;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--border-soft);
  border-radius: var(--r-sm);
}

.res-card__thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  border-radius: inherit;
}

.res-card__placeholder {
  color: var(--text-4);
  font-size: 11px;
  letter-spacing: 1px;
}

.res-card__body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.res-card__title {
  font-size: 13px;
  color: var(--text);
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.res-card__version {
  font-size: 11px;
  color: var(--accent);
  font-family: "Cascadia Code", "Consolas", "Menlo", monospace;
  line-height: 1.4;
}

.res-card__meta {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
}

.res-card__bbs {
  color: var(--text-3);
  font-size: 12px;
  cursor: pointer;
}

.res-card__bbs:hover {
  color: var(--text);
  text-decoration: underline;
}

.res-card__progress {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.res-card__progress-text {
  font-size: 11px;
  color: var(--text-3);
  text-align: right;
}

.res-card__action {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

/* 底部操作按钮：统一圆角并补充按下反馈 */
.res-card__action :deep(.el-button) {
  border-radius: var(--r-sm);
}
.res-card__action :deep(.el-button:active) {
  transform: translateY(1px);
}

.bbs-state {
  padding: 36px 0;
  text-align: center;
  color: var(--text-4);
  font-size: 13px;
}
.bbs-state--err {
  color: var(--danger-text);
}
.bbs-content {
  padding: 4px 8px 18px;
  max-height: 62vh;
  overflow-y: auto;
  background: var(--panel-solid);
  color: var(--text-2);
  font-size: 13px;
  line-height: 1.8;
  word-break: break-word;
}
.bbs-content :deep(h1),
.bbs-content :deep(h2),
.bbs-content :deep(h3),
.bbs-content :deep(h4) {
  margin: 0 0 16px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--border);
  color: var(--text);
  font-size: 19px;
  font-weight: 600;
  line-height: 1.4;
}
.bbs-content :deep(h2),
.bbs-content :deep(h3),
.bbs-content :deep(h4) {
  margin-top: 22px;
  font-size: 15px;
}
.bbs-content :deep(p) {
  margin: 0 0 12px;
  white-space: pre-wrap;
}
/* 含截图的段落改为画廊式并排 */
.bbs-content :deep(p:has(img)) {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  gap: 8px;
}
.bbs-content :deep(ul),
.bbs-content :deep(ol) {
  margin: 0 0 14px;
  padding-left: 24px;
}
.bbs-content :deep(li) {
  margin: 4px 0;
}
.bbs-content :deep(blockquote) {
  margin: 12px 0;
  padding: 8px 12px;
  border-left: 3px solid var(--accent);
  background: var(--bg-soft-solid);
  color: var(--text-3);
}
.bbs-content :deep(img) {
  display: block;
  max-width: 100%;
  max-height: 40vh;
  margin: 4px auto;
  object-fit: contain;
  border-radius: var(--r-sm);
  background: var(--bg-soft-solid);
  border: 1px solid var(--border-soft);
}
/* 隐藏装饰性图片：分类图 / 作者头像 / 等级徽章 / 话题标签 */
.bbs-content :deep(img[data-ignore]),
.bbs-content :deep(a:has(> img[data-ignore])),
.bbs-content :deep(span:has(img[data-ignore])) {
  display: none !important;
}
.bbs-content :deep(table) {
  width: 100%;
  margin: 12px 0;
  border-collapse: collapse;
  font-size: 12px;
}
.bbs-content :deep(th),
.bbs-content :deep(td) {
  padding: 7px 9px;
  border: 1px solid var(--border);
  text-align: left;
}
.bbs-content :deep(th) {
  background: var(--bg-soft-solid);
  color: var(--text);
}
.bbs-content :deep(.jinsom-file-download) {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 18px;
  padding: 12px;
  border: 1px solid var(--border);
  border-radius: var(--r-sm);
  background: var(--bg-soft-solid);
  line-height: 1.5;
}
.bbs-content :deep(.jinsom-file-download .name) {
  min-width: 0;
  flex: 1 1 220px;
  overflow-wrap: anywhere;
  color: var(--text);
  font-size: 13px;
  font-weight: 500;
}
.bbs-content :deep(hr) {
  margin: 18px 0;
  border: 0;
  border-top: 1px solid var(--border);
}
.bbs-content :deep(pre) {
  overflow-x: auto;
  padding: 10px 12px;
  background: var(--bg-soft-solid);
  border: 1px solid var(--border);
}
.bbs-content :deep(code) {
  font-family: "Cascadia Code", "Consolas", monospace;
}
.bbs-content :deep(pre),
.bbs-content :deep(code) {
  white-space: pre-wrap;
  word-break: break-all;
}
.bbs-content :deep(.jinsom-file-download .pass) {
  margin-top: 3px;
  color: var(--text-4);
  font-size: 12px;
}
.bbs-content :deep(.jinsom-file-download .btn) {
  flex: 0 0 auto;
  min-width: 54px;
  padding: 4px 10px;
  border: 1px solid var(--border);
  border-radius: var(--r-xs);
  color: var(--accent);
  font-size: 12px;
  cursor: default;
  text-align: center;
}
.bbs-content :deep(.jinsom-file-download .btn:hover) {
  border-color: var(--accent);
}
.bbs-content :deep(.jinsom-file-download .pass:empty),
.bbs-content :deep(.jinsom-file-download .btn:empty) {
  display: none;
}
.bbs-content :deep(a) {
  color: var(--accent);
}
.bbs-content :deep(pre),
.bbs-content :deep(code) {
  white-space: pre-wrap;
  word-break: break-all;
}
</style>
