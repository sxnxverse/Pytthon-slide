<template>
  <img
    v-if="$nav.currentLayout !== 'intro'"
    src="/logo.png"
    alt="Logo"
    class="slide-corner-logo"
  />
  <footer class="slide-page-number" aria-label="Slide number">
    <SlideCurrentNo /> / <SlidesTotal />
  </footer>
</template>

<style scoped>
.slide-corner-logo {
  position: fixed;
  left: 1.25rem;
  bottom: 0.65rem;
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 6px;
  object-fit: cover;
  opacity: 0.9;
  z-index: 10;
  pointer-events: none;
  user-select: none;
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
