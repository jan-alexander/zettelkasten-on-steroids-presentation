# Zettelkasten on Steroids

Ein interaktiver **Slidev**-Vortrag (~30 Minuten) über Niklas Luhmanns Zettelkasten,
warum eine **Graphdatenbank** das passende Datenmodell für vernetztes Wissen ist, und
wie der Outliner **Tana** dieses Prinzip ausreizt.

Das Deck enthält drei Live-Demos als Vue-Komponenten — es wird live geklickt, nicht nur
geblättert.

---

## Schnellstart

Voraussetzung: **Node ≥ 20.12** (getestet mit Node 22).

```bash
npm install
npm run dev      # öffnet die Präsentation im Browser (Hot-Reload)
```

Im Browser:

- **F** — Vollbild
- **O** — Folienübersicht
- **P** — Presenter-Modus (mit Sprechernotizen!)
- Pfeiltasten / Leertaste — blättern

---

## Bauen & Exportieren

```bash
npm run build         # statische Website nach ./dist
npm run export        # PNG/Folien-Export
npm run export:pdf    # PDF-Export
```

> Für den PDF-/PNG-Export braucht Slidev einen Headless-Browser:
> ```bash
> npm i -D playwright-chromium
> ```

---

## Aufbau

```
slides.md            ← der gesamte Vortrag (21 Folien, deutsch, mit Sprechernotizen)
style.css            ← lädt das Design-System
styles/index.css     ← Design-System: »Karteikarten-Brutalismus« + roter Faden
global-bottom.vue    ← Fußzeile: jede Folie bekommt ihre eigene Luhmann-Signatur
components/
  LuhmannZettel.vue  ← Demo: Luhmanns verzweigende ID-Logik (1 → 1a → 1a1 …)
  ZettelGraph.vue    ← Demo: Kraftgesteuerter Wissensgraph (ziehen, verknüpfen, wachsen)
  BaumVsGraph.vue    ← Demo: ein Gedanke, viele Kontexte — Baum vs. Graph
  TanaDemo.vue       ← Demo: Faux-Tana mit Supertags, Feldern und Live-Query
  ZettelCard.vue     ← Karteikarte (Slot-Inhalt, leichte Drehung)
  CountUp.vue        ← animierter Zähler (zählt erst bei aktiver Folie hoch)
```

### Foliendramaturgie

1. **Cover** — Titel
2. **Hook + Fahrplan** — »Notizen anlegen ist leicht, sie verbinden ist schwer«
3. **Luhmann** — Kennzahlen (CountUp) + »Kommunikationspartner«
4. **Was ist ein Zettel?** — drei Karteikarten
5. **Demo:** Luhmanns ID-Signatur
6. *Sektion:* Kein Baum. Ein Netz.
7. **Verweise statt Kategorien**
8. **Demo:** der Wissensgraph
9. **Emergenz · Hubs · Serendipität**
10. **Demo:** Baum vs. Graph
11. **Grenze der Hierarchie**
12. *Sektion:* Warum eine Graphdatenbank?
13. **Knoten · Kanten · Eigenschaften**
14. **Graph vs. Tabelle (SQL)**
15. *Sektion:* Tana
16. **Was Tana ausmacht**
17. **Demo:** Tana
18. **Was »on Steroids« bedeutet**
19. **Grenzen & Kosten**
20. **Mitnehmen** — drei Kernsätze
21. **Quellen & Danke**

---

## Hinweise

- **Schriften** (Fraunces, Hanken Grotesk, IBM Plex Mono) werden zur Laufzeit per
  Google-Fonts-`@import` geladen — beim ersten Start ist eine Internetverbindung nötig.
  Wer offline präsentiert, lädt die Schriften einmal vor oder bindet sie lokal ein.
- Alle Demos respektieren `prefers-reduced-motion`.
- Inhaltliche Zahlen zu Luhmann sind bewusst als Größenordnungen (»≈«) gehalten;
  die »6 Zettel/Tag« ist eine Überschlagsrechnung, kein historischer Messwert.
