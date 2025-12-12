<template>

  <div class="grain"></div>
  <div class="vignette"></div>


  <section class="hero" ref="hero">
    <CursorStar />

    <div class="scene" ref="scene">
      <div ref="orb" class="light-orb"></div>
    </div>

    <div class="click">
      <span v-for="i in 6" :key="i">Click Anywhere</span>
    </div>

    <div class="title">sbvalentine#speesh</div>
    <div ref="stage" class="stage"></div>

    <!-- стеклянная панель (Space) -->
    <div ref="panel" class="glass-panel" aria-hidden="true">
      <div class="glass-head">
        <div class="glass-dot"></div>
        <div class="glass-title">Update</div>
        <div class="glass-hint">Space</div>
      </div>

      <div class="glass-item"><span>Status</span><strong>Online</strong></div>
      <div class="glass-item"><span>Mode</span><strong>Interactive</strong></div>
      <div class="glass-item"><span>Build</span><strong>cinematic</strong></div>
      <div class="glass-item"><span>Enter</span><strong class="arrow">→</strong></div>
    </div>

    <div class="scroll-hint">Scroll ↓</div>
  </section>


  <svg width="0" height="0" style="position:absolute">
    <filter id="pxsort">
      <feTurbulence type="fractalNoise" baseFrequency="0.012" numOctaves="2" seed="2" result="noise"/>
      <feDisplacementMap in="SourceGraphic" in2="noise" scale="16" xChannelSelector="R" yChannelSelector="G"/>
    </filter>
  </svg>


  <section class="scroll-section" ref="scrollTriggerEl">
    <div class="pin">
      <div class="stack" ref="stack">
        <img class="stack-img base pxsort" src="/scroll/knight-1.jpg" alt="knight 1" />
        <img ref="topImg" class="stack-img reveal pxsort" src="/scroll/knight-2.jpg" alt="knight 2" />

        <div class="caption">
          <div class="cap-kicker">Cinematic sequence</div>
          <div class="cap-title">KNIGHT / SIGNAL</div>
          <div class="cap-sub">Scroll to wipe • subtle pixel distortion • film grain</div>
        </div>
      </div>
    </div>
  </section>


  <section class="outro">
    <div class="outro-inner">
      <h2>Archive</h2>
      <p>
        Click anywhere to spawn images. Press <span class="kbd">Space</span> for the glass panel.
        This section exists to make the page feel like a real site — not a single static screen.
      </p>

      <div class="outro-grid">
        <div class="outro-card">
          <div class="outro-label">A</div>
          <div class="outro-big">Signal</div>
          <div class="outro-small">Noise, grain, displacement</div>
        </div>
        <div class="outro-card">
          <div class="outro-label">B</div>
          <div class="outro-big">Wipe</div>
          <div class="outro-small">Scroll-controlled reveal</div>
        </div>
        <div class="outro-card">
          <div class="outro-label">C</div>
          <div class="outro-big">Motion</div>
          <div class="outro-small">Light orb + reactions</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useNuxtApp } from '#app'
import CursorStar from '~/components/CursorStar.vue'

const { $gsap } = useNuxtApp()

const hero = ref(null)
const scene = ref(null)
const orb = ref(null)
const stage = ref(null)
const panel = ref(null)

const scrollTriggerEl = ref(null)
const stack = ref(null)
const topImg = ref(null)

let panelOpen = false

const clickImages = [
  '/images/1.jpg','/images/2.jpg','/images/3.jpg','/images/4.jpg',
  '/images/5.jpg','/images/6.jpg','/images/7.jpg','/images/8.jpg'
]

let lastSmokeTime = 0
let lastX = 0
let lastY = 0

function makeRipple(x, y) {
  const r = document.createElement('div')
  r.className = 'ripple'
  stage.value.appendChild(r)
  $gsap.set(r, { x, y, scale: 0.2, opacity: 0.85 })
  $gsap.to(r, { scale: 8, opacity: 0, duration: 1.05, ease: 'power2.out', onComplete: () => r.remove() })
}

function makePhoto(x, y) {
  const img = document.createElement('img')
  img.src = clickImages[Math.floor(Math.random() * clickImages.length)]
  img.className = 'fly'
  stage.value.appendChild(img)

  // keep memory light
  const current = stage.value.querySelectorAll('.fly')
  if (current.length > 14) current[0].remove()

  const s = 200 + Math.random() * 160
  const rot = (Math.random() * 18) - 9
  const lift = 90 + Math.random() * 90

  $gsap.set(img, {
    width: s,
    x: x - s / 2,
    y: y - s / 2,
    opacity: 0,
    scale: 0.86,
    rotate: rot,
    filter: 'brightness(0.92) contrast(1.08)'
  })

  $gsap.to(img, { opacity: 1, scale: 1, duration: 0.55, ease: 'power3.out' })
  $gsap.to(img, { y: `-=${lift}`, opacity: 0, scale: 0.72, duration: 1.15, delay: 1, ease: 'power2.in', onComplete: () => img.remove() })
}

function makeSmoke(x, y) {
  const smoke = document.createElement('div')
  smoke.className = 'smoke'
  document.body.appendChild(smoke)

  const s = 70 + Math.random() * 90
  $gsap.set(smoke, { width: s, height: s, x: x - s / 2, y: y - s / 2, opacity: 0.32, scale: 0.65 })
  $gsap.to(smoke, { scale: 1.35, opacity: 0, duration: 1.15, ease: 'power2.out', onComplete: () => smoke.remove() })
}

onMounted(() => {
  // orb breathing
  $gsap.to(orb.value, { scale: 1.18, opacity: 0.95, duration: 6, repeat: -1, yoyo: true, ease: 'sine.inOut' })

  // panel initial hidden
  $gsap.set(panel.value, { opacity: 0, scale: 0.97, pointerEvents: 'none', y: -6 })

  // mousemove: parallax + orb follow + photo lighting + smoke (optimized)
  window.addEventListener('mousemove', (e) => {
    const px = (e.clientX / window.innerWidth - 0.5) * 18
    const py = (e.clientY / window.innerHeight - 0.5) * 18

    $gsap.to(scene.value, { x: px, y: py, duration: 1.6, ease: 'power3.out' })
    $gsap.to(orb.value, { x: e.clientX - window.innerWidth / 2, y: e.clientY - window.innerHeight / 2, duration: 2.2, ease: 'power3.out' })

    // light-reactive click images
    stage.value?.querySelectorAll?.('.fly')?.forEach?.((img) => {
      const rect = img.getBoundingClientRect()
      const dx = rect.left + rect.width / 2 - e.clientX
      const dy = rect.top + rect.height / 2 - e.clientY
      const dist = Math.sqrt(dx * dx + dy * dy)
      const intensity = Math.max(0.86, 1.18 - dist / 620)
      img.style.filter = `brightness(${intensity}) contrast(1.08)`
    })

    // smoke perf throttle + velocity gate
    const now = Date.now()
    const dx = Math.abs(e.clientX - lastX)
    const dy = Math.abs(e.clientY - lastY)
    lastX = e.clientX
    lastY = e.clientY

    if ((dx + dy) > 16 && (now - lastSmokeTime) > 80) {
      lastSmokeTime = now
      makeSmoke(e.clientX, e.clientY)
    }
  }, { passive: true })

  // click: ripple + photo
  window.addEventListener('click', (e) => {
    makeRipple(e.clientX, e.clientY)
    makePhoto(e.clientX, e.clientY)
  })

  // glass panel toggle (Space)
  window.addEventListener('keydown', (e) => {
    if (e.key !== ' ') return
    panelOpen = !panelOpen
    $gsap.to(panel.value, {
      opacity: panelOpen ? 1 : 0,
      y: panelOpen ? 0 : -6,
      scale: panelOpen ? 1 : 0.97,
      duration: 0.5,
      ease: 'power3.out',
      pointerEvents: panelOpen ? 'auto' : 'none'
    })
  })

  // CINEMATIC WIPE (scroll-controlled)
  // make sure CSS custom prop exists
  $gsap.set(topImg.value, { '--r': '0%' })

  // slight extra "pixelsort" vibe while wiping
  $gsap.to(topImg.value, {
    '--r': '150%',
    ease: 'none',
    scrollTrigger: {
      trigger: scrollTriggerEl.value,
      start: 'top top',
      end: '+=1100',
      scrub: true,
      pin: true
    }
  })
})
</script>
