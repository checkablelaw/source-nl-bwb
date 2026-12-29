# source-nl-bwb

The Dutch Basiswettenbestand (BWB) as a Checkable Law Source. `Source.toml` holds the rights and
describes how source-core reads the publisher's XML; this repository holds no reader program of
its own. Its one dataset, `datasets/bwb`, lists the works and editions in `Dataset.toml`.

## What it covers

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

The index gives the place and status of every article and paragraph the reader finds. It doesn't
give the day an article took effect, headings or references, and it isn't stated as complete. So for an
article it doesn't list, the answer is `not_indexed` and never that the article is absent.

This repository holds the four work manifests, in `datasets/bwb/originals/`, and none of the 62 texts.
`datasets/bwb/retrieval.toml` gives the URL of all 66 files at
repository.officiele-overheidspublicaties.nl, the time it was downloaded and its SHA-256; each
work manifest gives the SHA-512 of every edition it lists.

## Build

Use `check` 0.5.0-datasets.2 and the source-core release that `Source.lock` names:

```sh
check source install --from <unpacked source-core release folder>
check source restore --fetch
check source test
check source build <empty-folder>
```

Restore downloads the 62 texts from the publisher and checks each SHA-256 before it places any in
`datasets/bwb/originals/`. Git ignores them there.

The publisher writes a work manifest again whenever its information about that work changes, and we
know no URL that keeps an earlier one. That's why the four manifests recorded here are in Git. If the
publisher changes a text, restore refuses it. `check source restore --from-package <folder>`
restores from an earlier build of the same commit instead.

`datasets/bwb/tests/cases.toml` holds the expected answers. A found case names the text by its byte range and
the SHA-256 of those bytes, so the file quotes no law.

## Licences

`NOTICE` says which licence covers which file and which conditions the publisher sets.
