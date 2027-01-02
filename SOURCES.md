# Data sources

KVoidCat combines package inventory metadata and classification evidence. A package name appears once in the catalogue, even if it is available from several repositories. Repository totals include subpackages and may overlap.

## Package repository inventories

| Repository | Role | Packages | Upstream | Terms |
| --- | --- | ---: | --- | --- |
| Void Linux current | official | 14,869 | [Void Linux current](https://repo-default.voidlinux.org/current/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Void Linux nonfree | official | 67 | [Void Linux nonfree](https://repo-default.voidlinux.org/current/nonfree/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Void Linux multilib | official | 5,757 | [Void Linux multilib](https://repo-default.voidlinux.org/current/multilib/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Void Linux multilib nonfree | official | 21 | [Void Linux multilib nonfree](https://repo-default.voidlinux.org/current/multilib/nonfree/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Void Linux debug | official | 8,326 | [Void Linux debug](https://repo-default.voidlinux.org/current/debug/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Khame XBPS repository | owner | 6 | [Khame XBPS repository](https://khame.github.io/void-packages/x86_64-repodata) | Owner repository; repository files MIT; individual package metadata retains its licence. |
| oSoWoSo OCO repository | community | 411 | [oSoWoSo OCO repository](https://repo.osowoso.org/x86_64/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Black Hole repository | community | 122 | [Black Hole repository](https://mirror.black-hole.dev/x86_64/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Universal Repo | community | 115 | [Universal Repo](https://universalrepo.pages.dev/void/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| SonicDE | community | 238 | [SonicDE](https://github.com/sonicde-void/sonicde-void/releases/latest/download/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Sofijacom | community | 68 | [Sofijacom](https://github.com/sofijacom/void-package/releases/latest/download/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| DUX | community | 18 | [DUX](https://void.duxlabs.dev/dux-repo/current/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| DMS | community | 4 | [DMS](https://void.duxlabs.dev/dms/current/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Hyprland (Sofijacom) | community | 33 | [Hyprland (Sofijacom)](https://raw.githubusercontent.com/sofijacom/hyprland-void/repository-x86_64-glibc/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| COSMIC | community | 39 | [COSMIC](https://repo.sys109.de/repo/x86_64/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| XLibre | community | 47 | [XLibre](https://github.com/xlibre-void/xlibre/releases/latest/download/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| AbyssWM | community | 24 | [AbyssWM](https://raw.githubusercontent.com/AbyssWM/void/main/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| GRVN | community | 14 | [GRVN](https://github.com/grvn/void-packages/releases/latest/download/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| LazyLinux | community | 351 | [LazyLinux](https://github.com/lazylinuxos/lazy-repo/releases/latest/download/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Noid Linux | community | 145 | [Noid Linux](https://github.com/noid-linux/xbps-repo/releases/latest/download/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| d77void | community | 89 | [d77void](https://downloads.sourceforge.net/project/d77void/d77void-repo/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| Odyssey Linux | community | 129 | [Odyssey Linux](https://repo.odysseylinux.org/odyssey-repo/x86_64/x86_64-repodata) | Binary inventory; individual package metadata retains its licence. |
| VUP | community | 37 | [VUP](https://github.com/VUP-Linux/vup) | Binary inventory; individual package metadata retains its licence. |
| oSoWoSo OCO templates | community | 430 | [oSoWoSo OCO templates](https://github.com/oSoWoSo/oco/archive/refs/heads/OCO.tar.gz) | Source templates; repository LICENSE is BSD-2-Clause-style for OCO. |
| Awesome Void Linux | discovery | — | [Awesome Void Linux](https://github.com/oSoWoSo/awesome-void-linux/archive/refs/heads/main.tar.gz) | GPL-3.0 discovery index; names, URLs, descriptions and section metadata only. |

VUP index sources: [core](https://github.com/VUP-Linux/vup/releases/download/core-x86_64-current/x86_64-repodata), [browsers](https://github.com/VUP-Linux/vup/releases/download/browsers-x86_64-current/x86_64-repodata), [communication](https://github.com/VUP-Linux/vup/releases/download/communication-x86_64-current/x86_64-repodata), [education](https://github.com/VUP-Linux/vup/releases/download/education-x86_64-current/x86_64-repodata), [editors](https://github.com/VUP-Linux/vup/releases/download/editors-x86_64-current/x86_64-repodata), [emulators](https://github.com/VUP-Linux/vup/releases/download/emulators-x86_64-current/x86_64-repodata), [games](https://github.com/VUP-Linux/vup/releases/download/games-x86_64-current/x86_64-repodata), [language-runtime-managers](https://github.com/VUP-Linux/vup/releases/download/language-runtime-managers-x86_64-current/x86_64-repodata), [language-servers](https://github.com/VUP-Linux/vup/releases/download/language-servers-x86_64-current/x86_64-repodata), [languages](https://github.com/VUP-Linux/vup/releases/download/languages-x86_64-current/x86_64-repodata), [multimedia](https://github.com/VUP-Linux/vup/releases/download/multimedia-x86_64-current/x86_64-repodata), [networking](https://github.com/VUP-Linux/vup/releases/download/networking-x86_64-current/x86_64-repodata), [productivity](https://github.com/VUP-Linux/vup/releases/download/productivity-x86_64-current/x86_64-repodata), [utilities](https://github.com/VUP-Linux/vup/releases/download/utilities-x86_64-current/x86_64-repodata).

Binary repositories provide package metadata including names, versions, source package names, short descriptions and homepages. Package metadata remains subject to each package's licence. Template availability does not prove that a binary is published. Discovery entries are not packages and do not enter package totals.

## Third-party sources

| Source ID | Used for | Upstream | Terms |
| --- | --- | --- | --- |
| `appstream` | Category names | [AppStream](https://github.com/ximion/appstream), Debian DEP-11 main, contrib and non-free (`deb.debian.org/debian/dists/stable/*/dep11/Components-amd64.yml.gz`), Ubuntu DEP-11 main, universe and multiverse (`archive.ubuntu.com/ubuntu/dists/noble/*/dep11/Components-amd64.yml.gz`), openSUSE Tumbleweed appdata (`download.opensuse.org/tumbleweed/repo/oss/repodata/repomd.xml`) and Flathub AppStream (`dl.flathub.org/repo/appstream/x86_64/appstream.xml.gz`) | AppStream is distributed under LGPL-2.1-or-later. Metadata is supplied by upstream projects under their own licenses; openSUSE and Flathub catalogs keep the terms of their component packages. Only component identifiers, names, package names, homepage URLs and category names are used. |
| `debian` | `Section` from Debian main | [debian.org](https://www.debian.org/) | No separate license is declared for the archive index. Each package's copyright and license are documented in the package. The section, homepage and short description are used. Descriptions are used only for verified matches when normal classification is unresolved. |
| `debian-extra` | `Section` from contrib, non-free and non-free-firmware | [debian.org](https://www.debian.org/) | Same as `debian`. |
| `ubuntu` | `Section` from universe and multiverse | [ubuntu.com](https://ubuntu.com/legal) | The Ubuntu archive has its own terms. Each package keeps its own license. The section, homepage and short description are used. Descriptions are used only for verified matches when normal classification is unresolved. |
| `gentoo` | `CATEGORY` | [gentoo.org](https://www.gentoo.org/), [Portage snapshot](https://distfiles.gentoo.org/snapshots/portage-latest.tar.xz) `metadata/md5-cache` | The ebuild repository is distributed under GPL-2. The category, homepage and short description are used for matching and classification. |
| `freebsd` | `CATEGORIES` | [freebsd.org/ports](https://www.freebsd.org/ports/), [INDEX-14.xz](https://download.freebsd.org/ports/index/INDEX-14.xz) | The Ports Collection is distributed under BSD-2-Clause, see `COPYRIGHT` in the ports tree. The origin category, homepage and short description are used for matching and classification. |
| `sbo` | `CATEGORY` | [slackbuilds.org](https://slackbuilds.org/) | Site content is all rights reserved; individual scripts are under their authors' licenses. Only the category name is used. Repology identities may be plain or category-qualified; package name and category must match the index entry. |
| `pkgsrc` | `CATEGORIES` | [pkgsrc.org](https://pkgsrc.org/) | The pkgsrc tree is distributed under the NetBSD Foundation license (BSD-2-Clause). Individual packages keep their own licenses. The origin category, package name, `HOMEPAGE` field and short description are used; homepage and description corroborate package identity only for otherwise unclassified packages. |
| `debtags` | Tags | [debtags.debian.org](https://debtags.debian.org/) | GPL-2. Only tag names are used. |
| `pypi` | Classifiers | [pypi.org](https://pypi.org/) | Classifiers are package metadata under each package's license. Only classifier strings are used. |
| `repology` | Category names | [repology.org](https://repology.org/) | No data license is published. The maintainer states that Repology imposes no additional restrictions on aggregate data; see [Repology](#repology). |
| upstream project summary | Short functional description for otherwise unclassified packages | Code-host README of the package homepage (GitHub, GitLab, GitGud, Codeberg) | README content remains under each project's license. Introductory prose paragraphs are read separately to apply functional rules for unresolved packages, with a shared daily budget (normally 40 requests) and seven-day cache. A one-time full migration can use a larger bounded budget. Fenced code is skipped, descriptive About or Overview sections are included, and usage, installation or build sections stop the introduction so later paragraphs do not replace the project's function. GitHub Pages project URLs can identify the corresponding GitHub README. GitHub repository metadata from `api.github.com` verifies an exact project-name, repository URL and client homepage cross-link for dependency-free GUI client relationships. Verified upstream project descriptions, repository topics, matching desktop and AppStream files, version-matched official Void source recipes and referenced NetBSD manual pages can supplement unresolved classifications. These sources retain their respective licences. No AI model is required. README and metadata responses are cached under `.cache/kvoidcat/` and are not published in the catalogue or web export. |

## Repology

Repology's code is licensed under GPLv3+. Its maintainer discusses the lack of a separate data licence in [Specify data license](https://github.com/repology/repology-rs/issues/108) and states the intended absence of additional restrictions on aggregate data. The underlying source repositories retain their own terms. KVoidCat uses factual category labels and identity evidence rather than redistributing the database.

## Catalogue and web export

The catalogue publishes normalized categories, tags, confidence, classification sources, package inheritance and availability. The website also displays package descriptions, homepages and versions from repository metadata. Upstream project summaries are not redistributed. The source labels `override`, `rule` and `subpackage` identify merged-PR community corrections, functional rules and inherited categories. No unapproved per-package overrides are used.

Project-authored catalogue data is dedicated to the public domain under [CC0 1.0](LICENSE-DATA). The dedication does not extend to third-party material. Keep this file and [NOTICE](NOTICE) with redistributed catalogue data.

Community classification contributions are data contributions under CC0 1.0. Their acceptance requires maintainer review; attribution is recorded separately.

## Trademarks and corrections

Product and project names are used for identification. Trademarks belong to their respective owners. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries. KVoidCat is independent and is not endorsed by its data providers.

Report missing or misattributed sources to khame.dev@protonmail.com, including the package name and source ID.
