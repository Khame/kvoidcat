# KVoidCat — Void Linux package catalogue

KVoidCat is an independent, unofficial catalogue of Void Linux packages. Browse and search packages by category, repository and availability on the [KVoidCat website](https://kvoidcat.khame.dev/). It is not affiliated with or endorsed by the Void Linux project.

## Catalogue at a glance

| Metric | Count |
| --- | ---: |
| Packages | 30,403 |
| Categorized | 11,188 |
| Subpackages | 19,214 |
| Unclassified | 1 |
| Conflicts | 9,186 |
| Repositories | 24 |

Counts include subpackages. Packages available from several repositories are counted once in the catalogue. Source templates do not imply binary availability.

## Browse and download

- [Web catalogue](https://kvoidcat.khame.dev/)
- [Latest catalogue (JSON)](https://github.com/Khame/kvoidcat/releases/latest/download/catalog-latest.json)
- [Dated releases](https://github.com/Khame/kvoidcat/releases)
- [New package history](kvoidcat-new-packages.md)
- [Latest report](https://github.com/Khame/kvoidcat/releases/latest/download/report.md)
- [Data sources and repository counts](SOURCES.md)

## Categories

- **Audio & Video**: players, editors, recording, production, streaming, converters, audio-servers, disc-burning
- **Development**: ides, compilers, build-tools, debuggers, version-control, testing
- **Education**: learning, teaching, reference, typing, flashcards
- **Games**: action, adventure, rpg, strategy, puzzle, arcade, board, card, shooters, simulation, sports, emulators, engines, launchers, tools
- **Graphics**: image-editors, viewers, vector, 3d, photography, scanning
- **Network**: browsers, mail, chat, file-sharing, torrent, vpn, remote-access, monitoring, download
- **Office**: word-processing, spreadsheets, presentations, pdf, finance, calendar, notes, e-books
- **Science & Math**: math, physics, chemistry, astronomy, biology, gis, cad, electronics
- **System**: settings, administration, security, virtualization, boot, filesystems, backup, containers, power-management
- **Utilities**: editors, file-managers, terminals, archivers, accessibility, text-tools, disk-utils, launchers, screenshots, system-info, calculators
- **Ham Radio**: sdr, logging, digital-modes, rig-control
- **Libraries**: gui-toolkits, multimedia, networking, system, compression, crypto, databases, graphics
- **Servers & Databases**: databases, web-servers, mail-servers, dns, storage
- **Desktop Environments & WMs**: environments, window-managers, compositors, display-managers, panels, screen-lockers
- **Fonts & Themes**: fonts, icons, themes, cursors
- **Kernel, Drivers & Firmware**: kernel, drivers, firmware
- **Documentation**: man-pages, docs
- **Other**

The [taxonomy](taxonomy.json) defines the categories, subcategories and tags. Catalogue entries provide classification, confidence, source attribution and repository availability; subpackages can inherit their base package's classification through `of`.

## How the catalogue is built

<p align="center">
  <strong>Void-compatible repositories</strong><br>
  ↓<br>
  <strong>Package inventory</strong><br>
  ↓<br>
  <strong>Classification</strong><br>
  ↓<br>
  <strong>Validation</strong><br>
  ↓<br>
  <strong>Catalogue release</strong><br>
  ↓<br>
  <strong>KVoidCat website</strong>
</p>

Configured Void-compatible repositories and source templates define the package inventory. External metadata helps classify existing packages but does not add packages to that inventory. Catalogue updates are validated before publication.

See [Data sources](SOURCES.md) and the [taxonomy](taxonomy.json) for further information.

## Contributions

Use **Suggest a correction** on the website or follow [CONTRIBUTING.md](CONTRIBUTING.md). Proposals require maintainer review before publication.

## Development and AI

KVoidCat is designed and maintained by Khame, with all source code written entirely by artificial intelligence.

Every part of the code is manually reviewed, understood and tested locally by Khame before being accepted. Readability, clarity and maintainability are fundamental requirements. No code is accepted unless its purpose and behaviour are fully understood.

AI handles the implementation, while Khame retains full control over the project's architecture, quality and development decisions.

This section was added by Bidon AI.

## Licences and attribution

Project-authored catalogue data is dedicated to the public domain under [CC0 1.0](LICENSE-DATA). See [LICENSE](LICENSE), [NOTICE](NOTICE) and [SOURCES.md](SOURCES.md) for licence terms and third-party attribution. The catalogue is informational and does not replace the package manager's own records.
