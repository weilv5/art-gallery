<template>
  <header class="site-header">
    <div class="header-inner">
      <a href="#" class="logo" @click.prevent="scrollToTop">
        <span class="logo-mark">◎</span>
        <span class="logo-text">墨廊</span>
      </a>

      <!-- Desktop Nav -->
      <nav class="nav-links" aria-label="主导航">
        <a
          v-for="item in navItems"
          :key="item.id"
          :href="'#' + item.id"
          class="nav-link"
          :class="{ active: activeSection === item.id }"
          @click.prevent="scrollTo(item.id)"
        >
          {{ item.label }}
        </a>
      </nav>

      <!-- Mobile Hamburger -->
      <button
        class="hamburger"
        :class="{ open: menuOpen }"
        aria-label="切换菜单"
        :aria-expanded="menuOpen"
        @click="menuOpen = !menuOpen"
      >
        <span /><span /><span />
      </button>
    </div>

    <!-- Mobile Menu -->
    <Transition name="slide-down">
      <div v-if="menuOpen" class="mobile-menu">
        <a
          v-for="item in navItems"
          :key="item.id"
          :href="'#' + item.id"
          class="mobile-link"
          :class="{ active: activeSection === item.id }"
          @click.prevent="navigate(item.id)"
        >
          {{ item.label }}
        </a>
      </div>
    </Transition>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const navItems = [
  { id: 'gallery', label: '全部作品' },
  { id: 'about', label: '关于' },
  { id: 'contact', label: '联系方式' },
]

const menuOpen = ref(false)
const activeSection = ref('gallery')

function scrollTo(id) {
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
  menuOpen.value = false
}

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function navigate(id) {
  scrollTo(id)
  menuOpen.value = false
}

function onScroll() {
  const offsets = navItems.map(item => {
    const el = document.getElementById(item.id)
    return { id: item.id, top: el ? el.getBoundingClientRect().top : Infinity }
  })
  const found = offsets.find(o => o.top > 60 && o.top < window.innerHeight / 2)
  activeSection.value = found ? found.id : 'gallery'
}

onMounted(() => window.addEventListener('scroll', onScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background-color: rgba(250, 250, 249, 0.88);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid #e7e5e4;
}

.header-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
  height: 4rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  cursor: pointer;
}

.logo-mark {
  font-size: 1.25rem;
  color: #1c1917;
  line-height: 1;
}

.logo-text {
  font-size: 1.125rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: #1c1917;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav-link {
  font-size: 0.875rem;
  color: #78716c;
  text-decoration: none;
  letter-spacing: -0.01em;
  transition: color 0.2s ease;
  padding-bottom: 2px;
  border-bottom: 1px solid transparent;
}

.nav-link:hover,
.nav-link.active {
  color: #1c1917;
  border-bottom-color: #1c1917;
}

/* Hamburger */
.hamburger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 2rem;
  height: 2rem;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
}

.hamburger span {
  display: block;
  width: 100%;
  height: 1.5px;
  background-color: #1c1917;
  transition: transform 0.3s ease, opacity 0.3s ease;
  transform-origin: center;
}

.hamburger.open span:nth-child(1) { transform: translateY(6.5px) rotate(45deg); }
.hamburger.open span:nth-child(2) { opacity: 0; }
.hamburger.open span:nth-child(3) { transform: translateY(-6.5px) rotate(-45deg); }

/* Mobile Menu */
.mobile-menu {
  display: flex;
  flex-direction: column;
  background-color: rgba(250, 250, 249, 0.96);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid #e7e5e4;
  padding: 0.75rem 2rem 1.25rem;
  gap: 0.25rem;
}

.mobile-link {
  font-size: 1rem;
  color: #78716c;
  text-decoration: none;
  padding: 0.625rem 0;
  border-bottom: 1px solid transparent;
  transition: color 0.2s ease;
}

.mobile-link:hover,
.mobile-link.active {
  color: #1c1917;
  border-bottom-color: #e7e5e4;
}

/* Slide transition */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

@media (max-width: 640px) {
  .header-inner { padding: 0 1.25rem; }
  .nav-links { display: none; }
  .hamburger { display: flex; }
}
</style>
