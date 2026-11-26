# lipa-recht

Plugin-Marketplace für Claude Desktop 3P mit dem Org-Plugin `lipa-recht`
(13 juristische Skills, angepasst aus
[mike-workflows](https://github.com/open-legal-products/mike-workflows), MIT).

Details zu den Skills, zur Prüfung und zum PKG-Rollout:
[plugins/lipa-recht/README.md](plugins/lipa-recht/README.md).

## Einbinden als Marketplace

Im Konfigurationsprofil (`com.anthropic.claudefordesktop`):

```xml
<key>allowedPluginMarketplaces</key>
<string>[{"source":"github","repo":"chopinauchocolat/lipa-recht","ref":"<40-stelliger Commit-SHA>","installationPreference":"auto_install"}]</string>
```

`auto_install` und `required` verlangen einen vollständigen Commit-SHA als `ref`.
Update: neuen Commit pushen, SHA im Profil ersetzen, Profil verteilen.

## Lizenz

MIT, siehe `plugins/lipa-recht/LICENSE` und `plugins/lipa-recht/NOTICE`.
