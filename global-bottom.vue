<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total, currentSlideRoute } = useNav()

// Luhmann-artige, verzweigende Zettel-IDs in Lesereihenfolge.
// Jeder Slide bekommt seine eigene »Signatur« — wie ein echter Zettel.
const ids: string[] = [
  '',          // 1  Cover (keine Fußzeile)
  '1',         // 2
  '1/1',       // 3
  '1/1a',      // 4
  '1/2',       // 5
  '2',         // 6
  '2/1',       // 7
  '2/1a',      // 8  Graph-Demo
  '2/2',       // 9
  '3',         // 10 Baum vs. Graph
  '3/1',       // 11
  '4',         // 12 Graphdatenbank
  '4/1',       // 13
  '4/2',       // 14
  '5',         // 15 Tana
  '5/1',       // 16
  '5/1a',      // 17 Tana-Demo
  '6',         // 18 on steroids
  '6/1',       // 19
  '7',         // 20 Schluss
  '7/1', '7/2', '8', '8/1', '9', '9/1', '9/2', '10',
]

const hidden = computed(() => currentPage.value === 1)
const zid = computed(() => ids[currentPage.value - 1] || String(currentPage.value))
const onInk = computed(() => {
  const cls = (currentSlideRoute.value?.meta?.slide?.frontmatter?.class as string) || ''
  return cls.includes('ink')
})
</script>

<template>
  <footer v-if="!hidden" class="zk-footer" :class="{ 'on-ink': onInk }">
    <div class="thread-line" />
    <div class="row">
      <span class="left mono">der rote Faden<span class="dots">·····</span></span>
      <span class="right mono">
        Zettel <b>{{ zid }}</b><span class="sep">·</span>{{ currentPage }}/{{ total }}
      </span>
    </div>
  </footer>
</template>

<style scoped>
.zk-footer {
  position: absolute;
  left: 0; right: 0; bottom: 0;
  padding: 0 3.2rem 0.7rem;
  pointer-events: none;
  z-index: 5;
}
.thread-line {
  height: 1px;
  background: linear-gradient(
    to right,
    transparent,
    color-mix(in srgb, var(--thread) 55%, transparent) 12%,
    color-mix(in srgb, var(--thread) 55%, transparent) 88%,
    transparent
  );
  margin-bottom: 0.4rem;
}
.row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  font-size: 0.66rem;
  letter-spacing: 0.06em;
}
.left  { color: var(--faded); text-transform: lowercase; }
.dots  { color: var(--thread); margin-left: 0.5em; letter-spacing: 0.3em; }
.right { color: var(--faded); }
.right b { color: var(--thread); font-weight: 600; }
.sep { margin: 0 0.5em; opacity: 0.5; }

.on-ink .left  { color: color-mix(in srgb, var(--paper) 52%, transparent); }
.on-ink .right { color: color-mix(in srgb, var(--paper) 52%, transparent); }
.on-ink .dots,
.on-ink .right b { color: var(--thread-bright); }
</style>
