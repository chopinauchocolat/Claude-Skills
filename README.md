# Claude-Skills (Linden Partners)

Plugin-Marketplace für Claude Desktop 3P. Enthält das Plugin `lipa-recht` mit 14 Skills:
13 juristische Skills, angepasst aus [mike-workflows](https://github.com/open-legal-products/mike-workflows) (MIT), und den Skill `aktenwissen` (Gedächtnis pro Akte, Pilot).

Details zu den Skills und zur Prüfung: [plugins/lipa-recht/README.md](plugins/lipa-recht/README.md).

> **Status:** Technisch geprüft. Fachliche Prüfung durch eine Anwältin oder einen Anwalt steht aus. Stellen mit `[PRÜFEN]` beachten.

## Aufbau

```
.claude-plugin/marketplace.json   Katalog (Name: lindenpartners)
plugins/lipa-recht/               Plugin
  .claude-plugin/plugin.json
  version.json
  skills/<name>/SKILL.md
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

## Update ausrollen

1. Änderung committen und pushen.
2. `version` in `plugins/lipa-recht/version.json` und `.claude-plugin/plugin.json` erhöhen.
3. Neuen Commit-SHA im Profil bei `ref` eintragen und das Profil über Intune verteilen.
4. Die Macs übernehmen den Stand beim nächsten App-Start.

Ohne Schritt 3 bleibt jeder Mac auf dem alten SHA. Das ist gewollt: Nur geprüfte Stände kommen auf die Geräte.

## Lizenz

MIT, siehe `LICENSE` und `plugins/lipa-recht/NOTICE`.

## Quellen

- https://claude.com/docs/third-party/claude-desktop/extensions
