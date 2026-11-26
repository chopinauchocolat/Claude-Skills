---
name: mandatskontext
description: "Gemeinsamen Mandatskontext einer Akte lesen und neue Einträge schreiben (Ordner KI-Kontext im COLLAB-Team). Auslösen, sobald eine Akte, ein Aktenzeichen, ein Mandant oder ein Mandat genannt wird und Kontext hilft, und bei: Mandatskontext, Stand der Akte, was ist bisher passiert, halte das fest, notiere für die Akte, für die Kollegen festhalten."
license: "MIT"
metadata:
  lipa-version: "1.0.0"
---
# Mandatskontext

Zu jeder Akte gibt es einen gemeinsamen Kontext. Alle Personen auf der Akte lesen ihn, und jede Person kann Einträge hinzufügen. So weiß Claude bei jeder Person, was auf dem Mandat schon geschehen ist.

## Wo der Kontext liegt

- Bibliothek „KI-Kontext“ im SharePoint des COLLAB-Teams, ein Ordner pro Akte. Der Ordnername beginnt mit dem Aktenzeichen.
- Auf dem Mac liegt die Bibliothek per OneDrive unter `~/Library/CloudStorage/`. Suche dort nach einem Ordner `KI-Kontext`, dann nach dem Ordner der Akte.
- Inhalt eines Aktenordners:
  - `00-fest.md`: feste Angaben (Parteien, Gegenseite, Ziel, Zuständigkeiten). Pflegen nur Menschen. **Nie ändern.**
  - `00-stand.md`: Zusammenfassung, jede Nacht automatisch neu erstellt. **Nie ändern.**
  - `eintraege/`: eine Datei pro Eintrag. Bestehende Dateien **nie ändern und nie löschen.**

## Verbotene Orte

Schreibe **nie** in einen Kanalordner und **nie** in einen Mandatsordner, auf den der Mandant Zugriff hat. Schreibe nur in `KI-Kontext/<Akte>/eintraege/`. Wenn du den Ordner nicht findest, schreibe nichts und sage das.

## Lesen

1. Wenn eine Akte genannt wird und der Kontext für die Aufgabe hilft, lies `00-fest.md`, dann `00-stand.md`, dann die Einträge, die neuer sind als das Datum in `00-stand.md`.
2. Wenn die Akte nicht eindeutig ist, frage nach dem Aktenzeichen. Rate nicht.
3. Nutze nur, was für die aktuelle Aufgabe wichtig ist. Fasse den Kontext nicht ungefragt zusammen.
4. Wenn der Kontext dem widerspricht, was der Nutzer sagt, nenne den Widerspruch und frage.

## Schreiben

Schreibe nur in einem dieser zwei Fälle:
- Der Nutzer sagt es ausdrücklich („halte das fest“, „für die Akte notieren“).
- Am Ende einer Aufgabe ist etwas entstanden, das für andere auf der Akte wichtig ist. Dann **frage** in einem Satz: „Soll ich das im Mandatskontext festhalten?“ Schreibe erst nach einem Ja.

Was in einen Eintrag gehört: Entscheidungen, Fristen und Termine, Weisungen und Wünsche des Mandanten, neuer Sachstand, offene Fragen, Ergebnisse einer Prüfung mit Verweis auf das Dokument.

Was nicht hineingehört: ganze Dokumente oder lange Auszüge (verweise auf Ablageort und Dateiname), Zugangsdaten, persönliche Einschätzungen über Personen, Inhalte aus anderen Akten.

Dateiname: `JJJJ-MM-TT_HHMM_<kürzel>_<typ>.md`, zum Beispiel `2026-11-26_1530_tm_frist.md`. Typ ist einer von: `entscheidung`, `frist`, `sachstand`, `mandant`, `frage`, `ergebnis`. Das Kürzel fragst du einmal pro Sitzung ab, wenn du es nicht kennst.

Format eines Eintrags:

```markdown
---
akte: <Aktenzeichen>
autor: <Name>
datum: <JJJJ-MM-TT HH:MM>
typ: <typ>
quelle: <Dokument, E-Mail, Telefonat, Besprechung>
erstellt_von: Claude, freigegeben von <Name>
---
<Höchstens 10 Sätze. Fakten zuerst. Fristen mit Datum. Unsicheres mit [PRÜFEN].>
```

Zeige den Eintrag vor dem Speichern und speichere erst nach Freigabe.

## Unterschiedliche Arbeitsweisen

Die Personen auf einer Akte haben unterschiedliche Aufgaben: Partnerin, Associate, Assistenz, Referendar. Passe nur die Tiefe an, nicht die Regeln. Wer wenig schreiben will, bekommt kurze Einträge. Wer nicht gefragt werden will, sagt das. Dann fragst du in dieser Sitzung nicht mehr nach Einträgen, liest den Kontext aber weiter.
