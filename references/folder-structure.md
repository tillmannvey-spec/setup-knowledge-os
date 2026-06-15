# Die Ordnerstruktur — ein Mono-Root für alles

Eine der wichtigsten Design-Entscheidungen des Knowledge-OS ist banal und mächtig
zugleich: **alles liegt in EINEM einzigen Wurzel-Ordner.** Alle Projekte, alles
Wissen, alle Infrastruktur — ein Verzeichnis.

## Warum ein einziger Ordner?

Weil du diesen einen Ordner in **einer einzigen VS-Code-Session** öffnest — und damit
in *jeder* Claude-Code-Session automatisch Zugriff auf **alles** hast: jedes Projekt,
jede Notiz, jede Entscheidung, jeden Deploy-Fakt. Du musst nicht zwischen Fenstern
springen, nicht Repos einzeln öffnen, nicht Kontext manuell zusammensuchen. Claude
kann querverweisen („wo habe ich dieses Pattern schon gebaut?"), weil alles im selben
Baum sichtbar ist. Der SessionStart-Hook und das Lookup-Protokoll funktionieren nur
deshalb so reibungslos, weil es **einen** Bezugsrahmen gibt statt 30 verstreuter.

Das ist der praktische Kern des „Stoffwechsels": ein Ort rein, ein Ort raus.

## Wie der Mono-Root aufgebaut ist (Tillmanns Referenz-Layout)

Unterhalb des Wurzel-Ordners liegen **thematische Buckets** — jedes Projekt gehört in
genau einen. Tillmanns Aufteilung:

| Bucket | Inhalt |
|--------|--------|
| `_os/` | Infrastruktur, System-Setup, Referenzen (das „Betriebssystem" des Roots) |
| `clients/` | Kundenarbeit |
| `frameforge/` | Die eigene Firma (Company-Site, Showcase, Brand) |
| `apps/` | Eigenständige Apps / Tools |
| `concepts/` | Konzepte, Experimente mit Substanz |
| `products/` | Produkte |
| `experiments/` | Spielwiese, kurzlebige Versuche |

Dazu auf Root-Ebene die **Steuer- und Lookup-Dateien**:
- `CLAUDE.md` — Root-Regeln + das Lookup-Protokoll (Stufe 1–4)
- `INDEX.md` — 1 Zeile pro Projekt: Name · Status · Pfad · Zweck (Stufe 1)
- `DEPLOYMENTS.md` — alle Live-URLs / Vercel-Projekte auf einen Blick (Stufe 3)

Jedes Projekt trägt im Stamm seine eigene `CLAUDE.md` (max ~200 Zeilen, Jack-Roberts-
System: What/Goal/Stack/Decisions/Memory-Map/References) und optional einen
`/memory/`-Ordner für ausgelagerte Details. So bleibt der Root navigierbar, obwohl er
~35 Projekte und tausende Dateien hält.

## Die Onboarding-Entscheidung: übernehmen oder eigene Struktur?

Diese Aufteilung ist **Tillmanns** Lösung für *seine* Arbeit (Webdesign/Agentur). Sie
ist nicht heilig. Beim Onboarding ist das eine echte Gabelung, die du dem User
**aktiv zur Wahl stellst** — nicht stillschweigend übernehmen:

**Option A — Struktur übernehmen.** Du legst dieselben Buckets an (`_os/ clients/
frameforge/ apps/ concepts/ products/ experiments/`) plus `INDEX.md` / `DEPLOYMENTS.md`
/ Root-`CLAUDE.md`. Schnell, erprobt, sofort kompatibel mit dem Switchboard, das genau
dieses Layout erwartet. Gut, wenn der User ähnlich arbeitet oder erstmal pragmatisch
starten will.

**Option B — Eigene Struktur erarbeiten.** Ihr entwerft gemeinsam Buckets, die zur
Arbeit des Users passen (ein Fotograf braucht andere als ein SaaS-Entwickler). Dann
ist wichtig: der Switchboard und das Lookup-Protokoll referenzieren Bucket-/Pfad-Namen
an mehreren Stellen — **jede Abweichung vom Referenz-Layout muss über das
Pfad-Migrations-Protokoll (`path-migration.md`) überall nachgezogen werden**, sonst
findet die Maschine die Projekte nicht. Mehr Aufwand, aber maßgeschneidert.

Stell die Frage offen, erklär den Trade-off (Geschwindigkeit/Kompatibilität vs.
Passgenauigkeit) und lass den User wählen. Beides ist legitim — nur die stille Annahme
„meine Struktur ist deine Struktur" ist falsch.
