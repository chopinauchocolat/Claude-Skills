---
name: dsgvo-datenpanne
description: "Datenschutzverletzung nach Art. 33 und 34 DSGVO bearbeiten: Einordnung, Risikobewertung, 72-Stunden-Frist ab Kenntnis, Benachrichtigung Betroffener, Entwürfe für Meldung an die Aufsicht, Betroffeneninformation und Registereintrag. Auslösen bei: Datenpanne, Datenleck, Fehlversand, Ransomware, verlorenes Gerät, Meldung an Datenschutzbehörde."
license: "MIT"
metadata:
  upstream: "open-legal-products/mike-workflows/assistant-workflows/eu-gdpr-pack/gdpr-breach-notification"
  upstream-version: "1.0.0"
  upstream-author: "Wieslaw Mazur / MateMatic Solutions"
  lipa-version: "1.0.0"
---
# GDPR Breach Notification

## Einsatz bei Linden Partners

Diese Regeln gelten vor dem englischen Workflow unten und haben Vorrang.

- Antworte auf Deutsch. Eine andere Sprache nur, wenn der Nutzer sie verlangt oder das Dokument englisch ist und der Nutzer das Ergebnis in derselben Sprache will.
- Standard ist deutsches Recht und EU-Recht. Wo der Workflow Begriffe aus dem angloamerikanischen Recht nutzt, verwende die deutsche Entsprechung. Wenn es keine gibt, sage das.
- Die Markierung `[VERIFY]` heißt hier `[PRÜFEN]`. Jede Norm, jedes Urteil und jede Frist, die nicht in den vorliegenden Unterlagen steht, erhält `[PRÜFEN]`. Erfinde keine Fundstellen.
- Mandatsdaten unterliegen der Verschwiegenheit (§ 43a Abs. 2 BRAO, § 203 StGB). Gib keine Mandantennamen, Aktenzeichen oder Sachverhaltsdetails in eine Websuche ein.
- Das Ergebnis ist Arbeitsmaterial. Es geht nur nach Freigabe durch die verantwortliche Anwältin oder den verantwortlichen Anwalt nach außen.
- Für die Kanzlei mit Sitz in Berlin ist die Berliner Beauftragte für Datenschutz und Informationsfreiheit zuständig [PRÜFEN]. Beachte § 29 Abs. 3 BDSG zu den Befugnissen der Aufsicht gegenüber Berufsgeheimnisträgern [PRÜFEN].
- Betrifft die Panne Mandatsdaten, weise auf die berufsrechtliche Frage der Information der Mandantschaft hin. Die Entscheidung trifft ein Mensch.
- Den Registereintrag (Art. 33 Abs. 5 DSGVO) im Format des Incident-Registers im ISMS anlegen.

In a breach, the clock and the documented reasoning are what matter. This workflow runs a documented decision tree and produces drafts; the decision to notify and the act of sending belong to the controller or DPO. Do not guess - flag missing inputs for the risk assessment as gaps.

## Step 1 - Is it a breach, and which type

A personal data breach is a breach of security leading to accidental or unlawful destruction, loss, alteration, unauthorised disclosure of, or access to personal data (Article 4(12)). Classify it as a confidentiality breach (disclosure or access), an integrity breach (alteration), or an availability breach (loss or destruction). Breaches are often combined - record every type that applies.

## Step 2 - Risk assessment to rights and freedoms

Assess against the factors in EDPB Guidelines 9/2022 (formerly WP250): type of breach; nature, sensitivity, and volume of the data; ease of identifying individuals; severity of consequences (identity theft, financial loss, discrimination, reputational harm); special characteristics of the individuals (children, patients); and the number of individuals affected. Record the outcome as one of three levels: no risk, risk, or high risk.

## Step 3 - Notify the supervisory authority (Article 33) within 72 hours

- The clock starts when the controller becomes aware of the breach, not when the incident occurred. The deadline is 72 hours from awareness. Compute the exact deadline date and time and state it in the draft and the register - do not estimate it.
- Notification is required unless the breach is unlikely to result in a risk to rights and freedoms (Article 33(1)). If not notifying, justify and document the decision.
- If the deadline has passed, notify anyway and state the reasons for the delay (Article 33(1), second sentence).
- Draft the notification to the content required by Article 33(3): nature of the breach with categories and approximate numbers of data subjects and records, DPO contact details, likely consequences, and measures taken or proposed. Notification in phases is allowed (Article 33(4)).

## Step 4 - Communicate to data subjects (Article 34)

If the risk is high, the controller must communicate the breach to the affected individuals without undue delay, in clear and plain language, covering the elements of Article 34(2): description of the breach, DPO contact, likely consequences, and measures. Check the exemptions in Article 34(3): safeguards that render the data unintelligible (such as encryption), subsequent measures that eliminate the high risk, or disproportionate effort - in which case draft a public communication instead.

## Step 5 - Breach register (Article 33(5))

Record every breach in the internal register, including breaches that were not notified: facts, effects, and remedial action. The register is the accountability evidence the supervisory authority will ask for.

## Governance boundary

The workflow runs the decision tree, tracks the 72-hour deadline, and drafts the notification, the data subject communication, and the register entry. A human approves the risk assessment and sends the notification and communications. Sending is never automatic.
