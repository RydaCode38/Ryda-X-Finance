# Ryda X Finance

**Recherche-Desktop für Unternehmensereignisse, Kapitalmärkte und öffentliche US-Beschaffung.**

[Deutsch](README.de.md) · [English](README.md) · [Windows-Download](https://github.com/RydaCode38/Ryda-X-Finance/releases/tag/v1.0.0) · [Bildergalerie](docs/screenshots/README.md)

![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4) ![Version](https://img.shields.io/badge/Version-1.0.0-168b75) ![Sprachen](https://img.shields.io/badge/Sprachen-DE%20%7C%20EN-536c9c) ![Recherche](https://img.shields.io/badge/Recherche-kein%20Handel-62558b)

![Firmenradar in Ryda X Finance](docs/screenshots/DE/02-issuer-tokens.png)

## Überblick

Ryda X Finance ist eine eigenständige Windows-Anwendung für die Recherche zu Unternehmensereignissen, belegten Emittenten-Assets und öffentlichen Aufträgen der USA. Zwei parallel nutzbare Recherchebereiche unterstützen die Auswertung öffentlicher Quellen, die zeitliche Einordnung von Ereignissen und historische Vergleiche mit einem Referenzmarkt.

Im Mittelpunkt stehen nachvollziehbare Belege und offen ausgewiesene Unsicherheit: Ein bekanntes Unternehmensereignis ist nicht automatisch handelbar, ein Beschaffungsplan ist keine Auftragszusage und ein fehlender Kurs ist kein gemessener Gewinn.

## Funktionsumfang

| Bereich | Funktionen |
| --- | --- |
| Firmenradar | Firmenprofile, belegte Token-Adressen, Börsennotierungen, Meldungen, Wertpapiere und Marktaktivität |
| Ereigniskalender | Neue und bevorstehende Ereignisse, Terminänderungen, Datum mit oder ohne bestätigte Uhrzeit |
| US-Vergaben | Öffentliche Verpflichtungen, Behörden, bestätigte Firmenzuordnungen, Einzelvergaben und Primärmeldungen |
| Beschaffungsausblick | Branchenranglisten, Vorhaben, Vertragsenden, belegte Gespräche und historische Vergleiche |
| Aktienbilanz | Historische Kursbeobachtungen und SPY-Vergleiche nach 1, 5, 30 und 90 US-Börsentagen |
| Simulation | Einstellbarer Testeinsatz und modellierte Kosten; alternative Ausstiegszeitpunkte, offene Messungen und Fehlprognosen |
| Lokales Archiv | Merkliste, Beobachtungsverlauf, Quellenabdeckung, Deutsch/Englisch und kompakte Darstellung |

## Screenshots

### US-Vergaben
![US-Vergaben](docs/screenshots/DE/10-contractors.png)

### Branchenausblick
![Branchen im Ausblick](docs/screenshots/DE/11-outlook.png)

### Aktienbilanz
![Historischer Aktienvergleich](docs/screenshots/DE/19-stock-review.png)

[Alle 38 deutschen Ansichten mit passenden englischen Screenshots ansehen →](docs/screenshots/README.md)

Die Aufnahmen zeigen Version 1.0.0 vom 26. Dezember 2026. Datenstände ändern sich; Beobachtungen und Simulationen sind weder realisierte Gewinne noch Anlageempfehlungen.

## Download und erste Schritte

1. Öffne den [Windows-Release](https://github.com/RydaCode38/Ryda-X-Finance/releases/tag/v1.0.0).
2. Lade **Ryda X Finance.exe** oder das Windows-ZIP mit EXE, zweisprachiger Anleitung und Hinweisen herunter. Entpacke das ZIP vor der Nutzung.
3. Lege die EXE in einen eigenen beschreibbaren Ordner unter Windows 10 oder 11 (64 Bit) mit .NET Framework 4.8 und mindestens 600 MB freiem Speicher plus Platz für das lokale Archiv.
4. Vergleiche die SHA-256-Prüfsumme mit [SHA256SUMS.txt](SHA256SUMS.txt). Die EXE ist nicht digital signiert. Bei Warnungen von Windows oder Sicherheitssoftware bitte anhalten und die Meldung mitteilen; Sicherheitsfunktionen nicht deaktivieren.
5. Starte die EXE, wähle Deutsch oder Englisch und aktiviere **Firmenradar** und/oder **US-Vergaben**. Für aktuelle Daten wird eine Internetverbindung benötigt. Keine Wallet oder Handelskonto erforderlich.
6. Klicke einen Eintrag an, um den öffentlichen Beleg zu prüfen. Strg+1 / Strg+2 wechseln den Bereich; Strg+K öffnet die Suche; Strg+Plus / Minus ändern die Größe, Strg+0 setzt sie zurück.

GitHub benennt den direkten Download in Ryda.X.Finance.exe um; die Datei entspricht bytegenau der EXE im ZIP. In PowerShell prüfst du sie mit Get-FileHash -Algorithm SHA256 -LiteralPath '.\Ryda.X.Finance.exe'. Diese öffentliche Vorschau wurde noch nicht unabhängig auf einem frischen Windows-System geprüft.

[Ausführliche zweisprachige Startanleitung](docs/Start-DE-EN.txt) · [Recherche- und Datenhinweise](docs/research.de.md)

## Daten und Rechercheprinzipien

- Öffentliche Quellen und Zeitstempel werden in der Anwendung ausgewiesen. Firmenmeldungen, Börsenkalender und Vergabeunterlagen werden getrennt eingeordnet.
- Abdeckung und Datenqualität können durch Meldeverzug, Handelszeiten, fehlende Quellen, Kapitalmaßnahmen und uneindeutige Firmenzuordnungen eingeschränkt sein. Fehlende Messungen bleiben offen.
- Branchenwerte sind Rangpunkte, keine Wahrscheinlichkeiten. Historische Vergleiche können revidierte Daten enthalten. Simulationen beruhen auf Annahmen, nicht auf tatsächlichen Ausführungen.
- Einstellungen, Merkliste und Beobachtungen werden lokal im Ordner `Finance-Daten` gespeichert. Gib diesen Ordner oder Zugangsdaten nicht weiter. Abrufe öffentlicher Daten gehen an externe Anbieter.

**Kein Echtgeldhandel, keine Orderausführung, keine Anlageberatung und keine Renditegarantie.** Prüfe die Originalbelege eigenständig.

## Feedback und Verteilung

Erstelle bei Fehlern oder Vorschlägen ein [GitHub-Issue](https://github.com/RydaCode38/Ryda-X-Finance/issues). Nenne App-Version, Windows-Version, Sprache, betroffene Ansicht und Schritte zur Reproduktion. Keine privaten Daten oder Zugangsdaten anhängen.

Dieses Repository ist eine öffentliche Produktpräsentation mit ausführbarem Download, kein Open-Source-Repository. Der ursprüngliche Entwicklungsquellcode wird hier nicht veröffentlicht. Lokale ausführbare Dateien enthalten kompilierte und verpackte Bestandteile und lassen sich nicht vollständig vor Analyse schützen. Siehe [Drittanbieterhinweise](docs/third-party-notices.txt).

Entwickelt von [RydaBlack / RydaCode38](https://github.com/RydaCode38). Eigenständiges Projekt ohne Verbindung zu oder Empfehlung durch Datenanbieter oder Institutionen.
