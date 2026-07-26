<template>
  <div class="min-h-screen bg-canvas">
    <HeaderNav />

    <main>
      <!-- Hero -->
      <section class="hero">
        <div class="hero-inner">
          <h1 class="hero-title">墨廊</h1>
          <p class="hero-sub">探索画作中的光影、色彩与情感</p>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" class="gallery-section">
        <div class="gallery-grid">
          <ArtworkCard
            v-for="artwork in artworks"
            :key="artwork.id"
            :artwork="artwork"
          />
        </div>
      </section>

      <!-- About -->
      <section id="about" class="about-section">
        <div class="section-inner">
          <h2 class="section-heading">关于</h2>
          <p class="about-text">
            墨廊是一个极简风格的在线画作展示空间，致力于呈现艺术作品最纯粹的视觉体验。
            我们相信，好的作品值得被安静地注视。
          </p>
          <p class="about-text">
            每幅画作都配有简短介绍，帮助观者在欣赏视觉之美的同时，理解创作者的意图与情感表达。
          </p>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="contact-section">
        <div class="section-inner">
          <h2 class="section-heading">联系方式</h2>
          <p class="contact-text">
            如果您希望在这里展示自己的作品，或有任何合作意向，欢迎通过以下方式联系我们：
          </p>
          <div class="contact-links">
            <a href="mailto:contact@molang.art" class="contact-link">
              <span class="contact-icon">✉</span>
              <span>contact@molang.art</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <p>© 2024 墨廊 · 记录每一幅画的故事</p>
    </footer>
  </div>
</template>

<script setup>
import HeaderNav from './components/HeaderNav.vue'
import ArtworkCard from './components/ArtworkCard.vue'
import { artworks } from './data/artworks.js'
</script>

<style>
.bg-canvas { background-color: #fafaf9; }
</style>

<style scoped>
.hero {
  padding: 7rem 2rem 5rem;
  text-align: center;
}

.hero-inner { max-width: 640px; margin: 0 auto; }

.hero-title {
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  font-weight: 800;
  letter-spacing: -0.04em;
  color: #1c1917;
  margin-bottom: 1rem;
  line-height: 1;
}

.hero-sub {
  font-size: 1.0625rem;
  color: #78716c;
  letter-spacing: -0.01em;
}

.gallery-section {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem 6rem;
}

.gallery-grid {
  columns: 1;
  column-gap: 1.5rem;
}

.gallery-grid > * {
  break-inside: avoid;
  margin-bottom: 1.5rem;
}

@media (min-width: 640px) { .gallery-grid { columns: 2; } }
@media (min-width: 1024px) { .gallery-grid { columns: 3; } }

/* Shared section */
.section-inner {
  max-width: 640px;
  margin: 0 auto;
  padding: 0 2rem;
}

.section-heading {
  font-size: 1.75rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  color: #1c1917;
  margin-bottom: 1.5rem;
}

/* About */
.about-section {
  padding: 6rem 2rem;
  border-top: 1px solid #e7e5e4;
}

.about-text {
  font-size: 1rem;
  color: #57534e;
  line-height: 1.8;
  margin-bottom: 1rem;
}

/* Contact */
.contact-section {
  padding: 6rem 2rem;
  border-top: 1px solid #e7e5e4;
}

.contact-text {
  font-size: 1rem;
  color: #57534e;
  line-height: 1.8;
  margin-bottom: 2rem;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.contact-link {
  display: inline-flex;
  align-items: center;
  gap: 0.625rem;
  font-size: 0.9375rem;
  color: #1c1917;
  text-decoration: none;
  border-bottom: 1px solid #e7e5e4;
  padding-bottom: 0.5rem;
  width: fit-content;
  transition: color 0.2s ease, border-color 0.2s ease;
}

.contact-link:hover {
  color: #57534e;
  border-bottom-color: #57534e;
}

.contact-icon { font-size: 1rem; }

/* Footer */
.site-footer {
  border-top: 1px solid #e7e5e4;
  padding: 2rem;
  text-align: center;
  font-size: 0.8125rem;
  color: #a8a29e;
}

@media (max-width: 640px) {
  .hero { padding: 5rem 1.25rem 3.5rem; }
  .gallery-section { padding: 0 1.25rem 4rem; }
  .about-section,
  .contact-section { padding: 4rem 1.25rem; }
  .section-inner { padding: 0 1.25rem; }
}
</style>
