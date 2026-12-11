# lipa-aktenwissen – Org-Plugin für Claude Desktop 3P

Ein Skill: `aktenwissen` (Befehl `/aktenwissen <Aktenzeichen>`). Gemeinsames Teamgedächtnis pro Akte.

## Status

Pilot. Eigener Skill von lindenpartners, kein Upstream.

## Funktion

- Jede Akte hat in Actaport einen Teams-Kanal in `COLLAB_DMT`, `COLLAB_CF` oder `COLLAB_BR`. Der Kanalname beginnt mit dem Aktenzeichen `NNNNN-JJ`.
- Das Gedächtnis liegt im Dateiordner des Kanals im Unterordner `Claude-Gedächtnis`.
- `CLAUDE.md`: Zusammenfassung mit Marker `zusammengefasst_bis`.
- `log/JJJJ-MM-TT_<nachname>.md`: eine Gedächtnisdatei pro Nutzer und Tag. Claude ergänzt sie laufend, ohne Nachfrage.
- `archiv/`: Vor jeder neuen Zusammenfassung kommt die alte `CLAUDE.md` hierher. Alte Stände bleiben abrufbar.
- `Claude-Kontext/` im Kanalordner: Dokumente, die Claude kennen soll. Das Team legt sie ab. Claude listet sie beim Start und liest sie bei Bedarf.
- Dokumente im Kanalordner ändert oder legt Claude nur auf ausdrückliche Bitte an, als neue Fassung mit Datum. Claude löscht nichts.
- Keine Sperrdateien. Jeder Nutzer schreibt nur in seine eigene Datei.
- Fehlt der Kanalordner, liest Claude `references/einrichtung.md`. Claude prüft dann, ob der Kanal existiert, und nennt dem Nutzer den nächsten Schritt.

## Nutzung in einem Claude-Projekt pro Akte

Projektanweisung (eine Zeile genügt):

```
Nutze /aktenwissen 14607-26
```

Dann lädt Claude in jedem Chat des Projekts vor der ersten Antwort Gedächtnis und Kontextliste, fragt nicht nach dem Aktenzeichen und hält laufend fest. Eine andere Akte lehnt Claude in diesem Projekt ab.

Optional als zweite Zeile, wenn Claude nicht zuverlässig startet:

```
Lade vor der ersten Antwort in jedem Chat das Aktenwissen. Gedächtnis und Dokumente liegen im Teams-Kanal der Akte (Ordner Claude-Gedächtnis und Claude-Kontext).
```

## Aufbau des Skills

```
skills/aktenwissen/
├── SKILL.md                 ← normaler Ablauf
└── references/
    └── einrichtung.md       ← nur bei fehlendem Kanalordner
```

## Voraussetzungen pro Nutzer

1. OneDrive läuft.
2. Mitglied in `COLLAB_DMT`, `COLLAB_CF` und `COLLAB_BR`.
3. Kanalordner der Akte in OneDrive verknüpft („Verknüpfung zu OneDrive hinzufügen“).
4. OneDrive-Ordner (oder der Kanalordner) in Claude freigegeben: „+“ → „Ordner hinzufügen“.
5. Für die Prüfung in Teams: Microsoft-365-Connector (lokal) mit den Berechtigungen `Team.ReadBasic.All` und `Channel.ReadBasic.All`, Claude Desktop ab 1.32885.1. Ohne diese Berechtigungen fragt Claude den Nutzer.

## Versionen

| Version | Änderung |
|---|---|
| 1.0.0 | Erste Fassung. Ersetzt den Skill `mandatskontext` aus `lipa-recht`. |
| 1.2.0 | Neuer Abschnitt „Später Aufruf: nachtragen“: Bei spätem Aufruf trägt Claude wichtige Inhalte aus dem bisherigen Gespräch in die eigene Gedächtnisdatei nach. |
| 2.0.0 | Gedächtnis liegt jetzt im Teams-Kanal der Akte (`Claude-Gedächtnis`). Neue Referenz `references/einrichtung.md`: Prüfung von Ordnerzugriff, Kanal und Verknüpfung. |
| 2.0.1 | Kanalordner wird auch unter dem Namen der OneDrive-Verknüpfung `<Team> - <Kanalname>` gefunden, zum Beispiel `COLLAB_DMT - 14615-26 …`. |
| 2.1.0 | Ordner `Claude-Kontext` im Kanalordner: Claude listet ihn beim Start, liest Dokumente bei Bedarf, neuere Kontextdokumente gehen dem Gedächtnis vor. Neuer Abschnitt „Aufruf aus einer Projektanweisung“: feste Akte pro Projekt, Start ohne Rückfrage. „Verbotene Orte“ wird „Schreibregeln“: Dokumente im Kanalordner nur auf ausdrückliche Bitte, als neue Fassung, nie löschen. |
| 2.0.2 | Suche nur noch über die Dateisuche mit festen Mustern auf `/**`, nicht über die Shell. Leerer Kanalordner: Pfad aus Team und Kanalname, Prüfung über die Dateisuche mit diesem Pfad als Suchordner (leer = existiert, Fehler = fehlt). Kurzfassung der Einrichtung in der SKILL.md, falls `references/einrichtung.md` nicht lesbar ist. |
