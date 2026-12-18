
<script setup lang="ts">
useSeoMeta({
  title: 'Download App | ComboLojoSPORT',
  description: 'Download the ComboLojoSPORT mobile app and book sports venues, join games and manage your sports activities.'
})

// Replace these with your actual published application links.
const androidDownloadUrl = '/downloads/combolojosport.apk'
const iosDownloadUrl = 'https://apps.apple.com/'

const navLinks = [
  { label: 'Home', to: '/' },
  { label: 'Venues', to: '/venues' },
  { label: 'About', to: '/about' },
  { label: 'Blogs', to: '/blogs' },
  { label: 'Just Play', to: '/just-play' },
  { label: 'Contact', to: '/contact' }
]

const features = [
  { icon: '▦', title: 'Book', description: 'Venues Easily' },
  { icon: '🏆', title: 'Join Games', description: 'Find Your Team' },
  { icon: '▶', title: 'Track Your', description: 'Activity' },
  { icon: '♧', title: 'Get Updates', description: 'Stay Connected' }
]

const statistics = [
  { icon: '♟', value: '50K+', label: 'Active Users' },
  { icon: '🏟', value: '1K+', label: 'Sports Venues' },
  { icon: '🏆', value: '10K+', label: 'Games Played' },
  { icon: '★', value: '4.8/5', label: 'User Rating' }
]

const sports = [
  { icon: '⚽', name: 'Football' },
  { icon: '🏀', name: 'Basketball' },
  { icon: '🏐', name: 'Volleyball' },
  { icon: '🎾', name: 'Tennis' }
]
</script>

<template>
  <main class="download-page">

    <!-- NAVIGATION -->
    <header class="site-header">
      <NuxtLink to="/" class="brand">
        <div class="brand-logo">🏆</div>
        <div class="brand-text">
          <h2>COMBOLOJO <span>SPORT</span></h2>
          <small>VENUE BOOKING</small>
        </div>
      </NuxtLink>

      <nav class="desktop-nav">
        <NuxtLink
          v-for="link in navLinks"
          :key="link.label"
          :to="link.to"
          class="nav-link"
        >
          {{ link.label }}
        </NuxtLink>
      </nav>

      <div class="header-actions">
        <NuxtLink to="/venues/create" class="add-venue">
          <span>＋</span> Add Venue
        </NuxtLink>

        <NuxtLink to="/login" class="sign-in">
          Sign In
        </NuxtLink>

        <NuxtLink to="/register" class="register">
          Register
        </NuxtLink>
      </div>
    </header>

    <!-- HERO SECTION -->
    <section class="hero">

      <div class="hero-background"></div>

      <div class="hero-content">

        <div class="app-label">
          <span class="phone-icon">▣</span>
          Official Mobile App
        </div>

        <h1>
          Your Sports<br />
          Experience<br />
          <span>Starts in the App</span>
        </h1>

        <p class="hero-description">
          Download the ComboLojoSPORT mobile app to book sports venues,
          choose available time slots, join games and manage your sports
          activities from your phone.
        </p>

        <!-- FEATURES -->
        <div class="features">
          <div
            v-for="feature in features"
            :key="feature.title"
            class="feature"
          >
            <div class="feature-icon">{{ feature.icon }}</div>
            <strong>{{ feature.title }}</strong>
            <span>{{ feature.description }}</span>
          </div>
        </div>

        <!-- DOWNLOAD BUTTONS -->
        <div class="download-buttons">
          <a
            :href="androidDownloadUrl"
            class="download-btn android-btn"
            download
          >
            <span class="download-icon">⬇</span>
            <span>Download for Android</span>
            <span class="arrow">›</span>
          </a>

          <a
            :href="iosDownloadUrl"
            class="download-btn ios-btn"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span class="apple-icon">●</span>
            <span>Download for iPhone</span>
            <span class="arrow">›</span>
          </a>
        </div>

        <p class="download-note">
          Free to download · Easy to use · Play anywhere
        </p>
      </div>

      <!-- PHONE MOCKUP -->
      <div class="phone-area">

        <div class="decorative-ball ball-one">⚽</div>
        <div class="decorative-ball ball-two">🏀</div>
        <div class="decorative-crown">♛</div>

        <div class="phone-frame">
          <div class="phone-notch"></div>

          <div class="phone-screen">

            <div class="phone-status">
              <span>9:41</span>
              <span>● ● ▰</span>
            </div>

            <div class="phone-header">
              <div class="mini-logo">🏆</div>
              <strong>COMBOLOJO <span>SPORT</span></strong>
              <span class="menu-icon">☰</span>
            </div>

            <div class="phone-heading">
              <h3>Find Your Next Game</h3>
              <div class="phone-search">⌕ Search venues...</div>
            </div>

            <div class="venue-preview">
              <div class="stadium-placeholder">
                <span>🏟️</span>
                <div>SPORTS VENUE</div>
              </div>
              <div class="venue-caption">
                <strong>Nearby Venues</strong>
                <span>➜</span>
              </div>
            </div>

            <div class="popular-sports">
              <h4>Popular Sports</h4>

              <div class="sports-grid">
                <div
                  v-for="sport in sports"
                  :key="sport.name"
                  class="sport-item"
                >
                  <div>{{ sport.icon }}</div>
                  <small>{{ sport.name }}</small>
                </div>
              </div>
            </div>

            <div class="upcoming">
              <div class="upcoming-title">
                <h4>Upcoming Games</h4>
                <span>See All →</span>
              </div>

              <div class="game-card">
                <div class="team-icon">🔴</div>
                <div class="game-info">
                  <strong>Arsenal vs Chelsea</strong>
                  <small>Dec 20, 2026 · 4:00 PM</small>
                </div>
                <div class="team-icon">🔵</div>
              </div>
            </div>

            <div class="phone-bottom">
              <span>⌂</span>
              <span>⚽</span>
              <span>♡</span>
              <span>♙</span>
            </div>

          </div>
        </div>
      </div>

    </section>

    <!-- STATISTICS -->
    <section class="statistics">
      <div
        v-for="stat in statistics"
        :key="stat.label"
        class="stat-item"
      >
        <div class="stat-icon">{{ stat.icon }}</div>
        <div>
          <h3>{{ stat.value }}</h3>
          <p>{{ stat.label }}</p>
        </div>
      </div>

      <div class="stat-slogan">
        Play More. Live Better.
      </div>
    </section>

    <!-- BOTTOM CTA -->
    <section class="bottom-cta">
      <div>
        <span class="cta-label">YOUR GAME. YOUR VENUE. YOUR APP.</span>
        <h2>Ready to Play More?</h2>
        <p>
          Get the ComboLojoSPORT app and enjoy a better sports experience.
        </p>
      </div>

      <NuxtLink to="/venues" class="explore-btn">
        Explore Venues →
      </NuxtLink>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <div class="footer-brand">
        COMBOLOJO <span>SPORT</span>
        <small>Venue Booking Platform</small>
      </div>

      <p>© 2026 ComboLojoSPORT. All rights reserved.</p>

      <div class="footer-links">
        <NuxtLink to="/privacy-policy">Privacy</NuxtLink>
        <NuxtLink to="/terms">Terms</NuxtLink>
        <NuxtLink to="/contact">Contact</NuxtLink>
      </div>
    </footer>

  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Pacifico&display=swap');

:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  font-family: 'Inter', sans-serif;
  color: #102b22;
}

.download-page {
  width: 100%;
  overflow: hidden;
  background: #f7fbf8;
}

/* HEADER */

.site-header {
  height: 98px;
  padding: 0 3%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 25px;
  background: #fff;
  position: relative;
  z-index: 10;
  box-shadow: 0 3px 15px rgba(0,0,0,.05);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: #092b20;
  flex-shrink: 0;
}

.brand-logo {
  font-size: 42px;
}

.brand-text h2 {
  font-size: 27px;
  font-weight: 900;
  margin: 0;
  letter-spacing: -1px;
}

.brand-text h2 span,
.footer-brand span {
  color: #0b9b46;
}

.brand-text small {
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 3px;
  color: #6c7b79;
}

.desktop-nav {
  display: flex;
  align-items: center;
  gap: 30px;
}

.nav-link {
  color: #243a34;
  font-weight: 650;
  text-decoration: none;
  padding: 12px 0;
  transition: .2s;
}

.nav-link:hover,
.nav-link.router-link-active {
  color: #087b36;
}

.header-actions {
  display: flex;
  gap: 10px;
  align-items: center;
}

.add-venue,
.register,
.sign-in {
  text-decoration: none;
  padding: 15px 19px;
  border-radius: 14px;
  font-weight: 700;
  white-space: nowrap;
}

.add-venue,
.register {
  background: #078b3b;
  color: white;
}

.add-venue:hover,
.register:hover {
  background: #056b30;
}

.sign-in {
  color: #123b2d;
  border: 1px solid #d5e1db;
  background: #fff;
}

/* HERO */

.hero {
  min-height: 745px;
  padding: 55px 3.2% 70px;
  position: relative;
  display: grid;
  grid-template-columns: 1.15fr .85fr;
  align-items: center;
  gap: 20px;
  color: white;
  isolation: isolate;
  background:
    radial-gradient(ellipse at 80% 20%, rgba(72,255,42,.45), transparent 35%),
    radial-gradient(ellipse at 60% 80%, rgba(26,190,63,.4), transparent 40%),
    linear-gradient(110deg, #004a30 0%, #00613b 52%, #008a36 100%);
}

.hero-background {
  position: absolute;
  inset: 0;
  z-index: -1;
  opacity: .4;
  background:
    repeating-linear-gradient(
      90deg,
      transparent 0,
      transparent 170px,
      rgba(255,255,255,.07) 171px,
      transparent 173px
    ),
    radial-gradient(ellipse at 85% 10%, #b6ff72 0%, transparent 22%);
}

.hero-content {
  max-width: 800px;
  z-index: 2;
}

.app-label {
  display: inline-flex;
  align-items: center;
  gap: 15px;
  border: 2px solid rgba(100,255,80,.55);
  background: rgba(0,40,28,.35);
  padding: 12px 23px;
  border-radius: 50px;
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 22px;
}

.phone-icon {
  font-size: 28px;
  color: #c1ff3b;
}

.hero h1 {
  font-size: clamp(48px, 5.5vw, 88px);
  line-height: .99;
  letter-spacing: -4px;
  font-weight: 900;
  margin: 0 0 22px;
}

.hero h1 span {
  color: #b7ff29;
}

.hero-description {
  max-width: 720px;
  color: #e2f5e9;
  font-size: 19px;
  line-height: 1.65;
  font-weight: 500;
}

/* FEATURES */

.features {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  max-width: 700px;
  margin: 28px 0 34px;
}

.feature {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 5px;
  padding: 5px;
  font-size: 14px;
}

.feature-icon {
  width: 60px;
  height: 60px;
  border: 2px solid rgba(155,255,93,.65);
  background: rgba(0,100,50,.65);
  color: #c3ff50;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 27px;
  margin-bottom: 7px;
}

.feature strong {
  font-size: 15px;
}

.feature span {
  color: #d6f1df;
  font-size: 13px;
}

/* DOWNLOAD BUTTONS */

.download-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 25px;
}

.download-btn {
  min-height: 72px;
  padding: 15px 25px;
  min-width: 300px;
  border-radius: 19px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  text-decoration: none;
  font-size: 18px;
  font-weight: 850;
  transition: .25s;
}

.android-btn {
  color: #092e16;
  background: #b8ff27;
}

.android-btn:hover {
  background: #d0ff70;
  transform: translateY(-4px);
  box-shadow: 0 10px 25px rgba(0,0,0,.2);
}

.ios-btn {
  color: #fff;
  border: 2px solid white;
  background: rgba(255,255,255,.1);
}

.ios-btn:hover {
  background: white;
  color: #06452d;
  transform: translateY(-4px);
}

.download-icon,
.apple-icon {
  font-size: 28px;
}

.arrow {
  font-size: 32px;
}

.download-note {
  color: #c5e9d0;
  font-size: 12px;
  margin-top: 15px;
}

/* PHONE MOCKUP */

.phone-area {
  min-height: 590px;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}

.phone-frame {
  position: relative;
  width: 310px;
  height: 590px;
  background: #080d0b;
  border: 8px solid #101715;
  border-radius: 48px;
  padding: 8px;
  box-shadow:
    0 30px 60px rgba(0,0,0,.4),
    inset 0 0 0 2px #45534d;
  transform: rotate(-5deg);
  z-index: 2;
}

.phone-notch {
  position: absolute;
  width: 115px;
  height: 24px;
  top: 7px;
  left: 50%;
  transform: translateX(-50%);
  border-radius: 0 0 16px 16px;
  background: #080d0b;
  z-index: 5;
}

.phone-screen {
  height: 100%;
  overflow: hidden;
  border-radius: 35px;
  color: #11251d;
  background: #f5f8f5;
}

.phone-status {
  background: #006b34;
  color: white;
  display: flex;
  justify-content: space-between;
  padding: 12px 15px 7px;
  font-size: 10px;
}

.phone-header {
  background: #006b34;
  color: white;
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 12px;
  font-size: 11px;
}

.phone-header span {
  color: #c1ff31;
}

.mini-logo {
  font-size: 21px;
}

.menu-icon {
  margin-left: auto;
  font-size: 18px;
}

.phone-heading {
  padding: 13px;
  background: #006b34;
  color: white;
}

.phone-heading h3 {
  font-size: 23px;
  line-height: 1.1;
  margin: 0 0 12px;
}

.phone-search {
  background: white;
  color: #718078;
  border-radius: 12px;
  padding: 12px;
  font-size: 12px;
}

.venue-preview {
  margin: 12px;
  border-radius: 13px;
  overflow: hidden;
  background: #d7e7d8;
}

.stadium-placeholder {
  height: 140px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 5px;
  background:
    linear-gradient(180deg, rgba(0,70,35,.1), rgba(0,70,35,.45)),
    linear-gradient(135deg, #80b979, #3a9952 45%, #b6d68b);
  color: white;
  font-weight: 800;
}

.stadium-placeholder span {
  font-size: 50px;
}

.venue-caption {
  padding: 10px;
  display: flex;
  justify-content: space-between;
  background: #e9f4e8;
  font-size: 12px;
}

.venue-caption span {
  background: #baff24;
  border-radius: 50%;
  width: 23px;
  height: 23px;
  text-align: center;
  padding-top: 3px;
}

.popular-sports {
  padding: 0 12px;
}

.popular-sports h4,
.upcoming h4 {
  font-size: 14px;
  margin: 8px 0;
}

.sports-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 5px;
}

.sport-item {
  text-align: center;
  background: white;
  padding: 9px 2px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,.06);
}

.sport-item div {
  font-size: 24px;
}

.sport-item small {
  font-size: 8px;
}

.upcoming {
  padding: 8px 12px;
}

.upcoming-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.upcoming-title span {
  color: #07853b;
  font-size: 10px;
}

.game-card {
  display: flex;
  align-items: center;
  gap: 6px;
  background: white;
  border-radius: 12px;
  padding: 10px 5px;
}

.team-icon {
  font-size: 20px;
}

.game-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
  font-size: 9px;
}

.game-info small {
  color: #69776e;
  font-size: 8px;
}

.phone-bottom {
  display: flex;
  justify-content: space-around;
  padding: 12px;
  background: white;
  color: #07853b;
  font-size: 17px;
}

.decorative-ball {
  position: absolute;
  font-size: 100px;
  opacity: .95;
  filter: drop-shadow(0 15px 12px rgba(0,0,0,.25));
}

.ball-one {
  right: -4%;
  top: 28%;
}

.ball-two {
  right: -12%;
  bottom: 13%;
  font-size: 125px;
}

.decorative-crown {
  position: absolute;
  top: 15%;
  right: 0;
  font-size: 85px;
  color: #ffd33f;
}

/* STATISTICS */

.statistics {
  min-height: 145px;
  padding: 25px 3.5%;
  display: grid;
  grid-template-columns: repeat(4, 1fr) 1.4fr;
  align-items: center;
  gap: 15px;
  background: #f7fbff;
  border-radius: 65px 65px 0 0;
  margin-top: -20px;
  position: relative;
  z-index: 3;
}

.stat-item {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  border-right: 1px solid #d4e1dc;
  min-height: 75px;
}

.stat-icon {
  color: #078b3b;
  font-size: 38px;
}

.stat-item h3 {
  font-size: 27px;
  font-weight: 900;
  margin: 0 0 5px;
}

.stat-item p {
  margin: 0;
  color: #344e44;
  font-weight: 600;
  font-size: 14px;
}

.stat-slogan {
  color: #078b3b;
  font-family: 'Pacifico', cursive;
  font-size: 26px;
  text-align: center;
  transform: rotate(-5deg);
}

/* CTA AND FOOTER */

.bottom-cta {
  margin: 55px auto;
  max-width: 1250px;
  padding: 45px;
  border-radius: 25px;
  background: linear-gradient(110deg, #e6f7e9, #f5fff2);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 25px;
}

.cta-label {
  color: #078b3b;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 2px;
}

.bottom-cta h2 {
  font-size: 32px;
  margin: 10px 0;
}

.bottom-cta p {
  color: #61756a;
}

.explore-btn {
  background: #078b3b;
  color: white;
  padding: 16px 25px;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 800;
  white-space: nowrap;
}

.footer {
  background: #062e20;
  color: white;
  padding: 35px 4%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
}

.footer-brand {
  font-size: 22px;
  font-weight: 900;
}

.footer-brand small {
  display: block;
  font-size: 11px;
  font-weight: 400;
  color: #c1d8ca;
  margin-top: 5px;
}

.footer p {
  color: #c1d8ca;
  font-size: 13px;
}

.footer-links {
  display: flex;
  gap: 20px;
}

.footer-links a {
  color: white;
  text-decoration: none;
  font-size: 13px;
}

/* RESPONSIVE */

@media (max-width: 1150px) {
  .desktop-nav {
    gap: 15px;
  }

  .brand-text h2 {
    font-size: 21px;
  }

  .header-actions {
    gap: 5px;
  }

  .add-venue,
  .register,
  .sign-in {
    padding: 12px;
    font-size: 13px;
  }

  .hero {
    grid-template-columns: 1fr .8fr;
  }

  .hero h1 {
    font-size: 58px;
  }

  .phone-frame {
    transform: scale(.85) rotate(-5deg);
  }
}

@media (max-width: 850px) {
  .site-header {
    height: auto;
    min-height: 80px;
    flex-wrap: wrap;
    padding: 15px 5%;
  }

  .desktop-nav {
    order: 3;
    width: 100%;
    overflow-x: auto;
    justify-content: center;
  }

  .header-actions {
    margin-left: auto;
  }

  .hero {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 55px 6%;
  }

  .hero-content {
    margin: auto;
  }

  .hero-description {
    margin-left: auto;
    margin-right: auto;
  }

  .features {
    margin-left: auto;
    margin-right: auto;
  }

  .download-buttons {
    justify-content: center;
  }

  .phone-area {
    min-height: 550px;
    margin-top: 15px;
  }

  .phone-frame {
    transform: rotate(-4deg) scale(.9);
  }

  .statistics {
    grid-template-columns: repeat(2, 1fr);
    border-radius: 35px 35px 0 0;
  }

  .stat-slogan {
    grid-column: 1 / -1;
  }
}

@media (max-width: 550px) {
  .brand-logo {
    font-size: 30px;
  }

  .brand-text h2 {
    font-size: 17px;
  }

  .brand-text small {
    font-size: 9px;
    letter-spacing: 2px;
  }

  .header-actions .add-venue {
    display: none;
  }

  .header-actions a {
    padding: 10px;
    font-size: 12px;
  }

  .desktop-nav {
    justify-content: flex-start;
    gap: 22px;
  }

  .nav-link {
    font-size: 13px;
  }

  .hero {
    padding: 40px 5% 55px;
  }

  .app-label {
    font-size: 14px;
  }

  .hero h1 {
    font-size: clamp(39px, 10vw, 55px);
    letter-spacing: -2px;
  }

  .hero-description {
    font-size: 15px;
  }

  .features {
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
  }

  .download-buttons {
    flex-direction: column;
  }

  .download-btn {
    width: 100%;
    min-width: unset;
    min-height: 60px;
    font-size: 15px;
  }

  .phone-area {
    min-height: 470px;
  }

  .phone-frame {
    transform: scale(.75) rotate(-4deg);
  }

  .decorative-ball {
    font-size: 65px;
    right: -5%;
  }

  .decorative-crown {
    font-size: 50px;
  }

  .statistics {
    padding: 30px 5%;
    gap: 15px;
  }

  .stat-item {
    justify-content: flex-start;
    gap: 8px;
    border: none;
  }

  .stat-icon {
    font-size: 27px;
  }

  .stat-item h3 {
    font-size: 20px;
  }

  .stat-item p {
    font-size: 11px;
  }

  .stat-slogan {
    font-size: 23px;
  }

  .bottom-cta {
    margin: 30px 5%;
    padding: 25px;
    flex-direction: column;
    align-items: flex-start;
  }

  .bottom-cta h2 {
    font-size: 25px;
  }

 
}
</style>
