# Ryda X Finance

**Evidence-first market intelligence and public procurement research for Windows.**

[Deutsch](README.de.md) · [English](README.md) · [Download for Windows](https://github.com/RydaCode38/Ryda-X-Finance/releases/tag/v1.0.0) · [Screenshot gallery](docs/screenshots/README.en.md)

![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4) ![Version](https://img.shields.io/badge/version-1.0.0-168b75) ![Languages](https://img.shields.io/badge/languages-DE%20%7C%20EN-536c9c) ![Research only](https://img.shields.io/badge/research-only-62558b)

![Company radar in Ryda X Finance](docs/screenshots/EN/02-issuer-tokens.png)

## Overview

Ryda X Finance is an independent desktop research workspace for corporate events, documented issuer assets and US federal contract activity. Two parallel research desks help analysts and independent builders investigate public records, understand when an event was reported and evaluate historical observations against a benchmark.

The product emphasizes traceable evidence and explicit uncertainty: a corporate event is not automatically a tradeable opportunity; a procurement plan is not a confirmed award; a missing price is not a measured return.

## Features

| Workspace | Capabilities |
| --- | --- |
| Company radar | Company and issuer profiles, documented token addresses, listings, announcements, securities and market activity |
| Event calendar | Upcoming and newly observed events, date revisions, date-only versus timed listings |
| US awards | Federal obligations, agencies, confirmed company matches, individual awards and source notices |
| Procurement outlook | Industry rankings, plans, expiring contracts, documented meetings and historical comparison |
| Stock research | Historical price observations and SPY comparisons over 1, 5, 30 and 90 US trading sessions |
| Paper simulation | Adjustable notional stake and modeled costs; alternative exit horizons, unresolved measurements and missed forecasts |
| Local archive | Saved items, historical observations, source coverage, German/English interface and compact mode |

## Screenshots

### US federal contracts
![US awards workspace](docs/screenshots/EN/10-contractors.png)

### Industry outlook
![Industry outlook and historical ranking](docs/screenshots/EN/11-outlook.png)

### Stock review
![Historical stock review and benchmark comparison](docs/screenshots/EN/19-stock-review.png)

[See all 38 English views and matching German screenshots →](docs/screenshots/README.en.md)

The screenshots depict version 1.0.0 on December 26, 2026. Data is time-sensitive; observations and simulations are not realized gains or investment recommendations.

## Download and start

1. Open the [Windows release](https://github.com/RydaCode38/Ryda-X-Finance/releases/tag/v1.0.0).
2. Download **Ryda X Finance.exe** or the Windows ZIP containing the EXE, bilingual guide and notices. Extract the ZIP before use.
3. Put the EXE in its own writable folder on Windows 10 or 11 (64-bit), with .NET Framework 4.8 and at least 600 MB of free space plus archive storage.
4. Verify the SHA-256 checksum against [SHA256SUMS.txt](SHA256SUMS.txt). This build is unsigned. If Windows or security software warns you, stop and report the warning; do not disable protection.
5. Start the EXE, choose English or German, then start **Company radar** and/or **US awards**. Internet access is needed for fresh records. No wallet or trading account is required.
6. Select a row to inspect the supporting public record. Ctrl+1 / Ctrl+2 switch desks; Ctrl+K focuses search; Ctrl+Plus / Minus zoom and Ctrl+0 resets.

GitHub normalizes the standalone filename to Ryda.X.Finance.exe; its bytes match the original EXE in the ZIP. To verify it in PowerShell, run Get-FileHash -Algorithm SHA256 -LiteralPath '.\Ryda.X.Finance.exe' and compare the hash. The current build is a public preview, not independently tested on a clean Windows machine.

[Detailed bilingual start guide](docs/Start-DE-EN.txt) · [Research and data notes](docs/research.md)

## Data and research principles

- Public-source evidence and timestamps are shown in the application. Official filings, exchange calendars and federal award records have different meanings.
- Reporting delays, market closures, incomplete sources, corporate actions and uncertain entity matches can limit coverage. Missing measurements remain unresolved.
- Sector outlook scores are rankings, not probabilities. Historical comparisons can use revised records. Paper results use assumptions, not actual execution.
- Preferences, saved records and observations are stored in the local `Finance-Daten` folder. Do not share that folder or credentials. Public data requests go to external providers.

**No live trading. No order placement. No investment advice or guaranteed returns.** Always verify original evidence independently.

## Feedback and distribution

Use [GitHub Issues](https://github.com/RydaCode38/Ryda-X-Finance/issues) for reproducible bugs or feature requests. Include the version, Windows version, language, affected screen and steps; do not attach private data or access credentials.

This repository is a public product showcase and binary distribution, not an open-source repository. Original development sources are not published here. The executable contains compiled and packaged components; local binaries cannot guarantee resistance to inspection. See [third-party notices](docs/third-party-notices.txt) for bundled components.

Built by [RydaBlack / RydaCode38](https://github.com/RydaCode38). Independent project; no affiliation with or endorsement by any data provider or institution.
