```vue
<template>
  <div class="partner-layout flex h-screen overflow-hidden bg-[#f7faf8] text-slate-800">

    <!-- MOBILE OVERLAY -->
    <Transition name="fade">
      <div
        v-if="mobileOpen"
        class="fixed inset-0 z-40 bg-slate-950/50 backdrop-blur-sm lg:hidden"
        @click="closeMobileSidebar"
      />
    </Transition>

    <!-- SIDEBAR -->
    <aside
      class="fixed inset-y-0 left-0 z-50 flex h-screen flex-col border-r border-[#212e3e] bg-[#0b111a] text-white shadow-xl transition-all duration-300 lg:z-30 lg:shadow-none"
      :class="[
        sidebarExpanded ? 'w-[226px]' : 'w-[82px]',
        mobileOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'
      ]"
    >
      <!-- SIDEBAR HEADER -->
      <div
        class="relative flex h-[76px] shrink-0 items-center border-b border-white/10"
        :class="sidebarExpanded ? 'px-5' : 'justify-center px-2'"
      >
        <NuxtLink
          to="/partner"
          class="flex min-w-0 items-center"
          :class="sidebarExpanded ? 'gap-3' : 'justify-center'"
          @click="closeMobileSidebar"
        >
          <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#16A34A]/15 text-[#16A34A] ring-1 ring-[#16A34A]/20">
            <Icon name="lucide:activity" class="h-7 w-7" />
          </div>

          <div v-if="sidebarExpanded" class="min-w-0 overflow-hidden">
            <h1 class="whitespace-nowrap text-lg font-black tracking-tight text-white">
              COMBO<span class="text-[#16A34A]">LOJO</span>
            </h1>
            <p class="whitespace-nowrap text-[10px] font-bold uppercase tracking-[0.16em] text-slate-400">
              Partner Portal
            </p>
          </div>
        </NuxtLink>

      </div>

      <!-- SIDEBAR NAVIGATION -->
      <div class="custom-scrollbar min-h-0 flex-1 overflow-x-hidden overflow-y-auto px-3 py-5">
        <p
          v-if="sidebarExpanded"
          class="mb-3 px-3 text-[10px] font-black uppercase tracking-[0.18em] text-slate-500"
        >
          Main Menu
        </p>

        <nav class="space-y-1.5">
          <NuxtLink
            v-for="item in navigation"
            :key="item.to"
            :to="item.to"
            class="sidebar-link group relative flex items-center rounded-xl transition-all duration-200"
            :class="[
              sidebarExpanded ? 'gap-3 px-3 py-3' : 'justify-center px-2 py-3',
              isActive(item.to)
                ? 'bg-[#16A34A] text-white shadow-lg shadow-emerald-950/20'
                : 'text-slate-300 hover:bg-white/10 hover:text-white'
            ]"
            :title="!sidebarExpanded ? item.label : undefined"
            @click="closeMobileSidebar"
          >
            <span
              v-if="isActive(item.to)"
              class="absolute left-0 top-1/2 h-7 w-1 -translate-y-1/2 rounded-r-full bg-[#a8ff3e]"
            />

            <Icon
              :name="item.icon"
              class="h-5 w-5 shrink-0 transition-transform duration-200 group-hover:scale-105"
            />

            <span v-if="sidebarExpanded" class="min-w-0 flex-1 truncate text-sm font-semibold">
              {{ item.label }}
            </span>

            <span
              v-if="sidebarExpanded && item.badge && item.badge.value > 0"
              class="flex h-5 min-w-5 items-center justify-center rounded-full bg-[#16A34A] px-1.5 text-[10px] font-black text-white"
            >
              {{ item.badge.value }}
            </span>

            <span
              v-if="!sidebarExpanded && item.badge && item.badge.value > 0"
              class="absolute right-1 top-1 h-2.5 w-2.5 rounded-full bg-[#16A34A] ring-2 ring-[#0b111a]"
            />
          </NuxtLink>
        </nav>

        <!-- ACCOUNT -->
        <div class="my-6">
          <p
            v-if="sidebarExpanded"
            class="mb-3 px-3 text-[10px] font-black uppercase tracking-[0.18em] text-slate-500"
          >
            Account
          </p>

          <nav class="space-y-1.5">
            <NuxtLink
              v-for="item in bottomNavigation"
              :key="item.to"
              :to="item.to"
              class="sidebar-link group relative flex items-center rounded-xl transition-all duration-200"
              :class="[
                sidebarExpanded ? 'gap-3 px-3 py-3' : 'justify-center px-2 py-3',
                isActive(item.to)
                  ? 'bg-[#16A34A] text-white shadow-lg shadow-emerald-950/20'
                  : 'text-slate-300 hover:bg-white/10 hover:text-white'
              ]"
              :title="!sidebarExpanded ? item.label : undefined"
              @click="closeMobileSidebar"
            >
              <span
                v-if="isActive(item.to)"
                class="absolute left-0 top-1/2 h-7 w-1 -translate-y-1/2 rounded-r-full bg-[#a8ff3e]"
              />

              <Icon :name="item.icon" class="h-5 w-5 shrink-0" />

              <span v-if="sidebarExpanded" class="text-sm font-semibold">
                {{ item.label }}
              </span>
            </NuxtLink>
          </nav>
        </div>
      </div>

      <!-- SIDEBAR FOOTER -->
      <div class="shrink-0 border-t border-white/10 p-3">
        <NuxtLink
          to="/partner/my-venue"
          class="flex items-center rounded-xl bg-[#131c27] transition hover:bg-[#1b2b3b]"
          :class="sidebarExpanded ? 'gap-3 px-3 py-3' : 'justify-center px-2 py-3'"
          aria-label="Grow your business by managing your venue"
        >
          <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-amber-400/15 text-xl text-amber-300">
            🏆
          </span>
          <span v-if="sidebarExpanded" class="min-w-0">
            <span class="block text-xs font-black text-white">Grow Your Business</span>
            <span class="mt-1 block text-[10px] leading-4 text-slate-400">Manage your venue and reach more players.</span>
            <span class="mt-2 inline-flex items-center gap-1 rounded-lg bg-[#16A34A] px-2.5 py-1 text-[10px] font-bold text-white">
              Learn More <Icon name="lucide:arrow-right" class="h-3 w-3" />
            </span>
          </span>
        </NuxtLink>
      </div>
    </aside>

    <!-- MAIN AREA -->
    <div
      class="flex h-screen min-h-0 min-w-0 flex-1 flex-col overflow-hidden transition-[margin] duration-300"
      :class="sidebarExpanded ? 'lg:ml-[226px]' : 'lg:ml-[82px]'"
    >
      <!-- FIXED NAVBAR -->
      <header class="relative z-30 flex h-16 min-h-16 shrink-0 items-center justify-between border-b border-slate-200 bg-white px-3 sm:px-6 lg:px-6">
        <!-- LEFT -->
        <div class="flex min-w-0 items-center gap-2 sm:gap-3">
          <button
            v-if="route.path !== '/partner'"
            type="button"
            class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl text-slate-600 transition hover:bg-slate-100"
            aria-label="Toggle partner navigation"
            @click="handleSidebarToggle"
          >
            <Icon name="lucide:menu" class="h-5 w-5" />
          </button>

          <div v-if="route.path !== '/partner'" class="min-w-0">
            <p class="hidden text-[10px] font-black uppercase tracking-[0.18em] text-[#16A34A] sm:block">
              Partner Portal
            </p>
            <h2 class="truncate text-base font-black text-slate-900 sm:text-lg lg:text-xl">
              {{ pageTitle }}
            </h2>
          </div>
        </div>

        <!-- RIGHT -->
        <div class="flex shrink-0 items-center gap-1.5 sm:gap-2 md:gap-3">

          <!-- VIEW SITE -->
          <button
            v-if="route.path !== '/partner'"
            type="button"
            class="flex items-center gap-1.5 rounded-xl px-2 py-2 text-xs font-bold text-slate-500 transition hover:bg-emerald-50 hover:text-[#16A34A] sm:gap-2 sm:px-3"
            title="Open public website"
            aria-label="View public website"
            @click="openPublicWebsite"
          >
            <Icon name="lucide:external-link" class="h-4 w-4 shrink-0" />
            <span class="hidden sm:inline">View Site</span>
          </button>

          <!-- NOTIFICATIONS -->
          <button
            type="button"
            class="relative flex h-10 w-10 items-center justify-center rounded-xl text-slate-600 transition hover:bg-slate-100 hover:text-slate-900"
            title="Notifications"
            aria-label="Notifications"
            @click="openNotifications"
          >
            <Icon name="lucide:bell" class="h-5 w-5" />
            <span
              v-if="notifications > 0"
              class="absolute right-1.5 top-1.5 flex h-4 min-w-4 items-center justify-center rounded-full bg-[#16A34A] px-1 text-[9px] font-black text-white ring-2 ring-white"
            >
              {{ notifications }}
            </span>
          </button>

          <!-- PROFILE -->
          <div ref="profileRef" class="relative">
            <button
              type="button"
              class="flex items-center gap-1.5 rounded-xl p-1 transition hover:bg-slate-100 sm:gap-2 sm:p-1.5"
              aria-label="Open profile menu"
              :aria-expanded="profileOpen"
              @click="toggleProfileMenu"
            >
              <div class="h-9 w-9 overflow-hidden rounded-full bg-emerald-100">
                <img
                  v-if="avatarUrl"
                  :src="avatarUrl"
                  :alt="userName"
                  class="h-full w-full object-cover"
                />
                <div
                  v-else
                  class="flex h-full w-full items-center justify-center text-sm font-black text-[#16A34A]"
                >
                  {{ userInitial }}
                </div>
              </div>

              <div class="hidden text-left lg:block">
                <p class="max-w-[130px] truncate text-sm font-bold text-slate-800">
                  {{ userName }}
                </p>
                <p class="text-[10px] font-semibold uppercase tracking-wider text-slate-400">
                  Partner
                </p>
              </div>

              <Icon name="lucide:chevron-down" class="hidden h-4 w-4 text-slate-400 lg:block" />
            </button>

            <!-- PROFILE DROPDOWN -->
            <Transition name="dropdown">
              <div
                v-if="profileOpen"
                class="absolute right-0 top-[calc(100%+10px)] z-50 w-64 overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-xl"
              >
                <div class="border-b border-slate-100 px-4 py-4">
                  <div class="flex items-center gap-3">
                    <div class="h-10 w-10 shrink-0 overflow-hidden rounded-full bg-emerald-100">
                      <img
                        v-if="avatarUrl"
                        :src="avatarUrl"
                        :alt="userName"
                        class="h-full w-full object-cover"
                      />
                      <div
                        v-else
                        class="flex h-full w-full items-center justify-center font-black text-[#16A34A]"
                      >
                        {{ userInitial }}
                      </div>
                    </div>

                    <div class="min-w-0">
                      <p class="truncate text-sm font-bold text-slate-900">{{ userName }}</p>
                      <p class="truncate text-xs text-slate-400">
                        {{ userEmail || 'Partner account' }}
                      </p>
                    </div>
                  </div>
                </div>

                <div class="p-2">
                  <NuxtLink
                    :to="profileLink"
                    class="flex items-center gap-3 rounded-xl px-3 py-2.5 text-sm font-semibold text-slate-600 transition hover:bg-slate-50 hover:text-slate-900"
                    @click="closeProfileMenu"
                  >
                    <Icon name="lucide:user-round" class="h-4 w-4" />
                    Profile
                  </NuxtLink>

                  <NuxtLink
                    to="/partner/settings"
                    class="flex items-center gap-3 rounded-xl px-3 py-2.5 text-sm font-semibold text-slate-600 transition hover:bg-slate-50 hover:text-slate-900"
                    @click="closeProfileMenu"
                  >
                    <Icon name="lucide:settings" class="h-4 w-4" />
                    Settings
                  </NuxtLink>
                </div>

                <div class="border-t border-slate-100 p-2">
                  <button
                    type="button"
                    class="flex w-full items-center gap-3 rounded-xl px-3 py-2.5 text-sm font-semibold text-red-600 transition hover:bg-red-50"
                    @click="logout"
                  >
                    <Icon name="lucide:log-out" class="h-4 w-4" />
                    Logout
                  </button>
                </div>
              </div>
            </Transition>
          </div>
        </div>
      </header>

      <!-- ONLY PAGE CONTENT SCROLLS -->
      <main
        id="partner-page-content"
        class="custom-scrollbar min-h-0 flex-1 overflow-x-hidden overflow-y-auto overscroll-y-contain px-3 py-3 sm:px-6 sm:py-4 lg:px-6 lg:py-3"
      >
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, provide, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()
const config = useRuntimeConfig()

const sidebarExpanded = ref(true)
const mobileOpen = ref(false)
const profileOpen = ref(false)
const profileRef = ref<HTMLElement | null>(null)

const bookingCount = useState<number>('partner-booking-count', () => 0)
const pendingPayouts = ref(1)
const notifications = ref(3)

const navigation = [
  { label: 'Dashboard', to: '/partner', icon: 'lucide:layout-dashboard' },
  { label: 'My Venue', to: '/partner/my-venue', icon: 'lucide:building-2' },
  { label: 'Manage Slots', to: '/partner/schedule', icon: 'lucide:calendar-clock' },
  {
    label: 'Bookings',
    to: '/partner/bookings',
    icon: 'lucide:calendar-check',
    badge: bookingCount
  },
  {
    label: 'Payouts & Wallet',
    to: '/partner/payouts',
    icon: 'lucide:banknote',
    badge: pendingPayouts
  }
]

const bottomNavigation = [
  { label: 'Profile', to: '/partner/profile', icon: 'lucide:user-round' },
  { label: 'Settings', to: '/partner/settings', icon: 'lucide:settings' }
]

/* PAGE TITLE */
const pageTitle = computed(() => {
  const path = route.path

  if (path === '/partner' || path === '/partner/dashboard') return 'Dashboard'
  if (path.startsWith('/partner/my-venue')) return 'My Venue'
  if (path.startsWith('/partner/schedule')) return 'Manage Slots'
  if (path.startsWith('/partner/bookings')) return 'Bookings'
  if (path.startsWith('/partner/payouts')) return 'Payouts'
  if (path.startsWith('/partner/profile')) return 'Profile'
  if (path.startsWith('/partner/settings')) return 'Settings'

  return 'Partner Portal'
})

/* USER */
const currentUser = computed(() => authStore.user)

const userName = computed(() =>
  currentUser.value?.name ||
  currentUser.value?.full_name ||
  currentUser.value?.fullName ||
  'Partner'
)

const userEmail = computed(() => currentUser.value?.email || '')

const userInitial = computed(() =>
  userName.value.charAt(0).toUpperCase() || 'P'
)

/* AVATAR */
const avatarUrl = computed(() => {
  const avatar =
    currentUser.value?.avatar ||
    currentUser.value?.profile_photo_url ||
    currentUser.value?.profilePhoto ||
    ''

  if (!avatar) return ''

  const avatarString = String(avatar)

  if (/^https?:\/\//i.test(avatarString)) {
    return avatarString
  }

  const baseUrl = String(
    config.public.apiBase || 'http://127.0.0.1:8001'
  ).replace(/\/+$/, '')

  return `${baseUrl}/${avatarString.replace(/^\/+/, '')}`
})

/* VIEW SITE */
function openPublicWebsite() {
  router.push('/')
}

function closeMobileSidebar() {
  mobileOpen.value = false
}

function openMobileSidebar() {
  mobileOpen.value = true
}

function toggleSidebar() {
  sidebarExpanded.value = !sidebarExpanded.value
}

function handleSidebarToggle() {
  if (window.matchMedia('(min-width: 1024px)').matches) {
    toggleSidebar()
    return
  }

  openMobileSidebar()
}

provide('partnerSidebarToggle', handleSidebarToggle)

/* ACTIVE ROUTE */
function isActive(path: string) {
  const currentPath = route.path.replace(/\/+$/, '') || '/'
  const targetPath = path.replace(/\/+$/, '') || '/'

  if (targetPath === '/partner') {
    return currentPath === '/partner' ||
      currentPath === '/partner/dashboard'
  }

  return currentPath === targetPath ||
    currentPath.startsWith(`${targetPath}/`)
}

/* PROFILE */
const profileLink = computed(() => {
  const role = currentUser.value?.role

  if (role === 'admin') return '/admin/profile'
  if (role === 'partner' || role === 'owner') return '/partner/profile'

  return '/profile'
})

function toggleProfileMenu() {
  profileOpen.value = !profileOpen.value
}

function closeProfileMenu() {
  profileOpen.value = false
}

function handleOutsideClick(event: MouseEvent) {
  const target = event.target as Node

  if (profileRef.value && !profileRef.value.contains(target)) {
    profileOpen.value = false
  }
}

/* LOGOUT */
async function logout() {
  profileOpen.value = false

  try {
    await authStore.logout()
  } catch (error) {
    console.error('Logout error:', error)
  } finally {
    await router.push('/auth')
  }
}

/* NOTIFICATIONS */
function openNotifications() {
  notifications.value = 0
  router.push('/partner/bookings')
}

/* INITIALIZATION */
onMounted(async () => {
  try {
    await authStore.init()
  } catch (error) {
    console.error('Auth initialization error:', error)
  }

  document.addEventListener('click', handleOutsideClick)
})

onBeforeUnmount(() => {
  document.removeEventListener('click', handleOutsideClick)
})
</script>

<style scoped>
.partner-layout {
  width: 100%;
  height: 100dvh;
  overflow: hidden;
}

.sidebar-link:hover {
  transform: translateX(1px);
}

.custom-scrollbar {
  scrollbar-width: thin;
  scrollbar-color: #cbd5e1 transparent;
}

.custom-scrollbar::-webkit-scrollbar {
  width: 5px;
}

.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}

.custom-scrollbar::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 9999px;
}

.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.dropdown-enter-active,
.dropdown-leave-active {
  transition: opacity 0.15s ease, transform 0.15s ease;
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-5px);
}

@media (max-width: 1023px) {
  .sidebar-link:hover {
    transform: none;
  }
}
</style>
```