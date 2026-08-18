# Boersi — Cursor-Plugin

Verbindet Cursor mit der **Boersi Finanz-Dossier-Datenbank**: strukturierte Fakten zu
Aktien, ETFs und weiteren Wertpapieren — je Firma und **immer mit Stichtag**.

Das Plugin ist eine dünne Hülle. Es enthält keinen Backend-Code, keine Daten und keine
Zugangsdaten; es verweist per URL auf den gehosteten Boersi-Server.

> **Reine Faktenauskunft, keine Anlageberatung.** Boersi liefert keine Empfehlungen,
> Kauf-/Verkaufsurteile oder Kursziele (§32 KWG).

## Inhalt

```text
.
├── plugin.json    # Plugin-Manifest (Agent Plugin, im Plugin-Wurzelverzeichnis)
├── mcp.json       # Remote-MCP-Referenz, keine Zugangsdaten
├── assets/logo.png
├── skills/        # 7 Skills
├── LICENSE
└── README.md
```

## Installation

1. **Plugin hinzufügen** — über den Cursor-Marketplace (*Customize → Plugins*) oder,
   für eine lokale Kopie, dieses Verzeichnis als Plugin-Ordner angeben.

2. **Verbinden:** Der Server steht fest auf `https://mcp.boersi.eu/mcp` und spricht
   **Streamable HTTP**. Beim ersten Tool-Aufruf startet der OAuth-Login
   (OAuth 2.1 mit PKCE). Es gehören keine Tokens oder Zugangsdaten in dieses Repo.

3. **Boersi-Konto erforderlich.** Ohne angemeldetes Konto antwortet der Server mit `401`;
   der Login-Flow führt zur Konto-Verknüpfung.

Eine andere Server-Adresse (z. B. für eine eigene Instanz) trägst du in `mcp.json` unter
`mcpServers.boersi.url` ein. In diese Datei gehört **nie** ein Token — die Anmeldung läuft
ausschließlich über OAuth.

## Skills

| Skill | Zweck |
| --- | --- |
| `boersi-dossier-lookup` | Grundlagen: Fakten zu **einer** Firma und die Wahl des richtigen Tools |
| `boersi-screening` | Grundlagen: mehrere Firmen finden, filtern, seitenweise durchgehen |
| `boersi-tearsheet` | Erzeugt ein sauberes Einseiten-Firmenprofil |
| `boersi-peer-vergleich` | Stellt mehrere Firmen strukturiert nebeneinander (Kennzahlen, Marktanteile, Moat) |
| `boersi-lieferketten-karte` | Baut die Zulieferer- und Kundenkarte einer Firma |
| `boersi-index-screener` | Filtert Firmen eines Index nach Kriterien und sortiert sie |
| `boersi-sektor-ueberblick` | Erstellt eine Branchen-Landschaft mit Vergleichsgruppe |

Die Skills nutzen die fünf **ausschließlich lesenden** Tools des Servers: `get_dossier`,
`get_field`, `search_dossiers`, `coverage_stats` und `list_sections`. Die fünf
Aufgaben-Skills bauen auf den beiden Grundlagen-Skills auf.

## Datenschutz und Sicherheit

- **Nur lesend.** Alle Tools sind read-only. Es gibt kein Tool, das schreibt oder löscht.
- **Kein Massenabruf.** Kein Export, kein Datenbank-Dump. Mehr-Firmen-Abfragen sind pro
  Seite begrenzt und werden seitenweise durchgereicht.
- **Keine Anlageberatung.** Empfehlungen, Kursziele und Anlageurteile werden serverseitig
  herausgefiltert (§32 KWG).
- **Jeder Wert mit Stichtag.** Je Feld werden nur der Wert und sein Stichtag ausgeliefert.
- **Anmeldung über OAuth 2.1** mit PKCE. Tokens hält dein Client, nicht das Plugin.
- **Datenhaltung in der EU.**

**Datenschutzerklärung:** https://boersi.app/rechtliches/datenschutz
**Nutzungsbedingungen:** https://boersi.app/rechtliches/nutzungsbedingungen

Bei der Nutzung verarbeitet Boersi deine Kontoidentität und Plan-Stufe, Nutzungs-Metadaten
je Tool-Aufruf (Zeitpunkt, Tool, Ergebnis, abgefragtes Wertpapier) sowie Verbrauchszähler.
Chatverläufe, Prompts und Antworttexte werden **nicht** an Boersi übertragen. Maßgeblich ist
die verlinkte Datenschutzerklärung.

## Lizenz

MIT — siehe [LICENSE](LICENSE). Die Lizenz deckt diese Plugin-Hülle, nicht die über den
Server bereitgestellten Daten.
