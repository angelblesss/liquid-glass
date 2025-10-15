<template>
  <main class="relative flex min-h-screen flex-col items-center justify-center overflow-hidden px-6 py-24">
    <div
      ref="targetRef"
      class="relative flex w-full max-w-4xl items-center justify-center rounded-[32px] border border-white/10 bg-white/10 px-10 py-16 text-center shadow-2xl backdrop-blur-2xl"
    >
      <div ref="heroContent" class="space-y-6">
        <p class="text-sm uppercase tracking-[0.4em] text-sky-200/80">nuxt 4 showcase</p>
        <h1 class="gradient-animate text-4xl font-semibold leading-tight sm:text-5xl">
          Liquid Glass Effect
        </h1>
        <p class="text-base text-slate-200/90 sm:text-lg">
          Experience the next-generation, glassmorphic UI powered by Nuxt 4, Three.js and our liquid glass renderer.
          This hero block is rendered server-side for SEO, then seamlessly transferred into a dynamic WebGL surface on the client.
        </p>
        <div class="mt-8 flex flex-wrap items-center justify-center gap-4">
          <a
            href="https://github.com/Specy/liquid-glass"
            class="btn-hover glass-dark inline-flex items-center gap-2 rounded-full px-6 py-3 text-sm font-medium text-white transition hover:scale-[1.02]"
          >
            <span>Star it on GitHub</span>
            <span aria-hidden="true">↗</span>
          </a>
          <span class="text-slate-300/80">or explore the floating controls below</span>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { LiquidGlass, PaintLayerCache } from 'liquid-glass-lib'

const targetRef = ref<HTMLElement | null>(null)
const heroContent = ref<HTMLElement | null>(null)

let bounceInterval: ReturnType<typeof setInterval> | null = null
let floatingRow: HTMLDivElement | null = null
let heroGlass: LiquidGlass | null = null
let badgeGlass: LiquidGlass | null = null
let circleGlass: LiquidGlass | null = null

onMounted(() => {
  PaintLayerCache.useHtml2CanvasPro(true)

  const target = targetRef.value
  const content = heroContent.value

  if (!target || !content) {
    return
  }

  const row = document.createElement('div')
  row.style.cssText = `
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: fixed;
    bottom: 0.5rem;
    width: fit-content;
    max-width: calc(100vw - 1rem);
    margin: 0 auto;
    left: 0.5rem;
    gap: 1rem;
    right: 0.5rem;
    z-index: 1000;
  `
  document.body.appendChild(row)
  floatingRow = row

  heroGlass = new LiquidGlass(
    document.body,
    `
      padding: 0.75rem 3rem;
      overflow: hidden;
    `,
    {
      radius: 22,
      depth: 24,
    }
  )

  const linkWrapper = document.createElement('div')
  linkWrapper.innerHTML = `
    <a href="https://github.com/Specy/liquid-glass" target="_blank" rel="noopener" class="text-sm font-medium text-white">
      Star it on GitHub!
    </a>
  `
  const linkChild = linkWrapper.firstElementChild ?? linkWrapper
  heroGlass.content.append(linkChild)

  circleGlass = new LiquidGlass(
    document.body,
    `
      width: 3rem;
      height: 3rem;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1000;
    `,
    {
      radius: 30,
      depth: 24,
    }
  )

  const circleContent = document.createElement('div')
  circleContent.innerHTML = '🖤'
  circleContent.style.cssText = `
    font-size: 24px;
    color: rgba(255, 255, 255, 0.9);
    text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
  `
  circleGlass.content.appendChild(circleContent)

  row.appendChild(heroGlass.element)
  row.appendChild(circleGlass.element)

  badgeGlass = new LiquidGlass(
    target,
    `
      inset: 0;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 1rem;
      position: absolute;
    `,
  )

  const fragment = document.createDocumentFragment()
  for (const node of Array.from(content.childNodes)) {
    fragment.append(node.cloneNode(true))
  }
  badgeGlass.content.append(fragment)
  target.appendChild(badgeGlass.element)
  content.style.display = 'none'

  let bounce = 0
  bounceInterval = setInterval(() => {
    if (!floatingRow) return
    bounce += 0.01
    const offset = Math.sin(bounce) * 100
    floatingRow.style.bottom = `${0.5 + offset}px`
    void badgeGlass?.forcePositionUpdate()
  }, 16)
})

onBeforeUnmount(() => {
  if (bounceInterval) {
    clearInterval(bounceInterval)
    bounceInterval = null
  }

  if (floatingRow?.parentNode) {
    floatingRow.parentNode.removeChild(floatingRow)
  }
  floatingRow = null

  badgeGlass?.destroy()
  badgeGlass = null

  heroGlass?.destroy()
  heroGlass = null

  circleGlass?.destroy()
  circleGlass = null

  const content = heroContent.value
  if (content) {
    content.style.removeProperty('display')
  }
})
</script>
