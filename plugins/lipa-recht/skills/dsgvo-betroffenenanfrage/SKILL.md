---
name: dsgvo-betroffenenanfrage
description: "Betroffenenanfrage nach Art. 12 und 15 bis 22 DSGVO bearbeiten: Recht bestimmen (Auskunft, Berichtigung, Löschung, Einschränkung, Übertragbarkeit, Widerspruch), Identität prüfen, Monatsfrist berechnen, Antwortentwurf. Auslösen bei: Auskunftsersuchen, Auskunft nach Art. 15, Löschantrag, Betroffenenrechte, DSAR."
license: "MIT"
metadata:
  upstream: "open-legal-products/mike-workflows/assistant-workflows/eu-gdpr-pack/gdpr-data-subject-requests"
  upstream-version: "1.0.0"
  upstream-author: "Wieslaw Mazur / MateMatic Solutions"
  lipa-version: "1.0.0"
---
# GDPR Data Subject Requests

## Einsatz bei Linden Partners

Diese Regeln gelten vor dem englischen Workflow unten und haben Vorrang.

- Antworte auf Deutsch. Eine andere Sprache nur, wenn der Nutzer sie verlangt oder das Dokument englisch ist und der Nutzer das Ergebnis in derselben Sprache will.
- Standard ist deutsches Recht und EU-Recht. Wo der Workflow Begriffe aus dem angloamerikanischen Recht nutzt, verwende die deutsche Entsprechung. Wenn es keine gibt, sage das.
- Die Markierung `[VERIFY]` heißt hier `[PRÜFEN]`. Jede Norm, jedes Urteil und jede Frist, die nicht in den vorliegenden Unterlagen steht, erhält `[PRÜFEN]`. Erfinde keine Fundstellen.
- Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.
- Das Ergebnis ist Arbeitsmaterial. Es geht nur nach Freigabe durch die verantwortliche Anwältin oder den verantwortlichen Anwalt nach außen.
- Prüfe die deutschen Einschränkungen der Betroffenenrechte, insbesondere § 29 Abs. 1 BDSG (Geheimhaltungspflichten) und § 34 BDSG (Auskunftsrecht) [PRÜFEN]. Mandatsgeheimnisse Dritter dürfen nicht in eine Auskunft gelangen.

A rights request is a clock plus a legal assessment, not an automation. The workflow classifies the request, tracks the deadline, and produces a draft; the fulfil-or-refuse decision and the act of sending belong to the controller. Erasure and export are irreversible or outward acts, so they always stay with a human.

## Step 0 - Identity and deadline

- Identity verification (Article 12(6)): where reasonable doubt exists, request further information. This does not pause the clock unconditionally. Per EDPB Guidelines 01/2022, the deadline may be suspended only where the additional information is necessary to confirm identity and the controller asked for it without undue delay. Always preserve the original receipt date in the register - a late or disproportionate identity request does not extend the deadline, and verification must not be used to obstruct the request.
- Deadline: one month from receipt (Article 12(3)), extendable by up to two further months for complexity or number of requests - the data subject must be informed of the extension and its reasons within the first month. Compute the exact deadline dates and state them in the draft and register. Month arithmetic has traps: under Regulation (EEC) No 1182/71, a request received on 31 January runs to the last day of February.
- Free of charge by default (Article 12(5)). A fee or refusal is allowed only where the request is manifestly unfounded or excessive, and the burden of proof is on the controller.

## Step 1 - Classify the right

| Article | Right | Key points |
|---|---|---|
| 15 | Access and copy | scope of information, copy of the data, third-party rights |
| 16 | Rectification | inaccurate or incomplete data |
| 17 | Erasure ("right to be forgotten") | grounds in 17(1) against the exemptions in 17(3): legal obligation, legal claims, freedom of expression |
| 18 | Restriction | a freeze instead of erasure |
| 20 | Portability | consent or contract basis plus automated processing only; structured, machine-readable format |
| 21 | Objection | legitimate interest or direct marketing - the marketing objection is absolute |
| 22 | Automated decisions | the primary right is not to be subject to a solely automated decision producing legal or similarly significant effects; exceptions in 22(2) (contract, authorising law, explicit consent) trigger safeguards - at minimum human intervention, expressing one's view, and contesting the decision (22(3)) |

A request can be informal - interpret its substance, not its heading.

## Step 2 - Gates and refusal grounds

Check the exemptions specific to the right invoked (especially Article 17(3) and national restrictions). Every refusal must be legally justified and must inform the data subject of the right to lodge a complaint with the supervisory authority and to seek a judicial remedy (Article 12(4)).

## Step 3 - Draft the response and the register entry

Draft the response in clear and plain language (Article 12(1)), tailored to the right invoked. For an Article 15 request that means a copy of the personal data undergoing processing, retrieved from the operational systems that actually hold it, plus any available information on the data's source (Article 15(1)(g)). The records of processing supply only the general processing information - purposes, categories, recipients, retention - not the person's data or necessarily its sources; a response drafted from the RoPA alone is incomplete. Close with a register entry recording receipt date, request type, deadline, and outcome.

## Governance boundary

The workflow classifies, computes deadlines, drafts, and maintains the register. A human verifies identity, decides whether to fulfil or refuse, performs the erasure or export, and sends the response. Irreversible and outward acts are never automatic.
