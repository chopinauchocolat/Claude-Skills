# lipa-recht – Org-Plugin für Claude Desktop 3P

13 juristische Skills, angepasst aus den MIT-lizenzierten Mike-Workflows
(`open-legal-products/mike-workflows`, Stand 26.11.2026).

## Status

- **Noch nicht im Marketplace.** Der Eintrag in `.claude-plugin/marketplace.json` kommt erst zum Rollout dazu. Bis dahin installiert Claude Desktop dieses Plugin nicht.
- Der frühere Skill `mandatskontext` ist entfernt. Nachfolger ist `aktenwissen` im Plugin `lipa-aktenwissen`.
- Technische Prüfung: erledigt (IT).
- **Fachliche Prüfung: offen.** Eine Anwältin oder ein Anwalt muss jeden Skill vor dem Rollout lesen. Alle Hinweise zu BDSG, ZPO und Aufsicht sind mit `[PRÜFEN]` markiert.

## Skills

| Skill | Upstream | Zweck | Anpassung |
|---|---|---|---|
| korrekturlesen | proofread | Tippfehler, Nummerierung, Verweise, Definitionen | Duden, Normzitierweise |
| dokumente-vergleichen | compare-documents | Vergleich mehrerer Dokumente in einer Tabelle | deutsche Spalten |
| eckdaten-extrahieren | extract-key-terms | Eckdaten eines Vertrags als Tabelle | deutsche Spalten |
| issues-list | issues-list-draft | Verhandlungspunkte als Word-Tabelle | deutsche Spalten, Ausweichen auf Chat |
| subsumtion | legal-syllogism | Obersatz, Untersatz, Subsumtion, Ergebnis | Gutachtenstil |
| richterblick | judicial-first-impression | Wirkung eines Schriftsatzes auf das Gericht | deutsches Zivilgericht als Maßstab |
| gegenseite-angriff | opposing-counsel-attack | Angriff aus Sicht der Gegenseite | Beweislast, §§ 296, 531 ZPO |
| red-team-pruefung | adversarial-legal-review | Mehrstufige Gegenprüfung für wichtige Ergebnisse | Kostenhinweis vor dem Start |
| ergebnis-bewerten | output-scoring | KI-Ergebnis vor Versand bewerten | – |
| dsgvo-datenpanne | gdpr-breach-notification | Art. 33/34 DSGVO, 72-Stunden-Frist | Berliner Aufsicht, § 29 Abs. 3 BDSG, ISMS-Register |
| dsgvo-betroffenenanfrage | gdpr-data-subject-requests | Art. 12, 15–22 DSGVO | §§ 29 Abs. 1, 34 BDSG |
| dsgvo-dsfa | gdpr-dpia | DSFA nach Art. 35 DSGVO | DSFA-Muss-Liste der deutschen Aufsicht |
| dsgvo-verarbeitungsverzeichnis | gdpr-records-of-processing | VVT nach Art. 30 DSGVO | – |

Jeder Skill hat den Abschnitt „Einsatz bei Linden Partners“: Antwort auf Deutsch, deutsches Recht als Standard, `[PRÜFEN]` statt `[VERIFY]`, keine Mandatsdaten in die Websuche, Freigabe durch Anwältin oder Anwalt. Der übrige Workflow ist englisch und unverändert.

## Nicht übernommen

| Upstream | Grund |
|---|---|
| dpa-review, dpa-draft | Bringen die AVV-Vorlage von Mike mit. Erst sinnvoll mit eigenem Muster-AVV. |
| legal-citation-extraction | Muster für englische Texte. |
| contract-clause-checklist | CUAD-Systematik, US-Vertragspraxis. |
| draft-from-template | Hängt an Werkzeugen von Mike, nicht ohne Umbau nutzbar. |
| verity-the-hallucination-audit | Braucht Westlaw, nur US-Recht. |
| german-liquidity-planning-pack | Gut, aber nur relevant mit Insolvenz- oder Sanierungsmandaten. |
| Tabular-Review-Workflows | Laufen nur mit der Tabellenansicht von Mike. |
| Länderpakete (FI, PL, CN, AU, SG) | Fremde Rechtsordnungen. |

## Rollout

Ziel auf jedem Mac: `/Library/Application Support/Claude/org-plugins/lipa-recht/`

`installationPreference` ist `auto_install`: Der Skill wird beim nächsten Start installiert, Nutzer können ihn entfernen. Für Pflicht: `required`.

PKG bauen:

```sh
mkdir -p root/Library/Application\ Support/Claude/org-plugins
cp -R lipa-recht root/Library/Application\ Support/Claude/org-plugins/
pkgbuild --root root --identifier eu.lindenpartners.claude.lipa-recht \
  --version 1.0.0 --install-location / lipa-recht-1.0.0.pkg
```

Dann in Intune als macOS-App (PKG) an „MDM Claude Bedrock“ zuweisen.

Update: Inhalt ändern, `version` in `version.json` **und** `--version` im PKG erhöhen. Claude Desktop liest die Änderung beim nächsten App-Start.
