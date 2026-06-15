# System-Komponenten — die Landkarte

Das Knowledge-OS besteht aus vier Säulen plus den Hooks, die sie verbinden. Diese
Datei listet jede Komponente, ihren **echten Datei-Ort** und — entscheidend für
sichere Umbauten — **wo überall ihr Pfad referenziert wird**. Die Pfade unten sind
Tillmanns aktuelle Werte (Stand 2026-06-15); bei einer frischen/anderen Maschine
sind sie das Ziel der Anpassung, nicht in Stein gemeißelt.

> Kanonische Tiefen-Doku: `experiments/system-architektur-doku_2026-06-15/00–05`.
> Bei Detailfragen dort nachlesen statt raten.

## Säule 1 — Memory-System (4 Ebenen)

| Ebene | Ort | Zweck |
|------|-----|------|
| 1 Auto-Memory | `~/.claude/projects/<root>/memory/*.md` + `MEMORY.md` | Projekt-Fakten, 1 Datei = 1 Fakt |
| 2 Vault-Global | `C:/Users/Tillm/Vault/claude-memory/index.md` | wird beim SessionStart injiziert |
| 3 Projekt-CLAUDE.md | `<projekt>/CLAUDE.md` | Projekt-Übersicht, max 200 Zeilen |
| 4 Globale CLAUDE.md | `~/.claude/CLAUDE.md` | Workflows, Regeln |

## Säule 2 — Vault (Speichersystem)

- Ort: `C:/Users/Tillm/Vault/` (eigenes git-Repo).
- Relevante Struktur: `claude-memory/index.md`, `wiki/{entities,concepts,summaries}/`,
  `raw/`, `projects/**` (Frontmatter mit `path:`, `last_touched`, `last_summary`,
  `next_action`, `recent_sessions`), `wiki/log.md`.
- `claude-memory/index.md` muss die **AUTOGEN-Marker** enthalten, sonst kann der
  Switchboard nichts regenerieren:
  `AUTOGEN-PROJECTS-ACTIVE`, `AUTOGEN-PROJECTS-RECENT`, `AUTOGEN-DECISIONS`,
  `AUTOGEN-LIVE` (je als `<!-- BEGIN … -->` / `<!-- END … -->`-Paar).

## Säule 3 — Switchboard / Agentic OS (die Maschine)

- Ort: `C:/Users/Tillm/Desktop/Coding  Webdesign/Agentic OS/switchboard/` (eigenes Repo).
- Stack: Node 20+ ESM, `better-sqlite3`, `@anthropic-ai/sdk` (Haiku), `js-yaml`, `dotenv`.
- Ports: **4123** (API), **4242** (Dashboard).
- Braucht `switchboard/.env` mit `ANTHROPIC_API_KEY=sk-ant-…` (NIE committen).
- Start: `cd switchboard && node server.mjs`. One-offs: `node indexer.mjs`, `node dream.mjs`.
- Kern-Module (Auswahl): `server.mjs`, `indexer.mjs`, `scanner.mjs`, `db.mjs`,
  `dream.mjs`, `lib/project-resolver.mjs`, `lib/yaml-frontmatter.mjs` (atomares
  Frontmatter-Patching), `lib/state-update-processor.mjs`,
  `scripts/update-project-state.mjs`, `scripts/regen-memory-index.mjs`.
- SQLite: 8 Tabellen (`sessions`, `tool_calls`, `skill_usage`, `prescriptions`,
  `project_meta`, `wiki_pages`+FTS, `project_state_updates`).

## Säule 4 — Lookup-Protokoll

- `INDEX.md` (Root) → Projekt-`CLAUDE.md ## Facts` → `DEPLOYMENTS.md` (Root).
- Live-Daten via `curl localhost:4123/api/projects/<base64url(cwd)>/detail`.

## Die Hooks (verbinden alles) — `~/.claude/settings.json`

| Event | Hook | Wirkung |
|------|------|--------|
| SessionStart | `cat "C:/Users/Tillm/Vault/claude-memory/index.md"` | injiziert Memory-Index → schließt den Kreis |
| SessionStart | `node hooks/gsd-check-update.js` | GSD-Check |
| Stop | `save-summary.ps1` + `triage-marker.ps1` | schreibt Summary, legt Queue-Marker `queue/pending-triage/<id>.marker.json` |
| PostToolUse | `gsd-context-monitor.js` | Status-Tracking |
| PreToolUse (Write/Edit) | `gsd-prompt-guard.js` | Guard |

Der **Stop-Hook `triage-marker.ps1`** ist die Brücke zur Maschine: sein Marker wird
vom 30-s-Loop (`processStateUpdates`) aufgegriffen → `update-project-state.mjs` →
`regen-memory-index.mjs` → fertig für den nächsten SessionStart.

## ⚠️ Wo Pfade hartkodiert sind (Pflicht-Checkliste bei Umzug)

Wenn das Switchboard-Repo, das Vault oder `~/.claude` umzieht/umbenannt wird, müssen
**mindestens** diese Stellen mitgezogen werden. Diese Liste ist der Startpunkt für
das Pfad-Migrations-Protokoll — nicht abschließend, immer zusätzlich live grep-en:

1. `switchboard/scripts/install-autostart.ps1` → Variable `$workDir` (hartkodierter
   Repo-Pfad) **und** der `$scriptPath`/WorkingDirectory daraus.
2. Die **Windows Scheduled Task** `FrameForge-Switchboard` (zeigt auf `server.mjs`
   im alten Pfad) — muss neu registriert werden, alte Task vorher exportieren.
3. `~/.claude/settings.json` → jeder Hook-`command`, der einen absoluten Pfad
   enthält (v.a. der SessionStart-`cat …/Vault/claude-memory/index.md` und die
   PS1-Hook-Pfade).
4. `switchboard/.env` und etwaige Pfad-Konstanten in den `.mjs`-Modulen
   (`lib/project-resolver.mjs` matcht CWD → Vault; Vault-Basis prüfen).
5. Doku/Lookup mit absoluten Pfaden: Root-`CLAUDE.md`, `INDEX.md`, `DEPLOYMENTS.md`,
   `Agentic OS/CLAUDE.md`, sowie die `memory/architecture.md` des Switchboards.
6. Vault-`projects/**`-Frontmatter `path:` (zeigt auf Projektordner) — relevant nur,
   wenn Projektordner selbst umziehen.

> CWD-Encoding-Falle: Projekt-Pfade werden in der API **base64url-codiert** (wegen
> Doppel-Leerzeichen `Coding  Webdesign`). Ändert sich der CWD, ändern sich die
> codierten Keys — Caches/`project_meta`-Rows ggf. invalidieren, nicht löschen.
