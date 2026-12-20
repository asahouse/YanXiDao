<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useUserStore } from '../../stores/userStore'
import { ChevronLeft, ChevronRight, Clock, Flame, Sparkles, Crown, Search } from 'lucide-vue-next'

const emit = defineEmits<{
  (e: 'openSpotlight'): void
}>()

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()

const isCheckingIn = ref(false)
const showCheckinToast = ref(false)
const checkinToastMsg = ref('')

async function handleCheckin() {
  if (isCheckingIn.value) return
  isCheckingIn.value = true
  try {
    const res = await userStore.checkIn()
    if (res) {
      checkinToastMsg.value = res.message || (res.alreadyCheckedIn ? '今日已完成打卡' : '打卡成功！')
      showCheckinToast.value = true
      setTimeout(() => {
        showCheckinToast.value = false
      }, 2500)
    }
  } finally {
    isCheckingIn.value = false
  }
}

const pageTitle = computed(() => {
  switch (route.name) {
    case 'home': return '工作台'
    case 'favorites': return '我的收藏'
    case 'courses': return '课程广场'
    case 'teaching': return '教辅广场'
    case 'course-detail': return '课程详情'
    case 'review': return '复习本'
    case 'settings': return '偏好设置'
    default: return '研习岛'
  }
})

const formattedRemainingQuota = computed(() => {
  if (userStore.vipActive) return '无限时'
  const secs = userStore.remainingFreeSeconds
  const m = Math.floor(secs / 60)
  const s = secs % 60
  return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
})

function openLevelTab() {
  userStore.userCenterTab = 'level'
  userStore.showUserCenterModal = true
}
</script>

<template>
  <header class="mac-toolbar h-12 flex items-center justify-between px-4 border-b select-none z-10 shrink-0 gap-3">
    <!-- Left: macOS History Back/Forward + Title -->
    <div class="flex items-center gap-2 min-w-0">
      <div class="flex items-center gap-0.5">
        <button
          @click="router.back()"
          class="mac-icon-btn w-7 h-7 rounded-lg flex items-center justify-center transition-colors cursor-pointer"
          title="后退"
        >
          <ChevronLeft class="w-4 h-4" />
        </button>
        <button
          @click="router.forward()"
          class="mac-icon-btn w-7 h-7 rounded-lg flex items-center justify-center transition-colors cursor-pointer"
          title="前进"
        >
          <ChevronRight class="w-4 h-4" />
        </button>
      </div>
      <span class="text-sm font-semibold tracking-tight truncate pl-1">{{ pageTitle }}</span>
    </div>

    <!-- Center: Spotlight quick trigger bar -->
    <button
      @click="emit('openSpotlight')"
      class="mac-search-field hidden md:flex items-center justify-between gap-6 px-3 py-1 rounded-lg text-xs min-w-[14rem] lg:min-w-[18rem] cursor-pointer transition-all"
      title="打开快捷指令面板 (⌘K / Ctrl+K)"
    >
      <span class="flex items-center gap-1.5 opacity-60">
        <Search class="w-3.5 h-3.5" />
        <span>快速跳转课程、功能或指令...</span>
      </span>
      <kbd class="px-1.5 py-0.5 text-[10px] font-mono rounded border border-current/15 opacity-55">⌘K</kbd>
    </button>

    <!-- Right: Compact Status Pills -->
    <div class="flex items-center gap-2 shrink-0">
      <!-- Quota / VIP pill -->
      <button
        @click="openLevelTab"
        class="mac-pill hidden sm:flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-mono cursor-pointer transition-colors"
        :title="`Lv.${userStore.levelInfo.level} ${userStore.levelInfo.title} | 点击查看等级与特权`"
      >
        <Crown v-if="userStore.vipActive" class="w-3.5 h-3.5 text-amber-400 fill-amber-400/20" />
        <Clock v-else class="w-3.5 h-3.5 opacity-70" />
        <span :class="!userStore.vipActive && userStore.remainingFreeSeconds <= 120 ? 'text-rose-500 font-bold' : ''">
          {{ userStore.vipActive ? '无限时' : formattedRemainingQuota }}
        </span>
      </button>

      <!-- Daily Check-in pill -->
      <div class="relative">
        <button
          @click="handleCheckin"
          :disabled="isCheckingIn"
          :class="[
            'flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-medium transition-all cursor-pointer border',
            userStore.profile.hasCheckedInToday
              ? 'bg-amber-500/15 border-amber-500/35 text-amber-500 dark:text-amber-300'
              : 'mac-pill hover:border-amber-500/40'
          ]"
        >
          <Flame class="w-3.5 h-3.5" :class="userStore.profile.hasCheckedInToday ? 'fill-amber-400 text-amber-400' : 'opacity-65'" />
          <span class="font-mono">{{ userStore.profile.hasCheckedInToday ? `${userStore.profile.continuousDays}天` : '打卡' }}</span>
        </button>

        <transition name="fade">
          <div
            v-if="showCheckinToast"
            class="absolute top-full right-0 mt-2 px-3 py-1.5 rounded-lg bg-slate-900/95 border border-teal-500/40 text-teal-200 text-xs shadow-xl whitespace-nowrap z-50 pointer-events-none flex items-center gap-1.5"
          >
            <Sparkles class="w-3.5 h-3.5 text-amber-400 shrink-0" />
            <span>{{ checkinToastMsg }}</span>
          </div>
        </transition>
      </div>
    </div>
  </header>
</template>
