<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import contactHeroImage from '~/assets/images/venues20.jpg'

// Route handling to capture coming references from previous pages (e.g. ?ref=5v5 Futsal Night)
const route = useRoute()

useHead({ title: 'Contact Us - EthioSport Combolojo' })

// Form State
const formData = ref({
  fullName: '',
  contactInfo: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)
const showSuccessMessage = ref(false)
const errorMessage = ref('')

// Pre-fill subject or message if redirected from another page
onMounted(() => {
  if (route.query.ref) {
    formData.value.subject = `Inquiry regarding: ${route.query.ref}`
    formData.value.message = `Hello, I would like to get more details or participate in "${route.query.ref}".`
  }
})

// FAQ Accordion State
const faqs = ref([
  { question: 'How can I book a venue?', answer: 'Go to the Venues page, select your preferred venue, pick a date and time, and complete the booking in just a few clicks.', isOpen: false },
  { question: 'What payment methods are supported?', answer: 'You can pay using Telebirr, CBE Birr, and credit/debit cards (Mastercard/Visa).', isOpen: false },
  { question: 'Can I cancel or reschedule my booking?', answer: 'Yes! If you cancel at least 24 hours before the game starts, you will receive a full refund.', isOpen: false },
  { question: 'Can I rent a venue for private tournaments or corporate events?', answer: 'Yes, we offer special arrangements for corporate events and large tournaments. Please give us a call for details.', isOpen: false }
])

const toggleFaq = (idx) => {
  faqs.value[idx].isOpen = !faqs.value[idx].isOpen
}

// Form Submission Handler
const handleSubmit = () => {
  errorMessage.value = ''
  
  if (!formData.value.fullName || !formData.value.contactInfo || !formData.value.message) {
    errorMessage.value = 'Please fill in all required fields correctly!'
    return
  }

  isSubmitting.value = true

  // Simulate API Call
  setTimeout(() => {
    isSubmitting.value = false
    showSuccessMessage.value = true

    // Reset Form
    formData.value = {
      fullName: '',
      contactInfo: '',
      subject: '',
      message: ''
    }

    // Hide success message after 5 seconds
    setTimeout(() => {
      showSuccessMessage.value = false
    }, 5000)
  }, 1200)
}
</script>

<template>
  <div class="min-h-screen bg-[#f7faf8] pt-[88px] text-slate-900 lg:pt-[96px]">
    <section class="relative isolate overflow-hidden bg-[#07150f]">
      <img
        :src="contactHeroImage"
        alt=""
        class="absolute inset-0 h-full w-full object-cover object-center"
      />
      <div class="absolute inset-0 bg-gradient-to-r from-[#07150f]/95 via-[#07150f]/75 to-[#07150f]/20" />
      <div class="relative mx-auto flex min-h-[150px] max-w-[1440px] items-center px-4 py-6 sm:px-6 lg:px-8">
        <div class="max-w-2xl border-l-4 border-emerald-400 pl-4 sm:pl-5">
          <h1 class="text-3xl font-black tracking-tight text-white sm:text-4xl">
            Contact <span class="text-emerald-400">Us</span>
          </h1>
          <p class="mt-2 max-w-xl text-sm leading-5 text-white/80 sm:text-base">
            We’d love to hear from you! Get in touch with us for questions, support, or partnership opportunities.
          </p>
        </div>
      </div>
    </section>

    <div class="mx-auto max-w-[1440px] px-4 py-5 sm:px-6 sm:py-7 lg:px-8">
      <div class="grid items-start gap-5 lg:grid-cols-[1.02fr_0.98fr]">
        <section>
          <p class="text-xs font-black uppercase tracking-[0.16em] text-emerald-700">
            Get in touch
          </p>
          <h2 class="mt-1 text-2xl font-black tracking-tight text-slate-900">
            Contact Information
          </h2>
          <p class="mt-1 text-sm text-slate-600">
            Reach out through any of the following channels. We’re here to help!
          </p>

          <div class="mt-4 grid gap-2.5 sm:grid-cols-2">
            <a
              href="tel:+251911000000"
              class="flex min-h-[76px] items-center gap-3 rounded-xl border border-emerald-100 bg-emerald-50/70 p-3 transition hover:border-emerald-300 hover:bg-emerald-50"
            >
              <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-emerald-600 text-lg text-white">☎</span>
              <span>
                <span class="block text-xs font-bold text-slate-800">Phone</span>
                <span class="mt-0.5 block text-sm font-bold text-slate-900">+251 911 000 000</span>
                <span class="block text-[11px] text-slate-500">+251 922 111 222</span>
              </span>
            </a>

            <a
              href="mailto:support@ethiosport.com"
              class="flex min-h-[76px] items-center gap-3 rounded-xl border border-emerald-100 bg-emerald-50/70 p-3 transition hover:border-emerald-300 hover:bg-emerald-50"
            >
              <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-emerald-600 text-lg text-white">✉</span>
              <span class="min-w-0">
                <span class="block text-xs font-bold text-slate-800">Email</span>
                <span class="mt-0.5 block truncate text-sm font-bold text-slate-900">support@ethiosport.com</span>
                <span class="block text-[11px] text-slate-500">We reply as soon as possible</span>
              </span>
            </a>

            <div class="flex min-h-[76px] items-center gap-3 rounded-xl border border-emerald-100 bg-emerald-50/70 p-3">
              <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-emerald-600 text-lg text-white">⌖</span>
              <span>
                <span class="block text-xs font-bold text-slate-800">Our Office</span>
                <span class="mt-0.5 block text-sm font-bold text-slate-900">Addis Ababa, Ethiopia</span>
                <span class="block text-[11px] text-slate-500">Bole, near Edna Mall</span>
              </span>
            </div>

            <div class="flex min-h-[76px] items-center gap-3 rounded-xl border border-emerald-100 bg-emerald-50/70 p-3">
              <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-emerald-600 text-lg text-white">?</span>
              <span>
                <span class="block text-xs font-bold text-slate-800">Booking Support</span>
                <span class="mt-0.5 block text-sm font-bold text-slate-900">Venue &amp; reservation help</span>
                <span class="block text-[11px] text-slate-500">Send us your questions anytime</span>
              </span>
            </div>
          </div>

          <div class="mt-3 overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm">
            <div class="flex items-center justify-between gap-4 px-3 py-2">
              <div>
                <h3 class="text-xs font-black text-slate-900">Our Location</h3>
                <p class="text-[11px] text-slate-500">Bole, Addis Ababa - Ethiopia</p>
              </div>
              <span class="text-xs font-semibold text-emerald-700">CombolojoSPORT</span>
            </div>
            <div class="h-[150px] overflow-hidden">
              <iframe
                title="CombolojoSPORT office location in Bole, Addis Ababa"
                src="https://maps.google.com/maps?q=Bole%20Medhanialem%20Addis%20Ababa&t=&z=14&ie=UTF8&iwloc=&output=embed"
                class="h-full w-full border-0"
                loading="lazy"
                allowfullscreen
              />
            </div>
          </div>
        </section>

        <section class="rounded-2xl border border-slate-200 bg-white p-4 shadow-sm sm:p-5">
          <p class="text-xs font-black uppercase tracking-[0.16em] text-emerald-700">
            Send a message
          </p>
          <h2 class="mt-1 text-2xl font-black tracking-tight text-slate-900">
            Drop Us a Message
          </h2>
          <p class="mt-1 text-sm text-slate-600">
            Fill out the form below and we’ll get back to you as soon as possible.
          </p>

          <transition name="fade">
            <div
              v-if="showSuccessMessage"
              role="status"
              aria-live="polite"
              class="mt-4 flex items-center gap-2 rounded-xl border border-emerald-200 bg-emerald-50 p-3 text-xs font-bold text-emerald-800"
            >
              <span>✅</span>
              Your message has been sent successfully! We will get back to you shortly.
            </div>
          </transition>

          <transition name="fade">
            <div
              v-if="errorMessage"
              role="alert"
              class="mt-4 flex items-center gap-2 rounded-xl border border-rose-200 bg-rose-50 p-3 text-xs font-bold text-rose-700"
            >
              <span>⚠️</span>
              {{ errorMessage }}
            </div>
          </transition>

          <form
            class="mt-4 grid grid-cols-1 gap-3 text-xs font-semibold sm:grid-cols-2"
            @submit.prevent="handleSubmit"
          >
            <div>
              <label for="contact-name" class="mb-1.5 block text-slate-700">
                Your Name <span class="text-rose-500">*</span>
              </label>
              <input
                id="contact-name"
                v-model="formData.fullName"
                type="text"
                autocomplete="name"
                placeholder="Enter your full name"
                required
                class="w-full rounded-xl border border-slate-200 bg-white px-3.5 py-3 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-emerald-500 focus:ring-4 focus:ring-emerald-100"
              />
            </div>

            <div>
              <label for="contact-info" class="mb-1.5 block text-slate-700">
                Email / Phone <span class="text-rose-500">*</span>
              </label>
              <input
                id="contact-info"
                v-model="formData.contactInfo"
                type="text"
                autocomplete="email"
                placeholder="09... or name@example.com"
                required
                class="w-full rounded-xl border border-slate-200 bg-white px-3.5 py-3 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-emerald-500 focus:ring-4 focus:ring-emerald-100"
              />
            </div>

            <div class="sm:col-span-2">
              <label for="contact-subject" class="mb-1.5 block text-slate-700">Subject</label>
              <input
                id="contact-subject"
                v-model="formData.subject"
                type="text"
                placeholder="e.g. Venue Booking Inquiry"
                class="w-full rounded-xl border border-slate-200 bg-white px-3.5 py-3 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-emerald-500 focus:ring-4 focus:ring-emerald-100"
              />
            </div>

            <div class="sm:col-span-2">
              <label for="contact-message" class="mb-1.5 block text-slate-700">
                Your Message <span class="text-rose-500">*</span>
              </label>
              <textarea
                id="contact-message"
                v-model="formData.message"
                rows="4"
                placeholder="Type your message here..."
                required
                class="w-full resize-y rounded-xl border border-slate-200 bg-white px-3.5 py-3 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-emerald-500 focus:ring-4 focus:ring-emerald-100"
              />
            </div>

            <button
              type="submit"
              :disabled="isSubmitting"
              class="flex w-full items-center justify-center gap-2 rounded-full bg-emerald-700 py-3.5 text-sm font-bold text-white shadow-lg shadow-emerald-700/15 transition hover:bg-emerald-800 disabled:cursor-not-allowed disabled:opacity-50 sm:col-span-2"
            >
              <span
                v-if="isSubmitting"
                class="h-4 w-4 animate-spin rounded-full border-2 border-white/30 border-t-white"
              />
              <span>{{ isSubmitting ? 'Sending...' : '➤ Send Message' }}</span>
            </button>
          </form>
        </section>
      </div>

      <section class="mx-auto mt-8 max-w-3xl space-y-4 pb-2">
        <div class="text-center">
          <h3 class="text-2xl font-black text-slate-900">
            Frequently Asked Questions
          </h3>
          <p class="mt-1 text-sm text-slate-600">
            Find quick answers to common questions about our service.
          </p>
        </div>

        <div class="space-y-2.5">
          <div
            v-for="(faq, idx) in faqs"
            :key="idx"
            class="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm transition"
          >
            <button
              type="button"
              :aria-expanded="faq.isOpen"
              class="flex w-full items-center justify-between gap-4 p-4 text-left text-sm font-bold text-slate-800 transition hover:bg-emerald-50"
              @click="toggleFaq(idx)"
            >
              <span>{{ faq.question }}</span>
              <span
                class="text-emerald-700 transition-transform duration-200"
                :class="{ 'rotate-180': faq.isOpen }"
                aria-hidden="true"
              >
                ▼
              </span>
            </button>
            <transition name="accordion">
              <div
                v-if="faq.isOpen"
                class="border-t border-slate-100 p-4 text-sm leading-relaxed text-slate-600"
              >
                {{ faq.answer }}
              </div>
            </transition>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.accordion-enter-active,
.accordion-leave-active {
  transition: all 0.2s ease-out;
  max-height: 200px;
}

.accordion-enter-from,
.accordion-leave-to {
  opacity: 0;
  max-height: 0;
}
</style>