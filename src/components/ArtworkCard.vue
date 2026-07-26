<template>
  <div class="artwork-card group cursor-pointer">
    <div class="artwork-image-wrap overflow-hidden">
      <img
        :src="artwork.url"
        :alt="artwork.title"
        class="artwork-image"
        loading="lazy"
      />
      <div class="artwork-overlay">
        <div class="artwork-info">
          <h3 class="artwork-title">{{ artwork.title }}</h3>
          <p class="artwork-meta">{{ artwork.author }} · {{ artwork.year }}</p>
          <p class="artwork-desc">{{ artwork.description }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  artwork: {
    type: Object,
    required: true,
  },
})
</script>

<style scoped>
.artwork-card {
  display: block;
}

.artwork-image-wrap {
  position: relative;
  aspect-ratio: 4 / 5;
  overflow: hidden;
  background-color: #e7e5e4;
}

.artwork-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  will-change: transform;
}

.artwork-card:hover .artwork-image {
  transform: scale(1.04);
}

.artwork-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(12, 10, 9, 0.85) 0%,
    rgba(12, 10, 9, 0.4) 45%,
    rgba(12, 10, 9, 0) 70%
  );
  display: flex;
  align-items: flex-end;
  padding: 1.75rem;
  opacity: 0;
  transition: opacity 0.4s ease-out;
}

.artwork-card:hover .artwork-overlay {
  opacity: 1;
}

.artwork-info {
  transform: translateY(12px);
  transition: transform 0.4s ease-out;
}

.artwork-card:hover .artwork-info {
  transform: translateY(0);
}

.artwork-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: #fafaf9;
  letter-spacing: -0.01em;
  margin-bottom: 0.25rem;
}

.artwork-meta {
  font-size: 0.75rem;
  color: #a8a29e;
  margin-bottom: 0.625rem;
  letter-spacing: 0.02em;
}

.artwork-desc {
  font-size: 0.8125rem;
  color: #d6d3d1;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* 移动端始终显示简介 */
@media (hover: none) {
  .artwork-overlay {
    opacity: 1;
    background: linear-gradient(
      to top,
      rgba(12, 10, 9, 0.75) 0%,
      rgba(12, 10, 9, 0.1) 50%,
      rgba(12, 10, 9, 0) 70%
    );
  }

  .artwork-info {
    transform: translateY(0);
  }
}
</style>
