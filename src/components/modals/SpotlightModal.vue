<script setup lang="ts">
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { useCourseStore } from '../../stores/courseStore'
import { useSettingsStore } from '../../stores/settingsStore'
import {
  Search,
  Home,
  BookOpen,
  Star,
  LayoutGrid,
  FileEdit,
  Settings,
  Play,
  Sun,
  Moon,
  CornerDownLeft,
  Sparkles,
} from 'lucide-vue-next'

const props = defineProps<{
  open: boolean
}>()

const emit = defineEmits<{
  (e: 'close'): void
}>()

const router = useRouter()
const courseStore = useCourseStore()
const settingsStore = useSettingsStore()

const query = ref('')
const activeIdx = ref(0)
const inputRef = ref<HTMLInputElement | null>(null)

interface SpotlightItem {
  id: string
  group: string
  title: string
  subtitle?: string
  icon: unknown
  action: () => void
}

const isLight = computed(() => settingsStore.settings.personalization?.theme === 'light')

const allItems = computed<SpotlightItem[]>(() => {
  const navItems: SpotlightItem[] = [
    { id: 'nav-home', group: '快速跳转', title: '首页工作台', subtitle: '学习概览与快捷入口', icon: Home, action: () => router.push('/') },
    { id: 'nav-courses', group: '快速跳转', title: '课程广场', subtitle: '浏览全部精选英语课程', icon: LayoutGrid, action: () => router.push('/courses') },
    { id: 'nav-teaching', group: '快速跳转', title: '教辅广场', subtitle: '同步教材与专项训练', icon: BookOpen, action: () => router.push('/teaching') },
    { id: 'nav-fav', group: '快速跳转', title: '我的收藏', subtitle: '收藏的课程与句子', icon: Star, action: () => router.push('/favorites') },
    { id: 'nav-review', group: '快速跳转', title: '复习本', subtitle: '错题与不熟悉句子巩固', icon: FileEdit, action: () => router.push('/review') },
    { id: 'nav-settings', group: '快速跳转', title: '偏好设置', subtitle: '发音、快捷键与外观', icon: Settings, action: () => router.push('/settings') },
    {
      id: 'act-practice',
      group: '快捷操作',
      title: '开始打字精听练习',
      subtitle: '进入高频英语 700 句第 1 课',
      icon: Play,
      action: () => router.push('/practice/c_700/lesson_700_1'),
    },
    {
      id: 'act-theme',
      group: '快捷操作',
      title: isLight.value ? '切换至深色模式' : '切换至浅色模式',
      subtitle: '立即切换 macOS 外观主题',
      icon: isLight.value ? Moon : Sun,
      action: () => settingsStore.toggleTheme(),
    },
  ]

  const courseItems: SpotlightItem[] = courseStore.courses.slice(0, 12).map(c => ({
    id: `course-${c.id}`,
    group: '课程直达',
    title: c.title,
    subtitle: `${c.instructor?.name || '研习岛'} · ${c.lessonCount || 0} 节`,
    icon: Sparkles,
    action: () => router.push(`/course/${c.id}`),
  }))

  return [...navItems, ...courseItems]
})

const filtered = computed(() => {
  const q = query.value.trim().toLowerCase()
  if (!q) return allItems.value.slice(0, 10)
  return allItems.value.filter(
    item =>
      item.title.toLowerCase().includes(q) ||
      (item.subtitle || '').toLowerCase().includes(q) ||
      item.group.toLowerCase().includes(q)
  ).slice(0, 10)
})

watch(() => props.open, async (val) => {
  if (val) {
    query.value = ''
    activeIdx.value = 0
    await nextTick()
    inputRef.value?.focus()
  }
})

watch(query, () => {
  activeIdx.value = 0
})

function runItem(item: SpotlightItem) {
  emit('close')
  item.action()
}

function onKeydown(e: KeyboardEvent) {
  if (!props.open) return
  if (e.key === 'Escape') {
    e.preventDefault()
    emit('close')
  } else if (e.key === 'ArrowDown') {
    e.preventDefault()
    activeIdx.value = Math.min(filtered.value.length - 1, activeIdx.value + 1)
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    activeIdx.value = Math.max(0, activeIdx.value - 1)
  } else if (e.key === 'Enter' && filtered.value[activeIdx.value]) {
    e.preventDefault()
    runItem(filtered.value[activeIdx.value])
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <transition name="fade">
    <div
      v-if="open"
      class="fixed inset-0 z-[100] flex items-start justify-center pt-[14vh] px-4 bg-black/45 backdrop-blur-sm"
      @click.self="emit('close')"
    >
      <div class="mac-spotlight w-full max-w-xl rounded-2xl overflow-hidden shadow-2xl border">
        <!-- Spotlight Search Input -->
        <div class="flex items-center gap-3 px-4 py-3.5 border-b border-black/10 dark:border-white/10">
          <Search class="w-4 h-4 opacity-55 shrink-0" />
          <input
            ref="inputRef"
            v-model="query"
            type="text"
            placeholder="搜索课程、跳转页面或执行指令..."
            class="flex-1 bg-transparent text-sm outline-none placeholder:opacity-50"
          />
          <kbd class="px-1.5 py-0.5 text-[10px] font-mono rounded border border-current/15 opacity-55">ESC</kbd>
        </div>

        <!-- Results -->
        <div class="max-h-80 overflow-y-auto py-2 px-2 space-y-0.5">
          <div v-if="filtered.length === 0" class="py-10 text-center text-xs opacity-50">
            没有匹配「{{ query }}」的内容
          </div>

          <button
            v-for="(item, idx) in filtered"
            :key="item.id"
            @mouseenter="activeIdx = idx"
            @click="runItem(item)"
            :class="[
              'w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-left transition-colors cursor-pointer',
              idx === activeIdx ? 'mac-spotlight-active' : 'hover:bg-white/5'
            ]"
          >
            <div class="w-8 h-8 rounded-lg flex items-center justify-center shrink-0 bg-teal-500/15 text-teal-400">
              <component :is="item.icon" class="w-4 h-4" />
            </div>
            <div class="flex-1 min-w-0">
              <div class="text-xs font-semibold truncate">{{ item.title }}</div>
              <div v-if="item.subtitle" class="text-[11px] opacity-60 truncate">{{ item.subtitle }}</div>
            </div>
            <span class="text-[10px] opacity-45 shrink-0">{{ item.group }}</span>
            <CornerDownLeft v-if="idx === activeIdx" class="w-3.5 h-3.5 opacity-70 shrink-0" />
          </button>
        </div>
      </div>
    </div>
  </transition>
</template>
