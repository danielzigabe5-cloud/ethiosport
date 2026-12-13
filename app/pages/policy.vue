<script setup lang="ts">
import { ref } from 'vue'

type Language = 'am' | 'en'

const language = ref<Language>('am')

const sections = [
  {
    id: 'terms',
    title: {
      am: 'የመድረኩ ሚና እና አጠቃላይ ውሎች',
      en: 'Platform Role & General Terms'
    },
    paragraphs: [
      {
        am: 'CombolojoSPORT ተጫዋቾችን በኢትዮጵያ ካሉ አጋር ስፖርት ቦታዎች ጋር የሚያገናኝ ዲጂታል መድረክ ነው። የመድረኩ ሚና የቦታ ፍለጋን እና ማስያዝን ማስተባበር ነው፤ እያንዳንዱ አጋር ቦታ ግን ተቋሙን ራሱ ያስተዳድራል።',
        en: 'CombolojoSPORT is a digital platform that connects players with partner sports venues in Ethiopia. We help users discover venues and arrange bookings; each partner venue operates and manages its own facility.'
      },
      {
        am: 'ተጠቃሚዎች ትክክለኛ የመለያ እና የማስያዣ መረጃ ማቅረብ፣ ይህንን ፖሊሲ ማክበር እና የተመረጠውን ቦታ ልዩ ደንቦች መከተል አለባቸው።',
        en: 'Users must provide accurate account and booking information, follow this policy, and comply with the selected venue’s rules.'
      }
    ],
    points: []
  },
  {
    id: 'booking',
    title: {
      am: 'ማስያዣዎች እና ክፍያዎች',
      en: 'Bookings & Payments'
    },
    paragraphs: [
      {
        am: 'ማስያዣ የሚረጋገጠው ክፍያው በተሳካ ሁኔታ ከተፈጸመ እና የማረጋገጫ መልዕክት ከተቀበሉ በኋላ ነው። ክፍያ ከመፈጸምዎ በፊት ቀኑን፣ ሰዓቱን፣ ቦታውን እና የክፍያ መጠኑን ያረጋግጡ።',
        en: 'A booking is confirmed after payment succeeds and you receive a confirmation. Before paying, check the date, time, venue, and amount.'
      }
    ],
    points: [
      {
        am: 'ጨዋታው ከመጀመሩ ቢያንስ 10 ደቂቃ በፊት ወደ ቦታው ይድረሱ።',
        en: 'Arrive at the venue at least 10 minutes before your booked start time.'
      },
      {
        am: 'የማስያዣ መረጃዎችን በአንድ ስርዓት በመከታተል ተመሳሳይ ሰዓት ላይ ድግግሞሽ ማስያዝን ለመከላከል እንሰራለን። ድግግሞሽ ቢፈጠር እናሳውቅዎታለን፤ ሌላ ሰዓት እንዲመርጡ ወይም ሙሉ ተመላሽ እንዲያገኙ እናቀርባለን።',
        en: 'We use booking records to prevent double bookings. If a double booking occurs, we will notify you and offer another time or a full refund.'
      }
    ]
  },
  {
    id: 'refund',
    title: {
      am: 'ስረዛ፣ የሰዓት ለውጥ እና ተመላሽ',
      en: 'Cancellation, Rescheduling & Refunds'
    },
    paragraphs: [
      {
        am: 'ከተያዘው የጨዋታ መጀመሪያ ሰዓት ቢያንስ 24 ሰዓት በፊት ማስያዣዎን ከሰረዙ ሙሉ ተመላሽ ያገኛሉ። ከመጀመሪያ ሰዓቱ በፊት ከ24 ሰዓት ባነሰ ጊዜ የሚደረግ ስረዛ በአጠቃላይ ተመላሽ አያስገኝም። ስረዛ ወይም የሰዓት ለውጥ ለመጠየቅ የማስያዣ ቁጥርዎን ይዘው የድጋፍ ቡድናችንን ያነጋግሩ።',
        en: 'Cancel at least 24 hours before your booked start time to receive a full refund. Cancellations made less than 24 hours before the start time are generally not refundable. To request a cancellation or reschedule, contact support with your booking reference.'
      },
      {
        am: 'አጋር ቦታው ማስያዣውን ከሰረዘ፣ ወይም ከባድ የአየር ሁኔታ ጨዋታውን የማይቻል ወይም ደህንነቱ የማይጠበቅ ካደረገው፣ ሙሉ ተመላሽ ወይም ተጨማሪ የማስያዣ ክፍያ ሳይጨመር ሌላ ሰዓት መርጠው ማስያዝ ይችላሉ።',
        en: 'If the venue cancels your booking, or severe weather makes play unavailable or unsafe, you may choose a full refund or reschedule without an additional booking fee.'
      }
    ],
    points: []
  },
  {
    id: 'rules',
    title: {
      am: 'የቦታ ደንቦች፣ ባህሪ፣ ደህንነት እና ኃላፊነት',
      en: 'Facility Rules, Conduct, Safety & Liability'
    },
    paragraphs: [
      {
        am: 'በቦታው የሚገኙ የደህንነት መመሪያዎችን እና የሰራተኞችን መመሪያ ይከተሉ። ለሜዳው አይነት ተስማሚ ጫማ ያድርጉ፤ በሰው ሰራሽ ሳር ላይ ለቱርፍ የተዘጋጀ ጫማ ይጠቀሙ። የብረት ጫፍ ያለው ጫማ ቦታው ካልፈቀደ አይጠቀሙ።',
        en: 'Follow posted safety instructions and staff directions. Wear footwear suitable for the surface, including turf shoes on artificial turf. Do not use metal studs unless the venue permits them.'
      },
      {
        am: 'የቦታውን ንብረት ይንከባከቡ፤ በአግባቡ ባለመጠቀም የሚደርስ ጉዳት በተጠቃሚው ኃላፊነት ሊሆን ይችላል።',
        en: 'Treat the venue and its equipment with care. Users may be responsible for damage caused by misuse.'
      },
      {
        am: 'ስፖርት መሳተፍ መውደቅ፣ ግጭት ወይም ጉዳት የመድረስ ተፈጥሯዊ አደጋዎች አሉት። በመሳተፍዎ እነዚህን ተፈጥሯዊ አደጋዎች እንደሚያውቁ እና ተገቢ ጥንቃቄ እንደሚያደርጉ ይቀበላሉ። በሕግ የማይታለፉ መብቶች በዚህ ፖሊሲ አይገደቡም።',
        en: 'Sports involve inherent risks, including falls, collisions, and injury. By participating, you acknowledge these ordinary risks and agree to take reasonable care. This policy does not waive rights or liabilities that cannot be waived under applicable law.'
      }
    ],
    points: []
  },
  {
    id: 'privacy',
    title: {
      am: 'የግላዊነት ፖሊሲ',
      en: 'Privacy Policy'
    },
    paragraphs: [
      {
        am: 'የስልክ ቁጥርዎን፣ ኢሜይልዎን እና የማስያዣ/ክፍያ መዝገቦችን በአግባቡ ለመጠበቅ ተገቢ የደህንነት እርምጃዎችን እንወስዳለን። መረጃዎቹን የመለያ አስተዳደር፣ ማስያዣ ማረጋገጫ፣ ክፍያ ማስተናገድ እና ድጋፍ ለመስጠት እንጠቀማለን።',
        en: 'We take reasonable steps to protect your phone number, email address, and booking and payment records. We use this information to manage accounts, confirm bookings, handle payments, and provide support.'
      },
      {
        am: 'የማስያዣ መረጃዎ ለቦታው አገልግሎት ለማቅረብ ሲያስፈልግ ለተመረጠው አጋር ቦታ ወይም ለክፍያ አገልግሎት አቅራቢ ሊጋራ ይችላል። መረጃዎችን የሚያዩት ለአገልግሎቱ የሚያስፈልጋቸው የተፈቀደላቸው ሰዎች ብቻ ናቸው።',
        en: 'When needed to provide your booking, relevant details may be shared with the selected partner venue or payment service provider. Access is limited to authorized people who need the information to provide the service.'
      },
      {
        am: 'ለሕጋዊ፣ ለደህንነት ወይም ለሂሳብ አስፈላጊነት ካልተጠየቀ በስተቀር መረጃዎችን ከአስፈላጊው ጊዜ በላይ አናቆይም። የግል መረጃዎን ለመመልከት ወይም ለማስተካከል ጥያቄ ካለዎት የድጋፍ ቡድናችንን ያነጋግሩ።',
        en: 'We retain information only as long as needed for service, legal, security, or accounting purposes. Contact support if you want to request access to or correction of your personal information.'
      }
    ],
    points: []
  }
]

useHead(() => ({
  title: language.value === 'am'
    ? 'የአገልግሎት ፖሊሲ | CombolojoSPORT'
    : 'Terms & Booking Policy | CombolojoSPORT',
  htmlAttrs: {
    lang: language.value
  },
  meta: [{
    name: 'description',
    content: language.value === 'am'
      ? 'የCombolojoSPORT ማስያዣ፣ ስረዛ፣ ተመላሽ እና የግላዊነት ፖሊሲ።'
      : 'Read the CombolojoSPORT booking, cancellation, refund, safety, and privacy policy.'
  }]
}))
</script>

<template>
  <main class="min-h-screen bg-[#f7faf8] px-4 pb-20 pt-[88px] text-slate-900 sm:px-6 sm:pt-[96px] lg:px-8">
    <div class="mx-auto max-w-5xl">
      <header class="relative overflow-hidden rounded-3xl border border-emerald-300/15 bg-gradient-to-br from-[#07150f] via-[#0f2f22] to-[#020907] px-6 py-10 text-white shadow-2xl shadow-emerald-950/20 sm:px-10 sm:py-14">
        <div class="absolute -right-20 -top-24 h-64 w-64 rounded-full bg-emerald-500/10 blur-3xl" aria-hidden="true"></div>
        <div class="absolute -bottom-24 -left-20 h-64 w-64 rounded-full bg-lime-400/10 blur-3xl" aria-hidden="true"></div>
        <div class="relative flex flex-col gap-8 sm:flex-row sm:items-end sm:justify-between">
          <div class="max-w-2xl">
            <p class="inline-flex items-center gap-2 rounded-full border border-lime-400/20 bg-lime-400/10 px-3 py-1.5 text-xs font-bold uppercase tracking-[0.16em] text-lime-400">
              <span class="h-2 w-2 rounded-full bg-lime-400" aria-hidden="true"></span>
              CombolojoSPORT
            </p>
            <h1 class="mt-5 text-3xl font-black tracking-tight text-white sm:text-5xl">
              {{ language === 'am' ? 'የአገልግሎት ፖሊሲ' : 'Terms & Booking Policy' }}
            </h1>
            <p class="mt-4 max-w-xl text-sm leading-7 text-white/75 sm:text-base">
              {{ language === 'am'
                ? 'ስለ ማስያዣዎች፣ ክፍያዎች፣ ደህንነት እና የግል መረጃዎ አጠቃቀም የሚያስፈልግዎት መረጃ።'
                : 'Clear information about bookings, payments, safety, and how your personal information is handled.' }}
            </p>
          </div>

          <div class="flex flex-col gap-3 sm:items-end">
            <div class="inline-flex w-fit rounded-xl border border-white/15 bg-black/20 p-1" role="group" aria-label="Policy language">
              <button
                type="button"
                :aria-pressed="language === 'am'"
                class="rounded-lg px-4 py-2 text-sm font-bold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-lime-400"
                :class="language === 'am' ? 'bg-lime-400 text-slate-950' : 'text-white/75 hover:bg-white/10 hover:text-white'"
                @click="language = 'am'"
              >
                አማርኛ
              </button>
              <button
                type="button"
                :aria-pressed="language === 'en'"
                class="rounded-lg px-4 py-2 text-sm font-bold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-lime-400"
                :class="language === 'en' ? 'bg-lime-400 text-slate-950' : 'text-white/75 hover:bg-white/10 hover:text-white'"
                @click="language = 'en'"
              >
                English
              </button>
            </div>
            <p class="text-xs text-white/60">
              {{ language === 'am' ? 'የመጨረሻ የተሻሻለበት' : 'Last Updated' }}:
              <time datetime="2026-12-13" class="font-semibold text-white">December 13, 2026</time>
            </p>
          </div>
        </div>
      </header>

      <Transition
        mode="out-in"
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-1 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="-translate-y-1 opacity-0"
      >
        <div :key="language" class="mt-8 grid gap-8 lg:grid-cols-[240px_minmax(0,1fr)]">
          <nav
            :aria-label="language === 'am' ? 'የፖሊሲ ክፍሎች' : 'Policy sections'"
            class="h-fit rounded-2xl border border-slate-200 bg-[#f0f5f2] p-5 shadow-sm lg:sticky lg:top-6"
          >
            <h2 class="mb-4 text-xs font-black uppercase tracking-[0.16em] text-slate-500">
              {{ language === 'am' ? 'ወደ ክፍል ይሂዱ' : 'On this page' }}
            </h2>
            <ul class="space-y-1">
              <li v-for="section in sections" :key="section.id">
                <a
                  :href="`#${section.id}`"
                  class="block rounded-lg px-3 py-2 text-sm leading-5 text-slate-600 transition-colors hover:bg-white hover:text-emerald-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-emerald-700"
                >
                  {{ section.title[language] }}
                </a>
              </li>
            </ul>
          </nav>

          <div class="space-y-5">
            <section
              v-for="section in sections"
              :id="section.id"
              :key="section.id"
              class="scroll-mt-8 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8"
            >
              <h2 class="text-xl font-extrabold leading-snug text-slate-900 sm:text-2xl">
                {{ section.title[language] }}
              </h2>
              <div class="mt-4 space-y-4 text-sm leading-7 text-slate-700 sm:text-base">
                <p v-for="(paragraph, index) in section.paragraphs" :key="index">
                  {{ paragraph[language] }}
                </p>
              </div>
              <ul v-if="section.points.length" class="mt-4 space-y-3">
                <li
                  v-for="(point, index) in section.points"
                  :key="index"
                  class="flex gap-3 text-sm leading-7 text-slate-700 sm:text-base"
                >
                  <span class="mt-3 h-1.5 w-1.5 shrink-0 rounded-full bg-emerald-600" aria-hidden="true"></span>
                  <span>{{ point[language] }}</span>
                </li>
              </ul>
            </section>

            <p class="px-1 text-xs leading-6 text-slate-500">
              {{ language === 'am'
                ? 'ይህ ፖሊሲ ሊሻሻል ይችላል፤ አዲሱ ስሪት በዚህ ገጽ ላይ ከታተመ በኋላ ተግባራዊ ይሆናል።'
                : 'This policy may be updated from time to time. The latest version will be posted on this page.' }}
            </p>
          </div>
        </div>
      </Transition>
    </div>
  </main>
</template>
