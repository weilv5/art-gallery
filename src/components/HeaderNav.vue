<template>
  <header class="site-header">
    <div class="header-inner">
      <div class="logo">
        <span class="logo-mark">◎</span>
        <span class="logo-text">墨廊</span>
      </div>
      <nav class="nav-links" aria-label="主导航">
        <a href="#" class="nav-link active">全部作品</a>
        <a href="#" class="nav-link">关于</a>
        <a href="#" class="nav-link">联系方式</a>
      </nav>
    </div>
  </header>
</template>

<script setup>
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
}

.logo-mark {
  font-size: 1.25rem;
  color: var(--color-ink);
  line-height: 1;
}

.logo-text {
  font-size: 1.125rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--color-ink);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav-link {
  font-size: 0.875rem;
  color: var(--color-muted);
  text-decoration: none;
  letter-spacing: -0.01em;
  transition: color 0.2s ease;
  padding-bottom: 2px;
  border-bottom: 1px solid transparent;
}

.nav-link:hover,
.nav-link.active {
  color: var(--color-ink);
  border-bottom-color: var(--color-ink);
}

@media (max-width: 640px) {
  .header-inner {
    padding: 0 1.25rem;
  }

  .nav-links {
    gap: 1.25rem;
  }

  .nav-link {
    font-size: 0.8125rem;
  }
}
</style>
