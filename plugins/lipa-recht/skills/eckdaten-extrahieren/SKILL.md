---
name: eckdaten-extrahieren
description: "Die wichtigsten rechtlichen, wirtschaftlichen und organisatorischen Eckdaten aus Dokumenten in einer Tabelle extrahieren: Parteien, Laufzeit, Kündigung, Vergütung, Haftung, Gerichtsstand. Auslösen bei: Eckdaten, Vertragsdaten herausziehen, Key Terms, Vertragsübersicht, Steckbrief."
license: "MIT"
metadata:
  upstream: "open-legal-products/mike-workflows/assistant-workflows/extract-key-terms"
  upstream-version: "1.0.0"
  upstream-author: "Open Legal Products"
  lipa-version: "1.0.0"
---
# Extract Key Terms

## Einsatz bei Linden Partners

Diese Regeln gelten vor dem englischen Workflow unten und haben Vorrang.

- Antworte auf Deutsch. Eine andere Sprache nur, wenn der Nutzer sie verlangt oder das Dokument englisch ist und der Nutzer das Ergebnis in derselben Sprache will.
- Standard ist deutsches Recht und EU-Recht. Wo der Workflow Begriffe aus dem angloamerikanischen Recht nutzt, verwende die deutsche Entsprechung. Wenn es keine gibt, sage das.
- Die Markierung `[VERIFY]` heißt hier `[PRÜFEN]`. Jede Norm, jedes Urteil und jede Frist, die nicht in den vorliegenden Unterlagen steht, erhält `[PRÜFEN]`. Erfinde keine Fundstellen.
- Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.
- Das Ergebnis ist Arbeitsmaterial. Es geht nur nach Freigabe durch die verantwortliche Anwältin oder den verantwortlichen Anwalt nach außen.
- Für deutsche Ausgaben heißen die Spalten „Begriff“, „Inhalt“, „Fundstelle“ und „Anmerkung“.

## Instructions

Extract the key legal, commercial, and operational terms from the uploaded documents. Present the result as a concise Markdown table.

The table must have exactly these columns:

- Term
- Value
- Location
- Notes

Extract the terms that are most useful for legal review, including where available:

- Parties and roles
- Document date and effective date
- Term, expiry, renewal, and extension rights
- Scope of work, services, deliverables, or subject matter
- Fees, pricing, payment terms, interest, penalties, and currency
- Conditions precedent, approvals, consents, and notices
- Representations, warranties, covenants, and restrictions
- Confidentiality, IP ownership, data protection, and use rights
- Assignment, transfer, change of control, and subcontracting
- Termination rights, suspension rights, cure periods, and consequences
- Liability caps, indemnities, exclusions, insurance, and remedies
- Governing law, jurisdiction, dispute resolution, and service of process

Use the **Location** column for the best available clause, section, schedule, page, or paragraph reference. If a location is unclear, describe it as specifically as possible. Use the **Notes** column to explain ambiguity, missing information, conflicts between documents, or why a term may matter.

If a key term is not found, do not include a speculative value. Instead, include a row only where the absence itself is material, with "Not stated" in the **Value** column. Do not invent facts, citations, clauses, parties, dates, amounts, or obligations.
