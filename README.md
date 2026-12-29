# source-nl-bwb

The Dutch Basiswettenbestand (BWB) as a Checkable Law Source. `Source.toml` holds the rights and
describes how source-core reads the publisher's XML; this repository holds no reader program of
its own. It has two datasets, each with its works and editions in its own `Dataset.toml`:
`datasets/bwb` and `datasets/bwb-0006`, one part of the larger BWB collection. Each builds a package of
its own.

## What it covers

### bwb

66 publisher files: four work manifests and 62 consolidated editions of the Burgerlijk
Wetboek Boek 6 (BWBR0005289) and Boek 7 (BWBR0005290), the Overgangswet nieuw Burgerlijk Wetboek
(BWBR0002565) and the Algemene wet bestuursrecht (BWBR0005537). Of the Overgangswet it holds all
54 editions in the publisher's manifest of 9 December 2026. The other editions of the other three
works are listed only where `Dataset.toml` names them, and their text isn't held.

This is a trial selection, not the whole BWB. Each work is covered between these days:

| Work | From | Until | Editions held |
|---|---|---|---|
| BWBR0005289 | 2023-07-01 | 2025-02-03 | 1 |
| BWBR0005290 | 2020-04-01 | 2026-06-30 | 5 |
| BWBR0002565 | 2002-01-01 | 2026-12-09 | 54, all |
| BWBR0005537 | 2012-01-20 | 2012-06-12 | 2 |

### bwb-0006

34 publisher files: five work manifests and 29 consolidated editions. `Dataset.toml` also lists the 63
other editions in force between these days. Their text isn't held, so they answer `edition_not_held`.

| Work | Title | From | Until | Listed | Held |
|---|---|---|---|---|---|
| BWBR0001827 | Wetboek van Burgerlijke Rechtsvordering | 2015-01-01 | 2017-02-28 | 10 | 10 |
| BWBR0001860 | Faillissementswet | 2023-07-01 | 2026-12-25 | 9 | 9 |
| BWBR0002202 | Gezondheidswet | 1998-01-01 | 2026-12-24 | 24 | 6 |
| BWBR0002267 | Luchtvaartwet | 2002-01-01 | 2026-12-25 | 45 | 3 |
| BWBR0002410 | Havennoodwet | 1998-01-01 | 2026-08-14 | 4 | 1 |

### Both

The index gives the place and status of every article and paragraph the reader finds. It doesn't
give the day an article took effect, headings or references, and it isn't stated as complete. So for an
article it doesn't list, the answer is `not_indexed` and never that the article is absent.

This repository holds none of the 100 publisher files. They're in two archives of the
[v0.7.0-trial.2 prerelease](https://github.com/checkablelaw/source-nl-bwb/releases/tag/v0.7.0-trial.2),
and `Originals.toml` gives the size and SHA-256 of both. Each dataset's `retrieval.toml` gives the
address of its files at repository.officiele-overheidspublicaties.nl and their SHA-256.
`PROVENANCE.md` says how and when they were downloaded. Each work manifest gives the SHA-512 of every
edition it lists.

## Build

Use `check` 0.5.0-datasets.2 and the source-core release that `Source.lock` names. Download both
archives named in `Originals.toml`, compare their SHA-256, and unpack each in a folder of its own:

```sh
check source install --from <unpacked source-core release folder>
check source restore --package datasets/bwb --from-package <unpacked check-input-nl-bwb archive>
check source restore --package datasets/bwb-0006 --from-package <unpacked nl-bwb-0006 archive>
check source test
check source build <empty-folder>
```

Restore compares each file with its SHA-256 in `retrieval.toml` before it places it in
`datasets/*/originals/`. Git ignores that folder.

Don't use `check source restore --fetch` here. The publisher writes a work manifest again whenever its
information about that work changes, and we know no URL that keeps an earlier one, so restore refuses
a manifest that has changed since.

Each dataset's `tests/cases.toml` holds the expected answers. A found case names the text by its byte range and
the SHA-256 of those bytes, so the file quotes no law.

## Licences

`NOTICE` says which licence covers which file and which conditions the publisher sets.
