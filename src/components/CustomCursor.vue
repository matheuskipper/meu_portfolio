<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const x = ref(-100);
const y = ref(-100);
const isHovering = ref(false);
const isVisible = ref(false);

const updateCursor = (e) => {
  x.value = e.clientX;
  y.value = e.clientY;
  if (!isVisible.value) isVisible.value = true;

  // Detecta se o mouse está sobre links, botões ou elementos com a classe .cursor-hover
  const target = e.target;
  isHovering.value = !!target.closest('a, button, input, textarea, [role="button"], .cursor-hover');
};

const handleMouseLeave = () => {
  isVisible.value = false;
};

onMounted(() => {
  window.addEventListener('mousemove', updateCursor, { passive: true });
  document.addEventListener('mouseleave', handleMouseLeave);
});

onUnmounted(() => {
  window.removeEventListener('mousemove', updateCursor);
  document.removeEventListener('mouseleave', handleMouseLeave);
});
</script>

<template>
  <div
    v-show="isVisible"
    class="custom-cursor"
    :class="{ 'is-hovering': isHovering }"
    :style="{ transform: `translate3d(${x}px, ${y}px, 0)` }"
    aria-hidden="true"
  >
    <svg class="cursor-icon cursor-arrow" viewBox="0 0 28 36">
      <path d="M2 2v27l7-7 5 11 4-2-5-11h10L2 2Z" />
      <path class="cursor-detail" d="m5 8 13 10h-8l5 11" />
    </svg>
    <svg class="cursor-icon cursor-hand" viewBox="0 0 32 36">
      <path d="M10 3.5a2 2 0 0 1 4 0V14h1V8.5a2 2 0 0 1 4 0V14h1v-3.5a2 2 0 0 1 4 0V15h1v-2a2 2 0 0 1 4 0v6.5c0 6.3-3.6 10-9 10h-3.3a7 7 0 0 1-5.8-3.1L6 19a2 2 0 0 1 3.2-2.4l2.8 3L10 18V3.5Z" />
      <path class="cursor-detail" d="M14.5 15.5v3m5-3v3m5-2.5v2.5" />
    </svg>
  </div>
</template>

<style scoped>
.custom-cursor {
  position: fixed;
  top: 0;
  left: 0;
  pointer-events: none;
  z-index: 9999;
  will-change: transform;
}

.cursor-icon {
  position: absolute;
  top: 0;
  left: 0;
  overflow: visible;
  fill: #0c0c0c;
  stroke: #2e7aff;
  stroke-width: 3.5;
  stroke-linejoin: round;
  paint-order: stroke;
  filter: drop-shadow(0 2px 3px rgba(0, 0, 0, 0.5));
  transition: opacity 0.14s ease, transform 0.18s ease;
}

.cursor-arrow {
  width: 19px;
  height: 26px;
}

.cursor-detail {
  fill: none;
  stroke: #bbbbbb;
  stroke-width: 1.3;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.cursor-hand {
  width: 22px;
  height: 26px;
  opacity: 0;
  transform: translate(-10px, -2px) scale(0.85);
}

.custom-cursor.is-hovering .cursor-arrow {
  opacity: 0;
  transform: scale(0.75);
}

.custom-cursor.is-hovering .cursor-hand {
  opacity: 1;
  transform: translate(-10px, -2px) scale(1);
}

@media (hover: none) and (pointer: coarse) {
  .custom-cursor {
    display: none;
  }
}
</style>