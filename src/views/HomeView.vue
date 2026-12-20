<script setup lang="ts">
import { userFetch } from '../utils/userApi'
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '../stores/userStore'
import { useSettingsStore } from '../stores/settingsStore'
import {
  Clock,
  Flame,
  Heart,
  ChevronLeft,
  ChevronRight,
  Share2,
  Play,
  CheckCircle2,
  X,
  Download,
  Copy,
  Sparkles,
  BookOpen,
  Calendar,
  TrendingUp,
  Headphones,
} from 'lucide-vue-next'
import * as echarts from 'echarts'

const router = useRouter()
const userStore = useUserStore()
const settingsStore = useSettingsStore()

const chartRef = ref<HTMLDivElement | null>(null)
let chartInstance: echarts.ECharts | null = null

const now = new Date()
const selectedYear = ref(now.getFullYear())
const selectedMonth = ref(now.getMonth() + 1) // 1..12
const currentMonthLabel = computed(() => `${selectedYear.value}-${String(selectedMonth.value).padStart(2, '0')}`)

const showPhilosophyModal = ref(false)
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

const greetingText = computed(() => {
  const h = new Date().getHours()
  if (h < 6) return '夜深了，注意休息'
  if (h < 12) return '早上好'
  if (h < 18) return '下午好'
  return '晚上好'
})

async function fetchRecentProgress() {
  try {
    const [recentRes, allRes] = await Promise.all([
      userFetch('/api/user/progress/recent'),
      userFetch('/api/user/progress'),
    ])
    if (recentRes.ok) {
      const data = await recentRes.json()
      if (data && data.courseId && data.lessonId) {
        recentProgress.value = data
      } else if (data?.success && data.progress) {
        recentProgress.value = data.progress
      }
    }
    if (allRes.ok) {
      const list = await allRes.json()
      if (Array.isArray(list)) {
        progressRecords.value = list
      }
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

function continuePractice() {
  if (typeof window !== 'undefined' && window.speechSynthesis) {
    try {
      window.speechSynthesis.resume()
    } catch {}
  }
  if (recentProgress.value && recentProgress.value.courseId && recentProgress.value.lessonId) {
    router.push(`/practice/${recentProgress.value.courseId}/${recentProgress.value.lessonId}?sentence=${recentProgress.value.sentenceIndex}`)
  } else {
    router.push('/practice/c_700/lesson_700_1')
  }
}

function shiftMonth(delta: number) {
  let m = selectedMonth.value + delta
  let y = selectedYear.value
  if (m < 1) {
    m = 12
    y -= 1
  } else if (m > 12) {
    m = 1
    y += 1
  }
  selectedYear.value = y
  selectedMonth.value = m
  initChart()
}

function buildMonthlySeries() {
  const y = selectedYear.value
  const m = selectedMonth.value
  const daysInMonth = new Date(y, m, 0).getDate()
  const dailyMinutes = new Array<number>(daysInMonth).fill(0)

  // Aggregate real progress records by day in selected month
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

  // Merge today's live study seconds for the current month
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

function initChart() {
  if (!chartRef.value) return
  if (chartInstance) {
    chartInstance.dispose()
  }
  chartInstance = echarts.init(chartRef.value)

  const isLight =
    settingsStore.settings.personalization?.theme === 'light' ||
    (typeof document !== 'undefined' && document.documentElement.classList.contains('light'))

  const { days, dailyMinutes } = buildMonthlySeries()
  const today = new Date()
  const isCurrentMonth = today.getFullYear() === selectedYear.value && today.getMonth() + 1 === selectedMonth.value

  const option: echarts.EChartsOption = {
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
      backgroundColor: isLight ? '#fffdf9' : '#182226',
      borderColor: isLight ? '#e3dfd5' : '#2c3d44',
      textStyle: { color: isLight ? '#1c2426' : '#f0f5f4', fontSize: 12 },
    },
    grid: {
      left: '1%',
      right: '1%',
      top: '14%',
      bottom: '6%',
      containLabel: true,
    },
    xAxis: {
      type: 'category',
      data: days,
      axisLine: { lineStyle: { color: isLight ? '#e3dfd5' : '#28363c' } },
      axisTick: { show: false },
      axisLabel: { color: isLight ? '#627075' : '#8da2a8', fontSize: 11 },
    },
    yAxis: {
      type: 'value',
      minInterval: 1,
      splitLine: { lineStyle: { color: isLight ? '#edeae2' : '#1e2a2f', type: 'dashed' } },
      axisLabel: { color: isLight ? '#8c9496' : '#6f858b', fontSize: 10 },
    },
    series: [
      {
        type: 'bar',
        barWidth: '58%',
        data: dailyMinutes.map((mins, idx) => {
          const isToday = isCurrentMonth && idx === today.getDate() - 1
          const hasData = mins > 0
          return {
            value: hasData ? mins : 0.12,
            itemStyle: {
              color: isToday
                ? new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                    { offset: 0, color: '#f59e0b' },
                    { offset: 1, color: '#14b8a6' },
                  ])
                : hasData
                ? '#14b8a6'
                : isLight
                ? '#e8e4da'
                : '#1f2d32',
              borderRadius: [6, 6, 0, 0],
            },
          }
        }),
      },
    ],
  }

  chartInstance.setOption(option)
}

function handleResize() {
  chartInstance?.resize()
}

watch(
  () => settingsStore.settings.personalization?.theme,
  () => initChart()
)

watch(
  () => userStore.profile.todayStudySeconds,
  () => initChart()
)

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
  const summary = `我在研习岛（YanXiDao）已连续打卡 ${userStore.profile.continuousDays} 天，累计精听练习 ${userStore.profile.totalSentenceCount} 句（${formatSeconds(userStore.profile.totalStudySeconds)}）！一起来敲着敲着学英语吧：${window.location.origin}`
  navigator.clipboard.writeText(summary)
  toastMsg.value = '战报与分享链接已复制！'
  setTimeout(() => {
    toastMsg.value = ''
  }, 2200)
}

function downloadSharePoster() {
  const canvas = document.createElement('canvas')
  canvas.width = 720
  canvas.height = 920
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  // Warm island gradient background
  const grad = ctx.createLinearGradient(0, 0, 720, 920)
  grad.addColorStop(0, '#182b2e')
  grad.addColorStop(0.55, '#132023')
  grad.addColorStop(1, '#0f181a')
  ctx.fillStyle = grad
  ctx.fillRect(0, 0, 720, 920)

  // Accent glow
  const glow = ctx.createRadialGradient(580, 140, 20, 580, 140, 280)
  glow.addColorStop(0, 'rgba(245, 158, 11, 0.24)')
  glow.addColorStop(1, 'rgba(245, 158, 11, 0)')
  ctx.fillStyle = glow
  ctx.fillRect(0, 0, 720, 920)

  ctx.fillStyle = '#5eead4'
  ctx.font = 'bold 28px "Plus Jakarta Sans", sans-serif'
  ctx.fillText('研习岛 · 学习战报', 64, 96)

  ctx.fillStyle = '#ffffff'
  ctx.font = 'bold 48px "Plus Jakarta Sans", sans-serif'
  ctx.fillText(userStore.profile.nickname || '研习学员', 64, 190)

  ctx.fillStyle = '#fbbf24'
  ctx.font = '600 28px "Plus Jakarta Sans", sans-serif'
  ctx.fillText(`连续打卡 ${userStore.profile.continuousDays} 天  ·  Lv.${userStore.levelInfo.level}`, 64, 245)

  // Stats boxes
  const drawStat = (x: number, y: number, label: string, value: string) => {
    ctx.fillStyle = 'rgba(255,255,255,0.06)'
    ctx.beginPath()
    ctx.roundRect(x, y, 280, 160, 24)
    ctx.fill()
    ctx.fillStyle = '#94a3b8'
    ctx.font = '24px "Plus Jakarta Sans", sans-serif'
    ctx.fillText(label, x + 28, y + 58)
    ctx.fillStyle = '#f8fafc'
    ctx.font = 'bold 44px "JetBrains Mono", monospace'
    ctx.fillText(value, x + 28, y + 122)
  }
  drawStat(64, 330, '累计敲击句子', `${userStore.profile.totalSentenceCount} 句`)
  drawStat(376, 330, '累计专注时长', formatSeconds(userStore.profile.totalStudySeconds))
  drawStat(64, 520, '今日已练习', `${userStore.profile.todaySentenceCount} 句`)
  drawStat(376, 520, '今日专注时长', formatSeconds(userStore.profile.todayStudySeconds))

  ctx.fillStyle = '#cbd5e1'
  ctx.font = '26px "Plus Jakarta Sans", sans-serif'
  ctx.fillText('“我们不想让英语变得更难，', 64, 770)
  ctx.fillText(' 只想让你敲着敲着就会了。”', 64, 814)

  ctx.fillStyle = '#64748b'
  ctx.font = '20px "JetBrains Mono", monospace'
  ctx.fillText(new Date().toLocaleDateString('zh-CN'), 64, 868)

  const a = document.createElement('a')
  a.href = canvas.toDataURL('image/png')
  a.download = `yanxidao-report-${currentMonthLabel.value}.png`
  a.click()
  toastMsg.value = '战报海报 PNG 已生成并下载！'
  setTimeout(() => {
    toastMsg.value = ''
  }, 2200)
}

const monthlyActiveDays = computed(() => {
  const { dailyMinutes } = buildMonthlySeries()
  return dailyMinutes.filter(m => m > 0).length
})
</script>

<template>
  <div class="p-6 md:p-8 space-y-6 max-w-7xl mx-auto select-none">
    <!-- Hero Section: Warm Welcome + Primary Continue Learning CTA -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
      <div class="home-hero-card lg:col-span-2 relative overflow-hidden p-6 md:p-7 rounded-3xl bg-gradient-to-br from-[#1b2d30] via-[#172327] to-[#121c1f] border border-[#2c4146] shadow-xl">
        <!-- Subtle warm ambient glow -->
        <div class="absolute -right-16 -top-16 w-64 h-64 rounded-full bg-amber-400/12 blur-3xl pointer-events-none"></div>
        <div class="absolute right-24 -bottom-20 w-56 h-56 rounded-full bg-teal-400/15 blur-3xl pointer-events-none"></div>

        <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-6">
          <div class="space-y-3 max-w-xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 border border-amber-500/30 text-amber-300 text-xs font-medium">
              <Sparkles class="w-3.5 h-3.5" />
              <span>{{ greetingText }}，{{ userStore.profile.nickname }}</span>
            </div>

            <h1 class="text-2xl md:text-3xl font-bold text-white tracking-tight leading-snug">
              {{ recentProgress ? recentProgress.courseTitle : '高频英语700句全场景通关' }}
            </h1>

            <p class="text-xs md:text-sm text-slate-300 leading-relaxed flex flex-wrap items-center gap-x-3 gap-y-1">
              <template v-if="recentProgress">
                <span>上次学到第 {{ recentProgress.lessonNumber }} 课</span>
                <span class="text-slate-500">·</span>
                <span>第 {{ recentProgress.sentenceIndex + 1 }} / {{ recentProgress.totalSentences }} 句</span>
                <span class="text-slate-500">·</span>
                <span class="text-amber-300 font-semibold font-mono">进度 {{ recentProgress.progressPercent }}%</span>
              </template>
              <template v-else>
                <span class="inline-flex items-center gap-1.5">
                  <Headphones class="w-4 h-4 text-indigo-400" />
                  建议打开声音搭配键盘使用，敲着敲着就会了
                </span>
              </template>
            </p>

            <!-- Course progress bar -->
            <div v-if="recentProgress" class="w-full max-w-md h-2 rounded-full bg-white/10 overflow-hidden">
              <div
                class="h-full rounded-full bg-gradient-to-r from-teal-400 via-emerald-400 to-amber-400 transition-all duration-500"
                :style="{ width: `${Math.min(100, Math.max(4, recentProgress.progressPercent))}%` }"
              ></div>
            </div>
          </div>

          <div class="flex flex-col gap-2.5 shrink-0">
            <button
              @click="continuePractice"
              class="px-7 py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-bold text-sm shadow-lg shadow-amber-500/25 flex items-center justify-center gap-2 transition-all hover:-translate-y-0.5 cursor-pointer"
            >
              <Play class="w-4 h-4 fill-slate-950" />
              <span>{{ recentProgress ? '继续练习' : '开始练习' }}</span>
            </button>
            <button
              @click="router.push('/courses')"
              class="px-5 py-2 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 text-slate-200 text-xs font-medium transition-colors cursor-pointer"
            >
              浏览全部课程
            </button>
          </div>
        </div>
      </div>

      <!-- Right Card: Daily Streak & Share -->
      <div class="p-6 rounded-3xl bg-[#141826] border border-[#22283e] flex flex-col justify-between gap-4 relative overflow-hidden">
        <div class="flex items-start justify-between">
          <div>
            <div class="text-xs font-medium text-slate-400">连续学习天数</div>
            <div class="mt-2 flex items-baseline gap-1.5">
              <span class="text-4xl font-bold text-white font-mono tracking-tight">{{ userStore.profile.continuousDays }}</span>
              <span class="text-sm text-slate-400">天</span>
            </div>
          </div>
          <div class="w-12 h-12 rounded-2xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center">
            <Flame class="w-6 h-6 text-amber-400 fill-amber-400/30" />
          </div>
        </div>

        <div class="text-xs text-slate-400 flex items-center gap-1.5">
          <CheckCircle2 class="w-3.5 h-3.5" :class="userStore.profile.hasCheckedInToday ? 'text-emerald-400' : 'text-slate-500'" />
          <span>{{ userStore.profile.hasCheckedInToday ? '今日已打卡，保持节奏很棒！' : '完成一节练习或点击右上角即可打卡' }}</span>
        </div>

        <button
          @click="showShareModal = true"
          class="share-achievement-btn w-full py-2.5 rounded-xl bg-teal-500/15 hover:bg-teal-500/25 border border-teal-500/35 text-teal-200 font-semibold text-xs flex items-center justify-center gap-2 transition-all cursor-pointer"
        >
          <Share2 class="w-3.5 h-3.5" />
          <span>生成学习战报海报</span>
        </button>
      </div>
    </div>

    <!-- Metric Cards with distinct icon anchors & warm hierarchy -->
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
      <div class="p-5 rounded-2xl bg-[#141826] border border-[#22283e] hover:border-blue-500/40 transition-colors flex items-center gap-4">
        <div class="w-11 h-11 rounded-2xl bg-blue-500/15 border border-blue-500/25 flex items-center justify-center shrink-0">
          <Clock class="w-5 h-5 text-blue-400" />
        </div>
        <div class="min-w-0">
          <div class="text-xs text-slate-400">今日学习时长</div>
          <div class="text-xl font-bold text-white font-mono mt-0.5 truncate">{{ formatSeconds(userStore.profile.todayStudySeconds) }}</div>
        </div>
      </div>

      <div class="p-5 rounded-2xl bg-[#141826] border border-[#22283e] hover:border-emerald-500/40 transition-colors flex items-center gap-4">
        <div class="w-11 h-11 rounded-2xl bg-emerald-500/15 border border-emerald-500/25 flex items-center justify-center shrink-0">
          <BookOpen class="w-5 h-5 text-emerald-400" />
        </div>
        <div class="min-w-0">
          <div class="text-xs text-slate-400">今日练习句数</div>
          <div class="text-xl font-bold text-white font-mono mt-0.5">{{ userStore.profile.todaySentenceCount }} <span class="text-xs font-sans font-normal text-slate-400">句</span></div>
        </div>
      </div>

      <div class="p-5 rounded-2xl bg-[#141826] border border-[#22283e] hover:border-indigo-500/40 transition-colors flex items-center gap-4">
        <div class="w-11 h-11 rounded-2xl bg-indigo-500/15 border border-indigo-500/25 flex items-center justify-center shrink-0">
          <Calendar class="w-5 h-5 text-indigo-400" />
        </div>
        <div class="min-w-0">
          <div class="text-xs text-slate-400">累计学习时长</div>
          <div class="text-xl font-bold text-white font-mono mt-0.5 truncate">{{ formatSeconds(userStore.profile.totalStudySeconds) }}</div>
        </div>
      </div>

      <div class="p-5 rounded-2xl bg-[#141826] border border-[#22283e] hover:border-purple-500/40 transition-colors flex items-center gap-4">
        <div class="w-11 h-11 rounded-2xl bg-purple-500/15 border border-purple-500/25 flex items-center justify-center shrink-0">
          <TrendingUp class="w-5 h-5 text-purple-400" />
        </div>
        <div class="min-w-0">
          <div class="text-xs text-slate-400">累计练习句数</div>
          <div class="text-xl font-bold text-white font-mono mt-0.5">{{ userStore.profile.totalSentenceCount }} <span class="text-xs font-sans font-normal text-slate-400">句</span></div>
        </div>
      </div>
    </div>

    <!-- Real Monthly Study Distribution Chart -->
    <div class="p-6 rounded-3xl bg-[#141826] border border-[#22283e] space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2.5">
          <div class="w-2.5 h-2.5 rounded-full bg-gradient-to-r from-teal-400 to-amber-400"></div>
          <div class="text-sm font-semibold text-slate-200">本月学习时长分布</div>
          <span class="text-[11px] px-2.5 py-0.5 rounded-full bg-[#1e2436] text-slate-300 font-mono">
            活跃 {{ monthlyActiveDays }} 天
          </span>
        </div>
        <div class="flex items-center gap-2 text-xs text-slate-400">
          <button
            @click="shiftMonth(-1)"
            class="p-1.5 rounded-lg bg-[#1c2237] hover:bg-[#252c46] text-slate-300 hover:text-white transition-colors cursor-pointer"
            title="上个月"
          >
            <ChevronLeft class="w-4 h-4" />
          </button>
          <span class="px-3 py-1 rounded-lg bg-[#1e2436] font-mono text-slate-200 min-w-[5.5rem] text-center">{{ currentMonthLabel }}</span>
          <button
            @click="shiftMonth(1)"
            class="p-1.5 rounded-lg bg-[#1c2237] hover:bg-[#252c46] text-slate-300 hover:text-white transition-colors cursor-pointer"
            title="下个月"
          >
            <ChevronRight class="w-4 h-4" />
          </button>
        </div>
      </div>

      <div ref="chartRef" class="w-full h-52"></div>
    </div>

    <!-- Subtle Philosophy Bar -->
    <div class="home-philosophy-bar flex flex-wrap items-center justify-between gap-3 px-6 py-4 rounded-2xl bg-[#141826]/80 border border-[#22283e]">
      <div class="flex items-center gap-3">
        <Heart class="w-4 h-4 text-rose-400 shrink-0" />
        <span class="text-xs md:text-sm text-slate-300">我们不想让英语变得更难，我们只想让你敲着敲着就会了。</span>
      </div>
      <button
        @click="showPhilosophyModal = true"
        class="px-4 py-1.5 rounded-xl bg-[#20263c] hover:bg-[#2b3452] text-xs font-semibold text-slate-200 border border-[#2d3652] transition-colors cursor-pointer"
      >
        我们的初心
      </button>
    </div>

    <!-- Philosophy Modal -->
    <div
      v-if="showPhilosophyModal"
      class="fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-sm p-4"
      @click.self="showPhilosophyModal = false"
    >
      <div class="w-full max-w-md bg-[#181c2b] border border-[#272d45] rounded-2xl p-6 shadow-2xl space-y-4">
        <div class="flex items-center justify-between border-b border-[#242a40] pb-3">
          <h3 class="text-base font-bold text-white flex items-center gap-2">
            <Heart class="w-4 h-4 text-rose-400 fill-rose-400" />
            <span>我们的初心</span>
          </h3>
          <button @click="showPhilosophyModal = false" class="text-slate-400 hover:text-white cursor-pointer">
            <X class="w-5 h-5" />
          </button>
        </div>
        <div class="text-sm text-slate-300 leading-relaxed space-y-2">
          <p>学英语不应该是一场痛苦的死记硬背。</p>
          <p>研习岛坚信：通过肌肉记忆、纯正 TTS 语音实时反馈、指法引导以及沉浸式的打字练习，你可以像玩游戏通关一样轻松掌握地道表达。</p>
          <p class="text-amber-300 font-medium">敲着敲着，英语自然印在脑海里。</p>
        </div>
        <button
          @click="showPhilosophyModal = false; continuePractice()"
          class="w-full py-2.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-bold text-xs mt-2 cursor-pointer"
        >
          开始敲击探索
        </button>
      </div>
    </div>

    <!-- Share Poster Modal (Real PNG Export) -->
    <div
      v-if="showShareModal"
      class="fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-sm p-4"
      @click.self="showShareModal = false"
    >
      <div class="w-full max-w-sm bg-[#181c2b] border border-[#272d45] rounded-2xl p-6 shadow-2xl space-y-4 text-center">
        <div class="flex items-center justify-between border-b border-[#242a40] pb-3 text-left">
          <span class="text-sm font-bold text-white">学习战报分享</span>
          <button @click="showShareModal = false" class="text-slate-400 hover:text-white cursor-pointer">
            <X class="w-5 h-5" />
          </button>
        </div>

        <div class="p-6 rounded-2xl bg-gradient-to-br from-[#232944] via-[#171b2d] to-[#111524] border border-[#30395c] space-y-4 relative overflow-hidden">
          <div class="absolute -right-8 -top-8 w-28 h-28 rounded-full bg-amber-400/15 blur-2xl pointer-events-none"></div>
          <div class="user-avatar-wrap w-16 h-16 mx-auto rounded-full overflow-hidden ring-4 ring-amber-400/40 flex items-center justify-center relative z-10">
            <img :src="userStore.profile.avatar" class="user-avatar-img w-full h-full object-cover" />
          </div>
          <div class="relative z-10">
            <div class="font-bold text-white text-base">{{ userStore.profile.nickname }}</div>
            <div class="text-xs text-amber-300 mt-1 font-medium">
              连续打卡 {{ userStore.profile.continuousDays }} 天 · Lv.{{ userStore.levelInfo.level }}
            </div>
          </div>

          <div class="grid grid-cols-2 gap-3 py-3 border-y border-white/10 text-left relative z-10">
            <div>
              <div class="text-[11px] text-slate-400">已敲击句子</div>
              <div class="text-lg font-bold text-white font-mono">{{ userStore.profile.totalSentenceCount }} 句</div>
            </div>
            <div>
              <div class="text-[11px] text-slate-400">专注学习</div>
              <div class="text-lg font-bold text-white font-mono">{{ formatSeconds(userStore.profile.totalStudySeconds) }}</div>
            </div>
          </div>

          <div class="text-[11px] text-slate-400 relative z-10">
            研习岛 · 敲着敲着就会了
          </div>
        </div>

        <div v-if="toastMsg" class="text-xs text-emerald-400 font-medium">
          {{ toastMsg }}
        </div>

        <div class="flex items-center gap-3">
          <button
            @click="copyShareLink"
            class="flex-1 py-2.5 rounded-xl bg-[#23293f] hover:bg-[#2e3754] text-xs font-semibold text-slate-200 flex items-center justify-center gap-1.5 transition-colors cursor-pointer"
          >
            <Copy class="w-3.5 h-3.5" />
            <span>复制文案</span>
          </button>
          <button
            @click="downloadSharePoster"
            class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-bold text-xs flex items-center justify-center gap-1.5 transition-colors cursor-pointer"
          >
            <Download class="w-3.5 h-3.5" />
            <span>保存海报 PNG</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
