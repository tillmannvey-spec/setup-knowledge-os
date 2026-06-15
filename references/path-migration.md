# Pfad-Migrations-Protokoll

Wenn ein Pfad, ein Ordnername oder ein Port sich ändert, ist das **nie nur eine
Stelle**. Hartkodierte Pfade leben verstreut: in PowerShell-Installern, in
`settings.json`-Hook-Commands, in einer Windows Scheduled Task, in `.env`, in den
Doku-/Lookup-Dateien. Eine verwaiste Referenz heißt: der Hook feuert ins Leere, der
Autostart zeigt auf einen toten Pfad, oder Claude liest beim SessionStart nichts —
und das fällt erst Tage später auf. Deshalb dieses Protokoll bei **jeder** Änderung
aus der Pfad-Map. Es ist bewusst gründlich, nicht schnell.

## Grundsatz
**Nie blind ersetzen.** Kein globales `sed`/`Replace-All` über den Baum. Jeder
Treffer wird gesehen, eingeordnet und einzeln bestätigt. Lieber drei Minuten mehr
als eine kaputte Verkabelung, die niemand bemerkt.

## Der Ablauf je Änderung (alt → neu)

1. **Pfad-Map führen.** Halte eine laufende Tabelle `alt | neu | Grund`. Sie ist die
   Checkliste und später Teil der Abnahme.

2. **Alle Vorkommen finden.** Durchsuche den gesamten relevanten Scope nach dem
   alten Wert — in *allen* plausiblen Schreibweisen, denn derselbe Pfad taucht
   unterschiedlich codiert auf:
   - roh: `Coding  Webdesign` (Doppel-Leerzeichen!)
   - mit Backslash und mit Forward-Slash (`\` vs `/`)
   - escaped in JSON (`C:\\Users\\…`)
   - base64url-codiert (API-CWD-Keys)
   - URL-encoded / `%20`
   Nutze Grep über: das Switchboard-Repo, `~/.claude/` (settings.json, CLAUDE.md,
   hooks/), die Root-Lookup-Dateien, das Vault. Beziehe die **Pflicht-Checkliste**
   aus `system-components.md` („Wo Pfade hartkodiert sind") immer zusätzlich mit ein
   — manche Stellen (Scheduled Task, `.env`) findet ein Text-Grep nicht.

3. **Treffer dem User zeigen.** Liste Datei + Zeile + Kontext jedes Treffers.
   Markiere, welche du ändern willst und welche absichtlich bleiben (z.B. ein
   historischer Eintrag in einem Decisions-Log). Auf Bestätigung warten.

4. **Einzeln aktualisieren.** Jede Stelle mit der für ihren Kontext **korrekten
   Codierung** ändern (JSON-escaped in settings.json, roh im PS1-`$workDir`, usw.).
   Vor dem Ändern einer Nicht-Repo-Datei: Backup (siehe Sicherheitsregel 1+2).

5. **Sonderfall Scheduled Task.** Ein reiner Texttausch reicht nicht — die Task
   `FrameForge-Switchboard` muss **neu registriert** werden: alte Definition
   exportieren (`Export-ScheduledTask` → Backup), `install-autostart.ps1` mit dem
   neuen `$workDir` laufen lassen, alte Task erst nach erfolgreicher Neu-Anlage
   deaktivieren (nicht hart löschen — siehe Sicherheitsregel 2).

6. **Re-Grep auf null Reste.** Suche den alten Wert (alle Codierungen) erneut über
   denselben Scope. Erwartung: **keine** unbeabsichtigten Treffer mehr. Verbleibende
   bewusste Ausnahmen explizit benennen. Das ist das Abnahme-Kriterium der Migration.

7. **Funktional gegenchecken.** Nicht nur Text: Switchboard neu starten, `curl` auf
   den (ggf. neuen) Port, einen SessionStart simulieren und prüfen, dass der
   `cat …/index.md`-Hook den richtigen, existierenden Pfad liest.

## Checkliste „erledigt"
- [ ] Pfad-Map vollständig (alt → neu für jede Änderung)
- [ ] Jeder Treffer in jeder Codierung gesehen + bestätigt
- [ ] settings.json-Hooks, `install-autostart.ps1 $workDir`, `.env`, Doku aktualisiert
- [ ] Scheduled Task neu registriert (alte gesichert, nicht gelöscht)
- [ ] Re-Grep: keine verwaisten alten Pfade
- [ ] Funktionstest: Switchboard erreichbar, SessionStart-Hook liest existierenden Index
- [ ] Backups/Archiv-Orte dem User genannt
