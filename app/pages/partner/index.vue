<script setup lang="ts">
import { computed, inject } from 'vue'
import type { Booking } from '~/composables/usePartnerDashboard'
import venueHeroImage from '~/assets/images/venues20.jpg'
import venueStadiumImage from '~/assets/images/venue2.jpg'

definePageMeta({
  layout: 'partner',
})

const toggleSidebar = inject<() => void>('partnerSidebarToggle')

if (!toggleSidebar) {
  throw new Error('Partner layout sidebar control is not available')
}

const {
  data,
  loading,
  error,
  fetchDashboard,
  refresh,
} = usePartnerDashboard()

await useAsyncData('partner-dashboard', async () => {
  try {
    await fetchDashboard()
  } catch (err) {
    console.error('Partner dashboard error:', err)
  }

  return true
})

const quickActions = [
  {
    to: '/partner/schedule',
    icon: 'lucide:calendar-clock',
    title: 'Manage Slots',
    description: 'Set your available time',
  },
  {
    to: '/partner/bookings',
    icon: 'lucide:calendar-check',
    title: 'View Bookings',
    description: 'Manage reservations',
  },
  {
    to: '/partner/payouts',
    icon: 'lucide:chart-line',
    title: 'View Earnings',
    description: 'Track your income',
  },
  {
    to: '/partner/my-venue',
    icon: 'lucide:building-2',
    title: 'Manage Venue',
    description: 'Update venue details',
  },
]

const pendingCount = computed(() => {
  const stat = data.value?.stats?.find(
    (item) => item.title === 'Pending Requests',
  )

  return Number(stat?.value ?? 0)
})

const statIcons = [
  'lucide:building-2',
  'lucide:calendar-check',
  'lucide:wallet',
  'lucide:star',
]

function statusClass(status: Booking['status']) {
  const map: Record<Booking['status'], string> = {
    Confirmed: 'bg-emerald-100 text-emerald-700',
    Pending: 'bg-amber-100 text-amber-700',
    Cancelled: 'bg-rose-100 text-rose-700',
    Completed: 'bg-sky-100 text-sky-700',
  }

  return map[status] ?? 'bg-slate-100 text-slate-700'
}

function trendClass(trend?: 'up' | 'down' | 'neutral') {
  if (trend === 'up') return 'text-[#16A34A]'
  if (trend === 'down') return 'text-rose-600'
  return 'text-slate-500'
}
</script>

<template>
  <div class="mx-auto w-full max-w-[1600px] space-y-4">
    <div class="flex flex-wrap items-end justify-between gap-3">
      <div class="flex items-end gap-3">
        <button
          type="button"
          class="mb-1 flex h-10 w-10 shrink-0 items-center justify-center rounded-xl text-slate-600 transition hover:bg-white hover:text-[#16A34A]"
          aria-label="Toggle partner navigation"
          @click="toggleSidebar"
        >
          <Icon name="lucide:menu" class="h-5 w-5" />
        </button>
        <div>
          <p class="inline-flex items-center rounded-full bg-green-50 px-2.5 py-1 text-[11px] font-black uppercase tracking-wide text-[#16A34A]">
            Partner Portal
          </p>
          <h1 class="mt-1 text-3xl font-black tracking-tight text-slate-900">
            Dashboard
          </h1>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button
          type="button"
          :disabled="loading"
          class="inline-flex items-center gap-2 rounded-xl border border-slate-200 bg-white px-3.5 py-2.5 text-sm font-bold text-slate-700 shadow-sm transition hover:border-emerald-200 hover:text-[#16A34A] disabled:cursor-not-allowed disabled:opacity-50"
          @click="refresh"
        >
          <Icon name="lucide:refresh-cw" class="h-4 w-4" :class="{ 'animate-spin': loading }" />
          <span class="hidden sm:inline">Refresh</span>
        </button>
        <NuxtLink
          to="/"
          class="inline-flex items-center gap-2 rounded-xl border border-slate-200 bg-white px-3.5 py-2.5 text-sm font-bold text-slate-700 shadow-sm transition hover:border-emerald-200 hover:text-[#16A34A]"
        >
          <Icon name="lucide:external-link" class="h-4 w-4" />
          View Site
          <Icon name="lucide:external-link" class="hidden h-3.5 w-3.5 sm:block" />
        </NuxtLink>
      </div>
    </div>

    <section class="relative isolate flex min-h-[78px] items-center overflow-hidden rounded-xl border border-green-100 bg-gradient-to-r from-[#f7faf8] via-green-50 to-emerald-50 px-4 py-4 shadow-sm sm:px-6">
      <img
        :src="venueHeroImage"
        alt=""
        class="absolute inset-y-0 right-0 -z-10 h-full w-[55%] object-cover object-center opacity-30"
      />
      <div class="absolute inset-0 -z-10 bg-gradient-to-r from-[#f7faf8] via-[#f7faf8]/95 to-transparent" />
      <div class="flex items-center gap-3">
        <span class="text-3xl" aria-hidden="true">👋</span>
        <div>
          <h2 class="text-lg font-black text-slate-900 sm:text-xl">
            Welcome back, Partner!
          </h2>
          <p class="text-xs font-medium text-slate-600 sm:text-sm">
            Manage your venues, slots, bookings and earnings.
          </p>
        </div>
      </div>
    </section>

    <div
      v-if="error"
      class="flex items-center gap-3 rounded-xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm font-semibold text-rose-700"
      role="alert"
    >
      <Icon name="lucide:triangle-alert" class="h-5 w-5 shrink-0" />
      <span>{{ error }}</span>
      <button
        type="button"
        class="ml-auto rounded-lg bg-rose-600 px-3 py-1.5 text-xs font-bold text-white transition hover:bg-rose-700"
        @click="refresh"
      >
        Retry
      </button>
    </div>

    <section class="grid gap-3 sm:grid-cols-2 xl:grid-cols-4" aria-label="Venue statistics">
      <template v-if="loading">
        <div
          v-for="index in 4"
          :key="index"
          class="h-[78px] animate-pulse rounded-xl border border-slate-200 bg-white"
        />
      </template>

      <template v-else-if="data">
        <article
          v-for="(stat, index) in data.stats.slice(0, 4)"
          :key="stat.title"
          class="relative flex min-h-[78px] items-center gap-3 overflow-hidden rounded-xl border border-slate-200 bg-white px-3.5 py-3 shadow-sm transition hover:border-emerald-200 hover:shadow-md sm:px-4"
        >
          <div class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-green-50 text-[#16A34A]">
            <Icon :name="statIcons[index] || 'lucide:chart-line'" class="h-5 w-5" />
          </div>

          <div class="min-w-0">
            <p class="truncate text-xs font-medium text-slate-500">{{ stat.title }}</p>
            <div class="mt-0.5 flex flex-wrap items-center gap-x-2">
              <p class="text-lg font-black leading-tight text-slate-900">{{ stat.value }}</p>
              <p class="flex items-center gap-0.5 text-[10px] font-bold" :class="trendClass(stat.trend)">
                <Icon
                  :name="stat.trend === 'down' ? 'lucide:arrow-down' : 'lucide:arrow-up'"
                  class="h-3 w-3"
                />
                {{ stat.change }}
              </p>
            </div>
          </div>

          <svg
            class="ml-auto hidden h-8 w-[58px] shrink-0 text-emerald-400 sm:block"
            viewBox="0 0 58 32"
            fill="none"
            aria-hidden="true"
          >
            <path d="M1 27.5 11 22l8 3 10-13 8 4 9-9 11-5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </article>
      </template>
    </section>

    <section
      v-if="loading"
      class="h-40 animate-pulse rounded-xl bg-slate-200"
      aria-label="Loading venue details"
    />

    <section
      v-else-if="data"
      class="relative isolate overflow-hidden rounded-xl bg-[#0b111a] text-white shadow-md"
    >
      <img
        :src="venueStadiumImage"
        alt=""
        class="absolute inset-0 -z-20 h-full w-full object-cover object-center opacity-50"
      />
      <div class="absolute inset-0 -z-10 bg-gradient-to-r from-[#0b111a] via-[#0b111a]/90 to-emerald-950/60" />

      <div class="grid xl:grid-cols-[minmax(0,1fr)_300px]">
        <div class="p-4 sm:p-5">
          <div class="flex items-center gap-3">
            <div class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-[#16A34A]/20 text-[#a8ff3e] ring-1 ring-[#16A34A]/30">
              <Icon name="lucide:building-2" class="h-5 w-5" />
            </div>
            <div>
              <p class="text-xs font-black uppercase tracking-wide text-[#a8ff3e]">
                My Sport Field
              </p>
              <h2 class="text-xl font-black text-white">{{ data.venue.name }}</h2>
            </div>
          </div>

          <div class="mt-4 grid gap-3 sm:grid-cols-3">
            <div class="flex items-center gap-2.5 pr-0 sm:border-r sm:border-white/20 sm:pr-2">
              <Icon name="lucide:map-pin" class="h-5 w-5 shrink-0 text-[#16A34A]" />
              <div class="min-w-0">
                <p class="text-xs text-slate-300">Location</p>
                <p class="truncate text-sm font-bold text-white">{{ data.venue.location }}</p>
              </div>
            </div>

            <div class="flex items-center gap-2.5 px-0 sm:border-r sm:border-white/20 sm:px-2">
              <Icon name="lucide:circle-dot" class="h-5 w-5 shrink-0 text-[#16A34A]" />
              <div class="min-w-0">
                <p class="text-xs text-slate-300">Sport Type</p>
                <p class="truncate text-sm font-bold text-white">{{ data.venue.sportType }}</p>
              </div>
            </div>

            <div class="flex items-center gap-2.5 pl-2">
              <Icon name="lucide:tag" class="h-5 w-5 shrink-0 text-[#16A34A]" />
              <div class="min-w-0">
                <p class="text-xs text-slate-300">Price / Hour</p>
                <p class="truncate text-sm font-bold text-white">ETB {{ data.venue.pricePerHour.toLocaleString() }}</p>
              </div>
            </div>
          </div>
        </div>

        <div class="border-t border-white/15 bg-slate-950/20 p-4 sm:p-5 xl:border-l xl:border-t-0">
          <div class="flex items-center justify-between gap-3">
            <span class="text-sm font-bold text-slate-200">Venue Status</span>
            <span class="inline-flex items-center gap-2 text-sm font-bold text-[#a8ff3e]">
              <span class="h-2.5 w-2.5 rounded-full bg-[#16A34A]" />
              {{ data.venue.status }}
            </span>
          </div>

          <div class="mt-3">
            <div class="mb-1.5 flex items-center justify-between text-xs">
              <span class="text-slate-300">Profile Completion</span>
              <span class="font-bold text-white">{{ data.venue.completion }}%</span>
            </div>
            <div class="h-2 overflow-hidden rounded-full bg-white/15">
              <div
                class="h-full rounded-full bg-[#16A34A] transition-all duration-700"
                :style="{ width: `${data.venue.completion}%` }"
              />
            </div>
          </div>

          <NuxtLink
            to="/partner/my-venue"
            class="mt-3 flex items-center justify-center gap-2 rounded-lg bg-white px-4 py-2.5 text-sm font-bold text-slate-900 transition hover:bg-emerald-50"
          >
            <Icon name="lucide:settings-2" class="h-4 w-4" />
            View Venue
          </NuxtLink>
        </div>
      </div>
    </section>

    <section class="grid gap-3 sm:grid-cols-2 xl:grid-cols-4" aria-label="Quick actions">
      <NuxtLink
        v-for="action in quickActions"
        :key="action.to"
        :to="action.to"
        class="group flex min-h-[66px] items-center gap-3 rounded-xl border border-slate-200 bg-white px-3.5 py-3 shadow-sm transition hover:-translate-y-0.5 hover:border-emerald-200 hover:shadow-md"
      >
        <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-green-50 text-[#16A34A] transition group-hover:bg-emerald-100">
          <Icon :name="action.icon" class="h-5 w-5" />
        </span>
        <span class="min-w-0 flex-1">
          <span class="block truncate text-xs font-black text-slate-900">{{ action.title }}</span>
          <span class="mt-0.5 block truncate text-[11px] text-slate-500">{{ action.description }}</span>
        </span>
        <Icon name="lucide:chevron-right" class="h-4 w-4 shrink-0 text-[#16A34A] transition group-hover:translate-x-0.5" />
      </NuxtLink>
    </section>

    <div class="grid gap-4 xl:grid-cols-[1.4fr_1fr]">
      <section class="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm">
        <div class="flex items-center justify-between border-b border-slate-100 px-4 py-3.5 sm:px-5">
          <div class="flex items-center gap-2.5">
            <span class="flex h-8 w-8 items-center justify-center rounded-lg bg-green-50 text-[#16A34A]">
              <Icon name="lucide:calendar-check" class="h-4 w-4" />
            </span>
            <div>
              <h2 class="text-sm font-black text-slate-900">Recent Bookings</h2>
              <p class="text-[11px] text-slate-500">Latest reservations for your venue</p>
            </div>
          </div>
          <NuxtLink
            to="/partner/bookings"
            class="inline-flex items-center gap-1 text-xs font-bold text-[#16A34A] transition hover:text-[#15803D]"
          >
            View All <Icon name="lucide:arrow-right" class="h-3.5 w-3.5" />
          </NuxtLink>
        </div>

        <div v-if="loading" class="space-y-3 p-4">
          <div v-for="index in 2" :key="index" class="h-10 animate-pulse rounded-lg bg-slate-100" />
        </div>

        <div v-else-if="data?.bookings.length" class="overflow-x-auto">
          <table class="w-full min-w-[560px] text-left text-xs">
            <thead class="bg-slate-50 text-[10px] font-black uppercase tracking-wide text-slate-500">
              <tr>
                <th scope="col" class="px-4 py-2.5">Booking ID</th>
                <th scope="col" class="px-4 py-2.5">Venue</th>
                <th scope="col" class="px-4 py-2.5">Date &amp; Time</th>
                <th scope="col" class="px-4 py-2.5">Status</th>
                <th scope="col" class="px-4 py-2.5 text-right">Action</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr
                v-for="booking in data.bookings.slice(0, 4)"
                :key="booking.id"
                class="transition hover:bg-slate-50"
              >
                <td class="whitespace-nowrap px-4 py-3 font-bold text-slate-900">#BK-{{ booking.id }}</td>
                <td class="max-w-[120px] truncate px-4 py-3 font-semibold text-slate-700">{{ data.venue.name }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-slate-600">
                  {{ booking.date }}<span class="text-slate-400"> · </span>{{ booking.time }}
                </td>
                <td class="px-4 py-3">
                  <span class="whitespace-nowrap rounded-full px-2.5 py-1 text-[10px] font-bold" :class="statusClass(booking.status)">
                    {{ booking.status }}
                  </span>
                </td>
                <td class="px-4 py-3 text-right">
                  <NuxtLink
                    to="/partner/bookings"
                    class="rounded-lg border border-slate-200 px-2.5 py-1.5 font-bold text-slate-600 transition hover:border-emerald-200 hover:text-[#16A34A]"
                  >
                    View
                  </NuxtLink>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-else class="flex min-h-[150px] flex-col items-center justify-center px-5 py-8 text-center">
          <span class="flex h-10 w-10 items-center justify-center rounded-full bg-green-50 text-[#16A34A]">
            <Icon name="lucide:calendar-days" class="h-5 w-5" />
          </span>
          <p class="mt-2 text-sm font-bold text-slate-800">No bookings yet</p>
          <p class="mt-1 max-w-xs text-xs text-slate-500">New venue reservations will appear here.</p>
        </div>
      </section>

      <section class="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm">
        <div class="flex items-center justify-between border-b border-slate-100 px-4 py-3.5 sm:px-5">
          <div class="flex items-center gap-2.5">
            <span class="flex h-8 w-8 items-center justify-center rounded-lg bg-amber-50 text-amber-500">
              <Icon name="lucide:star" class="h-4 w-4" />
            </span>
            <div>
              <h2 class="text-sm font-black text-slate-900">Upcoming Events</h2>
              <p class="text-[11px] text-slate-500">Sports happening in your community</p>
            </div>
          </div>
          <NuxtLink
            to="/events"
            class="inline-flex items-center gap-1 text-xs font-bold text-[#16A34A] transition hover:text-[#15803D]"
          >
            View All <Icon name="lucide:arrow-right" class="h-3.5 w-3.5" />
          </NuxtLink>
        </div>

        <div class="flex min-h-[150px] flex-col justify-center gap-3 p-4 sm:p-5">
          <div class="flex items-center gap-3">
            <span class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-green-50 text-[#16A34A]">
              <Icon name="lucide:trophy" class="h-5 w-5" />
            </span>
            <div>
              <p class="text-sm font-bold text-slate-900">Explore local sports events</p>
              <p class="mt-1 text-xs leading-5 text-slate-500">Find tournaments and games happening near your venue.</p>
            </div>
          </div>
          <NuxtLink
            to="/events"
            class="inline-flex items-center justify-center gap-2 rounded-lg bg-[#16A34A] px-4 py-2.5 text-xs font-bold text-white transition hover:bg-[#15803D]"
          >
            Browse Events <Icon name="lucide:arrow-right" class="h-3.5 w-3.5" />
          </NuxtLink>
        </div>
      </section>
    </div>
  </div>
</template>
