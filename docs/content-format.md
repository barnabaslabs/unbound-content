# Content format

## Folder layout

```
bibles/<id>/resource.toml      the resource record
bibles/<id>/usfm/<CODE>.usfm   Bible text in USFM, one file per book (BSB, KJV)
bibles/<id>/words/<Book>.tsv   original-language word tables, one file per book (SBLGNT, WLC)
```

Planned, same pattern: `notes/<id>/`, `dictionaries/<id>/`, `articles/<id>/`, `media/<id>/`, `plans/<id>/`, `commentary/<id>/`.

## References

Every reference uses OSIS book ids: `Gen`, `Exod`, … `Ps`, … `Matt`, `John`, `1Cor`, `Rev`. A verse is `John.3.16`; a range is `John.3.16-John.3.18`. The full list is in `unbound-app/pipeline/unbound/books.py`.

## The resource record (`resource.toml`)

| Key | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Short id, same as the folder name (`bsb`) |
| `type` | yes | `bible`, `notes`, `dictionary`, `articles`, `media`, `commentary` or `plans` |
| `format` | yes | `usfm`, `words`, `markdown` or `json` |
| `title`, `abbreviation` | title yes | Display names |
| `language` | yes | ISO 639 code (`en`, `grc`, `hbo`) |
| `direction` | no | `rtl` for Hebrew; default `ltr` |
| `canon` | Bibles | `bible`, `ot` or `nt` |
| `versification` | Bibles | `english` or `hebrew` |
| `license` | yes | One of the ids in [LICENSES.md](../LICENSES.md) |
| `copyright` | recommended | The copyright line as the publisher gives it |
| `attribution` | CC BY / BY-SA | The credit line the app must show |
| `version` | yes | This resource's version; bump it when content changes |
| `review_status` | yes | `source` (as published), `revised` or `reviewed` |
| `notes` | no | Anything a maintainer needs to know |
| `[source]` | yes | `name`, `url`, `retrieved` required; `repository`, `commit`, `version`, `sha256` when known |

## Word tables (`words/*.tsv`)

Tab-separated, UTF-8, with a header row. One row per word:

| Column | Meaning |
| --- | --- |
| `ref` | Verse, e.g. `Gen.1.1` |
| `pos` | Word number in the verse, from 1 |
| `text` | The word as printed |
| `before` / `after` | Text printed before or after the word (space, punctuation, maqqef, sof pasuq, apparatus marks) |
| `para` | `1` when a paragraph starts at this word |
| `lemma` | Dictionary form: Greek lemma (ἀρχή) or OSHB lemma id (`b/7225`) |
| `morph` | Parsing code: Robinson-style for Greek (`V-AAI-3S`), OSHB for Hebrew (`HC/Vqw3ms`) |
| `strong` | Strong's number: `G746`, `H7225` (a letter may follow for OSHB's finer senses: `H1254a`; a compound word joins several: `G5228+G1537+G4053`) |
| `gloss` | Short English gloss from the Berean Interlinear (Greek, for now) |
| `segs` | Hebrew word split into morphemes with `/` |
| `qere` | The qere reading for a ketiv word |
| `wid` | The source's permanent word id (OSHB) |

## Versification

The WLC keeps Hebrew verse numbers (Psalm titles are verse 1; Malachi has three chapters). Mapping between Hebrew and English numbering, for showing texts side by side, is planned for the build; it is not done yet.
