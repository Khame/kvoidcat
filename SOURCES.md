# Data sources

KVoidCat builds `catalog.json` from metadata that package repositories
publish. This file records what the build takes from each source, where the
source lives, and the terms attached to it.

A catalog entry contains the package name, one category from the project
taxonomy, an optional subcategory, normalized tags, a confidence value and
the source that supplied the category. The catalog does not contain raw
source labels, source code, patches, build scripts, package contents or
long descriptions. Raw labels are kept in the build inputs, such as
`data/repology-categories.json` and the files in `mappings/`. The optional
web export adds `short_desc`, `homepage` and `version` from the Void Linux
repodata; see [Web export](#web-export).

## Package repository inventories

`repositories.json` lists package inventories. Repository references and
availability are stored per package in the optional `repositories` entry map
(`binary` for a published binary repository package, `template` for a source
template, `extra` for an explicit `overrides.json` extra package). Packages
present in several repositories stay one catalogue entry and keep every
reference.

| Repository ID | Role | Upstream | Terms and limitations |
| --- | --- | --- | --- |
| `void-current` | `official` | [Void Linux current](https://repo-default.voidlinux.org/current/x86_64-repodata) | Official Void Linux binary repository. Repodata supplies package names, versions, `sourcepkg`, `short_desc` and `homepage`. Package metadata remains under each package's license. |
| `void-nonfree` | `official` | [Void Linux nonfree](https://repo-default.voidlinux.org/current/nonfree/x86_64-repodata) | Official Void Linux nonfree repository. Same fields and terms as `void-current`. |
| `void-multilib` | `official` | [Void Linux multilib](https://repo-default.voidlinux.org/current/multilib/x86_64-repodata) | Official Void Linux multilib repository. Same fields and terms as `void-current`. |
| `void-multilib-nonfree` | `official` | [Void Linux multilib nonfree](https://repo-default.voidlinux.org/current/multilib/nonfree/x86_64-repodata) | Official Void Linux multilib nonfree repository. Same fields and terms as `void-current`. |
| `void-debug` | `official` | [Void Linux debug](https://repo-default.voidlinux.org/current/debug/x86_64-repodata) | Official Void Linux debug repository. Same fields and terms as `void-current`. Debug packages are separate binary packages, not additional applications. |
| `khame` | `owner` | [Khame XBPS repository](https://khame.github.io/void-packages/) | Owner-maintained binary repository, not official Void Linux. The repository files are MIT licensed; package metadata remains under each package's license. Repodata supplies names, versions, `sourcepkg`, `short_desc` and `homepage`. |
| `oco-binary` | `community` | [oSoWoSo OCO repository](https://repo.osowoso.org/x86_64/) | Community binary repository, not official Void Linux. Repodata supplies names, versions, `sourcepkg`, `short_desc` and `homepage`. Package metadata remains under each package's license. |
| `oco` | `community` | [oSoWoSo OCO](https://github.com/oSoWoSo/oco) (Codeberg mirror: [oSoWoSo/oco](https://codeberg.org/oSoWoSo/oco)) | Community source-template collection, not a binary repository. The repository `LICENSE` is BSD-2-Clause-style. Only `pkgname`, `version`, `revision`, `short_desc`, `homepage` and subpackage names are read. Template presence is recorded as `template` and never proves a published or accessible binary. |
| `awesome-void-linux` | `discovery` | [Awesome Void Linux](https://github.com/oSoWoSo/awesome-void-linux) | Curated markdown discovery index, not a package repository. Repository content is GPL-3.0; only entry names, URLs, short descriptions, section headings and source filenames are extracted into the optional top-level `discovery` list. Entries never enter package counts or official snapshots and are linked to a package only by matching homepage URL. |

The official Void repositories remain the authoritative official binary
inventory. Khame, OCO and Awesome Void Linux entries are kept distinct by role
and availability. See `docs/kvoidcat-awesome-discovery.md`.

## Third-party sources

| Source ID | Used for | Upstream | Terms |
| --- | --- | --- | --- |
| `appstream` | Category names | [AppStream](https://github.com/ximion/appstream), Debian DEP-11 main, contrib and non-free (`deb.debian.org/debian/dists/stable/*/dep11/Components-amd64.yml.gz`), Ubuntu DEP-11 main, universe and multiverse (`archive.ubuntu.com/ubuntu/dists/noble/*/dep11/Components-amd64.yml.gz`), openSUSE Tumbleweed appdata (`download.opensuse.org/tumbleweed/repo/oss/repodata/repomd.xml`) and Flathub AppStream (`dl.flathub.org/repo/appstream/x86_64/appstream.xml.gz`) | AppStream is distributed under LGPL-2.1-or-later. Metadata is supplied by upstream projects under their own licenses; openSUSE and Flathub catalogs keep the terms of their component packages. Only component identifiers, names, package names, homepage URLs and category names are used. |
| `debian` | `Section` from Debian main | [debian.org](https://www.debian.org/) | No separate license is declared for the archive index. Each package's copyright and license are documented in the package. Only the `Section` label is used. |
| `debian-extra` | `Section` from contrib, non-free and non-free-firmware | [debian.org](https://www.debian.org/) | Same as `debian`. |
| `ubuntu` | `Section` from universe and multiverse | [ubuntu.com](https://ubuntu.com/legal) | The Ubuntu archive has its own terms. Each package keeps its own license. Only the `Section` label is used. |
| `gentoo` | `CATEGORY` | [gentoo.org](https://www.gentoo.org/), [Portage snapshot](https://distfiles.gentoo.org/snapshots/portage-latest.tar.xz) `metadata/md5-cache` | The ebuild repository is distributed under GPL-2. The category name and `HOMEPAGE` field are used only to match packages and derive the category. |
| `freebsd` | `CATEGORIES` | [freebsd.org/ports](https://www.freebsd.org/ports/), [INDEX-14.xz](https://download.freebsd.org/ports/index/INDEX-14.xz) | The Ports Collection is distributed under BSD-2-Clause, see `COPYRIGHT` in the ports tree. The origin category and `WWW` field are used only to match packages and derive the category. |
| `sbo` | `CATEGORY` | [slackbuilds.org](https://slackbuilds.org/) | Site content is all rights reserved; individual scripts are under their authors' licenses. Only the category name is used. Repology identities may be plain or category-qualified; package name and category must match the index entry. |
| `pkgsrc` | `CATEGORIES` | [pkgsrc.org](https://pkgsrc.org/) | The pkgsrc tree is distributed under the NetBSD Foundation license (BSD-2-Clause). Individual packages keep their own licenses. The origin category, package name, `HOMEPAGE` field and short description are used; homepage and description corroborate package identity only for otherwise unclassified packages. |
| `debtags` | Tags | [debtags.debian.org](https://debtags.debian.org/) | GPL-2. Only tag names are used. |
| `pypi` | Classifiers | [pypi.org](https://pypi.org/) | Classifiers are package metadata under each package's license. Only classifier strings are used. |
| `repology` | Category names | [repology.org](https://repology.org/) | No data license is published. The maintainer states that Repology imposes no additional restrictions on aggregate data; see [Repology](#repology). |
| upstream project summary | Short functional description for otherwise unclassified packages | Code-host README of the package homepage (GitHub, GitLab, Codeberg) | README content remains under each project's license. Only the first prose paragraph is read transiently to apply local rules; it is cached under `.cache/kvoidcat/` and is not published in the catalogue or web export. |

## Project-internal values

| Source ID | Meaning |
| --- | --- |
| `override` | A named package decision from `overrides.json`. |
| `rule` | A family rule from `rules.json`. |
| `subpackage` | The entry is a subpackage and takes its category from the base package through `of`. |

These values describe decisions made in this repository. The taxonomy,
mappings, rules and overrides are dedicated to the public domain under
CC0 1.0; see `LICENSE-DATA`.

## Repology

Repology publishes no data license. The footer on every page says "Code
licensed under GPLv3+", which covers the updater and the web application,
not the database. The dump server README and the API documentation contain
no license terms either; the API page sets rate limits and a User-Agent
requirement for bulk clients.

The maintainer opened an issue about this gap on 1 July 2019. It is still
open as of 9 December 2026:

> It's time to specify a license for the data we provide. IANAL so I'm not
> sure how to handle the individual licenses of each repository we support,
> but there should at least be a note that Repology does not impose any
> additional restrictions on aggregate data (e.g. CC0). Need a page under
> Docs and a note in the footer linking to it.
>
> AMDmi3, "Specify data license",
> [repology/repology-rs#108](https://github.com/repology/repology-rs/issues/108)

KVoidCat reads package names, source names, binary names and effective
names from the dump only to match Void packages to Repology rows. It stores
two values from a matching row: the repository name and the category value.
It does not store or publish project identity data, descriptions,
maintainers, links or version status. The build uses a cached identity map
(`.cache/kvoidcat/repology-voidlinux.json`) only to find matching rows; the
map is not part of the repository or the published data.

Repology copied those categories from the source repositories listed
above, so the extracted values are short factual labels rather than
Repology's own editorial work. The snapshot is
`data/repology-categories.json`.

Incremental API responses are stored separately in the untracked cache
`.cache/kvoidcat/repology-api-cache.jsonl` with timestamps and provenance.
The build reads that cache only when `--repology-api-cache` is passed.
The API client identifies itself with a User-Agent linking to the project
repository and uses at most one sequential request per second by default.

If Repology publishes a formal data license, this section and the snapshot
note will be updated to cite it.

## Web export

The optional web export (`scripts/export_web.py`, later
`kvoidcat export-web`) adds three fields from the Void Linux repodata:
`short_desc`, `homepage` and `version`. With `--repositories` it reads those
fields from all configured repository caches. The void-packages tree is
distributed under its `COPYING` license (BSD-2-Clause). Package descriptions
and homepages remain subject to the terms of the respective packages.

`data/web-extras.json` holds metadata for packages that are not in the
repodata, such as `kxbps`. Those entries are project data under CC0 1.0.

## Attribution

`catalog.json` does not carry per-package source URLs. Attribution works
through the `source` field on each entry, this file and `NOTICE`. The web
interface shows the source next to each package.

The taxonomy, the mapping tables and the normalized tags are project work
under CC0 1.0. The raw labels they map are short facts from the sources
listed above.

If you republish the catalog or the web export, keep `NOTICE` and this
file with the data.

## Trademarks

Product and project names are used for identification; any associated trademarks belong to their respective owners. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.

KVoidCat is independent and is not affiliated with, sponsored by or endorsed by the Void Linux project or the providers of its data sources.

## Reporting a problem

Write to khame.dev@protonmail.com if a source is missing, misattributed or
used beyond its terms. Include the package name and the source ID from the
catalog.

Community classification contributions
--------------------------------------
Package classification proposals submitted through public pull requests are data contributions under LICENSE-DATA (CC0 1.0). Their acceptance and later publication require maintainer review and authoritative private validation. Contribution provenance is kept separately from classification logic.
