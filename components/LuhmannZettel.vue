<script setup lang="ts">
import { reactive, ref, computed } from 'vue'

interface Zettel {
  id: string
  text: string
  children: Zettel[]
}

/* ---- Saat-Baum (immer frisch klonen, keine geteilten Referenzen) ---- */
function seed(): Zettel[] {
  return [
    {
      id: '1',
      text: 'Vertrauen reduziert soziale Komplexität',
      children: [
        { id: '1a', text: 'Vertrauen ist riskante Vorleistung', children: [] },
        { id: '1b', text: 'Misstrauen ist sein funktionales Äquivalent', children: [] },
      ],
    },
    {
      id: '2',
      text: 'Doppelte Kontingenz: Ego erwartet Alters Erwartung',
      children: [],
    },
  ]
}

const tree = reactive<Zettel[]>(seed())
const selected = ref<string>('1')
const flashing = ref<string | null>(null)
let flashTimer: number | undefined

/* ----------------------- Luhmanns ID-Arithmetik ----------------------- */
function splitTrailing(id: string): [string, string] {
  const m = id.match(/^(.*?)(\d+|[a-z]+)$/)
  if (!m) return ['', id]
  return [m[1], m[2]]
}
function endsWithDigit(id: string): boolean {
  return /\d$/.test(id)
}
function incLetters(s: string): string {
  const arr = s.split('')
  let i = arr.length - 1
  while (i >= 0) {
    if (arr[i] === 'z') { arr[i] = 'a'; i-- }
    else { arr[i] = String.fromCharCode(arr[i].charCodeAt(0) + 1); return arr.join('') }
  }
  return 'a' + arr.join('')
}
function incSeg(id: string): string {
  const [prefix, seg] = splitTrailing(id)
  if (/^\d+$/.test(seg)) return prefix + String(parseInt(seg, 10) + 1)
  return prefix + incLetters(seg)
}
function childId(id: string): string {
  // Ziffer -> Buchstabe -> Ziffer …  (1 → 1a → 1a1 → 1a1a)
  return endsWithDigit(id) ? id + 'a' : id + '1'
}
function nextFree(candidate: string, taken: Set<string>): string {
  let c = candidate
  while (taken.has(c)) c = incSeg(c)
  return c
}

/* --------------------------- Baum-Navigation -------------------------- */
function locate(
  id: string,
  nodes: Zettel[] = tree,
): { node: Zettel; siblings: Zettel[]; index: number } | null {
  for (let i = 0; i < nodes.length; i++) {
    if (nodes[i].id === id) return { node: nodes[i], siblings: nodes, index: i }
    const found = locate(id, nodes[i].children)
    if (found) return found
  }
  return null
}

interface Row { node: Zettel; depth: number }
function flatten(nodes: Zettel[], depth = 0, acc: Row[] = []): Row[] {
  for (const n of nodes) {
    acc.push({ node: n, depth })
    flatten(n.children, depth + 1, acc)
  }
  return acc
}
const rows = computed<Row[]>(() => flatten(tree))

/* ------------------------------ Vorschau ------------------------------ */
const folgePreview = computed(() => {
  const loc = locate(selected.value)
  if (!loc) return ''
  const ids = new Set(loc.node.children.map((c) => c.id))
  return nextFree(childId(loc.node.id), ids)
})
const nebenPreview = computed(() => {
  const loc = locate(selected.value)
  if (!loc) return ''
  const ids = new Set(loc.siblings.map((s) => s.id))
  return nextFree(incSeg(loc.node.id), ids)
})

/* ------------------------------ Texte --------------------------------- */
const pool = [
  'Sinn ist die Einheit von Aktualität und Möglichkeit',
  'Kommunikation ist unwahrscheinlich',
  'Autopoiesis: das System erzeugt seine Elemente selbst',
  'Beobachtung zweiter Ordnung',
  'Strukturelle Kopplung von System und Umwelt',
  'Geld als symbolisch generalisiertes Medium',
  'Macht erhöht die Folgebereitschaft',
  'Recht stabilisiert normative Erwartungen',
  'Form ist die Differenz, die sie markiert',
  'Kontingenz: alles könnte auch anders sein',
]
let poolIdx = 0
function nextText(): string {
  const t = pool[poolIdx % pool.length]
  poolIdx++
  return t
}

/* ------------------------------ Aktionen ------------------------------ */
function pulse(id: string) {
  flashing.value = id
  if (flashTimer) clearTimeout(flashTimer)
  flashTimer = window.setTimeout(() => { flashing.value = null }, 1500)
}

function addFolge() {
  const loc = locate(selected.value)
  if (!loc) return
  const ids = new Set(loc.node.children.map((c) => c.id))
  const id = nextFree(childId(loc.node.id), ids)
  loc.node.children.push({ id, text: nextText(), children: [] })
  selected.value = id
  pulse(id)
}

function addNeben() {
  const loc = locate(selected.value)
  if (!loc) return
  const ids = new Set(loc.siblings.map((s) => s.id))
  const id = nextFree(incSeg(loc.node.id), ids)
  loc.siblings.splice(loc.index + 1, 0, { id, text: nextText(), children: [] })
  selected.value = id
  pulse(id)
}

function reset() {
  tree.splice(0, tree.length, ...seed())
  selected.value = '1'
  poolIdx = 0
  flashing.value = null
}
</script>

<template>
  <div class="lz">
    <div class="lz-tree" role="tree" aria-label="Luhmanns Zettelkasten">
      <button
        v-for="row in rows"
        :key="row.node.id"
        class="lz-row"
        :class="{ sel: selected === row.node.id, flash: flashing === row.node.id }"
        :style="{ paddingLeft: 0.7 + row.depth * 1.6 + 'rem' }"
        role="treeitem"
        :aria-selected="selected === row.node.id"
        @click="selected = row.node.id"
      >
        <span class="lz-id mono">{{ row.node.id }}</span>
        <span class="lz-text">{{ row.node.text }}</span>
      </button>
    </div>

    <div class="lz-side">
      <div class="lz-sel">
        <div class="lz-sel-label">ausgewählt</div>
        <div class="lz-sel-id mono">{{ selected }}</div>
      </div>

      <div class="lz-actions">
        <button class="lz-btn folge" @click="addFolge">
          <span class="lz-btn-main">↳ Folgezettel</span>
          <span class="lz-btn-hint mono">wird {{ folgePreview }}</span>
        </button>
        <button class="lz-btn neben" @click="addNeben">
          <span class="lz-btn-main">→ Nebenzettel</span>
          <span class="lz-btn-hint mono">wird {{ nebenPreview }}</span>
        </button>
        <button class="lz-btn ghost" @click="reset">↺ Zurücksetzen</button>
      </div>

      <p class="lz-note">
        Keine Signatur wird je neu vergeben — neue Gedanken hängen sich
        <em>zwischen</em> die alten.
      </p>
    </div>
  </div>
</template>

<style scoped>
.lz {
  display: grid;
  grid-template-columns: 1.35fr 0.95fr;
  gap: 1.4rem;
  align-items: start;
  font-family: var(--font-body);
}

/* ---- Baum ---- */
.lz-tree {
  background: var(--paper-2);
  border: 1px solid var(--paper-edge);
  border-radius: 4px;
  padding: 0.5rem;
  box-shadow: 3px 4px 0 rgba(34, 30, 22, 0.06);
  display: flex;
  flex-direction: column;
  gap: 0.18rem;
  min-height: 320px;
}
.lz-row {
  display: flex;
  align-items: baseline;
  gap: 0.7rem;
  width: 100%;
  text-align: left;
  background: transparent;
  border: 0;
  border-left: 3px solid transparent;
  border-radius: 3px;
  padding: 0.4rem 0.6rem;
  cursor: pointer;
  font-size: 0.95rem;
  color: var(--ink);
  transition: background 0.14s ease, border-color 0.14s ease;
}
.lz-row:hover { background: rgba(194, 58, 43, 0.06); }
.lz-row.sel {
  background: rgba(194, 58, 43, 0.10);
  border-left-color: var(--thread);
}
.lz-row.flash { animation: lzflash 1.5s ease-out; }
@keyframes lzflash {
  0% { background: var(--thread); color: var(--paper-2); }
  100% { background: rgba(194, 58, 43, 0.10); color: var(--ink); }
}
.lz-id {
  flex: none;
  min-width: 3.2rem;
  font-size: 0.86rem;
  font-weight: 600;
  color: var(--thread);
  letter-spacing: 0.01em;
}
.lz-row.flash .lz-id { color: inherit; }
.lz-text { line-height: 1.3; }

/* ---- Seitenpanel ---- */
.lz-side { display: flex; flex-direction: column; gap: 1rem; }
.lz-sel {
  border: 1px dashed var(--paper-edge);
  border-radius: 4px;
  padding: 0.7rem 0.9rem;
  background: var(--paper-2);
}
.lz-sel-label {
  font-family: var(--font-mono);
  font-size: 0.66rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--faded);
}
.lz-sel-id {
  font-size: 1.7rem;
  font-weight: 600;
  color: var(--ink-deep);
  line-height: 1.1;
  margin-top: 0.1rem;
}

.lz-actions { display: flex; flex-direction: column; gap: 0.55rem; }
.lz-btn {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.1rem;
  border: 1.5px solid var(--ink);
  background: var(--paper-2);
  border-radius: 4px;
  padding: 0.6rem 0.85rem;
  cursor: pointer;
  transition: transform 0.1s ease, box-shadow 0.1s ease, background 0.12s ease;
  box-shadow: 2px 2px 0 var(--ink);
}
.lz-btn:hover { transform: translate(-1px, -1px); box-shadow: 3px 3px 0 var(--ink); }
.lz-btn:active { transform: translate(1px, 1px); box-shadow: 1px 1px 0 var(--ink); }
.lz-btn-main { font-weight: 600; font-size: 0.98rem; color: var(--ink); }
.lz-btn-hint { font-size: 0.74rem; color: var(--faded); }
.lz-btn.folge { border-color: var(--thread); box-shadow: 2px 2px 0 var(--thread); }
.lz-btn.folge:hover { box-shadow: 3px 3px 0 var(--thread); }
.lz-btn.folge .lz-btn-main { color: var(--thread); }
.lz-btn.neben { border-color: var(--green); box-shadow: 2px 2px 0 var(--green); }
.lz-btn.neben:hover { box-shadow: 3px 3px 0 var(--green); }
.lz-btn.neben .lz-btn-main { color: var(--green); }
.lz-btn.ghost {
  border-style: dashed;
  border-color: var(--faded);
  box-shadow: none;
  background: transparent;
  flex-direction: row;
  align-items: center;
}
.lz-btn.ghost:hover { box-shadow: none; transform: none; background: rgba(0, 0, 0, 0.03); }
.lz-btn.ghost .lz-btn-main { color: var(--faded); font-weight: 500; }

.lz-note {
  font-size: 0.88rem;
  line-height: 1.42;
  color: var(--ink-soft);
  border-left: 3px solid var(--thread);
  padding-left: 0.8rem;
  margin: 0;
}
.lz-note em { color: var(--thread); font-style: italic; }

@media (max-width: 820px) {
  .lz { grid-template-columns: 1fr; }
}
</style>
