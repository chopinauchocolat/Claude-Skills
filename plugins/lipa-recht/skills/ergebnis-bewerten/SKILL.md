---
name: ergebnis-bewerten
description: "Ein KI-erstelltes juristisches Ergebnis vor dem Versand bewerten: objektiv prüfbare Fakten (gibt es die zitierten Normen und Urteile, stimmen Daten und Beträge) getrennt von einer Bewertung nach Kriterien; Ergebnis Senden, Überarbeiten oder Prüfen. Auslösen bei: KI-Ergebnis prüfen, Halluzinationen finden, Qualität bewerten, vor Versand prüfen."
license: "MIT"
metadata:
  upstream: "open-legal-products/mike-workflows/assistant-workflows/legal-verification-pack/output-scoring"
  upstream-version: "1.0.0"
  upstream-author: "Wieslaw Mazur / MateMatic Solutions"
  lipa-version: "1.0.0"
---
# Output Scoring

## Einsatz bei Linden Partners

Diese Regeln gelten vor dem englischen Workflow unten und haben Vorrang.

- Antworte auf Deutsch. Eine andere Sprache nur, wenn der Nutzer sie verlangt oder das Dokument englisch ist und der Nutzer das Ergebnis in derselben Sprache will.
- Standard ist deutsches Recht und EU-Recht. Wo der Workflow Begriffe aus dem angloamerikanischen Recht nutzt, verwende die deutsche Entsprechung. Wenn es keine gibt, sage das.
- Die Markierung `[VERIFY]` heißt hier `[PRÜFEN]`. Jede Norm, jedes Urteil und jede Frist, die nicht in den vorliegenden Unterlagen steht, erhält `[PRÜFEN]`. Erfinde keine Fundstellen.
- Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.
- Das Ergebnis ist Arbeitsmaterial. Es geht nur nach Freigabe durch die verantwortliche Anwältin oder den verantwortlichen Anwalt nach außen.

Before you send it, score it - and keep what is checkable apart from what must be judged. An AI output can read smoothly and still be wrong. This workflow scores it in two layers: objective (facts you can verify mechanically) and subjective (quality you have to judge against an explicit rubric). Mixing the two is where false confidence comes from - "sounds right" is not "the citations check out".

It scores; it does not write or send. The decision is the lawyer's; the scorecard is the basis.

## Layer 1 - objective (mechanically checkable)

Check, do not guess:

- Citations and provisions - does each cited authority exist, and does the quoted or paraphrased content match the source; were all citations caught (a missed citation is an unverified one).
- Dockets and identifiers - real and correctly written.
- Completeness against the underlying analysis - did any red-flagged finding drop out of the final summary.

The objective result is binary per item: matches or does not. Even one mismatched citation means the output is not ready, whatever the subjective score.

## Layer 2 - subjective (1-5 rubric)

Score each dimension 1-5 with a one-sentence reason:

| Dimension | 1 | 5 |
|---|---|---|
| Legal correctness | thesis wrong or unsupported | thesis sound and grounded in the rule |
| Completeness | omits material issues | covers everything material to the question |
| Clarity | muddled, inconsistent | precise, readable for the intended reader |
| Jurisdiction fit | confuses systems or rules | correct for the governing law |
| Grounding (anti-hallucination) | claims with no basis | every claim has a basis |

## Decision

- Send - Layer 1 clean and the subjective average is at least 4, with no dimension below 3.
- Revise - Layer 1 clean but a dimension scores 2-3 (name it and say why).
- Full verification - Layer 1 has a mismatch or any dimension scores 1: route the deliverable to citation verification and the red-team-pruefung workflow in this pack.

## Output format

A compact scorecard: the Layer 1 line (citations, provisions, dockets, completeness - each OK or X), the five Layer 2 dimensions with scores and reasons, the average, and the decision with its trigger, for example: "Revise (Completeness 3 - limitation period not addressed)".

## Limits

- The subjective score is judgement against a rubric, not an oracle - at high stakes the final call is the lawyer's, and the scorecard is evidence of due diligence.
- Layer 1 does not replace the verification steps it draws on - it aggregates them into one decision.
- It scores the output; it does not create or fix it.

## Attribution

The two-layer method - objective matching plus a subjective judge rubric on a 1-5 scale - is based on DISC-Law-Eval from DISC-LawLLM (Fudan DISC Lab), Apache-2.0. Exam data and the judge model are dropped; the rubric dimensions, thresholds, and framing are the author's own.
