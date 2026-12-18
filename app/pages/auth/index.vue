<script setup lang="ts">
import { ref, reactive, computed, onMounted } from 'vue'
import { useAuthStore } from '~/stores/auth'
import authHeroImage from '~/assets/images/venues20.jpg'

definePageMeta({
  layout: false,
})

const router = useRouter()
const route = useRoute()
const authStore = useAuthStore()

const isLogin = ref(route.query.mode !== 'register')
const loading = ref(false)
const showPassword = ref(false)
const showConfirmPassword = ref(false)

const dashboardLink = computed(() => {
  const role = String(authStore.user?.role || '')
    .trim()
    .toLowerCase()

  if (role === 'admin') return '/admin'
  if (role === 'partner' || role === 'owner') return '/partner'

  return '/'
})

const resolveRedirect = (): string => {
  const redirect = route.query.redirect

  // Prevent external redirects
  if (
    typeof redirect === 'string' &&
    redirect.startsWith('/') &&
    !redirect.startsWith('//')
  ) {
    return redirect
  }

  return dashboardLink.value
}

const feedback = reactive({
  show: false,
  message: '',
  type: 'success' as 'success' | 'error',
})

const showAlert = (
  message: string,
  type: 'success' | 'error' = 'success'
) => {
  feedback.message = message
  feedback.type = type
  feedback.show = true
}

const form = reactive({
  name: '',
  email: '',
  phone: '',
  password: '',
  confirmPassword: '',
})

const errors = reactive({
  name: '',
  email: '',
  phone: '',
  password: '',
  confirmPassword: '',
})

const validateName = () => {
  if (isLogin.value) {
    errors.name = ''
    return true
  }

  const name = form.name.trim()

  if (!name) {
    errors.name = 'Full name is required'
    return false
  }

  if (name.length < 2) {
    errors.name = 'Name must be at least 2 characters'
    return false
  }

  if (name.length > 50) {
    errors.name = 'Name must be less than 50 characters'
    return false
  }

  errors.name = ''
  return true
}

const validateEmail = () => {
  const email = form.email.trim()

  if (!email) {
    errors.email = 'Email is required'
    return false
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!emailRegex.test(email)) {
    errors.email = 'Please enter a valid email address'
    return false
  }

  errors.email = ''
  return true
}

const validatePhone = () => {
  if (isLogin.value) {
    errors.phone = ''
    return true
  }

  const phone = form.phone.replace(/\s+/g, '')

  if (!phone) {
    errors.phone = 'Phone number is required'
    return false
  }

  const phoneRegex = /^\+?[0-9]{9,15}$/

  if (!phoneRegex.test(phone)) {
    errors.phone = 'Enter a valid phone number, e.g. +251911111111'
    return false
  }

  errors.phone = ''
  return true
}

const validatePassword = () => {
  if (!form.password) {
    errors.password = 'Password is required'
    return false
  }

  if (form.password.length < 6) {
    errors.password = 'Password must be at least 6 characters'
    return false
  }

  if (!isLogin.value && form.password.length > 50) {
    errors.password = 'Password must be less than 50 characters'
    return false
  }

  errors.password = ''
  return true
}

const validateConfirmPassword = () => {
  if (isLogin.value) {
    errors.confirmPassword = ''
    return true
  }

  if (!form.confirmPassword) {
    errors.confirmPassword = 'Please confirm your password'
    return false
  }

  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = 'Passwords do not match'
    return false
  }

  errors.confirmPassword = ''
  return true
}

const handlePasswordInput = () => {
  errors.password = ''
  if (form.confirmPassword) validateConfirmPassword()
}

const validateAll = () => {
  const nameValid = validateName()
  const emailValid = validateEmail()
  const phoneValid = validatePhone()
  const passwordValid = validatePassword()
  const confirmPasswordValid = validateConfirmPassword()

  return (
    nameValid &&
    emailValid &&
    phoneValid &&
    passwordValid &&
    confirmPasswordValid
  )
}

const isFormValid = computed(() => {
  if (isLogin.value) {
    return (
      !!form.email.trim() &&
      !errors.email &&
      !!form.password &&
      form.password.length >= 6 &&
      !errors.password
    )
  }

  return (
    !!form.name.trim() &&
    !errors.name &&
    !!form.email.trim() &&
    !errors.email &&
    !!form.phone.trim() &&
    !errors.phone &&
    form.password.length >= 6 &&
    form.password.length <= 50 &&
    !errors.password &&
    !!form.confirmPassword &&
    form.confirmPassword === form.password &&
    !errors.confirmPassword
  )
})

const setMode = (mode: 'login' | 'register') => {
  const nextIsLogin = mode === 'login'
  if (isLogin.value === nextIsLogin) return

  isLogin.value = nextIsLogin
  showPassword.value = false
  showConfirmPassword.value = false

  form.password = ''
  form.confirmPassword = ''

  errors.name = ''
  errors.email = ''
  errors.phone = ''
  errors.password = ''
  errors.confirmPassword = ''

  feedback.show = false
}

const extractErrorMessage = (error: unknown): string => {
  if (error instanceof Error) return error.message
  if (typeof error === 'object' && error !== null && 'message' in error) {
    const msg = (error as { message?: unknown }).message
    if (typeof msg === 'string' && msg.trim()) return msg
  }
  return 'Connection error. Please check the backend.'
}

onMounted(() => {
  authStore.init()

  if (authStore.token) {
    router.replace(resolveRedirect())
  }
})

const handleSubmit = async () => {
  if (loading.value || !validateAll()) return

  loading.value = true
  feedback.show = false

  try {
    if (isLogin.value) {
      const res = await authStore.login({
        email: form.email.trim(),
        password: form.password,
      })

      if (res?.success) {
        showAlert('Login successful!', 'success')

        setTimeout(() => {
          router.replace(resolveRedirect())
        }, 800)
      } else {
        showAlert(
          res?.message || 'Login failed. Please check your credentials.',
          'error'
        )
      }
    } else {
      const res = await authStore.sendOTP({
        email: form.email.trim(),
        phone: form.phone.trim(),
        name: form.name.trim(),
      })

      if (res?.success) {
        authStore.tempPassword = form.password
        showAlert('OTP sent successfully!', 'success')

        router.push({
          path: '/auth/otp',
          query: { email: form.email.trim() },
        })
      } else {
        showAlert(
          res?.message || 'Unable to send OTP. Please try again.',
          'error'
        )
      }
    }
  } catch (error: unknown) {
    showAlert(extractErrorMessage(error), 'error')
    console.error('Authentication error:', error)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <main
    class="flex min-h-screen items-center justify-center bg-[#f1f4f1] p-3 sm:p-6 lg:p-10"
  >
    <section
      class="grid w-full max-w-5xl overflow-hidden rounded-[2rem] border-2 border-white bg-[#07150f] shadow-2xl shadow-emerald-950/15 lg:min-h-[620px] lg:grid-cols-[0.9fr_1.1fr]"
    >
      <div
        class="relative flex flex-col overflow-hidden bg-gradient-to-br from-[#07150f] via-[#06140e] to-[#0b2117] px-5 py-6 text-white sm:px-8 sm:py-8 lg:px-10 lg:py-8"
      >
        <div
          class="pointer-events-none absolute -left-28 -top-24 h-72 w-72 rounded-full bg-emerald-500/10 blur-3xl"
        />

        <div class="relative flex items-center justify-between gap-2">
          <NuxtLink
            to="/"
            class="inline-flex w-fit items-center gap-1 text-lg font-black tracking-tight"
          >
            <span>COMBOLOJO</span>
            <span class="text-lime-400">SPORT</span>
          </NuxtLink>

          <div class="inline-flex rounded-full border border-white/10 bg-white/5 p-0.5 text-[11px] font-bold">
            <button
              type="button"
              class="rounded-full px-3 py-1 transition"
              :class="isLogin ? 'bg-emerald-500 text-white' : 'text-white/60 hover:text-white'"
              @click="setMode('login')"
            >
              Sign In
            </button>
            <button
              type="button"
              class="rounded-full px-3 py-1 transition"
              :class="!isLogin ? 'bg-emerald-500 text-white' : 'text-white/60 hover:text-white'"
              @click="setMode('register')"
            >
              Register
            </button>
          </div>
        </div>

        <div class="relative mx-auto flex w-full max-w-sm flex-1 flex-col justify-center py-6">
          <div class="mb-5 text-center">
            <div
              class="mx-auto mb-3 flex h-10 w-10 items-center justify-center rounded-full border border-emerald-400/30 bg-emerald-400/10 text-emerald-400"
            >
              <svg
                class="h-5 w-5"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                aria-hidden="true"
              >
                <circle cx="12" cy="8" r="3.2" />
                <path d="M5.5 20a6.5 6.5 0 0 1 13 0" stroke-linecap="round" />
              </svg>
            </div>
            <h1 class="text-2xl font-extrabold tracking-tight text-white">
              {{ isLogin ? 'Welcome Back' : 'Create Account' }}
            </h1>
            <p class="mt-2 text-sm text-white/50">
              {{
                isLogin
                  ? 'Glad to see you again. Sign in to your account.'
                  : 'Create your account and get ready to play.'
              }}
            </p>

            <p
              v-if="route.query.redirect"
              class="mt-4 break-all rounded-xl border border-emerald-400/20 bg-emerald-400/10 px-4 py-3 text-left text-sm text-emerald-200"
            >
              Please sign in to continue to {{ route.query.redirect }}
            </p>
          </div>

          <div
            v-if="feedback.show"
            role="status"
            aria-live="polite"
            :class="[
              'mb-4 rounded-xl border p-3 text-sm',
              feedback.type === 'success'
                ? 'border-emerald-400/30 bg-emerald-400/10 text-emerald-200'
                : 'border-red-400/30 bg-red-400/10 text-red-200',
            ]"
          >
            {{ feedback.message }}
          </div>

          <form class="space-y-3" novalidate @submit.prevent="handleSubmit">
            <div v-if="!isLogin">
              <label for="name" class="mb-1.5 block text-xs font-medium text-white/60">
                Full Name *
              </label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                autocomplete="name"
                placeholder="e.g. Abebe Balcha"
                maxlength="50"
                :aria-invalid="!!errors.name"
                class="w-full rounded-lg border bg-white/[0.04] px-4 py-2.5 text-sm text-white outline-none transition placeholder:text-white/30 focus:border-emerald-400 focus:ring-4 focus:ring-emerald-400/10"
                :class="errors.name ? 'border-red-400' : 'border-white/10'"
                @blur="validateName"
                @input="errors.name = ''"
              />
              <p v-if="errors.name" class="mt-1 text-xs text-red-300">
                {{ errors.name }}
              </p>
            </div>

            <div v-if="!isLogin">
              <label for="phone" class="mb-1.5 block text-xs font-medium text-white/60">
                Mobile Number *
              </label>
              <input
                id="phone"
                v-model="form.phone"
                type="tel"
                autocomplete="tel"
                placeholder="+251911111111"
                :aria-invalid="!!errors.phone"
                class="w-full rounded-lg border bg-white/[0.04] px-4 py-2.5 text-sm text-white outline-none transition placeholder:text-white/30 focus:border-emerald-400 focus:ring-4 focus:ring-emerald-400/10"
                :class="errors.phone ? 'border-red-400' : 'border-white/10'"
                @blur="validatePhone"
                @input="errors.phone = ''"
              />
              <p v-if="errors.phone" class="mt-1 text-xs text-red-300">
                {{ errors.phone }}
              </p>
            </div>

            <div>
              <label for="email" class="mb-1.5 block text-xs font-medium text-white/60">
                Email Address *
              </label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                autocomplete="email"
                placeholder="example@gmail.com"
                :aria-invalid="!!errors.email"
                class="w-full rounded-lg border bg-white/[0.04] px-4 py-2.5 text-sm text-white outline-none transition placeholder:text-white/30 focus:border-emerald-400 focus:ring-4 focus:ring-emerald-400/10"
                :class="errors.email ? 'border-red-400' : 'border-white/10'"
                @blur="validateEmail"
                @input="errors.email = ''"
              />
              <p v-if="errors.email" class="mt-1 text-xs text-red-300">
                {{ errors.email }}
              </p>
            </div>

            <div>
              <label for="password" class="mb-1.5 block text-xs font-medium text-white/60">
                Password *
              </label>
              <div class="relative">
                <input
                  id="password"
                  v-model="form.password"
                  :type="showPassword ? 'text' : 'password'"
                  :autocomplete="isLogin ? 'current-password' : 'new-password'"
                  :placeholder="isLogin ? 'Enter your password' : 'Create a password'"
                  minlength="6"
                  :maxlength="isLogin ? undefined : 50"
                  :aria-invalid="!!errors.password"
                  class="w-full rounded-lg border bg-white/[0.04] px-4 py-2.5 pr-12 text-sm text-white outline-none transition placeholder:text-white/30 focus:border-emerald-400 focus:ring-4 focus:ring-emerald-400/10"
                  :class="errors.password ? 'border-red-400' : 'border-white/10'"
                  @blur="validatePassword"
                  @input="handlePasswordInput"
                />
                <button
                  type="button"
                  :aria-label="showPassword ? 'Hide password' : 'Show password'"
                  class="absolute inset-y-0 right-0 flex items-center px-4 text-white/45 transition hover:text-emerald-300"
                  @click="showPassword = !showPassword"
                >
                  {{ showPassword ? '🙈' : '👁️' }}
                </button>
              </div>
              <p v-if="errors.password" class="mt-1 text-xs text-red-300">
                {{ errors.password }}
              </p>
            </div>

            <div v-if="!isLogin">
              <label for="confirm-password" class="mb-1.5 block text-xs font-medium text-white/60">
                Confirm Password *
              </label>
              <div class="relative">
                <input
                  id="confirm-password"
                  v-model="form.confirmPassword"
                  :type="showConfirmPassword ? 'text' : 'password'"
                  autocomplete="new-password"
                  placeholder="Re-enter your password"
                  minlength="6"
                  maxlength="50"
                  :aria-invalid="!!errors.confirmPassword"
                  class="w-full rounded-lg border bg-white/[0.04] px-4 py-2.5 pr-12 text-sm text-white outline-none transition placeholder:text-white/30 focus:border-emerald-400 focus:ring-4 focus:ring-emerald-400/10"
                  :class="errors.confirmPassword ? 'border-red-400' : 'border-white/10'"
                  @blur="validateConfirmPassword"
                  @input="errors.confirmPassword = ''"
                />
                <button
                  type="button"
                  :aria-label="showConfirmPassword ? 'Hide confirm password' : 'Show confirm password'"
                  class="absolute inset-y-0 right-0 flex items-center px-4 text-white/45 transition hover:text-emerald-300"
                  @click="showConfirmPassword = !showConfirmPassword"
                >
                  {{ showConfirmPassword ? '🙈' : '👁️' }}
                </button>
              </div>
              <p v-if="errors.confirmPassword" class="mt-1 text-xs text-red-300">
                {{ errors.confirmPassword }}
              </p>
            </div>

            <button
              type="submit"
              :disabled="loading || !isFormValid"
              class="flex w-full items-center justify-center gap-2 rounded-full bg-emerald-500 py-3 text-sm font-bold text-white shadow-lg shadow-emerald-950/30 transition hover:bg-emerald-400 disabled:cursor-not-allowed disabled:opacity-50"
            >
              <svg
                v-if="loading"
                class="h-5 w-5 animate-spin"
                xmlns="http://www.w3.org/2000/svg"
                fill="none"
                viewBox="0 0 24 24"
              >
                <circle
                  class="opacity-25"
                  cx="12"
                  cy="12"
                  r="10"
                  stroke="currentColor"
                  stroke-width="4"
                />
                <path
                  class="opacity-75"
                  fill="currentColor"
                  d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"
                />
              </svg>
              {{
                loading
                  ? 'PLEASE WAIT...'
                  : isLogin
                    ? 'SIGN IN'
                    : 'REGISTER & GET OTP'
              }}
            </button>
          </form>

          <p class="mt-4 text-center text-xs text-white/45">
            {{ isLogin ? "Don't have an account?" : 'Already have an account?' }}
            <button
              type="button"
              class="ml-1 font-semibold text-emerald-400 transition hover:text-emerald-300"
              @click="setMode(isLogin ? 'register' : 'login')"
            >
              {{ isLogin ? 'Register' : 'Sign in' }}
            </button>
          </p>

          <div class="mt-4 flex items-center justify-center gap-3 border-t border-white/10 pt-3 text-xs text-white/35">
            <NuxtLink to="/" class="transition hover:text-emerald-300">
              Back to home
            </NuxtLink>
            <span aria-hidden="true">·</span>
            <NuxtLink to="/policy" class="transition hover:text-emerald-300">
              Terms &amp; Privacy
            </NuxtLink>
          </div>
        </div>
      </div>

      <aside class="relative min-h-[200px] overflow-hidden bg-[#07150f] p-3 sm:min-h-72 lg:min-h-[620px]">
        <div class="absolute inset-3">
          <img
            :src="authHeroImage"
            alt="ComboLojoSPORT football venue"
            class="h-full w-full rounded-2xl object-cover object-[58%_center] sm:rounded-[1.5rem]"
          />
          <div
            class="pointer-events-none absolute inset-0 rounded-2xl bg-gradient-to-t from-[#07150f]/20 via-transparent to-transparent sm:rounded-[1.5rem]"
          />
        </div>
      </aside>
    </section>
  </main>
</template>