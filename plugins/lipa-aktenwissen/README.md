# lipa-aktenwissen – Org-Plugin für Claude Desktop 3P

Ein Skill: `aktenwissen` (Befehl `/aktenwissen <Aktenzeichen>`). Gemeinsames Teamgedächtnis pro Akte.

## Status

Pilot. Eigener Skill von Linden Partners, kein Upstream.

## Funktion

- Gedächtnis im SharePoint-Ordner „Claude Memory (Pilot)“, per OneDrive auf dem Mac verknüpft.
- Pro Akte ein Ordner, Name beginnt mit dem Aktenzeichen.
- `CLAUDE.md`: Zusammenfassung mit Marker `zusammengefasst_bis`.
- `log/JJJJ-MM-TT_<nachname>.md`: eine Gedächtnisdatei pro Nutzer und Tag. Claude ergänzt sie laufend, ohne Nachfrage.
- `archiv/`: Vor jeder neuen Zusammenfassung kommt die alte `CLAUDE.md` hierher. Alte Stände bleiben abrufbar.
- Keine Sperrdateien. Jeder Nutzer schreibt nur in seine eigene Datei.

## Voraussetzungen pro Nutzer

1. OneDrive läuft.
2. SharePoint-Recht auf „Claude Memory (Pilot)“.
3. Ordner in OneDrive verknüpft (empfohlen: immer offline verfügbar).
4. Ordner in Claude freigegeben: „+“ → „Ordner hinzufügen“ → Ordner wählen.

## Versionen

| Version | Änderung |
|---|---|
| 1.0.0 | Erste Fassung. Ersetzt den Skill `mandatskontext` aus `lipa-recht`. |
| 1.2.0 | Neuer Abschnitt „Später Aufruf: nachtragen“: Bei spätem Aufruf trägt Claude wichtige Inhalte aus dem bisherigen Gespräch in die eigene Gedächtnisdatei nach. |
