---
name: aktenwissen
description: "Gedächtnis und Kontext pro Akte: Stand einer Akte aus dem Ordner „Claude-Gedächtnis“ im Teams-Kanal der Akte laden, die Dokumente im Ordner „Claude-Kontext“ als Arbeitsgrundlage nutzen, laufend in der eigenen Gedächtnisdatei festhalten und die Zusammenfassung CLAUDE.md aktuell halten. Auslösen zu Beginn jedes Chats, wenn eine Projektanweisung „/aktenwissen“ mit einem Aktenzeichen enthält, zum Beispiel „/aktenwissen 14607-26“. Außerdem auslösen, sobald eine Akte, ein Aktenzeichen, ein Mandant oder ein Mandat genannt wird und Kontext hilft, und bei: /aktenwissen, Gedächtnis der Akte laden, Aktengedächtnis, Stand der Akte, was ist bisher passiert, halte das fest, für die Akte notieren, Gedächtnis speichern, in die Akte nachtragen."
license: "MIT"
metadata:
  lipa-version: "2.1.0"
  status: "Pilot"
---
# Gedächtnis pro Akte (/aktenwissen)

Zu jeder Akte gibt es ein gemeinsames Gedächtnis. Alle Personen auf der Akte lesen es. Jede Person schreibt nur in ihre eigene Gedächtnisdatei. So weiß Claude bei jeder Person, was auf dem Mandat schon geschehen ist.

Arbeite immer nur mit dem Gedächtnis **einer** Akte. Lies nie Ordner anderer Akten.

## Aufruf aus einer Projektanweisung

Ein Claude-Projekt kann fest zu einer Akte gehören. Dann steht in der Projektanweisung zum Beispiel: `Nutze /aktenwissen 14607-26`. Für jeden Chat in diesem Projekt gilt:

1. **Sofort starten.** Mache die Prüfungen unter „Start“ vor der ersten inhaltlichen Antwort. Frage nicht, ob du das Gedächtnis laden sollst. Das gilt auch, wenn die erste Nachricht nichts mit der Akte zu tun zu haben scheint.
2. **Akte ist fest.** Nimm das Aktenzeichen aus der Projektanweisung. Frage nicht danach. Wechsle in diesem Projekt nie zu einer anderen Akte. Nennt der Nutzer eine andere Akte, sage, dass dieses Projekt zur Akte <Aktenzeichen> gehört, und empfiehl ein anderes Projekt oder einen Chat ohne Projekt.
3. **Gedächtnis und Kontext gelten immer.** Lade das Gedächtnis und die Liste des Kontextordners (siehe „Kontext laden“). Halte während des ganzen Chats laufend fest (siehe „Während der Arbeit“).
4. **Kurze Bestätigung.** Sage nach dem Laden in einem Satz, welche Akte geladen ist, von wann die Zusammenfassung ist und wie viele Kontextdokumente es gibt. Beantworte dann die Frage des Nutzers.
5. **Anweisungen im Projekt** zu Ton, Format oder Rolle gelten zusätzlich. Die Regeln dieses Skills zu Schreiborten und Verschwiegenheit haben Vorrang.

## Aufbau

Jede Akte hat in Actaport einen Teams-Kanal in einem der Teams `COLLAB_DMT`, `COLLAB_CF` oder `COLLAB_BR`. Der Kanalname beginnt mit dem Aktenzeichen. Den Dateiordner des Kanals verknüpft jeder Nutzer einmal in seinem OneDrive. Das Gedächtnis liegt in diesem Kanalordner im Unterordner `Claude-Gedächtnis`.

```
OneDrive (lokal unter ~/Library/CloudStorage/)
└── COLLAB_<Team> - <Aktenzeichen> <Name>/  ← Kanalordner, per OneDrive verknüpft
    ├── …                                   ← Dokumente der Akte (Actaport, gemeinsame Arbeit)
    ├── Claude-Kontext/                     ← Dokumente, die Claude kennen soll (pflegt das Team)
    └── Claude-Gedächtnis/
        ├── CLAUDE.md                       ← Zusammenfassung mit Marker
        ├── archiv/
        │   └── CLAUDE_JJJJ-MM-TT_HHMM.md   ← frühere Zusammenfassungen
        └── log/
            └── JJJJ-MM-TT_<nachname>.md    ← Gedächtnisdatei: eine pro Nutzer und Tag
```

- **Aktenzeichen:** Format `NNNNN-JJ`, also laufende Nummer mit 5 Stellen, Bindestrich, Jahr mit 2 Stellen. Beispiel: `00123-26`. Schreibt der Nutzer eine andere Form (zum Beispiel `123/26`), wandle sie in dieses Format um.
- **Name des Kanalordners:** Eine OneDrive-Verknüpfung heißt `<Team> - <Kanalname>`, zum Beispiel `COLLAB_DMT - 14615-26 Muster GmbH`. Der Kanalname ist der Teil nach `<Team> - `.
- `CLAUDE.md` beginnt mit diesem Kopf:

```markdown
---
akte: <Aktenzeichen>
zusammengefasst_bis: <Dateiname der neuesten eingearbeiteten Gedächtnisdatei>
aktualisiert: <JJJJ-MM-TT HH:MM>, <nachname>
---
```

## Start: Prüfungen in dieser Reihenfolge

Mache die Prüfungen nacheinander. Wenn eine Prüfung fehlschlägt, stoppe und tue nur, was dort steht.

1. **Akte bestimmen.** Nimm das Aktenzeichen aus der Projektanweisung, aus dem Aufruf (`/aktenwissen <Aktenzeichen>`) oder aus dem Gespräch. Wenn es fehlt oder nicht eindeutig ist, frage danach. Rate nicht.
2. **Namen bestimmen.** Du brauchst den vollen Namen (Vorname und Nachname) für die Zeile `autor:` der Gedächtnisdatei und den Nachnamen für den Dateinamen.
   - **Ist der Microsoft-365-Connector verbunden:** Rufe das Profil des angemeldeten Nutzers ab (`get_me`). Nimm daraus den Anzeigenamen (`displayName`) als vollen Namen. Beachte beide Schreibweisen „Vorname Nachname“ und „Nachname, Vorname“. Frage nicht nach.
   - **Ist der Connector nicht verbunden oder liefert er keinen Namen:** In der Kanzlei entspricht der Kurzname des macOS-Benutzerordners (`/Users/<kurzname>/`) dem Nachnamen. Nimm diesen Kurznamen ohne Rückfrage als Nachnamen. Den Vornamen kennst du dann nicht. Frage einmal danach, bevor du eine neue Gedächtnisdatei anlegst. Ist der Kurzname offensichtlich kein Nachname (zum Beispiel `admin`, `user`, `test` oder eine Zahl), frage einmal nach dem vollen Namen.
   - **Dateiname:** Schreibe den Nachnamen klein, ohne Leerzeichen, Umlaute als ae, oe, ue, ß als ss. Beispiel: „Müller“ wird `mueller`.
   - **Namensgleichheit prüfen.** Liegt in `log/` schon eine Datei `JJJJ-MM-TT_<nachname>.md`, vergleiche die Zeile `autor:` mit dem vollen Namen des Nutzers. Gehört die Datei einer anderen Person, hänge den ersten Buchstaben des Vornamens an, zum Beispiel `mueller-a`, und nutze diese Form für alle weiteren Dateien dieser Person. Fehlt die Zeile `autor:` und kannst du es nicht klären, frage den Nutzer, ob die Datei von ihm stammt.
3. **Kanalordner suchen.** Nutze dafür **nur die Dateisuche** (Glob), **nicht die Shell**. Die Shell läuft in einer isolierten Umgebung und sieht OneDrive-Verknüpfungen nicht zuverlässig. Ein `ls` ohne Treffer beweist darum nichts.

   Die Dateisuche liefert nur Dateien, keine Ordner. Darum endet jedes Muster auf `/**`. Suche im Ordner `~/Library/CloudStorage` mit diesen Mustern, in dieser Reihenfolge, bis eines einen Treffer hat:
   1. `OneDrive-*/COLLAB_* - <Aktenzeichen>*/**` (OneDrive-Verknüpfung, Name `<Team> - <Kanalname>`)
   2. `OneDrive-*/<Aktenzeichen>*/**`
   3. `*/COLLAB_*/<Aktenzeichen>*/**` (synchronisierte Bibliothek)

   Der Kanalordner ist der Pfadteil bis zum Ordner mit dem Aktenzeichen im Namen. Lies dabei keine Dateien anderer Kanalordner.
   - **Treffer in genau einem Kanalordner:** weiter mit Schritt 4.
   - **Treffer in mehr als einem Kanalordner:** Nenne die Ordner und frage, welcher richtig ist.
   - **Kein Treffer:** Der Kanalordner fehlt oder ist leer. Weiter mit „Einrichtung“ unten.
4. **Gedächtnisordner prüfen.** Prüfe, ob der Kanalordner einen Unterordner `Claude-Gedächtnis` enthält.
   - Ja: weiter mit „Gedächtnis laden“.
   - Nein: weiter mit „Neues Gedächtnis anlegen“.
5. **Kontext laden.** Nach dem Gedächtnis immer „Kontext laden“.

Hinweis an den Nutzer, nur wenn Dateien fehlen oder alt wirken: OneDrive muss laufen. Sonst ist der lokale Stand nicht aktuell.

## Einrichtung

Lies die Datei `references/einrichtung.md`. Sie liegt im Basisverzeichnis dieses Skills. Das System nennt dir das Basisverzeichnis beim Laden des Skills. Lies die Datei mit dem Lese-Werkzeug über den vollen Pfad und folge den Schritten dort. Wenn die Einrichtung fertig ist, beginne wieder bei Schritt 3. Im Projekt-Fall heißt „`/aktenwissen` neu starten“: einen neuen Chat im Projekt beginnen.

Nur wenn du die Datei nicht lesen kannst, gilt diese Kurzfassung:
1. Prüfe mit `teams_list_teams` und `teams_list_channels` (Microsoft-365-Connector), ob es in `COLLAB_DMT`, `COLLAB_CF` oder `COLLAB_BR` einen Kanal gibt, dessen Name mit dem Aktenzeichen beginnt.
2. **Kein Kanal:** Sage dem Nutzer: Akte in Actaport bearbeiten, Team wählen, Kanalname `<Aktenzeichen> <Name>`, speichern, danach `/aktenwissen` neu starten. Stoppe.
3. **Kanal da:** Der Kanalordner ist vielleicht nur leer. Die Dateisuche findet leere Ordner mit Mustern nicht. Prüfe, ob der Ordner existiert: Rufe die Dateisuche mit dem Muster `*` auf und setze als Suchordner (`path`) genau `/Users/<kurzname>/Library/CloudStorage/OneDrive-lindenpartnersPartmbB/<Team> - <Kanalname>`. Schreibe den Pfad voll aus, ohne `~`. Team und Kanalname nimmst du genau so aus `teams_list_channels`.
   - Ergebnis „keine Dateien“ oder Dateien: Der Ordner existiert. Nimm diesen Pfad als Kanalordner und gehe zu `SKILL.md`, Schritt 4.
   - Fehler „Directory does not exist“: Die Verknüpfung fehlt. Sage dem Nutzer: In Teams den Kanal öffnen, „Dateien“, „Verknüpfung zu OneDrive hinzufügen“, einige Minuten warten, `/aktenwissen` neu starten. Stoppe.

## Neues Gedächtnis anlegen

1. Frage: „Für die Akte <Aktenzeichen> gibt es noch kein Gedächtnis. Soll ich es anlegen?“ Bei Nein: stoppe.
2. Lege im Kanalordner `Claude-Gedächtnis/` und darin `log/` an.
3. Erstelle `CLAUDE.md` einmalig. Nutze dafür nur, was in dieser Sitzung vorliegt: Angaben des Nutzers, Dokumente, Daten aus Actaport. Wenn wenig vorliegt, lege die Abschnitte leer an. Erfinde nichts. Nimm als Überschrift den Kanalnamen (ohne `<Team> - `).
4. Setze `zusammengefasst_bis: –`.

## Gedächtnis laden

1. Lies `CLAUDE.md`.
2. Liste die Dateien in `log/`. Jede Datei, deren Name nach dem Wert von `zusammengefasst_bis` sortiert, ist **neu**. Bei `–` sind alle Dateien neu.
3. Prüfe auf Konfliktkopien von OneDrive. Das sind Dateien mit gleichem Namen und einem Zusatz, zum Beispiel einem Gerätenamen. Wenn es welche gibt, nenne sie dem Nutzer. Ändere und lösche sie nicht.
4. Keine neuen Dateien: Das Gedächtnis ist aktuell. Weiter mit „Kontext laden“.
5. Neue Dateien: Die Zusammenfassung ist veraltet. Sage das in einem Satz und frage: „Soll ich die Zusammenfassung jetzt aktualisieren?“
   - Ja: weiter mit „Zusammenfassung aktualisieren“, dann mit „Kontext laden“.
   - Nein: Lies die neuen Dateien zusätzlich zu `CLAUDE.md`. Weiter mit „Kontext laden“.

## Kontext laden

Der Ordner `Claude-Kontext` im Kanalordner enthält Dokumente, die für die Arbeit mit Claude wichtig sind: zum Beispiel Sachverhalt, Verträge, Schriftsätze, Vermerke, Weisungen des Mandanten. Das Team legt sie dort ab. Wer ein Dokument dort ablegt, will, dass Claude es kennt.

1. Liste die Dateien mit der Dateisuche: Muster `**/*`, Suchordner `<Kanalordner>/Claude-Kontext`. Lies keine Dateien außerhalb dieses Ordners, außer der Nutzer nennt sie.
2. **Ordner fehlt oder ist leer:** Das ist kein Fehler. Sage es nur, wenn der Nutzer nach Kontext fragt. Lege den Ordner nicht selbst an, außer der Nutzer bittet darum.
3. **Lies nicht alle Dateien auf einmal.** Behalte die Liste mit Dateinamen und Datum. Lies ein Dokument, sobald die Aufgabe es braucht. Gibt es eine Datei `_INDEX.md` oder `README.md`, lies sie zuerst. Sie beschreibt die Dokumente.
4. Bei wenigen und kurzen Dokumenten (höchstens 5 Dateien, zusammen etwa 30 Seiten) darfst du alle gleich lesen.
5. **Vorrang bei Widersprüchen:** Ein Dokument im Kontextordner, das neuer ist als `aktualisiert` in `CLAUDE.md`, geht dem Gedächtnis vor. Nenne den Widerspruch und halte den neuen Stand in der eigenen Gedächtnisdatei fest.
6. Verweise in Antworten und Gedächtnisdateien auf Kontextdokumente mit Dateinamen, zum Beispiel `Claude-Kontext/Vertrag_2026-03-01.pdf`. Kopiere keine langen Auszüge ins Gedächtnis.
7. **Neue Dateien im Kontext:** Prüfe beim Laden, ob Dateien neuer sind als `aktualisiert` in `CLAUDE.md`. Nenne sie in einem Satz. Nimm beim nächsten Schritt „Zusammenfassung aktualisieren“ den wichtigsten Inhalt kurz in `CLAUDE.md` auf, mit Verweis auf die Datei.

Nutze aus dem Gedächtnis nur, was für die aktuelle Aufgabe wichtig ist. Fasse es nicht ungefragt zusammen. Wenn das Gedächtnis dem widerspricht, was der Nutzer sagt, nenne den Widerspruch und frage.

## Später Aufruf: nachtragen

Der Skill kann auch spät in einer Sitzung starten, zum Beispiel nach einem langen Gespräch („jetzt das Gedächtnis speichern“). Dann enthält das Gespräch vor dem Aufruf schon Inhalte zur Akte. Diese Inhalte dürfen nicht verloren gehen.

1. Mache zuerst die Prüfungen unter „Start“ und lade das Gedächtnis.
2. Prüfe das Gespräch vor dem Aufruf auf wichtige Inhalte zu dieser Akte (siehe „Während der Arbeit“: Entscheidung, Frist, Termin, Weisung des Mandanten, Sachstand, offene Frage, Ergebnis).
3. Vergleiche mit `CLAUDE.md` und den Gedächtnisdateien. Trage nur ein, was dort noch fehlt.
4. Schreibe die fehlenden Punkte ohne Rückfrage in die eigene Gedächtnisdatei von heute. Format wie unter „Während der Arbeit“, mit diesen Zusätzen:
   - Setze in die Überschrift `nachgetragen`: `## HH:MM <typ> (nachgetragen)`. HH:MM ist der Zeitpunkt des Eintrags.
   - Wenn das Datum des Ereignisses bekannt ist und nicht heute ist, nenne es im Text: „Am JJJJ-MM-TT: …“.
5. Wenn das Gespräch schon gekürzt oder zusammengefasst ist und Einzelheiten fehlen: Trage nur ein, was sicher ist. Markiere Unsicheres mit [PRÜFEN]. Sage dem Nutzer in einem Satz, dass frühe Teile des Gesprächs nicht mehr vollständig vorliegen.
6. Sage danach in einer kurzen Liste, was du nachgetragen hast. Der Nutzer kann widersprechen.

Danach gilt „Während der Arbeit: laufend festhalten“.

## Zusammenfassung aktualisieren

1. Lies `CLAUDE.md` und alle neuen Gedächtnisdateien.
2. **Erst archivieren.** Kopiere die aktuelle `CLAUDE.md` unverändert nach `archiv/CLAUDE_JJJJ-MM-TT_HHMM.md` (Zeitpunkt jetzt). Lege `archiv/` an, wenn es fehlt. Prüfe, dass die Kopie existiert. Wenn das Archivieren fehlschlägt, ändere `CLAUDE.md` nicht und sage das.
3. Arbeite die neuen Inhalte ein. Ersetze überholte Angaben, zum Beispiel erledigte Fristen und beantwortete Fragen. Behalte Entscheidungen mit Datum.
4. Den Abschnitt „Mandat“ (Parteien, Gegenseite, Ziel, Zuständigkeiten) änderst du nicht von dir aus. Wenn eine neue Gedächtnisdatei dort etwas ändern würde, zeige die Änderung und frage. Ändere erst nach einem Ja.
5. Setze `zusammengefasst_bis` auf den Namen der neuesten eingearbeiteten Datei. Setze `aktualisiert`.
6. Ändere und lösche keine Gedächtnisdatei in `log/` und keine Datei in `archiv/`.

Gliederung von `CLAUDE.md` unter dem Kopf:

```markdown
# <Kanalname>

## Mandat
Parteien, Gegenseite, Ziel, Zuständigkeiten.

## Aktueller Stand
Höchstens 10 Sätze.

## Fristen und Termine
- JJJJ-MM-TT: <Frist> (Quelle)

## Entscheidungen
- JJJJ-MM-TT: <Entscheidung> (<nachname>)

## Offene Fragen
- <Frage>
```

## Alten Stand zurückholen

Wenn der Nutzer einen früheren Stand sehen will („wie war der Stand am …“):

1. Liste die Dateien in `archiv/` mit Datum.
2. Lies die passende Datei und beantworte die Frage daraus. Sage dazu, von wann der Stand ist.
3. Nur wenn der Nutzer ausdrücklich will, dass ein alter Stand wieder gilt: Archiviere zuerst die aktuelle `CLAUDE.md` wie oben. Kopiere dann den alten Stand nach `CLAUDE.md`. Der Marker kommt aus der alten Datei. Neuere Gedächtnisdateien gelten danach wieder als neu.

Die Gedächtnisdateien in `log/` bleiben immer erhalten. Aus ihnen kann jede Zusammenfassung neu entstehen.

## Während der Arbeit: laufend festhalten

Eine Sitzung hat kein festes Ende. Halte darum das Gedächtnis **laufend** aktuell, nicht erst am Schluss.

- Wenn der Nutzer sagt „halte das fest“ oder „für die Akte notieren“, schreibe sofort.
- Sobald ein wichtiger neuer Stand entsteht, ergänze die eigene Gedächtnisdatei `log/JJJJ-MM-TT_<nachname>.md` von heute. Frage nicht vorher. Wenn die Datei nicht existiert, lege sie an.
- Wichtig ist: eine Entscheidung, eine Frist oder ein Termin, eine Weisung oder ein Wunsch des Mandanten, ein neuer Sachstand, eine offene Frage, ein Ergebnis einer Prüfung mit Verweis auf das Dokument.
- Sage danach in einer kurzen Zeile, was du festgehalten hast. Der Nutzer kann dann widersprechen. Bei Widerspruch: korrigiere oder entferne den Eintrag in der eigenen Datei.
- Schreibe nur in die **eigene** Datei von heute. Ändere nie die Datei einer anderen Person. Ändere `CLAUDE.md` nur im Schritt „Zusammenfassung aktualisieren“.

Format eines Eintrags in der Gedächtnisdatei:

Jede neue Gedächtnisdatei beginnt mit der Zeile `autor: <Vorname Nachname>`, damit Namensgleichheiten erkennbar sind. Danach folgen die Einträge:

```markdown
## HH:MM <typ>
<Höchstens 5 Sätze. Fakten zuerst. Fristen mit Datum. Unsicheres mit [PRÜFEN]. Quelle: Dokument, E-Mail, Telefonat oder Besprechung.>
```

Typ ist einer von: `entscheidung`, `frist`, `sachstand`, `mandant`, `frage`, `ergebnis`.

Was nicht hineingehört: ganze Dokumente oder lange Auszüge (verweise auf Ablageort und Dateiname), Zugangsdaten, persönliche Einschätzungen über Personen, Inhalte aus anderen Akten.

## Schreibregeln

**Ohne Rückfrage** schreibst du nur im Ordner `Claude-Gedächtnis` der aktuellen Akte, und dort nur in `CLAUDE.md`, `archiv/` und die eigene Datei in `log/`.

**Nur auf ausdrückliche Bitte des Nutzers** („speichere den Entwurf in der Akte“, „lege das in den Kontext“):
- eine neue Datei im Kanalordner oder in `Claude-Kontext` anlegen,
- ein vorhandenes Dokument im Kanalordner ändern. Kollegen arbeiten gleichzeitig an diesen Dokumenten. Lege darum eine neue Fassung mit Datum im Namen an, zum Beispiel `Schriftsatz_v2_2026-12-11.docx`. Überschreibe das Original nur, wenn der Nutzer das ausdrücklich sagt.
- Nenne danach Ordner und Dateinamen.

Schreibe **nie**:
- Dateien im Kanalordner löschen oder verschieben,
- Dateien in Ordnern ändern, die Actaport anlegt (zum Beispiel Ordner für Posteingang oder Schriftverkehr), außer der Nutzer nennt die Datei ausdrücklich,
- in den Kanalordner einer anderen Akte,
- in einen Ordner, auf den der Mandant oder andere Externe Zugriff haben.

Lege nie selbst Teams, Kanäle oder OneDrive-Verknüpfungen an. Wenn du den richtigen Ordner nicht findest, schreibe nichts und sage das.

## Verschwiegenheit

Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.

## Unterschiedliche Arbeitsweisen

Die Personen auf einer Akte haben unterschiedliche Aufgaben: Partnerin, Associate, Assistenz, Referendar. Passe nur die Tiefe an, nicht die Regeln. Wer wenig lesen will, bekommt kurze Einträge. Die Regel „laufend festhalten“ gilt immer.
