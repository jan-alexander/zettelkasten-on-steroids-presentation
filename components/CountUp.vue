<script setup lang="ts">
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { useIsSlideActive } from '@slidev/client'

const props = withDefaults(defineProps<{
  to: number
  duration?: number
  prefix?: string
  suffix?: string
  decimals?: number
}>(), {
  duration: 1500,
  prefix: '',
  suffix: '',
  decimals: 0,
})

// Slidev sagt uns, ob der Slide gerade aktiv ist → erst dann zählen wir hoch.
const active = useIsSlideActive()
const display = ref(0)
let raf = 0
let done = false

// Deutsches Zahlenformat: Tausenderpunkte, Dezimalkomma.
function fmt(v: number): string {
  const fixed = v.toFixed(props.decimals)
  const [int, frac] = fixed.split('.')
  const grouped = int.replace(/\B(?=(\d{3})+(?!\d))/g, '.')
  return frac ? `${grouped},${frac}` : grouped
}

function run() {
  if (done || typeof window === 'undefined') return
  done = true
  const reduce = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches
  if (reduce) { display.value = props.to; return }
  const start = performance.now()
  const tick = (now: number) => {
    const t = Math.min(1, (now - start) / props.duration)
    const eased = 1 - Math.pow(1 - t, 3) // ease-out cubic
    display.value = props.to * eased
    if (t < 1) raf = requestAnimationFrame(tick)
    else display.value = props.to
  }
  raf = requestAnimationFrame(tick)
}

// Aktiv-Werden startet die Animation; onMounted fängt den Fall »schon aktiv« ab.
watch(active, (v) => { if (v) run() })
onMounted(() => { if (active.value) run() })
onBeforeUnmount(() => cancelAnimationFrame(raf))
</script>

<template>
  <span class="countup mono">{{ prefix }}{{ fmt(display) }}{{ suffix }}</span>
</template>

<style scoped>
.countup {
  font-variant-numeric: tabular-nums;
  font-feature-settings: 'tnum';
}
</style>
