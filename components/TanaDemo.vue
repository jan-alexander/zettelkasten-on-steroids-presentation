<script setup lang="ts">
import { ref, reactive, computed } from 'vue'

interface Node {
  id: number
  title: string
  disziplin: string
  ref?: string      // Titel des referenzierten Knotens
  fresh?: boolean
}

let uid = 100

// Anfangsbestand: ein paar #Konzept-Knoten aus Luhmanns Themenwelt.
const nodes = reactive<Node[]>([
  { id: 1, title: 'Vertrauen',           disziplin: 'Soziologie',    ref: 'Komplexität' },
  { id: 2, title: 'Komplexität',         disziplin: 'Systemtheorie' },
  { id: 3, title: 'Doppelte Kontingenz', disziplin: 'Soziologie',    ref: 'Vertrauen' },
  { id: 4, title: 'Macht',               disziplin: 'Soziologie',    ref: 'Komplexität' },
])

// Warteschlange: jeder Klick lässt ein neues Konzept »entstehen«.
const queue: Omit<Node, 'id'>[] = [
  { title: 'Autopoiesis',            disziplin: 'Soziologie',       ref: 'Komplexität' },
  { title: 'Sinn',                   disziplin: 'Soziologie',       ref: 'Komplexität' },
  { title: 'Beobachtung 2. Ordnung', disziplin: 'Erkenntnistheorie' },
  { title: 'Strukturelle Kopplung',  disziplin: 'Systemtheorie',    ref: 'Autopoiesis' },
]
const qi = ref(0)
const canAdd = computed(() => qi.value < queue.length)
const justId = ref<number | null>(null)

function addNode() {
  if (!canAdd.value) return
  const n = queue[qi.value++]
  const created: Node = { id: ++uid, ...n }
  nodes.push(created)
  justId.value = created.id
  if (typeof window !== 'undefined') {
    window.setTimeout(() => {
      if (justId.value === created.id) justId.value = null
    }, 1600)
  }
}

function reset() {
  nodes.splice(4) // alles nach den vier Ausgangsknoten entfernen
  qi.value = 0
  justId.value = null
}

// Die »Search node« — eine lebende Abfrage über das Feld »Disziplin«.
const filters = ['Soziologie', 'Systemtheorie', 'alle'] as const
const filter = ref<typeof filters[number]>('Soziologie')
const results = computed(() =>
  nodes.filter(n => (filter.value === 'alle' ? true : n.disziplin === filter.value)),
)
</script>

<template>
  <div class="tana">
    <!-- Fenster-Kopf: evoziert die App -->
    <div class="bar">
      <span class="dot r" /><span class="dot y" /><span class="dot g" />
      <span class="bar-title mono">tana · Knowledge Graph</span>
    </div>

    <div class="cols">
      <!-- ───────────── Outline ───────────── -->
      <div class="outline">
        <div class="col-label mono">// outline</div>

        <div
          v-for="n in nodes"
          :key="n.id"
          class="node"
          :class="{ fresh: n.id === justId }"
        >
          <span class="bullet" />
          <div class="node-main">
            <span class="title">{{ n.title }}</span>
            <span class="chip tag">#Konzept</span>
            <span class="chip field">Disziplin: {{ n.disziplin }}</span>
            <span v-if="n.ref" class="chip ref">→ {{ n.ref }}</span>
          </div>
        </div>

        <div class="add-row">
          <button class="btn" :disabled="!canAdd" @click="addNode">
            + Konzept hinzufügen
          </button>
          <button class="btn ghost" @click="reset">Zurücksetzen</button>
          <span v-if="!canAdd" class="exhausted mono">— alle erfasst —</span>
        </div>
      </div>

      <!-- ───────────── Search node ───────────── -->
      <div class="search">
        <div class="col-label mono">// search node</div>

        <div class="query">
          <span class="q-tag tag">#Konzept</span>
          <span class="q-where mono">where</span>
          <div class="seg">
            <button
              v-for="f in filters"
              :key="f"
              class="seg-btn"
              :class="{ on: filter === f }"
              @click="filter = f"
            >{{ f === 'alle' ? 'Disziplin: *' : f }}</button>
          </div>
        </div>

        <div class="live">
          <span class="pulse" />
          <span class="live-label mono">live · {{ results.length }} Treffer</span>
        </div>

        <transition-group name="pop" tag="div" class="hits">
          <div v-for="n in results" :key="n.id" class="hit">
            <span class="hit-dot" />
            <span class="hit-title">{{ n.title }}</span>
            <span class="hit-disz mono">{{ n.disziplin }}</span>
          </div>
        </transition-group>

        <div class="note mono">
          Kein Eintrag von Hand gepflegt.<br />Das Register schreibt sich selbst.
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tana {
  --t-bg: #14110B;
  --t-card: #1C1810;
  --t-line: rgba(241, 234, 217, 0.10);
  --t-fg: #ECE3D0;
  --t-dim: rgba(236, 227, 208, 0.5);
  width: 100%;
  background: var(--t-bg);
  border: 1px solid var(--t-line);
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 30px 60px -30px rgba(0, 0, 0, 0.7);
  font-family: var(--font-body);
  color: var(--t-fg);
}

/* Fensterleiste */
.bar {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.5rem 0.8rem;
  background: #100D08;
  border-bottom: 1px solid var(--t-line);
}
.dot { width: 0.62rem; height: 0.62rem; border-radius: 50%; }
.dot.r { background: #E0533F; }
.dot.y { background: #D9A441; }
.dot.g { background: #5E9B79; }
.bar-title { margin-left: 0.5rem; font-size: 0.72rem; color: var(--t-dim); }

.cols { display: grid; grid-template-columns: 1.25fr 1fr; }
.col-label {
  font-size: 0.66rem;
  letter-spacing: 0.12em;
  color: var(--t-dim);
  margin-bottom: 0.7rem;
  text-transform: uppercase;
}

/* Outline-Spalte */
.outline { padding: 1rem 1.1rem; border-right: 1px solid var(--t-line); }
.node {
  display: flex;
  align-items: flex-start;
  gap: 0.55rem;
  padding: 0.34rem 0.4rem;
  border-radius: 6px;
  transition: background 0.3s ease;
}
.node.fresh { background: color-mix(in srgb, var(--thread) 22%, transparent); }
.bullet {
  flex: none;
  width: 0.5rem; height: 0.5rem;
  margin-top: 0.45rem;
  border-radius: 50%;
  background: var(--t-fg);
  opacity: 0.65;
}
.node-main { display: flex; flex-wrap: wrap; align-items: center; gap: 0.35rem; }
.title { font-size: 0.92rem; font-weight: 600; margin-right: 0.15rem; }

/* Chips erben die globalen Pill-Farben, hier nur dunkler Grund-Tweak */
.chip { line-height: 1.5; }
.chip.tag {
  color: var(--green-bright);
  background: color-mix(in srgb, var(--green) 26%, var(--t-bg));
  border-color: color-mix(in srgb, var(--green-bright) 42%, transparent);
}
.chip.field {
  color: var(--blue-bright);
  background: color-mix(in srgb, var(--blue) 24%, var(--t-bg));
  border-color: color-mix(in srgb, var(--blue-bright) 42%, transparent);
}
.chip.ref { color: var(--thread-bright); border-color: var(--thread-bright); }

.add-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.9rem;
  padding-top: 0.8rem;
  border-top: 1px dashed var(--t-line);
}
.btn {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  color: var(--paper);
  background: color-mix(in srgb, var(--thread) 80%, transparent);
  border: 1px solid var(--thread-bright);
  border-radius: 6px;
  padding: 0.34rem 0.7rem;
  cursor: pointer;
  transition: background 0.15s ease, transform 0.05s ease;
}
.btn:hover { background: var(--thread); }
.btn:active { transform: translateY(1px); }
.btn:disabled { opacity: 0.4; cursor: not-allowed; }
.btn.ghost {
  color: var(--t-dim);
  background: transparent;
  border-color: var(--t-line);
}
.btn.ghost:hover { background: rgba(241, 234, 217, 0.06); color: var(--t-fg); }
.exhausted { font-size: 0.68rem; color: var(--t-dim); margin-left: auto; }

/* Search-Spalte */
.search { padding: 1rem 1.1rem; background: #110E09; }
.query {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
  margin-bottom: 0.7rem;
}
.q-where { font-size: 0.74rem; color: var(--t-dim); }
.seg {
  display: inline-flex;
  border: 1px solid var(--t-line);
  border-radius: 6px;
  overflow: hidden;
}
.seg-btn {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: var(--t-dim);
  background: transparent;
  border: none;
  padding: 0.22rem 0.5rem;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
}
.seg-btn:not(:last-child) { border-right: 1px solid var(--t-line); }
.seg-btn.on { color: var(--paper); background: color-mix(in srgb, var(--blue) 55%, transparent); }

.live { display: flex; align-items: center; gap: 0.45rem; margin-bottom: 0.6rem; }
.pulse {
  width: 0.5rem; height: 0.5rem; border-radius: 50%;
  background: var(--green-bright);
  box-shadow: 0 0 0 0 color-mix(in srgb, var(--green-bright) 70%, transparent);
  animation: pulse 1.8s infinite;
}
@keyframes pulse {
  0%   { box-shadow: 0 0 0 0 color-mix(in srgb, var(--green-bright) 60%, transparent); }
  70%  { box-shadow: 0 0 0 0.5rem transparent; }
  100% { box-shadow: 0 0 0 0 transparent; }
}
.live-label { font-size: 0.7rem; color: var(--green-bright); }

.hits { display: flex; flex-direction: column; gap: 0.3rem; min-height: 5.5rem; }
.hit {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.32rem 0.5rem;
  background: var(--t-card);
  border: 1px solid var(--t-line);
  border-left: 2px solid var(--thread);
  border-radius: 5px;
}
.hit-dot {
  width: 0.36rem; height: 0.36rem; border-radius: 50%;
  background: var(--thread-bright);
}
.hit-title { font-size: 0.84rem; font-weight: 600; }
.hit-disz { font-size: 0.66rem; color: var(--t-dim); margin-left: auto; }

.note {
  margin-top: 0.9rem;
  padding-top: 0.7rem;
  border-top: 1px dashed var(--t-line);
  font-size: 0.68rem;
  line-height: 1.5;
  color: var(--t-dim);
}

/* Eintritt neuer Treffer */
.pop-enter-active { transition: all 0.45s cubic-bezier(0.2, 0.9, 0.3, 1.2); }
.pop-enter-from { opacity: 0; transform: translateX(-8px) scale(0.96); }
.pop-leave-active { transition: all 0.25s ease; position: absolute; }
.pop-leave-to { opacity: 0; }
.pop-move { transition: transform 0.3s ease; }

@media (prefers-reduced-motion: reduce) {
  .pulse { animation: none; }
  .pop-enter-active, .pop-leave-active, .pop-move { transition: none; }
}
</style>
