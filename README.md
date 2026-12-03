# Claude-Skills (Linden Partners)

Plugin-Marketplace für Claude Desktop 3P. Zwei Plugins, getrennt ausrollbar:

| Plugin | Inhalt | Im Marketplace |
|---|---|---|
| `lipa-aktenwissen` | Skill `aktenwissen`: gemeinsames Teamgedächtnis pro Akte (Pilot) | ja |
| `lipa-recht` | 13 juristische Skills, angepasst aus [mike-workflows](https://github.com/open-legal-products/mike-workflows) (MIT) | nein, folgt später |

Details: [plugins/lipa-aktenwissen/README.md](plugins/lipa-aktenwissen/README.md), [plugins/lipa-recht/README.md](plugins/lipa-recht/README.md).

> **Status lipa-recht:** Technisch geprüft. Fachliche Prüfung durch eine Anwältin oder einen Anwalt steht aus. Stellen mit `[PRÜFEN]` beachten.

## Aufbau

```
.claude-plugin/marketplace.json   Katalog (Name: lindenpartners)
plugins/<plugin>/                 ein Ordner pro Plugin
  .claude-plugin/plugin.json
  version.json
  skills/<name>/SKILL.md

Nur Plugins, die in marketplace.json stehen, kommen auf die Macs.
```

## Einbinden über das Konfigurationsprofil

Präferenzdomäne `com.anthropic.claudefordesktop`. Wert ist ein JSON-Array als Zeichenkette:

```xml
<key>allowedPluginMarketplaces</key>
<string>[{"source":"github","repo":"chopinauchocolat/Claude-Skills","ref":"<40-stelliger Commit-SHA>","expectedName":"lindenpartners","installationPreference":"auto_install"}]</string>
```

| Feld | Wert | Hinweis |
|---|---|---|
| `ref` | vollständiger Commit-SHA | Pflicht bei `auto_install` und `required`. Branch- oder Tag-Namen lehnt Claude Desktop dann ab. |
| `expectedName` | `lindenpartners` | Schutz gegen einen geänderten Katalognamen |
| `installationPreference` | `auto_install` | Nutzer können das Plugin entfernen. `required`: nicht entfernbar. `available`: nur zur manuellen Installation. |
| `credentialKind` | weglassen | Das Repo ist öffentlich, kein Zugang nötig |

Den SHA des aktuellen Stands zeigt `git rev-parse HEAD` oder GitHub in der Commit-Liste.

## Voraussetzungen auf den Macs

- **Git:** Claude Desktop klont das Repo mit dem vorhandenen Git. Auf macOS liefern die Xcode Command Line Tools Git.
- **Egress-Allowlist:** `github.com` erlauben.
- Die Plugins erscheinen unter **Customize → Plugins → Discover → Organization**.

## lipa-recht später freischalten

In `.claude-plugin/marketplace.json` unter `plugins` den Eintrag ergänzen:

```json
{ "name": "lipa-recht", "source": "./plugins/lipa-recht", "description": "Juristische Arbeits-Skills: Korrekturlesen, Vergleich, Eckdaten, Issues List, Subsumtion, Prüfung aus Sicht von Gericht und Gegenseite, DSGVO." }
```

Dann wie unter „Update ausrollen“ weiter.

## Update ausrollen

1. Änderung committen und pushen.
2. `version` im geänderten Plugin erhöhen: `plugins/<plugin>/version.json` und `plugins/<plugin>/.claude-plugin/plugin.json`.
3. Neuen Commit-SHA im Profil bei `ref` eintragen und das Profil über Intune verteilen.
4. Die Macs übernehmen den Stand beim nächsten App-Start.

Ohne Schritt 3 bleibt jeder Mac auf dem alten SHA. Das ist gewollt: Nur geprüfte Stände kommen auf die Geräte.

## Lizenz

MIT, siehe `LICENSE`, `plugins/lipa-aktenwissen/LICENSE` und `plugins/lipa-recht/NOTICE`.

## Quellen

- https://claude.com/docs/third-party/claude-desktop/extensions
