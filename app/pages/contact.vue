
<script setup lang="ts">
import { ref } from 'vue'

useSeoMeta({
  title: 'Contact Us | ComboLojoSPORT',
  description: 'Contact ComboLojoSPORT for venue booking support, questions and feedback.'
})

const form = ref({
  fullName: '',
  email: '',
  subject: '',
  message: ''
})

const attachment = ref<File | null>(null)
const isSubmitting = ref(false)
const successMessage = ref('')
const errorMessage = ref('')

const subjects = [
  'General Inquiry',
  'Venue Booking Support',
  'Technical Support',
  'Partnership',
  'Feedback',
  'Other'
]

function handleFile(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]

  attachment.value = null
  errorMessage.value = ''

  if (!file) return

  if (file.size > 5 * 1024 * 1024) {
    errorMessage.value = 'File size must be less than 5 MB.'
    target.value = ''
    return
  }

  attachment.value = file
}

async function sendMessage() {
  successMessage.value = ''
  errorMessage.value = ''

  if (!form.value.fullName.trim() ||
      !form.value.email.trim() ||
      !form.value.subject ||
      !form.value.message.trim()) {
    errorMessage.value = 'Please complete all required fields.'
    return
  }

  isSubmitting.value = true

  try {
    const data = new FormData()

    data.append('fullName', form.value.fullName)
    data.append('email', form.value.email)
    data.append('subject', form.value.subject)
    data.append('message', form.value.message)

    if (attachment.value) {
      data.append('attachment', attachment.value)
    }

    await $fetch('/api/contact', {
      method: 'POST',
      body: data
    })

    successMessage.value = 'Your message has been submitted successfully. We will contact you soon.'

    form.value = {
      fullName: '',
      email: '',
      subject: '',
      message: ''
    }

    attachment.value = null

    const fileInput = document.querySelector<HTMLInputElement>('#attachment')
    if (fileInput) fileInput.value = ''

  } catch (error: any) {
    errorMessage.value =
      error?.data?.message ||
      'Unable to send your message. Please try again later.'
  } finally {
    isSubmitting.value = false
  }
}

const socialLinks = [
  { name: 'Facebook', icon: 'f', url: 'https://facebook.com/' },
  { name: 'X', icon: '𝕏', url: 'https://x.com/' },
  { name: 'YouTube', icon: '▶', url: 'https://youtube.com/' },
  { name: 'Telegram', icon: '➤', url: 'https://t.me/' },
  { name: 'LinkedIn', icon: 'in', url: 'https://linkedin.com/' }
]
</script>

<template>
  <main class="contact-page">

    <!-- HERO -->
    <section class="contact-hero">
      <div class="hero-overlay"></div>

      <div class="hero-content">
        <div class="hero-badge">
          <span class="headset-icon">♬</span>
          Get in Touch
        </div>

        <h1>Contact <span>Us</span></h1>

        <p>
          We're here to help! Reach out to us for any questions,
          support or feedback about ComboLojoSPORT.
        </p>
      </div>

      <div class="hero-decoration decoration-one">⚽</div>
      <div class="hero-decoration decoration-two">🏀</div>
    </section>

    <!-- CONTACT INFORMATION -->
    <section class="contact-info">

      <a href="tel:+251912345678" class="info-card">
        <div class="info-icon">☎</div>
        <div>
          <h3>+251 912 345678</h3>
          <p>Mon – Fri: 8AM – 6PM</p>
        </div>
      </a>

      <a href="mailto:info@combolojosport.com" class="info-card">
        <div class="info-icon">✉</div>
        <div>
          <h3>info@combolojosport.com</h3>
          <p>We reply within 24 hours</p>
        </div>
      </a>

      <a
        href="https://www.google.com/maps/search/?api=1&query=Bole+Addis+Ababa+Ethiopia"
        target="_blank"
        rel="noopener noreferrer"
        class="info-card"
      >
        <div class="info-icon">⌖</div>
        <div>
          <h3>Addis Ababa, Ethiopia</h3>
          <p>Bole Subcity, Woreda 01</p>
        </div>
      </a>

    </section>

    <!-- MAIN CONTENT -->
    <section class="contact-main">

      <!-- CONTACT FORM -->
      <div class="content-card message-card">

        <div class="section-heading">
          <div class="heading-icon">➤</div>
          <div>
            <h2>Send Us a Message</h2>
            <p>Fill out the form below and we'll get back to you soon.</p>
          </div>
        </div>

        <form @submit.prevent="sendMessage">

          <div class="form-grid">

            <div class="form-group">
              <label for="fullName">Full Name <span>*</span></label>
              <input
                id="fullName"
                v-model="form.fullName"
                type="text"
                placeholder="Your full name"
                autocomplete="name"
                required
              />
            </div>

            <div class="form-group">
              <label for="email">Email Address <span>*</span></label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                placeholder="you@example.com"
                autocomplete="email"
                required
              />
            </div>

            <div class="form-group">
              <label for="subject">Subject <span>*</span></label>
              <select
                id="subject"
                v-model="form.subject"
                required
              >
                <option value="" disabled>Select a subject</option>
                <option
                  v-for="subject in subjects"
                  :key="subject"
                  :value="subject"
                >
                  {{ subject }}
                </option>
              </select>
            </div>

            <div class="form-group message-group">
              <label for="message">Message <span>*</span></label>
              <textarea
                id="message"
                v-model="form.message"
                placeholder="Type your message..."
                rows="5"
                required
              ></textarea>
            </div>

            <div class="form-group attachment-group">
              <label for="attachment" class="upload-box">
                <span class="upload-icon">📎</span>
                <span>
                  <strong>Attach File (Optional)</strong>
                  <small>
                    {{ attachment ? attachment.name : 'Choose a file · Maximum 5 MB' }}
                  </small>
                </span>
              </label>

              <input
                id="attachment"
                type="file"
                class="file-input"
                accept=".pdf,.png,.jpg,.jpeg,.doc,.docx"
                @change="handleFile"
              />
            </div>

          </div>

          <div
            v-if="errorMessage"
            class="alert error-alert"
            role="alert"
          >
            {{ errorMessage }}
          </div>

          <div
            v-if="successMessage"
            class="alert success-alert"
            role="status"
          >
            ✓ {{ successMessage }}
          </div>

          <button
            type="submit"
            class="send-button"
            :disabled="isSubmitting"
          >
            <span>{{ isSubmitting ? 'Sending...' : '➤ Send Message' }}</span>
          </button>

          <p class="privacy-note">
            Your information is private and will only be used to respond to your inquiry.
          </p>

        </form>
      </div>

      <!-- RIGHT COLUMN -->
      <div class="right-column">

        <!-- LOCATION -->
        <div class="content-card location-card">

          <div class="section-heading">
            <div class="heading-icon">⌖</div>
            <div>
              <h2>Our Location</h2>
              <p>Visit our office or find us on the map.</p>
            </div>
          </div>

          <div class="map-container">
            <iframe
              title="ComboLojoSPORT office location"
              src="https://www.openstreetmap.org/export/embed.html?bbox=38.75%2C8.95%2C38.82%2C9.02&layer=mapnik&marker=8.99%2C38.78"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>

          <div class="office-address">
            <div class="office-icon">▦</div>
            <div>
              <h4>ComboLojoSPORT Head Office</h4>
              <p>Bole Subcity, Addis Ababa, Ethiopia</p>
            </div>
          </div>

          <a
            class="direction-link"
            href="https://www.google.com/maps/search/?api=1&query=Bole+Addis+Ababa+Ethiopia"
            target="_blank"
            rel="noopener noreferrer"
          >
            Get Directions →
          </a>

        </div>

        <!-- SOCIAL MEDIA -->
        <div class="content-card social-card">

          <div class="section-heading">
            <div class="heading-icon">◎</div>
            <div>
              <h2>Follow Us</h2>
              <p>Stay connected with us on social media.</p>
            </div>
          </div>

          <div class="social-links">
            <a
              v-for="social in socialLinks"
              :key="social.name"
              :href="social.url"
              :aria-label="social.name"
              :title="social.name"
              target="_blank"
              rel="noopener noreferrer"
            >
              {{ social.icon }}
            </a>
          </div>

        </div>

      </div>
    </section>

    <!-- BOTTOM SUPPORT SECTION -->
    <section class="support-banner">
      <div class="support-icon">🏆</div>
      <div>
        <h2>Need Help With Your Next Game?</h2>
        <p>Our support team is ready to help you enjoy every moment.</p>
      </div>
      <NuxtLink to="/venues" class="support-button">
        Explore Venues →
      </NuxtLink>
    </section>

  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background: #f3faf6;
  color: #103c2b;
}

.contact-page {
  width: 100%;
  overflow: hidden;
  background: #f3faf6;
}

/* HERO */

.contact-hero {
  min-height: 315px;
  position: relative;
  display: flex;
  align-items: center;
  padding: 45px 5.5%;
  overflow: hidden;
  isolation: isolate;
  color: white;
  background:
    linear-gradient(90deg, rgba(0,61,38,.96), rgba(0,91,49,.82) 52%, rgba(0,80,37,.25)),
    url('https://images.unsplash.com/photo-1461896836934-ffe607ba8211?auto=format&fit=crop&w=2000&q=85')
    center 48% / cover no-repeat;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  z-index: -1;
  background: linear-gradient(120deg, rgba(0,68,39,.5), transparent 80%);
}

.hero-content {
  max-width: 720px;
  position: relative;
  z-index: 2;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 10px 19px;
  border: 1px solid #9aff38;
  background: rgba(0,115,48,.45);
  border-radius: 50px;
  font-weight: 700;
  margin-bottom: 14px;
}

.headset-icon {
  font-size: 24px;
  color: #baff37;
}

.contact-hero h1 {
  font-size: clamp(55px, 7vw, 88px);
  font-weight: 900;
  letter-spacing: -4px;
  margin: 0;
  line-height: 1.05;
}

.contact-hero h1 span {
  color: #baff2b;
}

.contact-hero p {
  max-width: 590px;
  color: #edf9f1;
  font-size: 19px;
  font-weight: 600;
  line-height: 1.6;
}

.hero-decoration {
  position: absolute;
  font-size: 130px;
  right: 10%;
  opacity: .25;
  filter: drop-shadow(0 10px 15px rgba(0,0,0,.3));
}

.decoration-one {
  top: 15px;
  right: 25%;
}

.decoration-two {
  bottom: 10px;
  right: 8%;
}

/* CONTACT INFO */

.contact-info {
  width: 92%;
  max-width: 1450px;
  margin: -28px auto 24px;
  position: relative;
  z-index: 3;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}

.info-card {
  display: flex;
  align-items: center;
  gap: 17px;
  padding: 22px 26px;
  min-height: 90px;
  text-decoration: none;
  color: #123c2c;
  border: 1px solid #e5eee8;
  border-radius: 18px;
  background: #fff;
  box-shadow: 0 7px 22px rgba(0,65,35,.08);
  transition: .25s;
}

.info-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 25px rgba(0,65,35,.13);
}

.info-icon {
  width: 55px;
  height: 55px;
  min-width: 55px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: #e5f8eb;
  color: #07843d;
  font-size: 30px;
  font-weight: 800;
}

.info-card h3 {
  font-size: 16px;
  margin: 0 0 7px;
  font-weight: 800;
}

.info-card p {
  color: #708178;
  font-size: 13px;
  margin: 0;
}

/* MAIN LAYOUT */

.contact-main {
  width: 94%;
  max-width: 1500px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1.06fr .94fr;
  gap: 22px;
  align-items: stretch;
}

.content-card {
  background: white;
  border: 1px solid #e5eee8;
  border-radius: 22px;
  padding: 25px;
  box-shadow: 0 7px 25px rgba(0,65,35,.06);
}

.message-card {
  padding: 28px;
}

.section-heading {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 25px;
}

.heading-icon {
  width: 48px;
  height: 48px;
  min-width: 48px;
  display: grid;
  place-items: center;
  background: #e6f8eb;
  color: #078a3d;
  border-radius: 13px;
  font-size: 27px;
  font-weight: 900;
}

.section-heading h2 {
  margin: 0 0 6px;
  color: #12452f;
  font-size: 22px;
  font-weight: 850;
}

.section-heading p {
  color: #718078;
  margin: 0;
  font-size: 13px;
  line-height: 1.5;
}

/* FORM */

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 9px;
  min-width: 0;
}

.form-group label {
  font-size: 14px;
  font-weight: 750;
  color: #203c32;
}

.form-group label span {
  color: #e33b3b;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid #dce7df;
  background: #fff;
  border-radius: 12px;
  color: #173c2e;
  font-family: inherit;
  font-size: 14px;
  outline: none;
  transition: .2s;
}

.form-group input,
.form-group select {
  height: 49px;
}

.form-group textarea {
  resize: vertical;
  min-height: 132px;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  border-color: #079144;
  box-shadow: 0 0 0 3px rgba(7,145,68,.1);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: #9aa69f;
}

.message-group {
  grid-column: 2;
  grid-row: 2 / span 2;
}

.attachment-group {
  grid-column: 1;
}

.upload-box {
  border: 1px solid #dce7df;
  min-height: 70px;
  border-radius: 13px;
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 12px;
  cursor: pointer;
  transition: .2s;
  overflow: hidden;
}

.upload-box:hover {
  background: #f2fbf4;
  border-color: #078b3b;
}

.upload-icon {
  color: #078b3b;
  font-size: 27px;
}

.upload-box strong,
.upload-box small {
  display: block;
}

.upload-box strong {
  font-size: 13px;
}

.upload-box small {
  font-size: 11px;
  color: #718078;
  margin-top: 5px;
  overflow-wrap: anywhere;
}

.file-input {
  display: none;
}

/* BUTTONS AND MESSAGES */

.send-button {
  width: 100%;
  min-height: 57px;
  border: 0;
  border-radius: 13px;
  margin-top: 22px;
  background: linear-gradient(100deg, #087d38, #079b48);
  color: white;
  font-size: 17px;
  font-family: inherit;
  font-weight: 800;
  cursor: pointer;
  transition: .25s;
}

.send-button:hover:not(:disabled) {
  background: #056c30;
  transform: translateY(-2px);
  box-shadow: 0 8px 18px rgba(0,100,45,.2);
}

.send-button:disabled {
  opacity: .65;
  cursor: not-allowed;
}

.privacy-note {
  color: #8a9991;
  font-size: 11px;
  text-align: center;
  margin: 12px 0 0;
}

.alert {
  margin-top: 16px;
  padding: 13px;
  border-radius: 10px;
  font-size: 13px;
  line-height: 1.5;
}

.error-alert {
  color: #a32929;
  background: #fff0f0;
  border: 1px solid #ffd2d2;
}

.success-alert {
  color: #126b38;
  background: #e9f9ee;
  border: 1px solid #c9efd4;
}

/* RIGHT COLUMN */

.right-column {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.location-card {
  flex: 1;
}

.map-container {
  width: 100%;
  height: 230px;
  overflow: hidden;
  border-radius: 14px;
  background: #e6eee7;
}

.map-container iframe {
  width: 100%;
  height: 100%;
  border: 0;
}

.office-address {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 15px;
  margin-top: 12px;
  background: #eaf8ee;
  border-radius: 12px;
}

.office-icon {
  color: #078a3d;
  font-size: 29px;
}

.office-address h4 {
  font-size: 14px;
  margin: 0 0 5px;
}

.office-address p {
  font-size: 12px;
  color: #63786c;
  margin: 0;
}

.direction-link {
  display: inline-block;
  margin-top: 13px;
  color: #078a3d;
  font-size: 13px;
  font-weight: 800;
  text-decoration: none;
}

.direction-link:hover {
  text-decoration: underline;
}

/* SOCIAL MEDIA */

.social-card {
  padding-bottom: 26px;
}

.social-card .section-heading {
  margin-bottom: 18px;
}

.social-links {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  padding-left: 63px;
}

.social-links a {
  width: 43px;
  height: 43px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #078a3d;
  color: white;
  font-weight: 800;
  font-size: 17px;
  text-decoration: none;
  transition: .2s;
}

.social-links a:hover {
  transform: translateY(-4px);
  background: #b6ef33;
  color: #064d29;
}

/* SUPPORT BANNER */

.support-banner {
  max-width: 1400px;
  width: 92%;
  margin: 55px auto;
  padding: 30px 35px;
  display: flex;
  align-items: center;
  gap: 20px;
  background: linear-gradient(110deg, #e2f8e9, #f6fff7);
  border: 1px solid #d7efde;
  border-radius: 22px;
}

.support-icon {
  width: 60px;
  height: 60px;
  display: grid;
  place-items: center;
  background: white;
  border-radius: 50%;
  font-size: 30px;
}

.support-banner h2 {
  font-size: 21px;
  margin: 0 0 7px;
}

.support-banner p {
  font-size: 13px;
  color: #6c8174;
  margin: 0;
}

.support-button {
  margin-left: auto;
  text-decoration: none;
  background: #078a3d;
  color: white;
  padding: 15px 22px;
  border-radius: 11px;
  font-size: 14px;
  font-weight: 800;
  white-space: nowrap;
  transition: .2s;
}

.support-button:hover {
  background: #05672e;
}

/* RESPONSIVE */

@media (max-width: 1000px) {
  .contact-main {
    grid-template-columns: 1fr;
  }

  .contact-info {
    gap: 10px;
  }

  .info-card {
    padding: 16px;
  }

  .info-card h3 {
    font-size: 13px;
  }
}

@media (max-width: 650px) {
  .contact-hero {
    min-height: 270px;
    padding: 40px 6%;
    background-position: center;
  }

  .contact-hero h1 {
    font-size: 55px;
    letter-spacing: -2px;
  }

  .contact-hero p {
    font-size: 15px;
  }

  .hero-decoration {
    opacity: .12;
  }

  .contact-info {
    grid-template-columns: 1fr;
    width: 90%;
    margin-top: -15px;
  }

  .info-card {
    min-height: 76px;
  }

  .contact-main {
    width: 90%;
  }

  .content-card,
  .message-card {
    padding: 20px;
  }

  .section-heading h2 {
    font-size: 18px;
  }

  .form-grid {
    grid-template-columns: 1fr;
    gap: 17px;
  }

  .message-group {
    grid-column: 1;
    grid-row: auto;
  }

  .attachment-group {
    grid-column: 1;
  }

  .map-container {
    height: 210px;
  }

  .social-links {
    padding-left: 0;
  }

  .support-banner {
    flex-wrap: wrap;
    padding: 23px;
  }

  .support-banner h2 {
    font-size: 18px;
  }

  .support-button {
    margin-left: 0;
    width: 100%;
    text-align: center;
  }
}
</style>
