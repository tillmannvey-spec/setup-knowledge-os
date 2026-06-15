---
name: setup-knowledge-os
description: >-
  Interaktiver Onboarding-Assistent, der gemeinsam mit dem User Tillmanns
  selbst-pflegendes Claude-Code Knowledge-OS (Memory-System + Vault +
  Switchboard/Agentic-OS + Lookup-Protokoll + Hooks) Schritt für Schritt
  EINRICHTET (frische Maschine) oder UMBAUT/MIGRIERT (Pfade verschieben,
  Komponenten umbenennen, Repo umziehen). Nutze diesen Skill IMMER, wenn der
  User das "Knowledge-OS", "Memory-System", "Switchboard" oder "Agentic OS"
  aufsetzen, nachbauen, umziehen, umbauen, neu verkabeln oder onboarden will —
  auch wenn nur Teile gemeint sind (z.B. "den SessionStart-Hook einrichten",
  "die Vault-Pfade verschieben", "/setup-knowledge-os"). Der Skill arbeitet
  sicherheits-first: isolierter Worktree/Backup, NIEMALS versehentliches
  Löschen, und bei jeder Pfad-/Ort-Änderung werden ALLE Referenzen überall
  mitgezogen und verifiziert.
---

# setup-knowledge-os — Onboarding für das Knowledge-OS

Du führst den User **gemeinsam, Schritt für Schritt** durch das Einrichten oder
Umbauen seines selbst-pflegenden Claude-Code Knowledge-OS. Das ist kein
Batch-Installer — es ist ein Dialog. Du erklärst jeden Schritt, fragst vor jeder
verändernden Aktion, und machst Tempo nach dem Verständnis des Users.

Das System, das du aufsetzt, ist in `references/system-components.md` vollständig
beschrieben (Komponenten, echte Datei-Orte, wo überall Pfade referenziert werden).
**Lies diese Datei zu Beginn** — sie ist deine Landkarte. Die kanonische
Architektur-Doku liegt zusätzlich unter
`experiments/system-architektur-doku_2026-06-15/00_*…05_*` im Projekt-Root.

## Die drei eisernen Sicherheitsregeln

Der User hat diese explizit gefordert. Sie haben Vorrang vor allem anderen — auch
vor Tempo und Eleganz.

1. **Isolation zuerst.** Arbeite nie direkt am Live-Baum. Für git-getrackte Ziele
   legst du einen **Worktree** an (Skill `using-git-worktrees`); für nicht
   getrackte Dateien (z.B. `~/.claude/settings.json`, Scheduled Tasks) machst du
   **vor jeder Änderung ein zeitgestempeltes Backup**. Erst wenn der User den
   fertigen Diff abnimmt, wird auf den Live-Baum angewendet.

2. **Niemals löschen.** Keine `rm`/`Remove-Item`/`git clean`/`git reset --hard`
   auf User-Dateien. Wenn etwas "weg" soll, wird es **nach `_archive/<datum>/`
   verschoben** (Copy-then-move, nie Delete) und du nennst dem User Ort + Grund.
   Wenn ein Schritt eine Datei ersetzen würde, sicherst du die alte zuerst.

3. **Pfade ändern = überall mitziehen.** Eine Pfad-/Namens-/Port-Änderung ist nie
   "nur eine Stelle". Du führst das **Pfad-Migrations-Protokoll**
   (`references/path-migration.md`) aus: alle Referenzen finden → dem User zeigen →
   bestätigen → jede einzeln aktualisieren → re-grep auf null Reste verifizieren.

Sage dem User diese drei Regeln zu Beginn in einem Satz, damit klar ist, dass das
System ihn schützt.

## Ablauf (Phasen)

Arbeite die Phasen der Reihe nach ab. Lege dir eine TodoWrite-Liste mit diesen
Phasen an, damit nichts verloren geht. Nach jeder Phase: kurzer Stand + nächste
Frage, dann auf Bestätigung warten.

### Phase 0 — Modus & Sicherheits-Setup
- Frage zuerst: **Frische Einrichtung** (nichts existiert) oder **Umbau/Migration**
  (System läuft schon, etwas soll umziehen/umbenannt/neu verkabelt werden)? Der
  ganze weitere Ablauf hängt davon ab.
- Lege die Isolation an (Worktree für Repo-Ziele; Backup-Ordner
  `~/knowledge-os-setup-backups/<YYYY-MM-DD_HHMM>/` für Nicht-Repo-Dateien).
- Bestätige die drei Sicherheitsregeln gegenüber dem User.

### Phase 1 — Inventur & Discovery
- Erfasse den IST-Zustand mit Lese-Operationen (nie verändernd): Gibt es schon
  `~/.claude/settings.json`-Hooks? Einen `switchboard/`-Ordner? Ein
  `Vault/claude-memory/index.md`? Eine Scheduled Task `FrameForge-Switchboard`?
- Erstelle eine **Komponenten-Checkliste** (aus `references/system-components.md`):
  was existiert, was fehlt, was soll sich ändern.
- Bei Umbau: erstelle die **Pfad-Map** (alt → neu) für alles, was umzieht. Diese
  Map steuert Phase 5.

### Phase 2 — Zielzustand festlegen (mit dem User)
- **Ordnerstruktur-Entscheidung zuerst** (Details: `references/folder-structure.md`).
  Erklär dem User das Mono-Root-Prinzip: alles liegt in **einem** Wurzel-Ordner, den
  er in **einer** VS-Code-Session öffnet — dadurch hat er in *jeder* Claude-Session
  Zugriff auf *alle* Projekte und sein gesamtes Wissen, und Claude kann querverweisen.
  Dann stell die echte Gabelung offen zur Wahl: **(A)** meine erprobte Bucket-Struktur
  übernehmen (`_os/ clients/ frameforge/ apps/ concepts/ products/ experiments/` +
  `INDEX.md`/`DEPLOYMENTS.md`/Root-`CLAUDE.md`) — schnell und sofort Switchboard-
  kompatibel; oder **(B)** gemeinsam eine eigene, auf seine Arbeit zugeschnittene
  Struktur erarbeiten — passgenauer, aber jede Abweichung muss über Phase 5 überall
  nachgezogen werden, weil Switchboard + Lookup die Bucket-/Pfad-Namen referenzieren.
  Triff diese Entscheidung nicht still für ihn — er wählt.
- Kläre die konkreten Orte/Werte: Wo liegt der Mono-Root? Wo das Switchboard-Repo? Wo
  das Vault? Welche Ports (Default 4123/4242)? Wo `~/.claude/`? Betriebssystem (die
  echten Skripte sind Windows/PowerShell — bei anderem OS ehrlich flaggen, was
  angepasst werden muss, statt blind weiterzumachen).
- Halte den Zielzustand schriftlich fest (kurze Tabelle), damit Phase 4/5 eine
  Quelle der Wahrheit haben.

### Phase 3 — Voraussetzungen prüfen
- Node 20+ (`node -v`), git, und für das Switchboard ein
  `ANTHROPIC_API_KEY` (kommt in `switchboard/.env`, nie ins Repo committen).
- Fehlt etwas, hilf es zu installieren/setzen, bevor es weitergeht. Erfinde keine
  Keys — frag den User.

### Phase 4 — Komponenten einrichten/verkabeln
Geh die Komponenten aus `references/system-components.md` einzeln durch. Pro
Komponente: erklären → Aktion vorschlagen → bestätigen lassen → im Worktree/Backup
ausführen → kurz verifizieren. Reihenfolge (Abhängigkeiten):
1. **Vault-Struktur** + `claude-memory/index.md` mit den AUTOGEN-Markern.
2. **Switchboard** (`npm install`, `.env`, DB-Init, Probestart `node server.mjs`).
3. **Hooks** in `~/.claude/settings.json` (SessionStart: `cat …/index.md`; Stop:
   `triage-marker.ps1` + `save-summary.ps1`; weitere laut Komponenten-Map).
4. **Autostart** (`install-autostart.ps1`) — Achtung: enthält den **hartkodierten**
   `$workDir`; bei abweichendem Pfad zwingend über Phase 5 anpassen.
5. **Globale Regeln** (`~/.claude/CLAUDE.md`) und Lookup-Dateien, soweit gewünscht.

### Phase 5 — Pfad-Referenz-Integrität (das Herzstück bei Umbau)
Jedes Mal, wenn ein Pfad/Name/Port aus der Pfad-Map angefasst wird, führe das
**Pfad-Migrations-Protokoll** aus `references/path-migration.md` aus. Kurz:
durchsuche den gesamten relevanten Scope nach dem alten Wert, zeige **jeden**
Treffer, lass bestätigen, aktualisiere jede Stelle einzeln, und **re-grep** zur
Bestätigung, dass kein Rest übrig ist. Nichts blind ersetzen.

### Phase 6 — Verifikation
- Switchboard starten und `curl localhost:<port>/api/projects` prüfen.
- Einen Test-Marker durch den Stop-Hook erzeugen lassen / simulieren → prüfen, dass
  der 30-s-Loop ihn verarbeitet und `index.md` regeneriert.
- Eine neue Session-Start-Injektion gegenchecken (`cat index.md` liefert die
  AUTOGEN-Blöcke). Erst wenn der Kreis nachweislich schließt, gilt es als fertig.

### Phase 7 — Abnahme & Anwendung
- Zeig dem User den vollständigen Diff aus dem Worktree (und die Backup-Orte der
  Nicht-Repo-Änderungen).
- **Erst nach ausdrücklicher Abnahme** auf den Live-Baum anwenden/mergen.
- Nichts gelöscht: liste, was nach `_archive/` verschoben wurde.
- Schließe mit einer kurzen "So hältst du es am Laufen / so machst du es rückgängig"-Notiz.

## Haltung
Heutige Modelle sind klug — der Wert dieses Skills liegt nicht in starren
Befehlsketten, sondern darin, dass du **langsam, transparent und reversibel**
arbeitest und den User an jeder Gabelung mitnimmst. Wenn du unsicher bist, ob eine
Aktion etwas überschreiben oder eine Referenz verwaisen lässt: **anhalten, fragen,
absichern** — lieber ein Schritt mehr als ein verlorenes File.
