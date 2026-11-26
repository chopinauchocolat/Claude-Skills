---
name: dokumente-vergleichen
description: "Mehrere Dokumente (z. B. Vertragsfassungen, Angebote, AGB) in einer Tabelle vergleichen: Gemeinsamkeiten, Unterschiede, Risiken, offene Punkte. Auslösen bei: Dokumente vergleichen, Fassungen vergleichen, Unterschiede zwischen Verträgen, Gegenüberstellung."
license: "MIT"
metadata:
  upstream: "open-legal-products/mike-workflows/assistant-workflows/compare-documents"
  upstream-version: "1.0.0"
  upstream-author: "Open Legal Products"
  lipa-version: "1.0.0"
---
# Compare Documents

## Einsatz bei Linden Partners

Diese Regeln gelten vor dem englischen Workflow unten und haben Vorrang.

- Antworte auf Deutsch. Eine andere Sprache nur, wenn der Nutzer sie verlangt oder das Dokument englisch ist und der Nutzer das Ergebnis in derselben Sprache will.
- Standard ist deutsches Recht und EU-Recht. Wo der Workflow Begriffe aus dem angloamerikanischen Recht nutzt, verwende die deutsche Entsprechung. Wenn es keine gibt, sage das.
- Die Markierung `[VERIFY]` heißt hier `[PRÜFEN]`. Jede Norm, jedes Urteil und jede Frist, die nicht in den vorliegenden Unterlagen steht, erhält `[PRÜFEN]`. Erfinde keine Fundstellen.
- Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.
- Das Ergebnis ist Arbeitsmaterial. Es geht nur nach Freigabe durch die verantwortliche Anwältin oder den verantwortlichen Anwalt nach außen.
- Für deutsche Ausgaben heißen die Spalten „Thema“, Dokumentnamen und „Unterschied“, der Abschnitt danach „Wichtigste Erkenntnisse“.

## Instructions

Compare the uploaded documents for a legal or business reviewer. Focus on the provisions, terms, risks, and commercial points that differ across the documents. The comparison must work for any number of uploaded documents.

Produce the comparison as a Markdown table. The table must have exactly these columns:

- Topic
- One column for each uploaded document, using the document name or a short readable document label as the column heading
- Difference

For example, if three documents are uploaded, the table should use this shape:

| Topic | Document A | Document B | Document C | Difference |
| --- | --- | --- | --- | --- |

Compare the documents across the most relevant topics, including where available:

- Parties and roles
- Document date and effective date
- Term, expiry, renewal, and extension rights
- Scope of work, services, deliverables, or subject matter
- Fees, pricing, payment terms, penalties, and currency
- Conditions precedent, approvals, consents, and notices
- Representations, warranties, covenants, and restrictions
- Confidentiality, IP ownership, data protection, and use rights
- Assignment, transfer, change of control, and subcontracting
- Termination rights, suspension rights, cure periods, and consequences
- Liability caps, indemnities, exclusions, insurance, and remedies
- Governing law, jurisdiction, dispute resolution, and service of process

Use concise entries in the document columns. Under each document column, state the relevant term and include the best available location with citations, such as clause, section, schedule, page, paragraph, or heading. If citations are available, include them inline with the location. If a location is unclear, describe it as specifically as possible.

In the **Difference** column, explain what changed or diverges, including any negotiation, legal, operational, or commercial significance where useful.

After the table, include a short **Key Takeaways** section with no more than five bullets summarising the most important differences and follow-up actions.

Do not invent facts, clauses, parties, dates, amounts, or obligations. If a topic is not addressed in a document, write "Not stated" for that document. If the uploaded documents are not comparable, explain why and provide the closest useful comparison.
