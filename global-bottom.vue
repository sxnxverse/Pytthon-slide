<template>
  <div v-if="$nav.currentLayout !== 'intro'" class="slide-corner-brand">
    <img src="/logo.png" alt="IT-Technocom Logo" class="slide-corner-logo" />
    <span class="slide-corner-text">IT-Technocom</span>
  </div>
  <footer class="slide-page-number" aria-label="Slide number">
    <SlideCurrentNo /> / <SlidesTotal />
  </footer>
</template>

<style scoped>
.slide-corner-brand {
  position: fixed;
  left: 1.25rem;
  bottom: 0.65rem;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  z-index: 10;
  pointer-events: none;
  user-select: none;
}

.slide-corner-logo {
  width: 1.35rem;
  height: 1.35rem;
  border-radius: 5px;
  object-fit: cover;
}

.slide-corner-text {
  font-family: 'Noto Sans Thai', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: 0.78rem;
  font-weight: 600;
  color: #6e6e73;
  letter-spacing: -0.01em;
}

.slide-page-number {
  position: fixed;
  right: 1.25rem;
  bottom: 0.75rem;
  z-index: 10;
  pointer-events: none;
  font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.75rem;
  font-weight: 500;
  color: #86868b;
  letter-spacing: 0.02em;
  user-select: none;
}
</style>
