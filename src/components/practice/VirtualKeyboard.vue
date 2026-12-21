<script setup lang="ts">
import { computed } from 'vue'
import { KEY_FINGER_MAP } from '../../stores/practiceStore'

const props = defineProps<{
  nextChar: string
  activeFinger: string | null
}>()

const emit = defineEmits<{
  (e: 'keyClick', char: string): void
}>()

// Standard QWERTY layout rows
const row1 = ['`', '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '=']
const row2 = ['Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P', '[', ']', '\\']
const row3 = ['A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L', ';', "'"]
const row4 = ['Z', 'X', 'C', 'V', 'B', 'N', 'M', ',', '.', '/']

const targetCharUpper = computed(() => {
  if (!props.nextChar) return ''
  return props.nextChar.toUpperCase()
})

const FINGER_META: Record<string, { label: string; badgeClass: string; activeKeyClass: string; dotColor: string }> = {
  'left-pinky':   { label: '左手小指', badgeClass: 'bg-rose-500/15 text-rose-300 border-rose-500/30', activeKeyClass: 'bg-rose-500 text-white ring-2 ring-rose-300 shadow-lg shadow-rose-500/40', dotColor: 'fill-rose-400' },
  'left-ring':    { label: '左手无名指', badgeClass: 'bg-amber-500/15 text-amber-300 border-amber-500/30', activeKeyClass: 'bg-amber-500 text-slate-950 ring-2 ring-amber-200 shadow-lg shadow-amber-500/40', dotColor: 'fill-amber-400' },
  'left-middle':  { label: '左手中指', badgeClass: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30', activeKeyClass: 'bg-emerald-500 text-slate-950 ring-2 ring-emerald-200 shadow-lg shadow-emerald-500/40', dotColor: 'fill-emerald-400' },
  'left-index':   { label: '左手食指', badgeClass: 'bg-sky-500/15 text-sky-300 border-sky-500/30', activeKeyClass: 'bg-sky-500 text-slate-950 ring-2 ring-sky-200 shadow-lg shadow-sky-500/40', dotColor: 'fill-sky-400' },
  'left-thumb':   { label: '拇指', badgeClass: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30', activeKeyClass: 'bg-indigo-500 text-white ring-2 ring-indigo-300 shadow-lg shadow-indigo-500/40', dotColor: 'fill-indigo-400' },
  'right-thumb':  { label: '拇指', badgeClass: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30', activeKeyClass: 'bg-indigo-500 text-white ring-2 ring-indigo-300 shadow-lg shadow-indigo-500/40', dotColor: 'fill-indigo-400' },
  'right-index':  { label: '右手食指', badgeClass: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30', activeKeyClass: 'bg-indigo-500 text-white ring-2 ring-indigo-300 shadow-lg shadow-indigo-500/40', dotColor: 'fill-indigo-400' },
  'right-middle': { label: '右手中指', badgeClass: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30', activeKeyClass: 'bg-emerald-500 text-slate-950 ring-2 ring-emerald-200 shadow-lg shadow-emerald-500/40', dotColor: 'fill-emerald-400' },
  'right-ring':   { label: '右手无名指', badgeClass: 'bg-amber-500/15 text-amber-300 border-amber-500/30', activeKeyClass: 'bg-amber-500 text-slate-950 ring-2 ring-amber-200 shadow-lg shadow-amber-500/40', dotColor: 'fill-amber-400' },
  'right-pinky':  { label: '右手小指', badgeClass: 'bg-rose-500/15 text-rose-300 border-rose-500/30', activeKeyClass: 'bg-rose-500 text-white ring-2 ring-rose-300 shadow-lg shadow-rose-500/40', dotColor: 'fill-rose-400' },
}

const ZONE_BASE_CLASS: Record<string, string> = {
  'left-pinky':   'bg-rose-500/10 text-slate-200 hover:bg-rose-500/20 border-rose-500/15',
  'left-ring':    'bg-amber-500/10 text-slate-200 hover:bg-amber-500/20 border-amber-500/15',
  'left-middle':  'bg-emerald-500/10 text-slate-200 hover:bg-emerald-500/20 border-emerald-500/15',
  'left-index':   'bg-sky-500/10 text-slate-200 hover:bg-sky-500/20 border-sky-500/15',
  'right-index':  'bg-indigo-500/10 text-slate-200 hover:bg-indigo-500/20 border-indigo-500/15',
  'right-middle': 'bg-emerald-500/10 text-slate-200 hover:bg-emerald-500/20 border-emerald-500/15',
  'right-ring':   'bg-amber-500/10 text-slate-200 hover:bg-amber-500/20 border-amber-500/15',
  'right-pinky':  'bg-rose-500/10 text-slate-200 hover:bg-rose-500/20 border-rose-500/15',
}

function isKeyActive(key: string) {
  if (!props.nextChar) return false
  if (key === 'Space' && props.nextChar === ' ') return true
  return key.toUpperCase() === targetCharUpper.value
}

function getKeyClass(key: string) {
  const finger = KEY_FINGER_MAP[key.toLowerCase()] || ''
  if (isKeyActive(key)) {
    const active = FINGER_META[finger]?.activeKeyClass || 'bg-indigo-600 text-white ring-2 ring-indigo-300 shadow-lg shadow-indigo-500/40'
    return `${active} scale-105 font-bold`
  }
  const zone = ZONE_BASE_CLASS[finger] || 'bg-[#1a1f33] text-slate-300 hover:bg-[#252c48] border-white/5'
  return `${zone}`
}

const currentFingerMeta = computed(() => {
  if (!props.activeFinger) return null
  return FINGER_META[props.activeFinger] || null
})
</script>

<template>
  <div class="relative w-full max-w-2xl mx-auto select-none space-y-1.5">
    <!-- Live Finger Guidance Pill -->
    <div class="flex items-center justify-center min-h-[1.5rem]">
      <div
        v-if="currentFingerMeta && props.nextChar"
        :class="['inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full border text-[11px] font-medium transition-all', currentFingerMeta.badgeClass]"
      >
        <span class="w-1.5 h-1.5 rounded-full bg-current animate-pulse"></span>
        <span>{{ currentFingerMeta.label }}</span>
        <span class="opacity-60">·</span>
        <span class="font-mono font-bold">{{ props.nextChar === ' ' ? 'Space' : props.nextChar.toUpperCase() }}</span>
      </div>
    </div>

    <div class="flex items-center justify-center">
      <!-- Compact Virtual Keyboard Glass Container -->
      <div class="vk-container px-3 py-2 rounded-2xl bg-[#162024]/95 border border-[#2a3b42] backdrop-blur-md shadow-xl relative z-10">
        <!-- Row 1 -->
        <div class="flex justify-center gap-1 mb-1">
          <button
            v-for="k in row1"
            :key="k"
            @click="emit('keyClick', k)"
            :class="['w-8 h-7 md:w-9 md:h-7 rounded-lg text-[11px] font-mono font-semibold flex items-center justify-center border transition-all duration-150 cursor-pointer', getKeyClass(k)]"
          >
            {{ k }}
          </button>
        </div>

        <!-- Row 2 -->
        <div class="flex justify-center gap-1 mb-1">
          <button
            v-for="k in row2"
            :key="k"
            @click="emit('keyClick', k)"
            :class="['w-8 h-7 md:w-9 md:h-7 rounded-lg text-[11px] font-mono font-semibold flex items-center justify-center border transition-all duration-150 cursor-pointer', getKeyClass(k)]"
          >
            {{ k }}
          </button>
        </div>

        <!-- Row 3 (with tactile home-row markers on F & J) -->
        <div class="flex justify-center gap-1 mb-1">
          <button
            v-for="k in row3"
            :key="k"
            @click="emit('keyClick', k)"
            :class="['relative w-8 h-7 md:w-9 md:h-7 rounded-lg text-[11px] font-mono font-semibold flex items-center justify-center border transition-all duration-150 cursor-pointer', getKeyClass(k)]"
          >
            {{ k }}
            <span
              v-if="k === 'F' || k === 'J'"
              class="absolute bottom-0.5 w-2.5 h-[2px] rounded-full bg-current opacity-60"
            ></span>
          </button>
        </div>

        <!-- Row 4 -->
        <div class="flex justify-center gap-1 mb-1">
          <button
            v-for="k in row4"
            :key="k"
            @click="emit('keyClick', k)"
            :class="['w-8 h-7 md:w-9 md:h-7 rounded-lg text-[11px] font-mono font-semibold flex items-center justify-center border transition-all duration-150 cursor-pointer', getKeyClass(k)]"
          >
            {{ k }}
          </button>
        </div>

        <!-- Row 5: Space -->
        <div class="flex justify-center">
          <button
            @click="emit('keyClick', ' ')"
            :class="[
              'w-56 h-7 rounded-lg text-[11px] font-mono font-semibold flex items-center justify-center border transition-all duration-150 tracking-wider cursor-pointer',
              isKeyActive('Space')
                ? 'bg-teal-500 text-slate-950 ring-2 ring-teal-200 shadow-lg shadow-teal-500/40 scale-[1.03]'
                : 'bg-[#1f2c31] text-slate-300 border-white/10 hover:bg-[#27383e]'
            ]"
          >
            Space
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
