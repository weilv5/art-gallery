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
      <section class="gallery-section">
        <div class="gallery-grid">
          <ArtworkCard
            v-for="artwork in artworks"
            :key="artwork.id"
            :artwork="artwork"
          />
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
.bg-canvas {
  background-color: #fafaf9;
}
</style>

<style scoped>
.hero {
  padding: 7rem 2rem 5rem;
  text-align: center;
}

.hero-inner {
  max-width: 640px;
  margin: 0 auto;
}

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

@media (min-width: 640px) {
  .gallery-grid {
    columns: 2;
  }
}

@media (min-width: 1024px) {
  .gallery-grid {
    columns: 3;
  }
}

.site-footer {
  border-top: 1px solid #e7e5e4;
  padding: 2rem;
  text-align: center;
  font-size: 0.8125rem;
  color: #a8a29e;
}

@media (max-width: 640px) {
  .hero {
    padding: 5rem 1.25rem 3.5rem;
  }

  .gallery-section {
    padding: 0 1.25rem 4rem;
  }
}
</style>
