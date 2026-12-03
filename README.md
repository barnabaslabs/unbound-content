# Unbound Bible content

The Bibles, study notes and reference works behind [unbound.bible](https://unbound.bible), a free Bible app for students and teachers of the word.

This library is **curated, not collected**. Everything here has been chosen, and most of it is edited, so readers can trust it. Everything here is also free to use and share under the license recorded with it.

## What's here

| Folder | Resource | License | Status |
| --- | --- | --- | --- |
| `bibles/bsb` | Berean Standard Bible | Public domain | Source text |
| `bibles/kjv` | King James Version (1769) | Public domain (US) | Source text |
| `bibles/sblgnt` | SBL Greek New Testament | CC BY 4.0 | Source text |
| `bibles/wlc` | Westminster Leningrad Codex + OSHB morphology | Public domain text; CC BY 4.0 data | Source text |
| `notes/tosn` | Tyndale Open Study Notes, adapted for the BSB | CC BY-SA 4.0 | Source, quotes being re-keyed to the BSB |
| `notes/unbound` | Unbound Bible Study Notes (original; 1 Peter so far) | CC0 1.0 | Revised |

Coming next: more books of Unbound Bible Study Notes, the UBS Greek and Hebrew dictionaries, the Tyndale Open Bible Dictionary and theme articles, maps and images.

## How it's organised

Every resource lives in its own folder, `<kind>/<id>/`, with a `resource.toml` that records what it is, where it came from, its license and how far it has been reviewed. See [docs/content-format.md](docs/content-format.md).

The app never reads this repo directly. The build pipeline in `barnabaslabs/unbound-app` validates it and turns it into versioned packages.

## Licenses

There is no single license for this repo: each resource carries its own. See [LICENSES.md](LICENSES.md).

## Contributing

Corrections and contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).
