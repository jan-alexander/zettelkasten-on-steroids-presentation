<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import {
  forceSimulation, forceLink, forceManyBody, forceCollide, forceX, forceY,
  type Simulation,
} from 'd3-force'

interface N {
  id: string; label: string; text: string
  x?: number; y?: number; vx?: number; vy?: number
  fx?: number | null; fy?: number | null
}
interface L { source: N | string; target: N | string }

const W = 780
const H = 432

// Atomare Zettel rund um Luhmanns eigene Themen (Vertrauen, Komplexität, Systeme).
const baseNodes: N[] = [
  { id: 'a', label: '21/3',  text: 'Vertrauen reduziert soziale Komplexität.' },
  { id: 'b', label: '21/3a', text: 'Komplexität = mehr Möglichkeiten als realisierbar.' },
  { id: 'c', label: '21/3b', text: 'Risiko: Vertrauen kann enttäuscht werden.' },
  { id: 'd', label: '21/3c', text: 'Vertrautheit ist nicht Vertrauen.' },
  { id: 'e', label: '48/2',  text: 'Ein System bildet eine Grenze zur Umwelt.' },
  { id: 'f', label: '48/2a', text: 'Sinn ist das Medium der Reduktion.' },
  { id: 'g', label: '9/8j',  text: 'Doppelte Kontingenz: Ego erwartet Alter.' },
  { id: 'h', label: '9/8k',  text: 'Erwartung von Erwartungen stabilisiert.' },
  { id: 'i', label: '57/4',  text: 'Geld als symbolisches Kommunikationsmedium.' },
  { id: 'j', label: '57/4b', text: 'Macht reduziert Kontingenz im Handeln.' },
]
// Verweise — inkl. weiter »Fernverweise« quer durch die Kästen (Luhmanns Trick).
const baseLinks: [string, string][] = [
  ['a', 'b'], ['a', 'c'], ['a', 'd'], ['b', 'f'],
  ['e', 'f'], ['e', 'g'], ['g', 'h'], ['f', 'h'],
  ['a', 'g'], ['d', 'g'], ['c', 'j'], ['i', 'j'], ['a', 'i'],
]
const folge: [string, string][] = [
  ['77/1', 'Anschlussfähigkeit als Selektionskriterium.'],
  ['77/2', 'Negation erzeugt neue Möglichkeiten.'],
  ['33/9', 'Beobachtung zweiter Ordnung.'],
  ['12/4', 'Autopoiesis: System reproduziert sich selbst.'],
  ['64/1', 'Zeit als Differenz von Vorher/Nachher.'],
  ['88/3', 'Form = Unterscheidung mit zwei Seiten.'],
]

let nodes: N[] = []
let links: L[] = []
let sim: Simulation<N, L> | null = null

const frame = ref(0)
const showLinks = ref(false)
const hovered = ref<string | null>(null)
const svgRef = ref<SVGSVGElement | null>(null)
let extra = 0

const reduce = typeof window !== 'undefined'
  && window.matchMedia?.('(prefers-reduced-motion: reduce)').matches

/* ---------------------------------------------------------- Hilfsfunktionen */

function thread(x1: number, y1: number, x2: number, y2: number) {
  const mx = (x1 + x2) / 2, my = (y1 + y2) / 2
  const len = Math.hypot(x2 - x1, y2 - y1)
  const sag = Math.min(30, len * 0.13)
  return `M${x1.toFixed(1)},${y1.toFixed(1)} Q${mx.toFixed(1)},${(my + sag).toFixed(1)} ${x2.toFixed(1)},${y2.toFixed(1)}`
}

const adj = computed(() => {
  const m: Record<string, Set<string>> = {}
  for (const n of nodes) m[n.id] = new Set()
  if (showLinks.value) {
    for (const l of links) {
      const s = (l.source as N).id, t = (l.target as N).id
      m[s]?.add(t); m[t]?.add(s)
    }
  }
  return m
})
function adjCount(id: string) { return adj.value[id]?.size ?? 0 }
function isNeighbor(id: string) {
  const h = hovered.value
  if (!h) return true
  return h === id || (adj.value[h]?.has(id) ?? false)
}

const renderNodes = computed(() => {
  frame.value
  return nodes.map(n => ({
    id: n.id, label: n.label, text: n.text,
    x: n.x ?? W / 2, y: n.y ?? H / 2,
  }))
})
const renderLinks = computed(() => {
  frame.value
  if (!showLinks.value) return []
  return links.map((l, i) => {
    const s = l.source as N, t = l.target as N
    return {
      i, d: thread(s.x!, s.y!, t.x!, t.y!),
      active: hovered.value === s.id || hovered.value === t.id,
      dim: hovered.value !== null && hovered.value !== s.id && hovered.value !== t.id,
    }
  })
})
const hoverNode = computed(() => renderNodes.value.find(n => n.id === hovered.value) || null)
const counts = computed(() => ({
  z: nodes.length,
  v: showLinks.value ? links.length : 0,
}))

/* ----------------------------------------------------------------- Simulation */

function applyLinkForce() {
  if (!sim) return
  if (showLinks.value) {
    sim.force('link', forceLink<N, L>(links).id(d => (d as N).id).distance(112).strength(0.45))
  } else {
    sim.force('link', null)
  }
}

function startSim() {
  sim?.stop()
  sim = forceSimulation(nodes)
    .force('charge', forceManyBody().strength(-280))
    .force('collide', forceCollide(34))
    .force('x', forceX(W / 2).strength(0.05))
    .force('y', forceY(H / 2).strength(0.07))
  applyLinkForce()
  sim.on('tick', () => {
    for (const n of nodes) {
      n.x = Math.max(54, Math.min(W - 54, n.x ?? W / 2))
      n.y = Math.max(40, Math.min(H - 36, n.y ?? H / 2))
    }
    frame.value++
  })
  sim.alpha(1).restart()
  if (reduce) { for (let k = 0; k < 220; k++) sim.tick(); sim.stop(); frame.value++ }
}

function build() {
  showLinks.value = false
  extra = 0
  nodes = baseNodes.map(n => ({
    ...n,
    x: W / 2 + (Math.random() - 0.5) * 320,
    y: H / 2 + (Math.random() - 0.5) * 230,
    fx: null, fy: null,
  }))
  const byId = Object.fromEntries(nodes.map(n => [n.id, n]))
  links = baseLinks.map(([s, t]) => ({ source: byId[s], target: byId[t] }))
  startSim()
}

function toggleLinks() {
  showLinks.value = !showLinks.value
  applyLinkForce()
  sim?.alpha(0.9).restart()
}

function addFolgezettel() {
  if (nodes.length === 0) return
  const src = nodes[Math.floor(Math.random() * nodes.length)]
  const [label, text] = folge[extra % folge.length]
  const node: N = {
    id: 'x' + extra, label, text,
    x: (src.x ?? W / 2) + (Math.random() - 0.5) * 50,
    y: (src.y ?? H / 2) + (Math.random() - 0.5) * 50,
    fx: null, fy: null,
  }
  extra++
  nodes.push(node)
  links.push({ source: node, target: src })
  showLinks.value = true
  sim?.nodes(nodes)
  applyLinkForce()
  sim?.alpha(0.9).restart()
}

/* ---------------------------------------------------------------------- Drag */

let dragId: string | null = null
function toSvg(e: PointerEvent) {
  const svg = svgRef.value as any
  if (!svg?.getScreenCTM) return { x: 0, y: 0 }
  const pt = svg.createSVGPoint()
  pt.x = e.clientX; pt.y = e.clientY
  const p = pt.matrixTransform(svg.getScreenCTM().inverse())
  return { x: p.x, y: p.y }
}
function onDown(e: PointerEvent, id: string) {
  dragId = id
  const n = nodes.find(n => n.id === id)
  if (!n) return
  const p = toSvg(e)
  n.fx = p.x; n.fy = p.y
  sim?.alphaTarget(0.3).restart()
  window.addEventListener('pointermove', onMove)
  window.addEventListener('pointerup', onUp)
}
function onMove(e: PointerEvent) {
  if (!dragId) return
  const n = nodes.find(n => n.id === dragId)
  if (!n) return
  const p = toSvg(e)
  n.fx = p.x; n.fy = p.y
}
function onUp() {
  if (dragId) {
    const n = nodes.find(n => n.id === dragId)
    if (n) { n.fx = null; n.fy = null }
  }
  dragId = null
  sim?.alphaTarget(0)
  window.removeEventListener('pointermove', onMove)
  window.removeEventListener('pointerup', onUp)
}

onMounted(build)
onBeforeUnmount(() => {
  sim?.stop()
  window.removeEventListener('pointermove', onMove)
  window.removeEventListener('pointerup', onUp)
})
</script>

<template>
  <div class="zg">
    <svg ref="svgRef" :viewBox="`0 0 ${W} ${H}`" class="canvas" preserveAspectRatio="xMidYMid meet">
      <!-- Verweise (der rote Faden) -->
      <g class="edges">
        <path
          v-for="e in renderLinks" :key="'e' + e.i" :d="e.d"
          class="thread" :class="{ active: e.active, dim: e.dim }"
        />
      </g>

      <!-- Zettel -->
      <g
        v-for="n in renderNodes" :key="n.id"
        :transform="`translate(${n.x},${n.y})`"
        class="node" :class="{ dim: !isNeighbor(n.id), hot: hovered === n.id }"
        @pointerdown.prevent="onDown($event, n.id)"
        @pointerenter="hovered = n.id"
        @pointerleave="hovered = null"
      >
        <circle class="halo" r="15" />
        <circle class="dot" r="6.5" />
        <text class="zid" x="12" y="3.5">{{ n.label }}</text>
      </g>

      <!-- Hover-Karte -->
      <foreignObject
        v-if="hoverNode"
        :x="Math.max(6, Math.min(W - 232, hoverNode.x + 16))"
        :y="Math.max(6, Math.min(H - 104, hoverNode.y - 54))"
        width="226" height="98" class="tip-fo"
      >
        <div class="tip">
          <div class="tip-id">{{ hoverNode.label }}</div>
          <div class="tip-text">{{ hoverNode.text }}</div>
          <div class="tip-meta">{{ adjCount(hoverNode.id) }} Verweise</div>
        </div>
      </foreignObject>
    </svg>

    <div class="bar">
      <button class="btn primary" @click="toggleLinks">
        {{ showLinks ? '✕ Verweise lösen' : '✚ Verweise knüpfen' }}
      </button>
      <button class="btn" @click="addFolgezettel">＋ Folgezettel</button>
      <button class="btn ghost" @click="build">↺ Zurücksetzen</button>
      <span class="count">
        <b>{{ counts.z }}</b> Zettel<span class="mid">·</span><b class="t">{{ counts.v }}</b> Verweise
      </span>
      <span class="hint">Knoten ziehen · überfahren zum Navigieren</span>
    </div>
  </div>
</template>

<style scoped>
.zg { width: 100%; }

.canvas {
  width: 100%;
  height: auto;
  border: 1px solid rgba(241, 234, 217, 0.14);
  border-radius: 8px;
  background:
    radial-gradient(120% 120% at 50% 30%, rgba(194,58,43,0.06), transparent 60%),
    rgba(241, 234, 217, 0.02);
  touch-action: none;
  user-select: none;
}

/* Verweise */
.thread {
  fill: none;
  stroke: var(--thread-bright);
  stroke-width: 1.6;
  stroke-linecap: round;
  opacity: 0.62;
  transition: opacity 0.18s ease, stroke-width 0.18s ease;
}
.thread.active { opacity: 1; stroke-width: 2.6; }
.thread.dim { opacity: 0.16; }

/* Zettel */
.node { cursor: grab; }
.node:active { cursor: grabbing; }
.halo { fill: var(--thread-bright); opacity: 0; transition: opacity 0.18s ease; }
.node.hot .halo { opacity: 0.14; }
.dot {
  fill: var(--paper);
  stroke: var(--thread-bright);
  stroke-width: 1.6;
  transition: r 0.15s ease, fill 0.15s ease;
}
.node.hot .dot { fill: var(--thread-bright); stroke: var(--paper); }
.zid {
  font-family: var(--font-mono);
  font-size: 11px;
  fill: color-mix(in srgb, var(--paper) 82%, transparent);
  pointer-events: none;
}
.node.hot .zid { fill: var(--paper); font-weight: 600; }
.node.dim { opacity: 0.26; }
.node.dim .zid { fill: color-mix(in srgb, var(--paper) 40%, transparent); }

/* Hover-Karte */
.tip-fo { pointer-events: none; overflow: visible; }
.tip {
  background: var(--ink-deep-2);
  border: 1px solid color-mix(in srgb, var(--thread-bright) 45%, transparent);
  border-left: 3px solid var(--thread-bright);
  border-radius: 6px;
  padding: 0.5rem 0.6rem;
  box-shadow: 0 14px 30px -16px rgba(0, 0, 0, 0.8);
}
.tip-id {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--thread-bright);
  letter-spacing: 0.02em;
}
.tip-text {
  font-family: var(--font-body);
  font-size: 0.82rem;
  color: var(--paper);
  line-height: 1.25;
  margin: 0.18rem 0 0.3rem;
}
.tip-meta {
  font-family: var(--font-mono);
  font-size: 0.66rem;
  color: color-mix(in srgb, var(--paper) 55%, transparent);
}

/* Steuerleiste */
.bar {
  display: flex;
  align-items: center;
  gap: 0.55rem;
  margin-top: 0.85rem;
  flex-wrap: wrap;
}
.btn {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  color: var(--paper);
  background: rgba(241, 234, 217, 0.08);
  border: 1px solid rgba(241, 234, 217, 0.2);
  border-radius: 6px;
  padding: 0.35rem 0.7rem;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease, transform 0.1s ease;
}
.btn:hover { background: rgba(241, 234, 217, 0.16); }
.btn:active { transform: translateY(1px); }
.btn.primary {
  color: var(--paper);
  background: color-mix(in srgb, var(--thread) 78%, transparent);
  border-color: var(--thread-bright);
}
.btn.primary:hover { background: var(--thread); }
.btn.ghost { opacity: 0.8; }
.count {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  color: color-mix(in srgb, var(--paper) 70%, transparent);
  margin-left: 0.3rem;
}
.count b { color: var(--paper); }
.count b.t { color: var(--thread-bright); }
.count .mid { margin: 0 0.5em; opacity: 0.4; }
.hint {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: color-mix(in srgb, var(--paper) 45%, transparent);
  margin-left: auto;
}
</style>
