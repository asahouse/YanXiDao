<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import {
  Plane,
  Coffee,
  Briefcase,
  GraduationCap,
  Heart,
  MessageCircle,
  ShoppingBag,
  Sun,
  Compass,
} from 'lucide-vue-next'

const props = defineProps<{
  imageUrl?: string | null
  sentenceEn?: string
  sentenceCn?: string
  courseTitle?: string
  lessonTitle?: string
  courseCover?: string
}>()

interface SceneTheme {
  id: string
  label: string
  gradient: string
  accent: string
  ring: string
  icon: unknown
  keywords: string[]
}

const SCENES: SceneTheme[] = [
  {
    id: 'travel',
    label: '出行旅行',
    gradient: 'from-sky-500/25 via-blue-600/15 to-indigo-900/40',
    accent: 'text-sky-300',
    ring: 'border-sky-400/30',
    icon: Plane,
    keywords: ['travel', 'airport', 'flight', 'hotel', 'ticket', 'trip', 'vacation', 'map', 'train', 'taxi', '旅行', '出国', '机场', '酒店', '车', '航班'],
  },
  {
    id: 'cafe',
    label: '美食日常',
    gradient: 'from-amber-500/25 via-orange-500/15 to-stone-900/40',
    accent: 'text-amber-300',
    ring: 'border-amber-400/30',
    icon: Coffee,
    keywords: ['coffee', 'tea', 'food', 'eat', 'drink', 'dinner', 'lunch', 'breakfast', 'menu', 'restaurant', 'cafe', 'water', 'hungry', '咖啡', '餐', '吃', '喝', '美食', '早餐', '午餐', '晚餐'],
  },
  {
    id: 'business',
    label: '职场外贸',
    gradient: 'from-teal-500/25 via-emerald-600/15 to-[#132023]',
    accent: 'text-teal-300',
    ring: 'border-teal-400/35',
    icon: Briefcase,
    keywords: ['business', 'work', 'office', 'meeting', 'price', 'order', 'email', 'project', 'team', 'client', 'trade', 'export', 'contract', '外贸', '商务', '会议', '工作', '客户', '订单', '报价', '职场'],
  },
  {
    id: 'campus',
    label: '校园学习',
    gradient: 'from-emerald-500/25 via-teal-500/15 to-slate-900/40',
    accent: 'text-emerald-300',
    ring: 'border-emerald-400/30',
    icon: GraduationCap,
    keywords: ['school', 'study', 'class', 'book', 'read', 'teacher', 'student', 'exam', 'learn', 'homework', 'university', '年级', '小学', '初中', '高中', '大学', '雅思', '学校', '学习', '课', '书'],
  },
  {
    id: 'family',
    label: '亲子家庭',
    gradient: 'from-rose-500/25 via-pink-500/15 to-slate-900/40',
    accent: 'text-rose-300',
    ring: 'border-rose-400/30',
    icon: Heart,
    keywords: ['family', 'home', 'mom', 'dad', 'kid', 'child', 'baby', 'love', 'parent', 'sleep', 'bed', '亲子', '家', '宝宝', '孩子', '妈妈', '爸爸'],
  },
  {
    id: 'shopping',
    label: '购物消费',
    gradient: 'from-violet-500/25 via-purple-500/15 to-slate-900/40',
    accent: 'text-violet-300',
    ring: 'border-violet-400/30',
    icon: ShoppingBag,
    keywords: ['buy', 'shop', 'store', 'pay', 'money', 'cheap', 'expensive', 'size', 'color', 'discount', '购物', '买', '商店', '付款', '价格'],
  },
  {
    id: 'greeting',
    label: '社交问候',
    gradient: 'from-cyan-500/25 via-indigo-500/15 to-slate-900/40',
    accent: 'text-cyan-300',
    ring: 'border-cyan-400/30',
    icon: MessageCircle,
    keywords: ['hello', 'hi', 'morning', 'evening', 'night', 'nice', 'meet', 'how are you', 'thank', 'sorry', 'please', 'yes', 'no', 'agree', '问候', '打招呼', '社交', '同意', '拒绝', '回应'],
  },
  {
    id: 'daily',
    label: '生活场景',
    gradient: 'from-amber-400/22 via-teal-500/18 to-[#132023]',
    accent: 'text-amber-200',
    ring: 'border-amber-300/30',
    icon: Sun,
    keywords: [],
  },
]

const matchedScene = computed<SceneTheme>(() => {
  const haystack = `${props.sentenceEn || ''} ${props.sentenceCn || ''} ${props.courseTitle || ''} ${props.lessonTitle || ''}`.toLowerCase()
  for (const scene of SCENES) {
    if (scene.keywords.some(kw => haystack.includes(kw))) {
      return scene
    }
  }
  return SCENES[SCENES.length - 1]
})

const imageError = ref(false)
watch(() => props.imageUrl, () => {
  imageError.value = false
})

const hasRealImage = computed(() => Boolean(props.imageUrl && props.imageUrl.trim() && !imageError.value))
</script>

<template>
  <!-- Real sentence illustration when available -->
  <div
    v-if="hasRealImage"
    class="relative w-full max-w-[30rem] md:max-w-[36rem] h-44 sm:h-52 md:h-60 rounded-2xl overflow-hidden shadow-xl border border-black/10 dark:border-white/10 bg-slate-200 dark:bg-slate-800 shrink-0 transition-all duration-300 group"
  >
    <img
      :src="imageUrl!"
      alt="场景配图"
      class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-[1.03]"
      loading="eager"
      @error="imageError = true"
    />
    <div class="absolute inset-x-0 bottom-0 h-12 bg-gradient-to-t from-black/50 via-black/15 to-transparent pointer-events-none flex items-end justify-between px-3.5 pb-2">
      <span class="inline-flex items-center gap-1.5 text-[11px] font-semibold text-white/95 drop-shadow">
        <component :is="matchedScene.icon || Compass" class="w-3.5 h-3.5" />
        {{ matchedScene.label }}
      </span>
      <span v-if="lessonTitle || courseTitle" class="text-[10px] text-white/85 truncate max-w-[14rem] drop-shadow">
        {{ lessonTitle || courseTitle }}
      </span>
    </div>
  </div>

  <!-- Rich offline-safe scene illustration fallback when sentence has no imageUrl -->
  <div
    v-else
    :class="[
      'relative w-full max-w-[30rem] md:max-w-[36rem] h-44 sm:h-52 md:h-60 rounded-2xl overflow-hidden border shadow-xl shrink-0 flex items-center justify-center bg-gradient-to-br transition-all duration-300',
      matchedScene.gradient,
      matchedScene.ring
    ]"
  >
    <!-- Soft decorative blurred cover tint if course has cover -->
    <img
      v-if="courseCover"
      :src="courseCover"
      alt=""
      class="absolute inset-0 w-full h-full object-cover opacity-15 blur-sm scale-110 pointer-events-none"
    />

    <!-- Decorative organic circles -->
    <div class="absolute -left-6 -bottom-6 w-24 h-24 rounded-full bg-white/10 blur-xl pointer-events-none"></div>
    <div class="absolute -right-4 -top-6 w-20 h-20 rounded-full bg-amber-300/15 blur-xl pointer-events-none"></div>

    <!-- Foreground scene emblem -->
    <div class="relative z-10 flex items-center gap-3.5 px-5 py-3 rounded-2xl bg-slate-950/35 backdrop-blur-md border border-white/10 shadow-lg">
      <div class="w-12 h-12 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center shrink-0">
        <component :is="matchedScene.icon || Compass" :class="['w-6 h-6', matchedScene.accent]" />
      </div>
      <div class="text-left">
        <div :class="['text-[11px] font-bold tracking-wider uppercase', matchedScene.accent]">
          {{ matchedScene.label }}
        </div>
        <div class="text-xs text-slate-200/90 font-medium max-w-[8.5rem] truncate mt-0.5">
          {{ lessonTitle || courseTitle || '情景精听训练' }}
        </div>
      </div>
    </div>
  </div>
</template>
