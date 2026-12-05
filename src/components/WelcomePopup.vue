<template>
  <Teleport to="body">
    <Transition name="popup">
      <div v-if="isOpen" class="popup-overlay" @click.self="closePopup">
        <div class="popup">
          <button class="popup-close" @click="closePopup" aria-label="Cerrar">
            ×
          </button>

          <div class="carousel">
            <Transition name="slide" mode="out-in">
              <img
                :key="currentSlide"
                :src="images[currentSlide]"
                class="carousel-image"
                alt="Imagen informativa"
              />
            </Transition>

            <template v-if="images.length > 1">
              <button
                class="carousel-arrow carousel-arrow--prev"
                @click="goPrev"
                aria-label="Foto anterior"
              >
                ←
              </button>

              <button
                class="carousel-arrow carousel-arrow--next"
                @click="goNext"
                aria-label="Foto siguiente"
              >
                →
              </button>

              <div class="carousel-dots">
                <button
                  v-for="(_, index) in images"
                  :key="index"
                  class="carousel-dot"
                  :class="{ 'is-active': currentSlide === index }"
                  @click="goTo(index)"
                  :aria-label="`Ir a imagen ${index + 1}`"
                ></button>
              </div>
            </template>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// Carga automática de todas las imágenes de src/assets/welcome
const modules = import.meta.glob(
  '@/assets/welcome/*.{jpg,jpeg,png,webp,avif}',
  { eager: true, query: '?url', import: 'default' }
)

// Orden alfabético/numérico por nombre de archivo (01-algo.jpg, 02-algo.jpg…)
const images = Object.entries(modules)
  .sort(([a], [b]) => a.localeCompare(b, undefined, { numeric: true }))
  .map(([, url]) => url)

const AUTOPLAY_MS = 7000

const isOpen = ref(false)
const currentSlide = ref(0)
let interval = null

function startAutoplay() {
  stopAutoplay()
  if (images.length > 1) {
    interval = setInterval(nextSlide, AUTOPLAY_MS)
  }
}

function stopAutoplay() {
  clearInterval(interval)
  interval = null
}

function nextSlide() {
  currentSlide.value = (currentSlide.value + 1) % images.length
}

function prevSlide() {
  currentSlide.value =
    (currentSlide.value - 1 + images.length) % images.length
}

// Al navegar a mano, reinicia el timer para que no salte enseguida
function goNext() {
  nextSlide()
  startAutoplay()
}

function goPrev() {
  prevSlide()
  startAutoplay()
}

function goTo(index) {
  currentSlide.value = index
  startAutoplay()
}

function closePopup() {
  isOpen.value = false
  stopAutoplay()
}

onMounted(() => {
  // Si no hay imágenes, no abre el popup
  if (!images.length) return
  isOpen.value = true
  startAutoplay()
})

onUnmounted(stopAutoplay)
</script>

<style scoped>
/* ── Fondo ── */
.popup-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;

  display: flex;
  align-items: center;
  justify-content: center;

  padding: 20px;

  background: rgba(0, 0, 0, 0.65);
}

/* ── Popup ── */
.popup {
  position: relative;
  width: min(90vw, 600px);
  aspect-ratio: 1 / 1;

  background: black;
  border: 1px solid black;
  border-radius: 10px;
  overflow: hidden;

  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.35);
}

/* ── Botón cerrar ── */
.popup-close {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 10;

  width: 38px;
  height: 38px;

  display: flex;
  align-items: center;
  justify-content: center;

  border: none;
  background: var(--color-negro);
  color: var(--color-blanco);

  font-size: 28px;
  line-height: 1;

  cursor: pointer;

  transition:
    background var(--transition),
    transform var(--transition);
}

.popup-close:hover {
  background: var(--color-acento);
  transform: rotate(90deg);
}

/* ── Carrusel ── */
.carousel {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 1;
  overflow: hidden;
}

.carousel-image {
  display: block;
  width: 100% !important;
  height: 100% !important;
  object-fit: contain;
}

/* ── Flechas ── */
.carousel-arrow {
  position: absolute;
  top: 50%;
  z-index: 5;

  transform: translateY(-50%);

  width: 45px;
  height: 45px;

  border: 1px solid var(--color-blanco);
  background: rgba(0, 0, 0, 0.55);
  color: var(--color-blanco);

  font-size: 22px;
  cursor: pointer;

  transition:
    background var(--transition),
    color var(--transition);
}

.carousel-arrow:hover {
  background: var(--color-acento);
  color: var(--color-negro);
}

.carousel-arrow--prev {
  left: 15px;
}

.carousel-arrow--next {
  right: 15px;
}

/* ── Indicadores ── */
.carousel-dots {
  position: absolute;
  bottom: 18px;
  left: 50%;

  display: flex;
  gap: 8px;

  transform: translateX(-50%);
}

.carousel-dot {
  width: 9px;
  height: 9px;

  padding: 0;

  border: 1px solid var(--color-blanco);
  border-radius: 50%;

  background: transparent;
  cursor: pointer;
}

.carousel-dot.is-active {
  background: var(--color-acento);
  border-color: var(--color-acento);
}

/* ── Animación del popup ── */
.popup-enter-active,
.popup-leave-active {
  transition: opacity 0.3s ease;
}

.popup-enter-active .popup,
.popup-leave-active .popup {
  transition:
    transform 0.3s ease,
    opacity 0.3s ease;
}

.popup-enter-from,
.popup-leave-to {
  opacity: 0;
}

.popup-enter-from .popup,
.popup-leave-to .popup {
  transform: translateY(20px) scale(0.97);
  opacity: 0;
}

/* ── Animación entre fotos ── */
.slide-enter-active,
.slide-leave-active {
  transition:
    opacity 0.35s ease,
    transform 0.35s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateX(30px);
}

.slide-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}

/* ── Mobile ── */
@media (max-width: 640px) {
  .popup-overlay {
    padding: 12px;
  }

  .popup {
    width: 100%;
  }

  .carousel-arrow {
    width: 38px;
    height: 38px;
  }

  .carousel-arrow--prev {
    left: 8px;
  }

  .carousel-arrow--next {
    right: 8px;
  }
}
</style>