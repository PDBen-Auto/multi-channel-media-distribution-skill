# Koordinierte Medienverteilung

<!-- product-guide:20261209:start -->

## Wann dieser Workflow passt

### `multi-channel-media-distribution`

Für Kampagnenredaktionen: Freigegebene Briefings führen zu kanalspezifischen Entwürfen, Prüfwarteschlangen und belegten Veröffentlichungsständen.

**Fallergebnis und Grenzen.** Bereinigter Outdoor-Zubehör-Verlauf: etwa 18-Sekunden-Entwürfe und Kanalanpassungen. Historisch wurden nur drei Konten geprüft; kein Nachweis für Veröffentlichung auf allen sieben. Kontoaktionen benötigen Plattformberechtigung.

[Offizieller Skill-Einstieg](https://github.com/PDBen-Auto/multi-channel-media-distribution-skill/blob/main/SKILL.md) · [Fall auf Englisch](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/en.html) · [Fall auf Chinesisch](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

Die ausdrücklich gewünschte Ausgabesprache verwenden, sonst der Sprache der Anfrage folgen. Befehle, Skill-IDs, JSON-Schlüssel, Enumerationswerte, Einheiten und Originalzitate unverändert lassen. Übersetzungen kennzeichnen. Land, Währung und Rechtsordnung nicht aus der Sprache ableiten. Relevante Detailreferenzen lesen und sämtliche bestehenden Prüfungen und Berechtigungsgrenzen einhalten.

## Installation und Nutzung

Das Repository herunterladen oder klonen und das angegebene Skill-Verzeichnis mit seinen vorhandenen references, scripts, assets und weiteren Abhängigkeiten in das Skill-Verzeichnis des Hosts kopieren. Name und SKILL.md beibehalten. Ein Sprachwechsel erfordert keine weitere Installation. Installationsbefehle sind Optionen und kein Nachweis einer Installation oder Aktivierung.

```sh
git clone https://github.com/PDBen-Auto/multi-channel-media-distribution-skill.git
```

## Koordinierte Medienverteilung

`multi-channel-media-distribution`

Aus geprüfter Kampagne Inhalte für Facebook, Reddit, TikTok, YouTube, X, Instagram und LinkedIn erstellen; Auswahl und Reihenfolge des Nutzers beachten.

Skill-Verzeichnis: `.`

**Umsetzungsgrundlage und Abhängigkeiten**

Agent, Belege, rechtmäßig nutzbare Medien und Schreibzugang. Python 3.10+ für Helfer, Medienwerkzeuge/FFmpeg und aktuelle Regeln bei Bedarf. Live-Aktionen brauchen verifiziertes Konto, Verbindung und konkrete Erlaubnis.

**Eingaben**

Briefing mit Zielgruppe, Ziel, Sprache, CTA und Kanalfolge; Medienrechte, kanalbezogene Editor-/Sendeerlaubnis, Ziel, Sichtbarkeit, Regeln und bestehendes Protokoll. Standard: keine externen Schreibaktionen.

**Ausgaben**

Unter input/work/output gemeinsame Belege, echte Medien, Kanaltexte, Prüfung/Übergabe, Ausführungsprotokoll und transportabler Markdown-/Einzeldatei-HTML-Bericht.

[Ablauf · Grenzen und Abbruchbedingungen · Beispielanfrage](references/i18n/de.md)

> Verwende `$multi-channel-media-distribution` — Sieben englische Kanalpakete aus bestätigten Produktfakten vorbereiten und die endgültige Sendung dem Nutzer überlassen; antworte auf Deutsch und erhalte Belege, unbekannte Werte und Berechtigungsgrenzen.

## Sprachumfang und Prüfung

Dieser lokalisierte Leitfaden umfasst Zweck, Voraussetzungen, Ein- und Ausgaben, Ablauf, Beispiele und Grenzen. Er übersetzt nicht jede Referenz Zeile für Zeile. Technische Detailreferenzen, historische Fälle, Skriptfehler, Beispieloberflächen und Bilder bleiben in der Originalsprache und können auf Wunsch erläutert werden. Struktur, Links und Kernbedingungen werden geprüft; ein muttersprachliches Lektorat je Sprache wird nicht behauptet.

Vor der Übergabe Eingaben, Belege, fehlende Werte, Ausgabedateien und ursprüngliche Abschlusskriterien abgleichen. Nicht ausgeführte Schritte als ungeprüft kennzeichnen; ein erfolgreicher Skriptablauf bestätigt keine geschäftliche Aussage.
