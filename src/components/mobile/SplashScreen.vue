<template>
  <Teleport to="body">
    <div
      v-if="visible"
      :key="playKey"
      class="splash-screen"
      :class="{ 'splash-screen--leaving': leaving }"
      role="dialog"
      aria-modal="true"
      aria-label="开屏"
    >
      <div class="splash-screen__veil" aria-hidden="true">
        <img class="icon-deco icon-deco--outer" src="@/assets/images/splash/mobile/3.svg" alt="" />
      </div>
      <div ref="stageEl" class="splash-screen__stage">
        <img class="icon-deco icon-deco--mid" src="@/assets/images/splash/mobile/2.svg" alt="" />
        <img class="icon-deco icon-deco--inner" src="@/assets/images/splash/mobile/1.svg" alt="" />
        <img class="icon-logo" src="@/assets/images/gif/4.svg" alt="" />
        <img class="icon-name" src="@/assets/images/gif/5.svg" alt="" />
      </div>
      <div class="splash-beian">
        <a
          href="https://beian.miit.gov.cn"
          target="_blank"
          rel="noopener noreferrer"
        >
          粤ICP备2026126915号
        </a>
        <a
          class="splash-beian__filing"
          href="https://beian.mps.gov.cn/#/query/webSearch?code=44010402003851"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="@/assets/images/filing_icon.jpg"
            alt=""
            draggable="false"
          />
          粤公网安备44010402003851号
        </a>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref } from 'vue'

const emit = defineEmits(['done'])

const DURATION_MS = 2500
const LEAVE_MS = 220
const THEME_COLOR = '#efedea'
const STAGE_WIDTH = 375
const STAGE_HEIGHT = 667

const visible = ref(true)
const leaving = ref(false)
const playKey = ref(0)
const stageEl = ref(null)
let closeTimer = null
let leaveTimer = null
let doneEmitted = false

function reassertThemeColor() {
  document.querySelectorAll('meta[name="theme-color"]').forEach((meta) => {
    meta.remove()
  })
  for (const scheme of ['light', 'dark']) {
    const meta = document.createElement('meta')
    meta.name = 'theme-color'
    meta.content = THEME_COLOR
    meta.media = `(prefers-color-scheme: ${scheme})`
    document.head.appendChild(meta)
  }
}

function updateStageScale() {
  const stage = stageEl.value
  if (!stage) return
  const scale = Math.min(window.innerWidth / STAGE_WIDTH, window.innerHeight / STAGE_HEIGHT)
  stage.style.transform = `scale(${scale})`
}

function emitDone() {
  if (doneEmitted) return
  doneEmitted = true
  reassertThemeColor()
  emit('done')
}

function clearCloseTimer() {
  if (closeTimer !== null) {
    window.clearTimeout(closeTimer)
    closeTimer = null
  }
  if (leaveTimer !== null) {
    window.clearTimeout(leaveTimer)
    leaveTimer = null
  }
}

function hideSplash() {
  leaving.value = true
  reassertThemeColor()
  leaveTimer = window.setTimeout(() => {
    visible.value = false
    leaving.value = false
    leaveTimer = null
    emitDone()
  }, LEAVE_MS)
}

function scheduleClose() {
  clearCloseTimer()
  closeTimer = window.setTimeout(() => {
    closeTimer = null
    hideSplash()
  }, DURATION_MS)
}

function startSplash() {
  clearCloseTimer()
  doneEmitted = false
  leaving.value = false
  playKey.value += 1
  visible.value = true
  reassertThemeColor()
  scheduleClose()
  nextTick(updateStageScale)
}

function onPageShow(event) {
  if (event.persisted) startSplash()
}

function onPrerenderingChange() {
  if (!document.prerendering) startSplash()
}

onMounted(() => {
  window.addEventListener('pageshow', onPageShow)
  window.addEventListener('resize', updateStageScale)
  window.addEventListener('orientationchange', updateStageScale)
  reassertThemeColor()
  nextTick(updateStageScale)

  if (document.prerendering) {
    document.addEventListener('prerenderingchange', onPrerenderingChange, { once: true })
    return
  }

  scheduleClose()
})

onBeforeUnmount(() => {
  clearCloseTimer()
  window.removeEventListener('pageshow', onPageShow)
  window.removeEventListener('resize', updateStageScale)
  window.removeEventListener('orientationchange', updateStageScale)
  document.removeEventListener('prerenderingchange', onPrerenderingChange)
  visible.value = false
  leaving.value = false
  emitDone()
})
</script>

<style lang="scss" scoped>
$enter: 0.8s;
$stage-ease: cubic-bezier(0.22, 0.8, 0.32, 1);
$outer-enter: 1.05s;
$outer-ease: cubic-bezier(0.33, 0.15, 0.2, 1);
$stage-1-delay: 0s;
$stage-2-delay: 0.08s;
$stage-3-delay: 0.4s;
$stage-4-delay: 0.72s;
$stage-5-delay: 1.04s;
$rise: 56PX;
$outer-rise: 120PX;

@keyframes splash-rise {
  0% {
    opacity: 0;
    transform: translate3d(0, $rise, 0);
  }
  100% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

@keyframes splash-rise-outer {
  0% {
    opacity: 0;
    transform: translate3d(0, $outer-rise, 0);
  }
  100% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

@keyframes splash-fade-in {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}

.splash-screen {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 10001;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  // 与 theme-color 相同。Safari 会把铺满视口的背景色采进状态栏和底栏，
  // 开屏移除后也不会重新取色，所以这层不能是紫色。
  background-color: #efedea;

  &--leaving {
    pointer-events: none;

    .splash-screen__veil,
    .splash-screen__stage,
    .splash-beian {
      opacity: 0;
    }
  }
}

.splash-screen__veil {
  position: absolute;
  top: calc(env(safe-area-inset-top, 0px) + 1PX);
  right: 0;
  bottom: calc(env(safe-area-inset-bottom, 0px) + 1PX);
  left: 0;
  background-color: #7b00ff;
  pointer-events: none;
  transition: opacity 0.22s ease;
}

.icon-deco--outer {
  left: -2PX;
  bottom: 0;
  width: calc(100% + 4PX);
  height: auto;
  aspect-ratio: 1062.99 / 797.69;
  animation: splash-rise-outer $outer-enter $outer-ease $stage-1-delay both;
}

.splash-screen__stage {
  position: relative;
  z-index: 1;
  width: 375PX;
  height: 667PX;
  flex: none;
  overflow: hidden;
  transform-origin: center center;
  transition: opacity 0.22s ease;
}

.splash-screen img {
  position: absolute;
  max-width: none;
  opacity: 0;
  backface-visibility: hidden;
  will-change: transform, opacity;
}

.icon-deco--mid {
  left: 54.4PX;
  top: 339.1PX;
  width: 266.2PX;
  height: 169.7PX;
  animation: splash-rise $enter $stage-ease $stage-2-delay both;
}

.icon-deco--inner {
  left: 92.8PX;
  top: 279.2PX;
  width: 189.4PX;
  height: 120.7PX;
  animation: splash-rise $enter $stage-ease $stage-3-delay both;
}

.icon-logo {
  top: 192PX;
  left: 0;
  right: 0;
  width: 164PX;
  height: auto;
  margin: 0 auto;
  animation: splash-rise $enter $stage-ease $stage-4-delay both;
}

.icon-name {
  top: 71.5PX;
  left: 0;
  right: 0;
  width: 93.7PX;
  height: auto;
  margin: 0 auto;
  animation: splash-rise $enter $stage-ease $stage-5-delay both;
}

.splash-beian {
  position: absolute;
  bottom: calc(20PX + env(safe-area-inset-bottom, 0px));
  left: 50%;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10PX;
  max-width: calc(100% - 24PX);
  transform: translateX(-50%);
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
  font-weight: 400;
  font-size: 8PX;
  line-height: 1;
  color: #f8fafc;
  white-space: nowrap;
  animation: splash-fade-in 0.7s $stage-ease $stage-5-delay both;
  transition: opacity 0.22s ease;

  a {
    color: inherit;
    text-decoration: none;
  }
}

.splash-beian__filing {
  display: inline-flex;
  align-items: center;
  gap: 4PX;

  img {
    position: static;
    display: block;
    width: 10PX;
    height: 11PX;
    flex-shrink: 0;
    object-fit: contain;
    opacity: 1;
    animation: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .splash-screen__veil,
  .splash-screen__stage,
  .splash-beian {
    transition: none;
  }

  .splash-screen img {
    animation: none;
    opacity: 1;
    transform: none;
  }
}
</style>
