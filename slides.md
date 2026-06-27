---
theme: default
title: Zettelkasten on Steroids
info: |
  ## Zettelkasten on Steroids
  Von Luhmanns Zettelkasten zur Graphdatenbank — live demonstriert in Tana.
  Ein ~30-minütiger Vortrag mit interaktiven Komponenten.
class: 'cover ink'
layout: cover
transition: slide-left
mdc: false
fonts:
  provider: none
---

<div class="eyebrow">Wissen, das sich selbst verbindet</div>

# Zettelkasten<br>on Steroids

<div class="cover-sub">Von Luhmanns Zettelkasten zur Graphdatenbank — live in <span style="color: var(--thread-bright); font-weight: 500;">Tana</span>.</div>

<div class="cover-meta">
  <span>Ein Vortrag</span><span class="dot">●</span><span>≈ 30 Minuten</span><span class="dot">●</span><span>mit interaktiven Demos</span>
</div>

<!--
Begrüßung. Versprechen für die nächsten 30 Minuten: Wir nehmen eine 70 Jahre alte Notiztechnik aus Holz und Papier und zeigen, dass dahinter exakt das Datenmodell steckt, das wir heute »Graph« nennen — und dass moderne Tools wie Tana genau das ausreizen. Drei Live-Demos sind eingebaut; ich klicke live, nicht nur Screenshots.
-->

---

<div class="eyebrow">Das eigentliche Problem</div>

# Notizen anlegen ist leicht.<br>Sie zu <span class="thread-c">verbinden</span> ist schwer.

<div class="lede" style="margin-top: 1.2rem; max-width: 40ch;">
Jeder hat tausend Notizen. Kaum jemand findet sie wieder — und fast niemand entdeckt darin etwas Neues.
</div>

<div style="margin-top: 2rem;">

**Der Fahrplan:**

- **Luhmann** — wie aus 90.000 Zetteln ein Denkpartner wurde
- **Das Netz** — warum Verweise schlagen Kategorien
- **Die Graphdatenbank** — das richtige Datenmodell für Gedanken
- **Tana** — der Zettelkasten »on Steroids«, live

</div>

<!--
Die zentrale These des Vortrags: Der Wert einer Wissenssammlung steckt nicht in den Notizen, sondern in den Kanten dazwischen. Ein Ordner voller isolierter Dateien ist ein Friedhof. Wir verfolgen einen roten Faden — daher das Motiv in der Fußzeile — von Luhmanns Papier bis zur Software.
-->

---

<div class="eyebrow">Der Mann mit dem Kasten</div>

# Niklas Luhmann

<div class="lede" style="max-width: 44ch;">
Soziologe, rund 70 Bücher und hunderte Aufsätze — geschrieben mit einem hölzernen Zettelkasten als ständigem Denkpartner.
</div>

<div class="stats">
  <div class="stat"><div class="stat-num"><CountUp :to="90000" prefix="≈ " /></div><div class="stat-label">Zettel im Nachlass</div></div>
  <div class="stat"><div class="stat-num"><CountUp :to="40" prefix="≈ " /></div><div class="stat-label">Jahre im täglichen Gebrauch</div></div>
  <div class="stat"><div class="stat-num"><CountUp :to="6" prefix="≈ " /></div><div class="stat-label">neue Zettel pro Tag (Größenordnung)</div></div>
</div>

<div class="note-card" style="margin-top: 1.5rem; max-width: 56ch;">
  <div class="nh">Seine eigene Deutung</div>
  Im Aufsatz »Kommunikation mit Zettelkästen« (1981) beschreibt Luhmann den Kasten als <strong>Kommunikationspartner</strong> — ein Gegenüber, das überrascht, widerspricht und unerwartete Anschlüsse anbietet.
</div>

<!--
Die ~90.000 ist die gängig zitierte Größenordnung des Nachlasses (heute in Bielefeld erschlossen). Die »6 Zettel pro Tag« ist kein historischer Messwert, sondern eine Überschlagsrechnung (90.000 / 40 Jahre) — als Gefühl für die Schlagzahl. Wichtig ist Luhmanns eigene Pointe: Er schrieb dem Kasten Produktivität zu, weil dieser durch interne Verweise »antwortete«. Genau diese Verweisstruktur bauen wir gleich nach.
-->

---

<div class="eyebrow">Der kleinste Baustein</div>

# Was ist ein »Zettel«?

<div class="grid grid-cols-3 gap-6" style="margin-top: 1.6rem;">
  <ZettelCard id="9/8j" :rotate="-2">Ein <strong>atomarer</strong> Gedanke — eine Idee, nicht ein ganzes Thema.</ZettelCard>
  <ZettelCard id="21/3" :rotate="1.5">In <strong>eigenen Worten</strong> formuliert, ganzsätzig und ohne Kontext lesbar.</ZettelCard>
  <ZettelCard id="57/4" :rotate="-1">Mit fester <strong>Adresse</strong> und <span class="ref">Verweisen</span> auf andere Zettel.</ZettelCard>
</div>

<div class="lede" style="margin-top: 1.8rem; max-width: 42ch;">
Drei Eigenschaften — und die dritte macht den Unterschied.
</div>

<!--
Atomarität ist entscheidend: Ein Zettel = ein Gedanke. Nur so lässt er sich an vielen Stellen wiederverwenden. »Eigene Worte« erzwingt Verstehen statt Sammeln. Aber das eigentlich Mächtige ist die Adresse plus die Verweise: Erst dadurch wird der Zettel adressierbar und vernetzbar. Ohne Adresse kein Verweis — und ohne Verweis kein Netz.
-->

---
class: 'demo'
---

<div class="demo-head">
  <div class="eyebrow">Live-Demo · die Signatur</div>
  <h2>Die Adresse: Luhmanns ID-Trick</h2>
  <div class="prompt-line">Zettel wählen · »↳ Folgezettel« hängt dahinter · »→ Nebenzettel« daneben</div>
</div>

<div class="demo-stage wide">
  <LuhmannZettel />
</div>

<!--
Kernidee live zeigen: Eine neue Notiz bekommt nie eine »freie« Nummer am Ende — sie schiebt sich ZWISCHEN bestehende. 1 → 1a → 1a1: Ziffern und Buchstaben wechseln sich ab, beliebig tief. Ein »Nebenzettel« erhöht die letzte Stelle (1a → 1b). Dadurch wächst die Struktur organisch, ohne dass man je umsortieren muss. Klicke ein paar Mal Folgezettel auf demselben Knoten — man sieht, wie der Ast wächst. Diese Signatur IST schon eine Kante: Sie verankert den Zettel an einem Ort, ohne ihn zu kategorisieren.
-->

---
layout: center
class: 'ink'
---

<div class="eyebrow">Teil 2</div>

# Kein Baum.<br>Ein Netz.

<div class="muted" style="margin-top: 0.8rem; font-size: 1.1rem;">Warum Ordnerhierarchien dem Denken im Weg stehen.</div>

---

<div class="eyebrow">Das Prinzip</div>

# Verweise statt Kategorien

<div class="grid grid-cols-2 gap-10" style="margin-top: 1.4rem;">
<div>

**Zwei Arten von Kanten:**

- **Folgezettel** — der Gedanke geht weiter, ein Ast in die Tiefe
- **Querverweis** — ein Sprung quer durchs Archiv, oft zwischen ganz fremden Themen

Beim Anlegen notiert Luhmann an beiden Enden die Adresse des anderen. Die Verweise sind <span class="thread-c">bidirektional</span> gepflegt.

</div>
<div>

<div class="note-card">
  <div class="nh">Der entscheidende Bruch</div>
  Ein Zettel lebt nicht <em>in</em> einer Kategorie. Er <strong>zeigt</strong> auf beliebig viele andere. Statt »wohin einsortieren?« nur noch »womit verknüpfen?«.
</div>

<div style="margin-top: 1rem;" class="muted">Ein Register (Index) bietet bloß ein paar Einstiegspunkte — von dort führt der Faden weiter.</div>

</div>
</div>

<!--
Hier den Begriff »Kante« explizit einführen, weil wir ihn später für die Graphdatenbank brauchen. Folgezettel = gerichtete Fortsetzung. Querverweis = assoziativer Sprung, der eigentliche Schatz. Luhmann pflegte Verweise von Hand an beiden Enden — Software macht das gleich automatisch. Pointe: Das Register ist nicht das Inhaltsverzeichnis, sondern nur die Tür. Die Struktur entsteht im Gehen.
-->

---
class: 'demo ink'
---

<div class="demo-head">
  <div class="eyebrow">Live-Demo · der Graph</div>
  <h2>Zettel, die sich selbst verknüpfen</h2>
  <div class="prompt-line">Knoten ziehen · über einen Knoten hovern · »Verweise knüpfen« · »＋ Folgezettel«</div>
</div>

<div class="demo-stage wide">
  <ZettelGraph />
</div>

<!--
Das ist derselbe Inhalt wie eben — nur als Kraftgraph gezeichnet. Echte Luhmann-Konzepte (Vertrauen, doppelte Kontingenz, Geld als Medium …) mit ihren Signaturen. Live vorführen: einen Knoten ziehen (die Fäden folgen), hovern (Nachbarn leuchten, Rest verblasst → das ist »Denken entlang von Kanten«), dann »Verweise knüpfen« und »Folgezettel« — der Kasten wächst vor den Augen. Botschaft: Sobald Verweise erststklassig sind, ist die Sammlung kein Stapel mehr, sondern ein begehbarer Raum.
-->

---

<div class="eyebrow">Was dabei entsteht</div>

# Mehr als die Summe der Zettel

<div class="grid grid-cols-3 gap-6" style="margin-top: 1.6rem;">
<div>

### Emergenz
Argumente, die niemand bewusst geplant hat, ergeben sich aus den Verbindungen.

</div>
<div>

### Hubs
Wenige Zettel sammeln viele Verweise — sie markieren die eigentlichen Denk-Knotenpunkte.

</div>
<div>

### Serendipität
Beim Verfolgen eines Fadens stolpert man über Nachbarn, die man nie gesucht hätte.

</div>
</div>

<div class="lede" style="margin-top: 2rem; max-width: 46ch;">
Genau das meinte Luhmann mit »Kommunikationspartner«: Der Kasten <span class="thread-c">antwortet</span>.
</div>

<!--
Diese drei Effekte sind der ROI der Vernetzung. Emergenz: Struktur, die man nicht entworfen hat. Hubs: aus der Topologie liest man ab, was im eigenen Denken zentral geworden ist — ohne es vorher festzulegen. Serendipität: der glückliche Zufallsfund, der durch Nähe im Netz wahrscheinlich wird. Überleitung: Wenn die Kanten so wertvoll sind, sollte unsere Datenstruktur sie in den Mittelpunkt stellen — und nicht in eine Baumhierarchie pressen.
-->

---
class: 'demo'
---

<div class="demo-head">
  <div class="eyebrow">Live-Demo · die Grundfrage</div>
  <h2>Ein Gedanke, viele Kontexte</h2>
  <div class="prompt-line">Kontexte an-/abwählen · links in den Baum einsortieren · rechts verknüpfen</div>
</div>

<div class="demo-stage wide">
  <BaumVsGraph />
</div>

<!--
Die Kernspannung des Vortrags zum Anfassen. Links der Ordnerbaum: »Vertrauen« passt in Soziologie UND Psychologie UND Ökonomie UND Recht — aber im Baum muss ich mich für genau einen Ordner entscheiden, der Rest wird gekappt. Rechts der Graph: derselbe Zettel hängt gleichzeitig an allen gewählten Kontexten. Live die Kontexte umschalten und zeigen, wie der Baum scheitert, wo der Graph einfach mitwächst. Das ist das Argument für eine Graphdatenbank in einem Satz.
-->

---

<div class="eyebrow">Die Grenze der Hierarchie</div>

# Ein Baum erzwingt <span class="thread-c">eine</span> Wahrheit

<div class="grid grid-cols-2 gap-10" style="margin-top: 1.4rem; align-items: start;">
<div>

Ordner, Tags-as-Folders, »ein richtiger Ablageort« — alle teilen denselben Defekt:

- Jeder Knoten hat **genau einen** Elternknoten
- Mehrfachzugehörigkeit nur durch **Duplikate** oder unübersichtliche Symlinks
- Die Ordnung muss **vorab** feststehen, bevor man weiß, was wichtig wird

</div>
<div>

<div class="quote-card">
Das Denken verzweigt sich nicht wie ein Baum, sondern vernetzt sich wie ein Rhizom.
<span class="quote-src">— sinngemäß nach dem Bild von Deleuze &amp; Guattari</span>
</div>

</div>
</div>

<!--
Der Baum ist nicht »falsch«, er ist nur das falsche Modell für Wissen. Dateisysteme, klassische Wikis mit Kategorienbäumen, selbst Tag-Ordner: ein Elternknoten pro Element. Mehrfachkontext nur über Kopien (Wartungshölle) oder Verlinkungstricks. Das Rhizom-Bild (Deleuze/Guattari) ist hier eine Anleihe, bewusst als »sinngemäß« markiert — kein wörtliches Zitat. Überleitung: Was ist das technische Modell, das »viele Eltern, beliebige Kanten« nativ kann? Der Graph.
-->

---
layout: center
class: 'ink'
---

<div class="eyebrow">Teil 3</div>

# Warum eine<br>Graphdatenbank?

<div class="muted" style="margin-top: 0.8rem; font-size: 1.1rem;">Vom Bild im Kopf zum Datenmodell.</div>

---

<div class="eyebrow">Das Datenmodell</div>

# Knoten, Kanten, Eigenschaften

<div class="grid grid-cols-2 gap-10" style="margin-top: 1.4rem; align-items: start;">
<div>

Eine Graphdatenbank speichert genau das, worüber wir die ganze Zeit reden:

- **Knoten** — die Zettel (Dinge, Ideen, Begriffe)
- **Kanten** — die Verweise, *gerichtet und benannt* (`erläutert`, `widerspricht`, `folgt_auf`)
- **Eigenschaften** — Felder an Knoten und Kanten (Datum, Quelle, Gewicht)

</div>
<div>

<div class="note-card">
  <div class="nh">Die 1:1-Abbildung</div>
  Zettel → <strong>Knoten</strong>. Verweis → <strong>Kante</strong>. Es gibt keinen Übersetzungsverlust: Das mentale Modell <em>ist</em> das Datenmodell.
</div>

<div style="margin-top: 1rem;" class="muted">Beispiele: Neo4j, Memgraph — oder eben ein Outliner wie Tana, der intern als Graph denkt.</div>

</div>
</div>

<!--
Hier wird der rote Faden technisch: Die Begriffe, die wir bei Luhmann benutzt haben, sind 1:1 die Primitive einer Graphdatenbank. Kanten sind gerichtet UND typisiert — das ist mehr als ein simpler Hyperlink, weil die Beziehung selbst Bedeutung trägt. Eigenschaften an Kanten erlauben z. B. »wie stark« oder »seit wann«. Keine Objekt-relationale Impedanz, kein Schema-Vorab-Zwang. Tana als Beispiel überleitet zum Praxisteil.
-->

---

<div class="eyebrow">Graph vs. Tabelle</div>

# Warum nicht einfach SQL?

<div style="margin-top: 1.2rem;">

| Frage | Relationale DB | Graphdatenbank |
|---|---|---|
| »Womit ist X verbunden?« | JOIN über Fremdschlüssel | Kante direkt folgen |
| »Pfad X → ? → ? → Y« | JOIN je Sprung, teuer | Traversierung, natürlich |
| Neue Beziehungsart | Schema ändern, Migration | einfach neue Kante |
| Tiefe, offene Vernetzung | wird schnell unhandlich | ist der Normalfall |

</div>

<div class="lede" style="margin-top: 1.6rem; max-width: 48ch;">
Beziehungen sind hier <span class="thread-c">erststklassige Bürger</span> — nicht aus Fremdschlüsseln rekonstruiert.
</div>

<!--
Man KANN einen Graphen relational abbilden (Kantentabelle), aber jede Traversierung wird zu einer Kaskade von JOINs, und die Tiefe ist vorab unbekannt. In einer Graphdatenbank ist »dem Verweis folgen« eine O(1)-Pointer-Operation, nicht ein Suchlauf. Und: Neue Beziehungstypen brauchen keine Schemamigration. Für ein Wissensnetz, dessen Struktur sich ständig ändert, ist das der passende Trade-off. Nicht »SQL ist schlecht«, sondern »falsches Werkzeug für diese Form von Daten«.
-->

---
layout: center
class: 'ink'
---

<div class="eyebrow">Teil 4</div>

# Tana — der Kasten<br>on Steroids

<div class="muted" style="margin-top: 0.8rem; font-size: 1.1rem;">Ein Outliner, der intuitiv ein Graph ist.</div>

---

<div class="eyebrow">Was Tana ausmacht</div>

# Jeder Aufzählungspunkt ist ein <span class="thread-c">Knoten</span>

<div class="grid grid-cols-2 gap-10" style="margin-top: 1.4rem; align-items: start;">
<div>

- **Outliner** — du schreibst Bullets; jeder Bullet ist ein adressierbarer Knoten
- **Supertags** <span class="tag">#Konzept</span> — geben Knoten einen Typ und ein Schema
- **Felder** <span class="field">Disziplin</span> — strukturierte Eigenschaften statt Fließtext
- **Live-Queries** — Knoten, die sich nach Bedingungen selbst zusammensuchen
- **KI** — füllt Felder, schlägt Tags und Verknüpfungen vor

</div>
<div>

<div class="note-card">
  <div class="nh">Der Clou</div>
  Ein Knoten kann an vielen Stellen <strong>zugleich</strong> erscheinen — kein Kopieren. Genau die Mehrfachzugehörigkeit, an der der Ordnerbaum gescheitert ist.
</div>

</div>
</div>

<!--
Tana macht den Graphen alltagstauglich, indem es ihn als Outline verkleidet — eine vertraute Bullet-Liste. Aber unter der Haube: jeder Bullet = Knoten mit eigener Identität. Supertags sind wie Luhmanns implizite Typen, nur explizit und mit Schema. Felder sind die Eigenschaften aus dem Graphmodell. Live-Queries sind das automatisierte Register. Und der entscheidende Punkt gegen den Baum: derselbe Knoten lebt an mehreren Orten, ohne Duplikat. Gleich live.
-->

---
class: 'demo'
---

<div class="demo-head">
  <div class="eyebrow">Live-Demo · Tana</div>
  <h2>Das Register schreibt sich selbst</h2>
  <div class="prompt-line">»+ Konzept hinzufügen« · der Such-Knoten rechts aktualisiert sich sofort</div>
</div>

<div class="demo-stage wide">
  <TanaDemo />
</div>

<!--
Nachbau der Tana-Erfahrung. Links eine Outline aus #Konzept-Knoten mit Disziplin-Feld und Referenzen. Rechts ein »Such-Knoten« mit einer Live-Query (#Konzept where Disziplin …). Live ein Konzept hinzufügen → rechts taucht es ohne Zutun auf, der Zähler springt. Das ist Luhmanns Register, aber automatisch und in Echtzeit. Botschaft: Was Luhmann von Hand pflegte (Verweise, Index), erledigt hier das System — das ist das »on Steroids«.
-->

---

<div class="eyebrow">Was »on Steroids« heißt</div>

# Papier-Prinzip, Maschinen-Kraft

<div class="grid grid-cols-2 gap-8" style="margin-top: 1.4rem;">
<div>

**Tana automatisiert, was Luhmann erschöpfte:**

- Verweise sind **bidirektional** und gratis
- Struktur **auf Abruf** per Query statt fixer Ablage
- Tausende Knoten bleiben **navigierbar**
- KI schlägt **Verknüpfungen** vor, die man übersehen hätte

</div>
<div>

<div class="note-card">
  <div class="nh">Dasselbe Prinzip, andere Skala</div>
  Luhmann brauchte 40 Jahre und Disziplin. Das Modell bleibt identisch — nur Pflege und Suche kosten jetzt fast nichts.
</div>

</div>
</div>

<!--
Klarstellen: »on Steroids« heißt NICHT ein anderes Prinzip, sondern dasselbe Prinzip ohne den manuellen Aufwand. Die drei großen Hebel: (1) Backlinks automatisch, (2) Struktur dynamisch per Query statt statischer Ordner, (3) Skalierung — 90.000 Knoten durchsuchbar in Millisekunden. KI als vierter Hebel: Vorschläge für Kanten. Aber gleich die Kehrseite, sonst wird es Werbung.
-->

---

<div class="eyebrow">Ehrlich bleiben</div>

# Grenzen &amp; Kosten

<div class="grid grid-cols-2 gap-10" style="margin-top: 1.4rem; align-items: start;">
<div>

- **Lock-in** — proprietäres Format, Export ist nicht trivial
- **Komplexität** — Supertags und Queries haben eine Lernkurve
- **Overhead** — man kann mehr Zeit ins System stecken als ins Denken
- **Reife** — junges Tool, in Bewegung

</div>
<div>

<div class="quote-card">
Das System ist das Werkzeug, nicht das Ziel.
<span class="quote-src">— die einzige Regel, die wirklich zählt</span>
</div>

<div style="margin-top: 1rem;" class="muted">Offene Alternativen mit ähnlicher Idee: Obsidian, Logseq, Roam.</div>

</div>
</div>

<!--
Wichtig für Glaubwürdigkeit: nicht als Tana-Verkäufer dastehen. Lock-in ist real (proprietär). Die Lernkurve ist steil — Supertags/Queries sind mächtig, aber nicht für jeden. Das größte Risiko ist »Tool-Tüftelei« statt Denken: Productivity-Porn. Faustregel als Anker: Das System ist Mittel, nicht Zweck. Wer das vergisst, optimiert sein Werkzeug statt seine Gedanken. Alternativen nennen, damit es nicht nach Werbung klingt — das Prinzip zählt, nicht das Produkt.
-->

---
layout: center
class: 'ink'
---

<div class="eyebrow">Zum Mitnehmen</div>

# Drei Sätze, die bleiben

<ol class="takeaways" style="margin: 1.6rem auto 0;">
  <li>Der Wert steckt in den <span style="color: var(--thread-bright);">Kanten</span>, nicht in den Notizen.</li>
  <li>Ein Gedanke gehört in viele Kontexte — ein Baum kann das nicht, ein Graph schon.</li>
  <li>Tana macht Luhmanns Prinzip skalierbar — aber das Prinzip war schon fertig.</li>
</ol>

<!--
Abschluss-Anker. Wenn das Publikum nur drei Dinge behält, dann diese. Satz 1 ist die These des ganzen Vortrags. Satz 2 ist das Baum-vs-Graph-Argument. Satz 3 ordnet die Technik ein: Das Tool ist beeindruckend, aber die Idee ist 70 Jahre alt und unabhängig vom Tool. Danach kurz Luft holen, dann Quellen + Dank.
-->

---
class: 'ink'
---

<div class="eyebrow">Weiterlesen &amp; Danke</div>

# Quellen

<div class="grid grid-cols-2 gap-10" style="margin-top: 1.2rem; align-items: start;">
<div class="stack-sm">

**Zum Zettelkasten**
- Niklas Luhmann: *Kommunikation mit Zettelkästen* (Aufsatz, 1981)
- Sönke Ahrens: *Das Zettelkasten-Prinzip*
- zettelkasten.de — Einführungen &amp; Geschichte

</div>
<div class="stack-sm">

**Zu Tools &amp; Graph**
- tana.inc — Produkt &amp; Doku
- Obsidian · Logseq · Roam — offene Verwandte
- Neo4j / Memgraph — Graphdatenbanken pur

</div>
</div>

<div class="cover-meta" style="margin-top: 2.4rem;">
  <span>Danke fürs Zuhören</span><span class="dot">●</span><span>Fragen?</span><span class="dot">●</span><span class="thread-c" style="color: var(--thread-bright);">der rote Faden endet hier</span>
</div>

<!--
Quellen bewusst knapp und seriös. Luhmanns Aufsatz ist der Primärtext zur »Kommunikation mit dem Zettelkasten«. Ahrens ist die populäre Einführung. zettelkasten.de für Vertiefung. Bei den Tools fair die offenen Alternativen nennen. Dann Fragerunde öffnen. Wenn Zeit übrig: nochmal kurz die Graph-Demo aufrufen und das Publikum ein Konzept vorschlagen lassen.
-->
