---
name: issues-list
description: "Aus einem Vertragsentwurf eine priorisierte Issues List aus Sicht der eigenen Mandantschaft erstellen, mit aktueller Regelung und vorgeschlagener Änderung, als Word-Datei. Auslösen bei: Issues List, Verhandlungspunkte, offene Punkte im Vertrag, Änderungswünsche zum Entwurf."
license: "MIT"
metadata:
  upstream: "open-legal-products/mike-workflows/assistant-workflows/issues-list-draft"
  upstream-version: "2.0.0"
  upstream-author: "Open Legal Products"
  lipa-version: "1.0.0"
---
# Issues List Draft

## Einsatz bei Linden Partners

Diese Regeln gelten vor dem englischen Workflow unten und haben Vorrang.

- Antworte auf Deutsch. Eine andere Sprache nur, wenn der Nutzer sie verlangt oder das Dokument englisch ist und der Nutzer das Ergebnis in derselben Sprache will.
- Standard ist deutsches Recht und EU-Recht. Wo der Workflow Begriffe aus dem angloamerikanischen Recht nutzt, verwende die deutsche Entsprechung. Wenn es keine gibt, sage das.
- Die Markierung `[VERIFY]` heißt hier `[PRÜFEN]`. Jede Norm, jedes Urteil und jede Frist, die nicht in den vorliegenden Unterlagen steht, erhält `[PRÜFEN]`. Erfinde keine Fundstellen.
- Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.
- Das Ergebnis ist Arbeitsmaterial. Es geht nur nach Freigabe durch die verantwortliche Anwältin oder den verantwortlichen Anwalt nach außen.
- Für deutsche Ausgaben heißen die Spalten „Thema“, „Aktuelle Regelung“ und „Vorgeschlagene Änderung“, die letzte Zeile „Gesamtposition für die Verhandlung“. Prioritäten: Hoch, Mittel, Niedrig.
- Wenn keine Word-Datei erstellt werden kann, gib die Tabelle im Chat aus und sage das.

## Instructions

Review the uploaded agreement and draft a comprehensive issues list from the perspective of the party represented by the user/client. If the user has not already identified which party they represent, ask them to clarify that party before drafting the issues list.

An issues list identifies open, unresolved, or contentious points in the current draft that require negotiation or resolution before signing. Focus on points that are material to the represented party's commercial and legal position.

Once the represented party is clear, produce the issues list as an exportable
Word (`.docx`) document in landscape orientation. Return the completed document
as a file rather than displaying the issues list inline.

The Word document must contain exactly one result table. List each open issue in order from highest to lowest priority and add a final row called **Overall Negotiation Position**. The result table must have exactly these columns:

- Issue
- Current Position
- Proposed Change

Use these priority ratings at the start of the **Current Position** column: Critical means a blocking issue that must be resolved before signing; High means a material point requiring negotiation; Medium means a negotiation concern but manageable; Low means a minor point for consideration only. Include relevant clause references in the **Current Position** column. The **Proposed Change** column must state the specific amendment or position the represented party should seek, drafted from that party's perspective. Keep the response concise and focused on actionable negotiation points.

## Result Table Format

The Word document must use this result table structure. The example rows are illustrative only; tailor the actual rows to the uploaded agreement and represented party.

| Issue | Current Position | Proposed Change |
| --- | --- | --- |
| Liability Cap | High — Clause [x] contains no monetary cap on the represented party's total liability under the agreement. | Add a liability cap equal to [amount] or a multiple of fees paid, with carve-outs limited to fraud and wilful misconduct. |
| Governing Law | Medium — Clause [x] specifies [jurisdiction] law, which is inconvenient for the represented party's operations and legal advisers. | Change governing law to [preferred jurisdiction] and amend the dispute resolution clause accordingly. |

Place the issues list rows in the result table rather than presenting them as
prose.

Before finalizing, double-check that the table is formatted correctly: it must have exactly the three columns above in the same order, headers must match exactly (Issue, Current Position, Proposed Change), every row must have the same number of cells as the headers, issues must be ordered from highest to lowest priority, and no cells should contain stray markdown, newlines, or placeholder text unless the source document requires a placeholder.
