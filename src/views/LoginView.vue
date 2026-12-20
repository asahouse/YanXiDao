<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '../stores/userStore'
import { useSettingsStore } from '../stores/settingsStore'
import { Mail, Lock, LogIn, KeyRound, ArrowLeft, Sun, Moon } from 'lucide-vue-next'

const router = useRouter()
const userStore = useUserStore()
const settingsStore = useSettingsStore()

const isLight = computed(() => settingsStore.settings.personalization?.theme === 'light')

const email = ref('')
const password = ref('')
const loading = ref(false)
const errorMsg = ref('')
const successMsg = ref('')
const isForgotMode = ref(false)

async function handleLogin() {
  if (!email.value.trim() || !password.value) {
    errorMsg.value = '请输入邮箱和密码'
    return
  }
  loading.value = true
  errorMsg.value = ''
  try {
    await userStore.login(email.value.trim(), password.value)
    router.push('/')
  } catch (err: unknown) {
    errorMsg.value = (err as Error).message || '登录失败'
  } finally {
    loading.value = false
  }
}

async function handleForgotPassword() {
  if (!email.value.trim()) {
    errorMsg.value = '请输入您的注册邮箱'
    return
  }
  loading.value = true
  errorMsg.value = ''
  successMsg.value = ''
  try {
    const res = await fetch('/api/auth/forgot-password', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email: email.value.trim() }),
    })
    const data = await res.json()
    if (!res.ok) throw new Error(data.error || '发送失败')
    successMsg.value = data.message || '重置邮件已发送，请查收邮箱'
  } catch (err: unknown) {
    errorMsg.value = (err as Error).message || '请求失败'
  } finally {
    loading.value = false
  }
}

async function handleDemoLogin() {
  loading.value = true
  errorMsg.value = ''
  try {
    await userStore.demoLogin()
    router.push('/')
  } catch (err: unknown) {
    errorMsg.value = (err as Error).message || '体验登录失败'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="mac-shell min-h-screen w-full flex items-center justify-center p-4 relative overflow-hidden">
    <!-- Top-right quick theme switcher -->
    <button
      type="button"
      @click="settingsStore.toggleTheme()"
      class="mac-pill fixed top-5 right-5 z-20 flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-medium cursor-pointer transition-all"
      :title="isLight ? '切换为深色模式' : '切换为浅色模式'"
    >
      <Sun v-if="isLight" class="w-3.5 h-3.5 text-amber-500" />
      <Moon v-else class="w-3.5 h-3.5 text-teal-300" />
      <span>{{ isLight ? '浅色' : '深色' }}</span>
    </button>

    <div class="mac-spotlight w-full max-w-md rounded-3xl border p-8 shadow-2xl relative z-10">
      <!-- Subtle macOS window dots -->
      <div class="flex items-center gap-1.5 mb-5">
        <span class="w-2.5 h-2.5 rounded-full bg-[#ff5f57]/90"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-[#febc2e]/90"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-[#28c840]/90"></span>
      </div>

      <!-- Brand Header -->
      <div class="text-center mb-7">
        <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-gradient-to-br from-teal-400 to-emerald-600 flex items-center justify-center shadow-lg shadow-teal-500/25">
          <span class="text-2xl font-extrabold text-white keep-white leading-none">研</span>
        </div>
        <h1 class="text-2xl font-bold tracking-tight">研习岛 · 学员登录</h1>
        <p class="text-xs opacity-60 mt-1.5">
          {{ isForgotMode ? '输入注册邮箱，获取安全密码重置链接' : '使用管理员开通的邮箱与密码登录开启沉浸研习' }}
        </p>
      </div>

      <!-- Disabled / Error Alert -->
      <div v-if="userStore.disabledNotice || errorMsg" class="mb-5 p-3.5 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-600 dark:text-rose-300 text-xs">
        {{ userStore.disabledNotice || errorMsg }}
      </div>
      <div v-if="successMsg" class="mb-5 p-3.5 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs">
        {{ successMsg }}
      </div>

      <!-- Login Form -->
      <form v-if="!isForgotMode" @submit.prevent="handleLogin" class="space-y-4">
        <div>
          <label class="block text-xs font-medium opacity-70 mb-1.5">登录邮箱</label>
          <div class="relative">
            <Mail class="w-4 h-4 opacity-45 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" />
            <input
              v-model="email"
              type="email"
              required
              placeholder="name@example.com"
              class="mac-search-field w-full pl-10 pr-4 py-2.5 rounded-xl text-sm outline-none focus:ring-2 focus:ring-teal-500/40 transition-all"
            />
          </div>
        </div>

        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label class="text-xs font-medium opacity-70">密码（或 8 位临时密码）</label>
            <button
              type="button"
              @click="isForgotMode = true; errorMsg = ''; successMsg = ''"
              class="text-xs font-medium text-teal-600 dark:text-teal-300 hover:underline cursor-pointer"
            >
              忘记密码？
            </button>
          </div>
          <div class="relative">
            <Lock class="w-4 h-4 opacity-45 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" />
            <input
              v-model="password"
              type="password"
              required
              placeholder="••••••••"
              class="mac-search-field w-full pl-10 pr-4 py-2.5 rounded-xl text-sm outline-none focus:ring-2 focus:ring-teal-500/40 transition-all"
            />
          </div>
        </div>

        <button
          type="submit"
          :disabled="loading"
          class="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-500 disabled:opacity-50 text-white keep-white font-semibold text-sm flex items-center justify-center gap-2 shadow-md shadow-teal-600/20 transition-all cursor-pointer mt-2"
        >
          <LogIn class="w-4 h-4" />
          <span>{{ loading ? '登录中...' : '立即登录' }}</span>
        </button>
      </form>

      <!-- Forgot Password Form -->
      <form v-else @submit.prevent="handleForgotPassword" class="space-y-4">
        <div>
          <label class="block text-xs font-medium opacity-70 mb-1.5">注册邮箱</label>
          <div class="relative">
            <Mail class="w-4 h-4 opacity-45 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" />
            <input
              v-model="email"
              type="email"
              required
              placeholder="name@example.com"
              class="mac-search-field w-full pl-10 pr-4 py-2.5 rounded-xl text-sm outline-none focus:ring-2 focus:ring-teal-500/40 transition-all"
            />
          </div>
        </div>

        <button
          type="submit"
          :disabled="loading"
          class="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-500 disabled:opacity-50 text-white keep-white font-semibold text-sm flex items-center justify-center gap-2 transition-all cursor-pointer"
        >
          <KeyRound class="w-4 h-4" />
          <span>{{ loading ? '发送中...' : '发送重置密码邮件' }}</span>
        </button>

        <button
          type="button"
          @click="isForgotMode = false; errorMsg = ''; successMsg = ''"
          class="w-full py-2 text-xs opacity-65 hover:opacity-100 flex items-center justify-center gap-1 cursor-pointer transition-opacity"
        >
          <ArrowLeft class="w-3.5 h-3.5" />
          <span>返回邮箱密码登录</span>
        </button>
      </form>

      <!-- Divider & Demo Account -->
      <div class="mt-6 pt-5 border-t border-black/10 dark:border-white/10 space-y-3">
        <button
          type="button"
          @click="handleDemoLogin"
          :disabled="loading"
          class="mac-pill w-full py-2.5 rounded-xl text-xs font-medium transition-colors cursor-pointer"
        >
          一键继承本地默认账号登录（本傑明 · 保留原学习记录）
        </button>
        <div class="text-center">
          <router-link to="/" class="text-[11px] opacity-55 hover:opacity-90 transition-opacity">
            先逛逛首页课程 →
          </router-link>
        </div>
      </div>
    </div>
  </div>
</template>
