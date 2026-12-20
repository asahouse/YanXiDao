<script setup lang="ts">
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useMenuStore } from '../../stores/menuStore'
import { useSettingsStore } from '../../stores/settingsStore'
import { useReviewStore } from '../../stores/reviewStore'
import { useUserStore } from '../../stores/userStore'
import { VIP_TYPE_INFO } from '../../utils/levelRules'
import {
  Home,
  Star,
  LayoutGrid,
  BookOpen,
  FileEdit,
  Settings,
  Moon,
  Sun,
  Search,
  Crown,
} from 'lucide-vue-next'

const emit = defineEmits<{
  (e: 'openSpotlight'): void
}>()

const route = useRoute()
const router = useRouter()
const menuStore = useMenuStore()
const settingsStore = useSettingsStore()
const reviewStore = useReviewStore()
const userStore = useUserStore()

const isLightMode = computed(() => settingsStore.settings.personalization?.theme === 'light')

const iconComponentMap: Record<string, unknown> = {
  Home,
  Star,
  LayoutGrid,
  BookOpen,
  FileEdit,
  Settings,
}

const navGroups = computed(() => {
  const all = menuStore.visibleMenuItems
  const study = all.filter(i => ['/', '/review'].includes(i.path))
  const library = all.filter(i => ['/courses', '/teaching', '/favorites'].includes(i.path))
  const system = all.filter(i => ['/settings'].includes(i.path))
  const used = new Set([...study, ...library, ...system].map(i => i.id))
  const extra = all.filter(i => !used.has(i.id))
  return [
    { label: '研习', items: study },
    { label: '题库', items: [...library, ...extra] },
    { label: '偏好', items: system },
  ].filter(g => g.items.length > 0)
})

const pendingReviewCount = computed(() => reviewStore.items.filter(i => !i.isLearned).length)

const vipShortLabel = computed(() => {
  if (userStore.vipActive) {
    return VIP_TYPE_INFO[userStore.profile.vipType]?.shortLabel || 'VIP'
  }
  return ''
})

function navigate(path: string) {
  router.push(path)
}

function isActive(path: string) {
  if (path === '/') return route.path === '/'
  return route.path.startsWith(path)
}
</script>

<template>
  <aside class="mac-sidebar w-60 h-full rounded-2xl flex flex-col select-none shrink-0 z-20 border overflow-hidden">
    <!-- Top Window Accent & Brand -->
    <div class="px-4 pt-3.5 pb-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <!-- Subtle macOS window dots -->
        <div class="flex items-center gap-1.5 pr-1">
          <span class="w-2.5 h-2.5 rounded-full bg-[#ff5f57]/90"></span>
          <span class="w-2.5 h-2.5 rounded-full bg-[#febc2e]/90"></span>
          <span class="w-2.5 h-2.5 rounded-full bg-[#28c840]/90"></span>
        </div>
        <div class="w-6 h-6 rounded-lg bg-gradient-to-br from-teal-400 to-emerald-600 flex items-center justify-center shadow-sm">
          <span class="text-[11px] font-extrabold text-white leading-none">研</span>
        </div>
        <span class="text-sm font-bold tracking-tight">研习岛</span>
      </div>

      <!-- Compact Theme Toggle -->
      <button
        @click="settingsStore.toggleTheme()"
        class="mac-icon-btn w-7 h-7 rounded-lg flex items-center justify-center transition-colors cursor-pointer"
        :title="isLightMode ? '点击切换为深色模式' : '点击切换为浅色模式'"
      >
        <Sun v-if="isLightMode" class="w-3.5 h-3.5 text-amber-500" />
        <Moon v-else class="w-3.5 h-3.5 text-teal-300" />
      </button>
    </div>

    <!-- Spotlight Trigger Search Field -->
    <div class="px-3 pb-3">
      <button
        @click="emit('openSpotlight')"
        class="mac-search-field w-full flex items-center justify-between gap-2 px-3 py-1.5 rounded-lg text-xs transition-all cursor-pointer"
      >
        <span class="flex items-center gap-2 opacity-65">
          <Search class="w-3.5 h-3.5" />
          <span>搜索...</span>
        </span>
        <kbd class="px-1.5 py-0.5 text-[10px] font-mono rounded border border-current/15 opacity-60">⌘K</kbd>
      </button>
    </div>

    <!-- Grouped macOS Navigation -->
    <nav class="flex-1 px-2.5 pb-3 space-y-4 overflow-y-auto">
      <div v-for="group in navGroups" :key="group.label" class="space-y-0.5">
        <div class="px-2.5 pb-1 text-[10px] font-semibold uppercase tracking-wider opacity-45">
          {{ group.label }}
        </div>
        <button
          v-for="item in group.items"
          :key="item.id"
          @click="navigate(item.path)"
          :class="[
            'mac-nav-item w-full flex items-center gap-2.5 px-2.5 py-2 rounded-lg text-[13px] font-medium transition-all duration-150 text-left cursor-pointer',
            isActive(item.path) ? 'is-active' : ''
          ]"
        >
          <component
            :is="iconComponentMap[item.iconName] || LayoutGrid"
            class="w-4 h-4 shrink-0"
            :class="isActive(item.path) ? 'text-teal-500 dark:text-teal-400' : 'opacity-65'"
          />
          <span class="flex-1 truncate">{{ item.label }}</span>
          <span
            v-if="item.path === '/review' && pendingReviewCount > 0"
            class="px-1.5 py-0.5 rounded-full text-[10px] font-mono font-bold bg-amber-500/20 text-amber-500 dark:text-amber-300 leading-none"
          >
            {{ pendingReviewCount }}
          </span>
        </button>
      </div>
    </nav>

    <!-- Bottom macOS User Profile Tile -->
    <div class="p-2.5 border-t border-black/5 dark:border-white/5">
      <button
        @click="userStore.userCenterTab = 'info'; userStore.showUserCenterModal = true"
        class="mac-profile-tile w-full flex items-center gap-2.5 p-2 rounded-xl transition-all cursor-pointer text-left"
      >
        <div
          class="user-avatar-wrap w-8 h-8 rounded-full overflow-hidden shrink-0 ring-2"
          :class="userStore.vipActive ? 'ring-amber-400' : 'ring-teal-500/40'"
        >
          <img
            :src="userStore.profile.avatar"
            alt="Avatar"
            class="user-avatar-img w-full h-full object-cover"
          />
        </div>
        <div class="flex-1 min-w-0">
          <div class="flex items-center gap-1.5">
            <span class="text-xs font-semibold truncate">{{ userStore.profile.nickname }}</span>
            <Crown v-if="userStore.vipActive" class="w-3 h-3 text-amber-400 fill-amber-400/30 shrink-0" />
          </div>
          <div class="text-[10px] opacity-55 font-mono truncate">
            Lv.{{ userStore.levelInfo.level }} · {{ vipShortLabel || '普通用户' }}
          </div>
        </div>
      </button>
    </div>
  </aside>
</template>
