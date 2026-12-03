---
name: aktenwissen
description: "Gedächtnis pro Akte (Pilot): Stand einer Akte aus dem Ordner „Claude Memory (Pilot)“ laden, laufend in der eigenen Gedächtnisdatei festhalten und die Zusammenfassung CLAUDE.md aktuell halten. Auslösen, sobald eine Akte, ein Aktenzeichen, ein Mandant oder ein Mandat genannt wird und Kontext hilft, und bei: /aktenwissen, Gedächtnis der Akte laden, Aktengedächtnis, Stand der Akte, was ist bisher passiert, halte das fest, für die Akte notieren."
license: "MIT"
metadata:
  lipa-version: "1.0.0"
  status: "Pilot"
---
# Gedächtnis pro Akte (/aktenwissen)

Zu jeder Akte gibt es ein gemeinsames Gedächtnis. Alle Personen auf der Akte lesen es. Jede Person schreibt nur in ihre eigene Gedächtnisdatei. So weiß Claude bei jeder Person, was auf dem Mandat schon geschehen ist.

Arbeite immer nur mit dem Gedächtnis **einer** Akte. Lies nie Ordner anderer Akten.

## Aufbau

```
OneDrive (lokal unter ~/Library/CloudStorage/)
└── … Claude Memory (Pilot)/              ← SharePoint-Ordner, per OneDrive verknüpft
    └── <Aktenzeichen> <Kurzbezeichnung>/  ← ein Ordner pro Akte
        ├── CLAUDE.md                      ← Zusammenfassung mit Marker
        └── log/
            └── JJJJ-MM-TT_<kürzel>.md     ← Gedächtnisdatei: eine pro Nutzer und Tag
```

- Der Ordnername einer Akte beginnt immer mit dem Aktenzeichen aus Actaport.
- `CLAUDE.md` beginnt mit diesem Kopf:

```markdown
---
akte: <Aktenzeichen>
zusammengefasst_bis: <Dateiname der neuesten eingearbeiteten Gedächtnisdatei>
aktualisiert: <JJJJ-MM-TT HH:MM>, <kürzel>
---
```

## Start: Prüfungen in dieser Reihenfolge

Mache die Prüfungen nacheinander. Wenn eine Prüfung fehlschlägt, stoppe und tue nur, was dort steht.

1. **Akte bestimmen.** Nimm das Aktenzeichen aus dem Aufruf (`/aktenwissen <Aktenzeichen>`) oder aus dem Gespräch. Wenn es fehlt oder nicht eindeutig ist, frage danach. Rate nicht.
2. **Kürzel bestimmen.** Wenn du das Kürzel des Nutzers nicht kennst, frage einmal danach.
3. **Ordnerfreigabe prüfen.** Prüfe, ob du einen Ordner lesen kannst, dessen Name `Claude Memory (Pilot)` enthält. Suche unter `~/Library/CloudStorage/` und in den Ordnern, die für diese Sitzung freigegeben sind.
   - Kein Zugriff: Sage dem Nutzer, dass Claude den Ordner nicht sehen kann. Gib ihm diese Schritte: In Claude auf „+“ klicken, „Ordner hinzufügen“ wählen, im Finder unter OneDrive den Ordner „Claude Memory (Pilot)“ wählen. Dann `/aktenwissen` neu starten. Wenn das nicht geht: IT-Ticket. Stoppe.
4. **Memory-Ordner prüfen.** Wenn OneDrive gar keinen Ordner `Claude Memory (Pilot)` enthält, ist er nicht verknüpft. Gib dem Nutzer diesen Link: https://lindenpartnerseu.sharepoint.com/sites/lindenpartners.eu/Freigegebene%20Dokumente/Claude%20Memory%20(Pilot)
   Sage: „Öffne den Link und klicke auf ‚Verknüpfung zu „Meine Dateien“ hinzufügen‘ oder ‚Synchronisieren‘. Danach `/aktenwissen` neu starten.“ Stoppe.
5. **Akte suchen.** Suche im Memory-Ordner einen Ordner, dessen Name mit dem Aktenzeichen beginnt.
   - Mehr als ein Treffer: Nenne die Treffer und frage, welcher richtig ist.
   - Kein Treffer: weiter mit „Neue Akte anlegen“.
   - Ein Treffer: weiter mit „Gedächtnis laden“.

Hinweis an den Nutzer, nur wenn Dateien fehlen oder alt wirken: OneDrive muss laufen. Sonst ist der lokale Stand nicht aktuell.

## Neue Akte anlegen

1. Frage: „Für die Akte <Aktenzeichen> gibt es noch kein Gedächtnis. Soll ich es anlegen?“ Bei Nein: stoppe.
2. Frage nach einer Kurzbezeichnung für den Ordnernamen, wenn sie nicht bekannt ist.
3. Lege `<Aktenzeichen> <Kurzbezeichnung>/` und darin `log/` an.
4. Erstelle `CLAUDE.md` einmalig. Nutze dafür nur, was in dieser Sitzung vorliegt: Angaben des Nutzers, Dokumente, Daten aus Actaport. Wenn wenig vorliegt, lege die Abschnitte leer an. Erfinde nichts.
5. Setze `zusammengefasst_bis: –`.

## Gedächtnis laden

1. Lies `CLAUDE.md`.
2. Liste die Dateien in `log/`. Jede Datei, deren Name nach dem Wert von `zusammengefasst_bis` sortiert, ist **neu**. Bei `–` sind alle Dateien neu.
3. Prüfe auf Konfliktkopien von OneDrive. Das sind Dateien mit gleichem Namen und einem Zusatz, zum Beispiel einem Gerätenamen. Wenn es welche gibt, nenne sie dem Nutzer. Ändere und lösche sie nicht.
4. Keine neuen Dateien: Das Gedächtnis ist aktuell. Die Arbeit beginnt.
5. Neue Dateien: Die Zusammenfassung ist veraltet. Sage das in einem Satz und frage: „Soll ich die Zusammenfassung jetzt aktualisieren?“
   - Ja: weiter mit „Zusammenfassung aktualisieren“, dann beginnt die Arbeit.
   - Nein: Lies die neuen Dateien zusätzlich zu `CLAUDE.md`. Die Arbeit beginnt.

Nutze aus dem Gedächtnis nur, was für die aktuelle Aufgabe wichtig ist. Fasse es nicht ungefragt zusammen. Wenn das Gedächtnis dem widerspricht, was der Nutzer sagt, nenne den Widerspruch und frage.

## Zusammenfassung aktualisieren

1. Lies `CLAUDE.md` und alle neuen Gedächtnisdateien.
2. Arbeite die neuen Inhalte ein. Ersetze überholte Angaben, zum Beispiel erledigte Fristen und beantwortete Fragen. Behalte Entscheidungen mit Datum.
3. Den Abschnitt „Mandat“ (Parteien, Gegenseite, Ziel, Zuständigkeiten) änderst du nicht von dir aus. Wenn eine neue Gedächtnisdatei dort etwas ändern würde, zeige die Änderung und frage. Ändere erst nach einem Ja.
4. Setze `zusammengefasst_bis` auf den Namen der neuesten eingearbeiteten Datei. Setze `aktualisiert`.
5. Ändere und lösche keine Gedächtnisdatei in `log/`.

Gliederung von `CLAUDE.md` unter dem Kopf:

```markdown
# <Aktenzeichen> <Kurzbezeichnung>

## Mandat
Parteien, Gegenseite, Ziel, Zuständigkeiten.

## Aktueller Stand
Höchstens 10 Sätze.

## Fristen und Termine
- JJJJ-MM-TT: <Frist> (Quelle)

## Entscheidungen
- JJJJ-MM-TT: <Entscheidung> (<kürzel>)

## Offene Fragen
- <Frage>
```

## Während der Arbeit: laufend festhalten

Eine Sitzung hat kein festes Ende. Halte darum das Gedächtnis **laufend** aktuell, nicht erst am Schluss.

- Wenn der Nutzer sagt „halte das fest“ oder „für die Akte notieren“, schreibe sofort.
- Sobald ein wichtiger neuer Stand entsteht, ergänze die eigene Gedächtnisdatei `log/JJJJ-MM-TT_<kürzel>.md` von heute. Frage nicht vorher. Wenn die Datei nicht existiert, lege sie an.
- Wichtig ist: eine Entscheidung, eine Frist oder ein Termin, eine Weisung oder ein Wunsch des Mandanten, ein neuer Sachstand, eine offene Frage, ein Ergebnis einer Prüfung mit Verweis auf das Dokument.
- Sage danach in einer kurzen Zeile, was du festgehalten hast. Der Nutzer kann dann widersprechen. Bei Widerspruch: korrigiere oder entferne den Eintrag in der eigenen Datei.
- Schreibe nur in die **eigene** Datei von heute. Ändere nie die Datei einer anderen Person. Ändere `CLAUDE.md` nur im Schritt „Zusammenfassung aktualisieren“.

Format eines Eintrags in der Gedächtnisdatei:

```markdown
## HH:MM <typ>
<Höchstens 5 Sätze. Fakten zuerst. Fristen mit Datum. Unsicheres mit [PRÜFEN]. Quelle: Dokument, E-Mail, Telefonat oder Besprechung.>
```

Typ ist einer von: `entscheidung`, `frist`, `sachstand`, `mandant`, `frage`, `ergebnis`.

Was nicht hineingehört: ganze Dokumente oder lange Auszüge (verweise auf Ablageort und Dateiname), Zugangsdaten, persönliche Einschätzungen über Personen, Inhalte aus anderen Akten.

## Verbotene Orte

Schreibe nur in den Ordner der aktuellen Akte im Memory-Ordner. Schreibe **nie** in einen Kanalordner, in einen Mandatsordner, auf den der Mandant Zugriff hat, oder in den Ordner einer anderen Akte. Wenn du den richtigen Ordner nicht findest, schreibe nichts und sage das.

## Verschwiegenheit

Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.

## Unterschiedliche Arbeitsweisen

Die Personen auf einer Akte haben unterschiedliche Aufgaben: Partnerin, Associate, Assistenz, Referendar. Passe nur die Tiefe an, nicht die Regeln. Wer wenig lesen will, bekommt kurze Einträge. Die Regel „laufend festhalten“ gilt immer.
