<script setup lang="ts">
import { reactive, computed } from 'vue'

interface Ctx { id: string; label: string; x: number; y: number }

const contexts: Ctx[] = [
  { id: 'soz',   label: 'Soziologie',  x: 172, y: 38 },
  { id: 'psy',   label: 'Psychologie', x: 312, y: 158 },
  { id: 'oek',   label: 'Ökonomie',    x: 172, y: 278 },
  { id: 'recht', label: 'Recht',       x: 32,  y: 158 },
]
const CX = 172, CY = 158

// Standardmäßig alle vier gewählt: die Pointe ist sofort sichtbar.
const sel = reactive(new Set<string>(['soz', 'psy', 'oek', 'recht']))
function toggle(id: string) { sel.has(id) ? sel.delete(id) : sel.add(id) }

// Der Baum kann nur EINEN Ablageort vergeben (der erste in fixer Reihenfolge).
const home = computed(() => contexts.find(c => sel.has(c.id)) || null)
const severed = computed(() => contexts.filter(c => sel.has(c.id) && c.id !== home.value?.id))

function thread(x1: number, y1: number, x2: number, y2: number) {
  const mx = (x1 + x2) / 2, my = (y1 + y2) / 2
  const len = Math.hypot(x2 - x1, y2 - y1)
  return `M${x1},${y1} Q${mx},${my + Math.min(22, len * 0.12)} ${x2},${y2}`
}
const graphThreads = computed(() =>
  contexts.filter(c => sel.has(c.id)).map(c => ({ id: c.id, d: thread(CX, CY, c.x, c.y) })))
</script>

<template>
  <div class="bvg">
    <div class="toolbar">
      <span class="prompt"><span class="ref">Vertrauen</span> verknüpfen mit:</span>
      <button
        v-for="c in contexts" :key="c.id"
        class="pill" :class="{ on: sel.has(c.id) }"
        @click="toggle(c.id)"
      >{{ c.label }}</button>
    </div>

    <div class="grid">
      <!-- ORDNERBAUM -->
      <section class="panel">
        <header class="phead"><span class="dot tree" />Ordnerbaum</header>
        <div class="tree">
          <div v-for="c in contexts" :key="c.id" class="folder">
            <div class="frow">
              <span class="fi">▸</span><span class="fname">{{ c.label }}</span>
            </div>
            <div v-if="home && home.id === c.id" class="leaf">
              <span class="bullet" />Vertrauen
            </div>
            <div v-else class="leaf empty">—</div>
          </div>

          <div v-if="severed.length" class="severed">
            <span class="sci">✂</span>
            <span>
              gekappt:
              <s v-for="c in severed" :key="c.id" class="cut">{{ c.label }}</s>
            </span>
          </div>
          <div v-else-if="!home" class="severed">
            <span class="sci">⚠</span><span>nirgends abgelegt — unauffindbar</span>
          </div>
        </div>
        <footer class="pfoot">Ein Zettel — <b>ein</b> Ort.</footer>
      </section>

      <!-- GRAPH -->
      <section class="panel">
        <header class="phead"><span class="dot graph" />Graph</header>
        <svg viewBox="0 0 344 316" class="gsvg">
          <g class="edges">
            <path v-for="t in graphThreads" :key="t.id" :d="t.d" class="gthread" />
          </g>
          <!-- Kontexte -->
          <g
            v-for="c in contexts" :key="c.id"
            :transform="`translate(${c.x},${c.y})`"
            class="ctx" :class="{ off: !sel.has(c.id) }"
          >
            <rect x="-46" y="-15" width="92" height="30" rx="15" class="ctxbg" />
            <text class="ctxt" y="4">{{ c.label }}</text>
          </g>
          <!-- Zettel im Zentrum -->
          <g :transform="`translate(${CX},${CY})`" class="center">
            <rect x="-44" y="-17" width="88" height="34" rx="6" class="cbg" />
            <text class="ct" y="4">Vertrauen</text>
          </g>
        </svg>
        <footer class="pfoot">Ein Zettel — <b>viele</b> Kontexte.</footer>
      </section>
    </div>
  </div>
</template>

<style scoped>
.bvg { width: 100%; }

.toolbar {
  display: flex; align-items: center; gap: 0.45rem; flex-wrap: wrap;
  margin-bottom: 0.9rem;
}
.prompt {
  font-family: var(--font-body); font-size: 0.92rem;
  color: var(--ink-soft); margin-right: 0.3rem;
}
.pill {
  font-family: var(--font-mono); font-size: 0.78rem;
  color: var(--faded);
  background: transparent;
  border: 1px solid var(--paper-edge);
  border-radius: 999px; padding: 0.26rem 0.7rem; cursor: pointer;
  transition: all 0.14s ease;
}
.pill:hover { border-color: var(--thread); }
.pill.on {
  color: var(--thread);
  background: color-mix(in srgb, var(--thread) 10%, var(--paper));
  border-color: var(--thread);
}

.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2rem; }

.panel {
  background: var(--paper-2);
  border: 1px solid var(--paper-edge);
  border-radius: 8px;
  padding: 0.9rem 1rem 0.8rem;
  display: flex; flex-direction: column;
}
.phead {
  font-family: var(--font-mono); font-size: 0.72rem;
  letter-spacing: 0.14em; text-transform: uppercase; color: var(--faded);
  display: flex; align-items: center; gap: 0.5em; margin-bottom: 0.7rem;
}
.dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; }
.dot.tree { background: var(--green); }
.dot.graph { background: var(--thread); }

/* Baum */
.tree { flex: 1; min-height: 252px; }
.folder { margin-bottom: 0.3rem; }
.frow {
  display: flex; align-items: center; gap: 0.4em;
  font-family: var(--font-body); color: var(--ink);
}
.fi { color: var(--green); font-size: 0.8em; }
.fname { font-weight: 600; }
.leaf {
  margin: 0.15rem 0 0.15rem 1.3rem;
  display: flex; align-items: center; gap: 0.45em;
  font-family: var(--font-body); font-size: 0.92rem; color: var(--ink-soft);
}
.bullet {
  width: 7px; height: 7px; border-radius: 50%;
  border: 1.5px solid var(--thread); display: inline-block;
}
.leaf.empty { color: var(--faded); opacity: 0.6; }

.severed {
  margin-top: 0.7rem; padding-top: 0.6rem;
  border-top: 1px dashed color-mix(in srgb, var(--thread) 45%, transparent);
  display: flex; align-items: flex-start; gap: 0.5em;
  font-family: var(--font-mono); font-size: 0.76rem; color: var(--thread);
}
.sci { font-size: 1em; }
.cut { margin-right: 0.5em; text-decoration-color: var(--thread); }

/* Graph */
.gsvg { width: 100%; height: auto; min-height: 252px; }
.gthread {
  fill: none; stroke: var(--thread); stroke-width: 2;
  stroke-linecap: round; opacity: 0.8;
}
.ctxbg {
  fill: color-mix(in srgb, var(--green) 12%, var(--paper-2));
  stroke: color-mix(in srgb, var(--green) 50%, transparent); stroke-width: 1;
}
.ctxt {
  font-family: var(--font-body); font-size: 12px; font-weight: 600;
  fill: var(--green); text-anchor: middle;
}
.ctx.off { opacity: 0.32; }
.ctx.off .ctxbg { stroke-dasharray: 3 3; }
.cbg {
  fill: var(--paper); stroke: var(--thread); stroke-width: 1.6;
  filter: drop-shadow(0 4px 10px rgba(34,30,22,0.18));
}
.ct {
  font-family: var(--font-display); font-size: 14px; font-weight: 600;
  fill: var(--ink); text-anchor: middle;
}

.pfoot {
  margin-top: 0.7rem; font-family: var(--font-mono); font-size: 0.74rem;
  color: var(--faded);
}
.pfoot b { color: var(--ink); }

@media (max-width: 900px) {
  .grid { grid-template-columns: 1fr; }
}
</style>
