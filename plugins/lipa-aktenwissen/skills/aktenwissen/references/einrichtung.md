# Einrichtung: Kanal, Verknüpfung, Ordnerzugriff

Lies diese Datei nur, wenn `SKILL.md` dich hierher schickt. Das ist der Fall, wenn du keinen Kanalordner zur Akte findest.

Ziel: Finde heraus, was fehlt. Sage dem Nutzer genau einen nächsten Schritt. Stoppe dann.

Läuft der Skill aus einer Projektanweisung: Wo unten „Starte `/aktenwissen <Aktenzeichen>` neu“ steht, sage stattdessen „Beginne einen neuen Chat in diesem Projekt“.

Regeln für die ganze Einrichtung:
- Schreibe nichts. Lege keine Ordner, Kanäle, Teams oder Verknüpfungen an.
- Lies keine Dateien in fremden Kanälen. Du brauchst nur Namen von Teams und Kanälen.
- Gib Aktenzeichen und Kanalnamen nie in eine Websuche ein.

## Schritt 1: Ordnerzugriff prüfen

Prüfe, ob du `~/Library/CloudStorage/` lesen kannst und dort einen Ordner `OneDrive-…` siehst.

- **Ja:** weiter mit Schritt 2.
- **Nein:** Claude hat keinen Zugriff auf OneDrive. Sage dem Nutzer:
  > Ich kann deinen OneDrive-Ordner nicht sehen. Klicke in Claude auf „+“ und wähle „Ordner hinzufügen“. Wähle im Finder unter „OneDrive – lindenpartners PartmbB“ den ganzen OneDrive-Ordner oder nur den Ordner der Akte. Starte danach `/aktenwissen <Aktenzeichen>` neu.

  Wenn der Nutzer nur den Ordner der Akte freigeben will und den Ordner nicht findet, mache mit Schritt 2 weiter. Sonst stoppe.

## Schritt 2: Kanal in Teams prüfen

Prüfe, ob der Microsoft-365-Connector die Werkzeuge `teams_list_teams` und `teams_list_channels` hat.

**Werkzeuge vorhanden:**

1. Rufe `teams_list_teams` auf. Behalte nur die Teams `COLLAB_DMT`, `COLLAB_CF` und `COLLAB_BR`.
2. Wenn keines dieser Teams in der Liste ist: Der Nutzer ist nicht Mitglied. Sage: „Du bist in keinem COLLAB-Team. Bitte erstelle ein IT-Ticket.“ Stoppe.
3. Rufe `teams_list_channels` für jedes dieser Teams auf.
4. Suche Kanäle, deren Name mit dem Aktenzeichen beginnt. Prüfe nur den Anfang des Namens.
   - **Kein Kanal:** weiter mit Fall A.
   - **Ein Kanal:** weiter mit Fall B. Merke dir Team und Kanalname.
   - **Mehr als ein Kanal:** Nenne Team und Kanalname jedes Treffers. Sage, dass es pro Akte nur einen Kanal geben darf, und bitte den Nutzer, das in Actaport zu klären. Stoppe.

**Werkzeuge nicht vorhanden oder Aufruf mit Fehler:**

Du kannst nicht prüfen, ob der Kanal existiert. Frage den Nutzer einmal:
> Ich finde keinen Ordner zur Akte <Aktenzeichen> und kann Teams nicht prüfen. Gibt es in Teams in COLLAB_DMT, COLLAB_CF oder COLLAB_BR schon einen Kanal, der mit <Aktenzeichen> beginnt?

- Nein oder weiß nicht: Fall A.
- Ja: Fall B.

## Fall A: Kein Kanal zur Akte

Die Akte ist in Actaport noch nicht mit Teams verbunden. Sage dem Nutzer:

> Für die Akte <Aktenzeichen> gibt es noch keinen Teams-Kanal. So legst du ihn an:
> 1. Öffne die Akte in Actaport und klicke auf „Bearbeiten“.
> 2. Wähle das Team: COLLAB_DMT, COLLAB_CF oder COLLAB_BR.
> 3. Ändere den Kanalnamen. Er muss mit dem Aktenzeichen beginnen: `<Aktenzeichen> <Name>`, zum Beispiel `00123-26 Muster GmbH ./. Beispiel AG`.
> 4. Speichere. Actaport legt den Kanal an und synchronisiert die Akte.
> 5. Öffne den Kanal in Teams einmal und klicke auf „Dateien“.
> 6. Starte danach `/aktenwissen <Aktenzeichen>` neu.

Stoppe.

## Fall B: Kanal da, aber kein Ordner im OneDrive

Die Dateisuche hat keinen Treffer. Der Kanalordner fehlt im OneDrive, oder er ist leer. Leere Ordner findet die Dateisuche mit Mustern nicht.

1. Prüfe, ob der Ordner existiert: Rufe die Dateisuche mit dem Muster `*` auf und setze als Suchordner (`path`) genau `/Users/<kurzname>/Library/CloudStorage/OneDrive-lindenpartnersPartmbB/<Team> - <Kanalname>`. Schreibe den Pfad voll aus, ohne `~`. Team und Kanalname nimmst du genau so aus `teams_list_channels`.
   - Ergebnis „keine Dateien“ oder Dateien: Der Ordner existiert. Nimm diesen Pfad als Kanalordner und gehe zu `SKILL.md`, Schritt 4.
   - Fehler „Directory does not exist“: Die Verknüpfung fehlt. Weiter mit Punkt 2.
2. Wenn der Connector `sharepoint_folder_search` hat: Suche den Ordner mit dem Kanalnamen. Wenn du genau einen Treffer im Team aus Schritt 2 findest, nimm seinen Link (`webUrl`). Sonst nimm keinen Link.
3. Sage dem Nutzer:

> Der Kanal „<Kanalname>“ im Team <Team> existiert. Er ist aber noch nicht mit deinem OneDrive verknüpft. So verknüpfst du ihn:
> 1. Öffne in Teams den Kanal „<Kanalname>“ und klicke auf „Dateien“. [Oder öffne diesen Link: <webUrl>]
> 2. Klicke auf „Verknüpfung zu OneDrive hinzufügen“ (im Browser: „Verknüpfung zu ‚Meine Dateien‘ hinzufügen“).
> 3. Warte einige Minuten. Im Finder erscheint der Ordner „<Team> - <Kanalname>“ unter „OneDrive – lindenpartners PartmbB“.
> 4. Starte danach `/aktenwissen <Aktenzeichen>` neu.

4. Stoppe.

Wenn du Team und Kanalname nicht aus dem Connector hast, kannst du Punkt 1 nicht prüfen. Frage dann nach dem genauen Ordnernamen im Finder und prüfe diesen Namen wie in Punkt 1. Rate den Namen nicht. Schreibe nie in einen Pfad, den die Prüfung nicht bestätigt hat. Ein falscher Name legt einen neuen Ordner im persönlichen OneDrive an.

Füge bei Fall B diesen Hinweis an, wenn der Nutzer sagt, dass er die Verknüpfung schon angelegt hat:
- OneDrive muss laufen. Prüfe das Wolkensymbol in der Menüleiste.
- Der Abgleich kann einige Minuten dauern.
- Wenn Claude nur einzelne Ordner freigegeben hat: Der neue Ordner muss auch in Claude freigegeben sein (siehe Schritt 1).

## Bekannte Probleme

Nenne diese Punkte nur, wenn sie zum Fall passen.

- **„Dateien“ im Kanal ist leer oder zeigt einen Fehler.** SharePoint legt den Ordner manchmal erst an, wenn jemand „Dateien“ zum ersten Mal öffnet. Lass den Nutzer „Dateien“ öffnen, einige Sekunden warten und neu laden.
- **Kanalname ohne Aktenzeichen.** Der Kanal wurde ohne Aktenzeichen am Anfang angelegt. Der Nutzer soll den Namen in Actaport korrigieren. Wenn der Ordner danach noch den alten Namen hat: IT-Ticket.
- **Kanal ist privat oder geteilt.** Dann liegt der Ordner auf einer eigenen SharePoint-Seite. Das ist nicht vorgesehen. IT-Ticket.
