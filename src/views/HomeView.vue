<script setup lang="ts">
import { userFetch } from '../utils/userApi'
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '../stores/userStore'
import { useSettingsStore } from '../stores/settingsStore'
import { useCourseStore } from '../stores/courseStore'
import { useReviewStore } from '../stores/reviewStore'
import {
  Flame,
  ChevronLeft,
  ChevronRight,
  Share2,
  Play,
  X,
  Download,
  Copy,
  Keyboard,
  Headphones,
  FileEdit,
  ArrowUpRight,
  CheckCircle2,
} from 'lucide-vue-next'
import * as echarts from 'echarts'

const router = useRouter()
const userStore = useUserStore()
const settingsStore = useSettingsStore()
const courseStore = useCourseStore()
const reviewStore = useReviewStore()

const chartRef = ref<HTMLDivElement | null>(null)
let chartInstance: echarts.ECharts | null = null

const now = new Date()
const selectedYear = ref(now.getFullYear())
const selectedMonth = ref(now.getMonth() + 1)
const currentMonthLabel = computed(() => `${selectedYear.value}-${String(selectedMonth.value).padStart(2, '0')}`)

const showShareModal = ref(false)
const toastMsg = ref('')

interface RecentProgress {
  courseId: string
  courseTitle: string
  lessonId: string
  lessonTitle: string
  lessonNumber: number
  totalLessons: number
  sentenceIndex: number
  totalSentences: number
  progressPercent: number
}

interface ProgressRecord {
  courseId: string
  studySeconds?: number
  lastPracticedAt?: string
}

const recentProgress = ref<RecentProgress | null>(null)
const progressRecords = ref<ProgressRecord[]>([])

const recentCourseCover = computed(() => {
  const cid = recentProgress.value?.courseId || 'c_700'
  return courseStore.getCourseById(cid)?.cover || ''
})

const quickCourses = computed(() => courseStore.courses.slice(0, 3))

const pendingReviewCount = computed(() => reviewStore.items.filter(i => !i.isLearned).length)

const greetingText = computed(() => {
  const h = new Date().getHours()
  if (h < 6) return '夜深了，注意休息'
  if (h < 12) return '早上好'
  if (h < 18) return '下午好'
  return '晚上好'
})

// Daily Activity Ring (target: daily quota minutes or 15 mins for VIP)
const dailyTargetSeconds = computed(() =>
  userStore.vipActive ? 15 * 60 : Math.max(60, userStore.dailyQuotaSeconds || 10 * 60)
)
const dailyRingPercent = computed(() =>
  Math.min(100, Math.round(((userStore.profile.todayStudySeconds || 0) / dailyTargetSeconds.value) * 100))
)
const ringCircumference = 2 * Math.PI * 28
const ringDashOffset = computed(() => ringCircumference * (1 - dailyRingPercent.value / 100))

// Gamification: 3 achievable daily micro-quests
const dailyQuests = computed(() => {
  const checkedIn = Boolean(userStore.profile.hasCheckedInToday)
  const sentences = Number(userStore.profile.todaySentenceCount || 0)
  const studyMins = Math.floor(Number(userStore.profile.todayStudySeconds || 0) / 60)
  return [
    { id: 'checkin', label: '完成今日打卡', current: checkedIn ? 1 : 0, target: 1, unit: '次', done: checkedIn },
    { id: 'sentences', label: '敲击 10 个句子', current: Math.min(10, sentences), target: 10, unit: '句', done: sentences >= 10 },
    { id: 'minutes', label: '专注学习 5 分钟', current: Math.min(5, studyMins), target: 5, unit: '分', done: studyMins >= 5 },
  ]
})
const completedQuestsCount = computed(() => dailyQuests.value.filter(q => q.done).length)

async function fetchRecentProgress() {
  try {
    const [recentRes, allRes] = await Promise.all([
      userFetch('/api/user/progress/recent'),
      userFetch('/api/user/progress'),
    ])
    if (recentRes.ok) {
      const data = await recentRes.json()
      if (data && data.courseId && data.lessonId) recentProgress.value = data
      else if (data?.success && data.progress) recentProgress.value = data.progress
    }
    if (allRes.ok) {
      const list = await allRes.json()
      if (Array.isArray(list)) progressRecords.value = list
    }
  } catch (err) {
    console.error('Failed to fetch recent progress:', err)
  }
}

function formatSeconds(totalSecs: number) {
  const safe = Math.max(0, Math.floor(totalSecs || 0))
  const hours = Math.floor(safe / 3600)
  const mins = Math.floor((safe % 3600) / 60)
  const secs = safe % 60
  if (hours > 0) return `${hours}时${mins}分`
  if (mins === 0) return `${secs}秒`
  return `${mins}分${secs}秒`
}

function continuePractice(mode?: string) {
  const base = recentProgress.value?.courseId && recentProgress.value?.lessonId
    ? `/practice/${recentProgress.value.courseId}/${recentProgress.value.lessonId}`
    : '/practice/c_700/lesson_700_1'
  const params = new URLSearchParams()
  if (recentProgress.value?.sentenceIndex) params.set('sentence', String(recentProgress.value.sentenceIndex))
  if (mode) params.set('mode', mode)
  const qs = params.toString()
  router.push(qs ? `${base}?${qs}` : base)
}

function shiftMonth(delta: number) {
  let m = selectedMonth.value + delta
  let y = selectedYear.value
  if (m < 1) { m = 12; y -= 1 }
  else if (m > 12) { m = 1; y += 1 }
  selectedYear.value = y
  selectedMonth.value = m
  initChart()
}

function buildMonthlySeries() {
  const y = selectedYear.value
  const m = selectedMonth.value
  const daysInMonth = new Date(y, m, 0).getDate()
  const dailyMinutes = new Array<number>(daysInMonth).fill(0)

  for (const rec of progressRecords.value) {
    if (!rec.lastPracticedAt) continue
    const dt = new Date(rec.lastPracticedAt.replace(' ', 'T'))
    if (Number.isNaN(dt.getTime())) continue
    if (dt.getFullYear() === y && dt.getMonth() + 1 === m) {
      const idx = dt.getDate() - 1
      if (idx >= 0 && idx < daysInMonth) {
        dailyMinutes[idx] += Math.max(0.5, Number(((rec.studySeconds || 0) / 60).toFixed(1)))
      }
    }
  }

  const today = new Date()
  if (today.getFullYear() === y && today.getMonth() + 1 === m) {
    const todayIdx = today.getDate() - 1
    const todayMins = Number(((userStore.profile.todayStudySeconds || 0) / 60).toFixed(1))
    if (todayIdx >= 0 && todayIdx < daysInMonth && todayMins > dailyMinutes[todayIdx]) {
      dailyMinutes[todayIdx] = todayMins
    }
  }

  const days = Array.from({ length: daysInMonth }, (_, i) => String(i + 1).padStart(2, '0'))
  return { days, dailyMinutes }
}

const monthlyActiveDays = computed(() => buildMonthlySeries().dailyMinutes.filter(m => m > 0).length)

function initChart() {
  if (!chartRef.value) return
  if (chartInstance) chartInstance.dispose()
  chartInstance = echarts.init(chartRef.value)

  const isLight =
    settingsStore.settings.personalization?.theme === 'light' ||
    (typeof document !== 'undefined' && document.documentElement.classList.contains('light'))

  const { days, dailyMinutes } = buildMonthlySeries()
  const today = new Date()
  const isCurrentMonth = today.getFullYear() === selectedYear.value && today.getMonth() + 1 === selectedMonth.value

  chartInstance.setOption({
    backgroundColor: 'transparent',
    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'shadow' },
      formatter: (params: unknown) => {
        const item = (params as Array<{ dataIndex: number; name: string }>)[0]
        if (!item) return ''
        const mins = dailyMinutes[item.dataIndex] || 0
        return `${currentMonthLabel.value}-${item.name}<br/>学习时长：<strong>${mins.toFixed(1)} 分钟</strong>`
      },
      backgroundColor: isLight ? 'rgba(255,255,255,0.95)' : 'rgba(28,32,36,0.95)',
      borderColor: isLight ? 'rgba(0,0,0,0.08)' : 'rgba(255,255,255,0.1)',
      textStyle: { color: isLight ? '#1c2426' : '#f0f5f4', fontSize: 12 },
    },
    grid: { left: '0%', right: '1%', top: '12%', bottom: '4%', containLabel: true },
    xAxis: {
      type: 'category',
      data: days,
      axisLine: { show: false },
      axisTick: { show: false },
      axisLabel: { color: isLight ? '#7c8689' : '#7b8a90', fontSize: 10 },
    },
    yAxis: {
      type: 'value',
      minInterval: 1,
      splitLine: { lineStyle: { color: isLight ? 'rgba(0,0,0,0.05)' : 'rgba(255,255,255,0.06)', type: 'dashed' } },
      axisLabel: { color: isLight ? '#9ca3a6' : '#5e6d73', fontSize: 10 },
    },
    series: [
      {
        type: 'bar',
        barWidth: '54%',
        data: dailyMinutes.map((mins, idx) => {
          const isToday = isCurrentMonth && idx === today.getDate() - 1
          const hasData = mins > 0
          return {
            value: hasData ? mins : 0.08,
            itemStyle: {
              color: isToday ? '#f59e0b' : hasData ? '#14b8a6' : isLight ? 'rgba(0,0,0,0.06)' : 'rgba(255,255,255,0.07)',
              borderRadius: [5, 5, 5, 5],
            },
          }
        }),
      },
    ],
  })
}

function handleResize() {
  chartInstance?.resize()
}

watch(() => settingsStore.settings.personalization?.theme, () => initChart())
watch(() => userStore.profile.todayStudySeconds, () => initChart())

onMounted(async () => {
  await userStore.fetchProfile()
  await fetchRecentProgress()
  initChart()
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  chartInstance?.dispose()
})

function copyShareLink() {
  const summary = `我在研习岛已连续打卡 ${userStore.profile.continuousDays} 天，累计精听练习 ${userStore.profile.totalSentenceCount} 句（${formatSeconds(userStore.profile.totalStudySeconds)}）！${window.location.origin}`
  navigator.clipboard.writeText(summary)
  toastMsg.value = '战报与分享链接已复制！'
  setTimeout(() => { toastMsg.value = '' }, 2200)
}

function downloadSharePoster() {
  const canvas = document.createElement('canvas')
  canvas.width = 720
  canvas.height = 920
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  const grad = ctx.createLinearGradient(0, 0, 720, 920)
  grad.addColorStop(0, '#172b2d')
  grad.addColorStop(1, '#0f1719')
  ctx.fillStyle = grad
  ctx.fillRect(0, 0, 720, 920)

  ctx.fillStyle = '#5eead4'
  ctx.font = 'bold 28px -apple-system, BlinkMacSystemFont, sans-serif'
  ctx.fillText('研习岛 · 学习战报', 64, 96)

  ctx.fillStyle = '#ffffff'
  ctx.font = 'bold 48px -apple-system, BlinkMacSystemFont, sans-serif'
  ctx.fillText(userStore.profile.nickname || '研习学员', 64, 190)

  ctx.fillStyle = '#fbbf24'
  ctx.font = '600 28px -apple-system, BlinkMacSystemFont, sans-serif'
  ctx.fillText(`连续打卡 ${userStore.profile.continuousDays} 天 · Lv.${userStore.levelInfo.level}`, 64, 245)

  const drawStat = (x: number, y: number, label: string, value: string) => {
    ctx.fillStyle = 'rgba(255,255,255,0.06)'
    ctx.beginPath()
    ctx.roundRect(x, y, 280, 160, 24)
    ctx.fill()
    ctx.fillStyle = '#94a3b8'
    ctx.font = '24px -apple-system, BlinkMacSystemFont, sans-serif'
    ctx.fillText(label, x + 28, y + 58)
    ctx.fillStyle = '#f8fafc'
    ctx.font = 'bold 44px monospace'
    ctx.fillText(value, x + 28, y + 122)
  }
  drawStat(64, 330, '累计敲击句子', `${userStore.profile.totalSentenceCount} 句`)
  drawStat(376, 330, '累计专注时长', formatSeconds(userStore.profile.totalStudySeconds))
  drawStat(64, 520, '今日已练习', `${userStore.profile.todaySentenceCount} 句`)
  drawStat(376, 520, '今日专注时长', formatSeconds(userStore.profile.todayStudySeconds))

  ctx.fillStyle = '#cbd5e1'
  ctx.font = '26px -apple-system, BlinkMacSystemFont, sans-serif'
  ctx.fillText('我们不想让英语变得更难，只想让你敲着敲着就会了。', 64, 790)

  const a = document.createElement('a')
  a.href = canvas.toDataURL('image/png')
  a.download = `yanxidao-report-${currentMonthLabel.value}.png`
  a.click()
  toastMsg.value = '战报海报 PNG 已下载！'
  setTimeout(() => { toastMsg.value = '' }, 2200)
}
</script>

<template>
  <div class="p-5 md:p-6 max-w-[1440px] mx-auto select-none">
    <!-- Asymmetric macOS Bento Workspace Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">
      <!-- LEFT MAIN COLUMN (8/12): Media Hero + Screen Time Activity -->
      <div class="lg:col-span-8 space-y-4">
        <!-- Apple-style Now Playing / Continue Learning Card -->
        <div class="mac-card relative overflow-hidden rounded-2xl border p-5 md:p-6 flex flex-col sm:flex-row items-start sm:items-center gap-5">
          <!-- Subtle blurred course cover tint -->
          <img
            v-if="recentCourseCover"
            :src="recentCourseCover"
            alt=""
            class="absolute inset-0 w-full h-full object-cover opacity-[0.07] blur-2xl scale-125 pointer-events-none"
          />

          <!-- Course Artwork Thumbnail -->
          <div class="relative z-10 w-24 h-32 sm:w-28 sm:h-36 rounded-xl overflow-hidden shadow-lg shrink-0 bg-teal-500/15 border border-black/10 dark:border-white/10">
            <img v-if="recentCourseCover" :src="recentCourseCover" alt="Cover" class="w-full h-full object-cover" />
            <div v-else class="w-full h-full flex items-center justify-center bg-gradient-to-br from-teal-500/40 to-amber-500/30 text-white font-bold text-2xl">
              研
            </div>
          </div>

          <!-- Content & Actions -->
          <div class="relative z-10 flex-1 min-w-0 space-y-2.5 w-full">
            <div class="text-xs font-medium opacity-60">
              {{ greetingText }}，{{ userStore.profile.nickname }} · 上次学习
            </div>
            <h1 class="text-xl md:text-2xl font-bold tracking-tight truncate">
              {{ recentProgress ? recentProgress.courseTitle : '高频英语700句全场景通关' }}
            </h1>
            <div class="text-xs opacity-70 flex flex-wrap items-center gap-x-2.5 gap-y-1">
              <template v-if="recentProgress">
                <span>第 {{ recentProgress.lessonNumber }} 课</span>
                <span>·</span>
                <span>第 {{ recentProgress.sentenceIndex + 1 }} / {{ recentProgress.totalSentences }} 句</span>
                <span>·</span>
                <span class="font-mono font-semibold text-teal-500 dark:text-teal-300">{{ recentProgress.progressPercent }}%</span>
              </template>
              <template v-else>
                <span>建议打开声音搭配键盘练习，体验更沉浸</span>
              </template>
            </div>

            <!-- Slim macOS progress bar -->
            <div class="w-full h-1.5 rounded-full bg-black/10 dark:bg-white/10 overflow-hidden">
              <div
                class="h-full rounded-full bg-gradient-to-r from-teal-500 to-amber-400 transition-all duration-500"
                :style="{ width: `${Math.max(4, recentProgress?.progressPercent || 4)}%` }"
              ></div>
            </div>

            <div class="flex flex-wrap items-center gap-2.5 pt-1">
              <button
                @click="continuePractice()"
                class="px-5 py-2 rounded-xl bg-teal-600 hover:bg-teal-500 text-white font-semibold text-xs shadow-sm flex items-center gap-1.5 transition-all cursor-pointer"
              >
                <Play class="w-3.5 h-3.5 fill-white" />
                <span>{{ recentProgress ? '继续练习' : '开始练习' }}</span>
              </button>
              <button
                @click="router.push('/courses')"
                class="mac-pill px-4 py-2 rounded-xl text-xs font-medium cursor-pointer transition-colors"
              >
                浏览课程
              </button>
            </div>
          </div>
        </div>

        <!-- macOS Screen Time-Style Activity Panel -->
        <div class="mac-card rounded-2xl border p-5 space-y-4">
          <div class="flex flex-wrap items-start justify-between gap-4">
            <div class="space-y-2">
              <div class="text-xs font-semibold uppercase tracking-wider opacity-50">学习活动</div>
              <!-- Integrated compact metrics (no separate bloated card row!) -->
              <div class="flex flex-wrap items-baseline gap-x-6 gap-y-2">
                <div>
                  <span class="text-[11px] opacity-55 mr-1.5">今日</span>
                  <span class="text-xl font-bold font-mono">{{ formatSeconds(userStore.profile.todayStudySeconds) }}</span>
                </div>
                <div>
                  <span class="text-[11px] opacity-55 mr-1.5">累计</span>
                  <span class="text-xl font-bold font-mono">{{ formatSeconds(userStore.profile.totalStudySeconds) }}</span>
                </div>
                <div>
                  <span class="text-[11px] opacity-55 mr-1.5">已敲击</span>
                  <span class="text-xl font-bold font-mono">{{ userStore.profile.totalSentenceCount }}</span>
                  <span class="text-[11px] opacity-55 ml-1">句</span>
                </div>
                <span class="text-[11px] px-2 py-0.5 rounded-full bg-teal-500/15 text-teal-600 dark:text-teal-300 font-mono font-medium">
                  本月活跃 {{ monthlyActiveDays }} 天
                </span>
              </div>
            </div>

            <!-- Segmented month switcher -->
            <div class="mac-segmented flex items-center rounded-lg p-0.5 border text-xs shrink-0">
              <button @click="shiftMonth(-1)" class="p-1 rounded-md hover:bg-black/5 dark:hover:bg-white/10 cursor-pointer" title="上个月">
                <ChevronLeft class="w-3.5 h-3.5" />
              </button>
              <span class="px-2.5 font-mono text-[11px] font-medium">{{ currentMonthLabel }}</span>
              <button @click="shiftMonth(1)" class="p-1 rounded-md hover:bg-black/5 dark:hover:bg-white/10 cursor-pointer" title="下个月">
                <ChevronRight class="w-3.5 h-3.5" />
              </button>
            </div>
          </div>

          <div ref="chartRef" class="w-full h-56"></div>
        </div>

        <!-- Gamified Daily Micro-Quests Strip -->
        <div class="mac-card rounded-2xl border p-4 space-y-3">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="text-xs font-semibold uppercase tracking-wider opacity-55">每日微任务</span>
              <span class="text-[11px] font-mono px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-600 dark:text-amber-300 font-semibold">
                {{ completedQuestsCount }} / 3
              </span>
            </div>
            <span
              v-if="completedQuestsCount === 3"
              class="text-[11px] font-semibold text-emerald-600 dark:text-emerald-300"
            >
              研习岛今日点亮 ✨
            </span>
            <span v-else class="text-[11px] opacity-50">全部完成点亮今日小岛</span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <div
              v-for="q in dailyQuests"
              :key="q.id"
              class="rounded-xl p-3 border transition-colors"
              :class="q.done
                ? 'bg-emerald-500/10 border-emerald-500/30'
                : 'bg-black/[0.03] dark:bg-white/[0.03] border-black/5 dark:border-white/5'"
            >
              <div class="flex items-center justify-between gap-2 text-xs font-medium">
                <span class="truncate">{{ q.label }}</span>
                <span class="font-mono text-[10px] shrink-0" :class="q.done ? 'text-emerald-600 dark:text-emerald-300 font-bold' : 'opacity-60'">
                  {{ q.done ? '✓' : `${q.current}/${q.target}${q.unit}` }}
                </span>
              </div>
              <div class="mt-2 w-full h-1.5 rounded-full bg-black/10 dark:bg-white/10 overflow-hidden">
                <div
                  class="h-full rounded-full transition-all duration-300"
                  :class="q.done ? 'bg-emerald-500' : 'bg-teal-500'"
                  :style="{ width: `${Math.min(100, (q.current / q.target) * 100)}%` }"
                ></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- RIGHT FUNCTIONAL INSPECTOR COLUMN (4/12): Control Center + Ring + Courses List -->
      <div class="lg:col-span-4 space-y-4">
        <!-- macOS Control Center 2x2 Quick Launchpad -->
        <div class="grid grid-cols-2 gap-3">
          <button
            @click="continuePractice('typing')"
            class="mac-card rounded-2xl border p-4 text-left space-y-2.5 hover:-translate-y-0.5 transition-all cursor-pointer group"
          >
            <div class="w-9 h-9 rounded-xl bg-teal-500/15 text-teal-500 dark:text-teal-300 flex items-center justify-center group-hover:scale-105 transition-transform">
              <Keyboard class="w-4 h-4" />
            </div>
            <div>
              <div class="text-xs font-bold">打字精听</div>
              <div class="text-[11px] opacity-55">指法与跟打</div>
            </div>
          </button>

          <button
            @click="continuePractice('dictation')"
            class="mac-card rounded-2xl border p-4 text-left space-y-2.5 hover:-translate-y-0.5 transition-all cursor-pointer group"
          >
            <div class="w-9 h-9 rounded-xl bg-sky-500/15 text-sky-500 dark:text-sky-300 flex items-center justify-center group-hover:scale-105 transition-transform">
              <Headphones class="w-4 h-4" />
            </div>
            <div>
              <div class="text-xs font-bold">纯听听写</div>
              <div class="text-[11px] opacity-55">盲听磨耳朵</div>
            </div>
          </button>

          <button
            @click="router.push('/review')"
            class="mac-card rounded-2xl border p-4 text-left space-y-2.5 hover:-translate-y-0.5 transition-all cursor-pointer group relative"
          >
            <div class="flex items-center justify-between">
              <div class="w-9 h-9 rounded-xl bg-amber-500/15 text-amber-500 dark:text-amber-300 flex items-center justify-center group-hover:scale-105 transition-transform">
                <FileEdit class="w-4 h-4" />
              </div>
              <span v-if="pendingReviewCount > 0" class="px-1.5 py-0.5 rounded-full text-[10px] font-mono font-bold bg-amber-500/20 text-amber-500 dark:text-amber-300">
                {{ pendingReviewCount }}
              </span>
            </div>
            <div>
              <div class="text-xs font-bold">复习错题</div>
              <div class="text-[11px] opacity-55">巩固薄弱句</div>
            </div>
          </button>

          <button
            @click="showShareModal = true"
            class="mac-card rounded-2xl border p-4 text-left space-y-2.5 hover:-translate-y-0.5 transition-all cursor-pointer group"
          >
            <div class="w-9 h-9 rounded-xl bg-emerald-500/15 text-emerald-500 dark:text-emerald-300 flex items-center justify-center group-hover:scale-105 transition-transform">
              <Share2 class="w-4 h-4" />
            </div>
            <div>
              <div class="text-xs font-bold">学习战报</div>
              <div class="text-[11px] opacity-55">导出 PNG 海报</div>
            </div>
          </button>
        </div>

        <!-- Daily Activity Ring & Streak Widget -->
        <div class="mac-card rounded-2xl border p-4 flex items-center gap-4">
          <div class="relative w-16 h-16 shrink-0 flex items-center justify-center">
            <svg class="w-16 h-16 -rotate-90" viewBox="0 0 68 68">
              <circle cx="34" cy="34" r="28" fill="none" stroke="currentColor" stroke-width="6" class="opacity-10" />
              <circle
                cx="34"
                cy="34"
                r="28"
                fill="none"
                stroke="#14b8a6"
                stroke-width="6"
                stroke-linecap="round"
                :stroke-dasharray="ringCircumference"
                :stroke-dashoffset="ringDashOffset"
                class="transition-all duration-500"
              />
            </svg>
            <span class="absolute text-xs font-bold font-mono">{{ dailyRingPercent }}%</span>
          </div>

          <div class="flex-1 min-w-0 space-y-1">
            <div class="flex items-center gap-1.5 text-sm font-bold">
              <Flame class="w-4 h-4 text-amber-500 fill-amber-400/30" />
              <span>连续学习 {{ userStore.profile.continuousDays }} 天</span>
            </div>
            <div class="text-[11px] opacity-60 flex items-center gap-1">
              <CheckCircle2 v-if="userStore.profile.hasCheckedInToday" class="w-3 h-3 text-emerald-500" />
              <span>{{ userStore.profile.hasCheckedInToday ? '今日已打卡，保持状态！' : '完成一课或点击右上角打卡' }}</span>
            </div>
          </div>
        </div>

        <!-- Quick Courses List (macOS Finder-style rows) -->
        <div class="mac-card rounded-2xl border p-4 space-y-2.5">
          <div class="flex items-center justify-between px-1">
            <span class="text-xs font-semibold opacity-60">推荐课程</span>
            <button @click="router.push('/courses')" class="text-[11px] font-medium text-teal-600 dark:text-teal-300 hover:underline cursor-pointer">
              全部
            </button>
          </div>

          <div class="space-y-1">
            <button
              v-for="course in quickCourses"
              :key="course.id"
              @click="router.push(`/course/${course.id}`)"
              class="w-full flex items-center gap-3 p-2 rounded-xl hover:bg-black/5 dark:hover:bg-white/5 transition-colors cursor-pointer text-left group"
            >
              <img
                v-if="course.cover"
                :src="course.cover"
                alt=""
                class="w-10 h-10 rounded-lg object-cover shrink-0 bg-black/10"
              />
              <div class="flex-1 min-w-0">
                <div class="text-xs font-semibold truncate">{{ course.title }}</div>
                <div class="text-[10px] opacity-55 truncate">{{ course.instructor?.name || '研习岛' }} · {{ course.lessonCount || 0 }} 小节</div>
              </div>
              <ArrowUpRight class="w-3.5 h-3.5 opacity-35 group-hover:opacity-80 transition-opacity shrink-0" />
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Share Poster Modal -->
    <div
      v-if="showShareModal"
      class="fixed inset-0 z-50 flex items-center justify-center bg-black/55 backdrop-blur-sm p-4"
      @click.self="showShareModal = false"
    >
      <div class="mac-spotlight w-full max-w-sm rounded-2xl border p-5 shadow-2xl space-y-4 text-center">
        <div class="flex items-center justify-between border-b border-black/10 dark:border-white/10 pb-3 text-left">
          <span class="text-sm font-bold">学习战报分享</span>
          <button @click="showShareModal = false" class="opacity-60 hover:opacity-100 cursor-pointer">
            <X class="w-4 h-4" />
          </button>
        </div>

        <div class="p-5 rounded-2xl bg-gradient-to-br from-[#193033] to-[#0f191c] text-white space-y-3 border border-white/10">
          <div class="w-14 h-14 mx-auto rounded-full overflow-hidden ring-2 ring-amber-400/50">
            <img :src="userStore.profile.avatar" class="w-full h-full object-cover" />
          </div>
          <div>
            <div class="font-bold text-base">{{ userStore.profile.nickname }}</div>
            <div class="text-xs text-amber-300 mt-0.5">连续打卡 {{ userStore.profile.continuousDays }} 天 · Lv.{{ userStore.levelInfo.level }}</div>
          </div>
          <div class="grid grid-cols-2 gap-3 py-3 border-y border-white/10 text-left text-xs">
            <div>
              <div class="text-white/60">已敲击句子</div>
              <div class="text-base font-bold font-mono">{{ userStore.profile.totalSentenceCount }} 句</div>
            </div>
            <div>
              <div class="text-white/60">专注学习</div>
              <div class="text-base font-bold font-mono">{{ formatSeconds(userStore.profile.totalStudySeconds) }}</div>
            </div>
          </div>
        </div>

        <div v-if="toastMsg" class="text-xs text-emerald-500 font-medium">{{ toastMsg }}</div>

        <div class="flex items-center gap-2.5">
          <button @click="copyShareLink" class="mac-pill flex-1 py-2 rounded-xl text-xs font-semibold flex items-center justify-center gap-1.5 cursor-pointer">
            <Copy class="w-3.5 h-3.5" />
            <span>复制文案</span>
          </button>
          <button @click="downloadSharePoster" class="flex-1 py-2 rounded-xl bg-teal-600 hover:bg-teal-500 text-white font-semibold text-xs flex items-center justify-center gap-1.5 cursor-pointer">
            <Download class="w-3.5 h-3.5" />
            <span>下载 PNG</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
