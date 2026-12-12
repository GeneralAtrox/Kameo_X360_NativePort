# Kameo — Elements of Power across Xbox 360 regions

[Evidence and dataset guide](EVIDENCE.md) · [Audio and localisation](LOCALISATION.md)

**All 477 non-executable files match byte for byte across Europe Rev 1, Japan and USA/Canada.** Only the header of `default.xex` changes. The executable payload, declared code pages and all file placements agree. The discs remain distinct releases with different execution metadata and region masks.

The existing 478-file working tree matches Europe Rev 1 by exact path and SHA-256. The other staged executable copies also match Europe. No separate World retail image or earlier European pressing was found among the project inputs. World labels belong to the [five downloadable packages](DLC.md).

## Release identification

| Release | Media ID | Version | Base version | Region mask | Savegame ID |
| --- | --- | --- | --- | --- | --- |
| Europe Rev 1 | `45BB5521` | `0.0.0.5` | `0.0.0.5` | `00FF0000` | `00000000` |
| Japan | `00000000` | `0.0.0.3` | `0.0.0.0` | `0000FD00` | `00000000` |
| USA/Canada | `00000000` | `0.0.0.1` | `0.0.0.0` | `000000FF` | `00000000` |

All report title ID `4D5307D2` and disc fields 0 / 0. Zero values are recorded as stored. The archive’s Rev 1 label and the XEX version use different numbering systems. The Japan mask is preserved exactly. Neither a zero media ID nor shared assets establish region-free operation.

## Pairwise results

Each ISO is 7,834,892,288 bytes (3,825,631 sectors of 2,048 bytes). Each XDVDFS tree has 478 readable files totalling 5,792,009,589 bytes. Every pair has zero added, removed, resized, relocated or unreadable files.

| Pair | ISO bytes different | Files identical | Only changed file | XEX bytes different | Stored body bytes different |
| --- | --- | --- | --- | --- | --- |
| Europe Rev 1 vs Japan | 1,505,842,837 | 477 | `default.xex` | 316 | 0 |
| Europe Rev 1 vs USA/Canada | 1,505,843,069 | 477 | `default.xex` | 316 | 0 |
| Japan vs USA/Canada | 1,505,847,326 | 477 | `default.xex` | 310 | 0 |

Every pair differs in the same 739,543 sectors. Only sectors 1,911,956 and 1,911,958 overlap listed files. Both fall in the XEX header. The [file matrix](data/files.csv) places `default.xex` at ISO byte 3,915,685,888 (sector 1,911,956). The preceding sector, 1,911,955, also changes but lies in a gap between files.

The remaining changes occupy sectors 129,824–129,855, 129,858–129,872, 129,888–131,630, 131,648–356,482 and 3,184,781–3,697,695. These ranges lie before the first or after the last listed file. Sector numbers are zero-based and ranges include both endpoints. The contents outside listed files were not classified.

## Executable and code

All three XEX files are 3,682,304 bytes. Their 3,670,016-byte stored bodies starting at `0x3000` compare equal directly and have SHA-256 `7df3f2f462f999eaf0cfc1d6a8aef4e10eb5dbbb20bd2d64afb2671def900a5c`. All changed bytes fall in the following header areas.

| XEX offsets (inclusive) | Area | Europe vs Japan | Europe vs USA/Canada | Japan vs USA/Canada |
| --- | --- | --- | --- | --- |
| `0x00C8–0x01C7` | Signature | 256 | 255 | 255 |
| `0x0200–0x023B` | Security metadata including region mask | 37 | 38 | 38 |
| `0x142C–0x1443` | Execution ID | 6 | 6 | 1 |
| `0x1568–0x1577` | Optional field `0x40404` | 16 | 16 | 16 |
| `0x157C` | Byte in field `0x40310` | 1 | 1 | 0 |

Image base `0x82000000` and entry point `0x8251F320` agree. All 191 page descriptors match in kind, address, size and declared SHA-1. They cover 99 code pages (6,488,064 bytes from `0x820B0000` through `0x826DFFFF`), 75 data pages (4,915,200 bytes) and 17 read-only pages (1,114,112 bytes).

All 13 library records report 2.0.2099 — D3D9LTCG, D3DX9, LIBCMT, X3DAUDL, XACTLTCG, XAPILIB, XAUDLTCG, XBOXKRNL, XGRAPHC, XHV, XMP, XONLINE and XRTLLIB. No changed instruction body is indicated. The comparison used stored bytes and header declarations. It did not independently recompute loaded page hashes or recover and count functions.

## Shared files and languages

| Extension | Files per disc | Bytes per disc | Matching files in every pair |
| --- | --- | --- | --- |
| `.bik` | 64 | 2,631,336,580 | 64 |
| `.bin` | 1 | 6,347 | 1 |
| `.kad` | 3 | 520,695 | 3 |
| `.lst` | 1 | 3,328 | 1 |
| `.lvl` | 68 | 1,629,137,057 | 68 |
| `.mdl` | 13 | 11,109,491 | 13 |
| `.plf` | 112 | 52,184,756 | 112 |
| `.ssf` | 3 | 525,676 | 3 |
| `.str` | 9 | 4,186,024 | 9 |
| `.xex` | 1 | 3,682,304 | 0 |
| `.xgs` | 3 | 227,923 | 3 |
| `.xwb` | 200 | 1,459,089,408 | 200 |

The root holds 59 level files, 13 models, `spa.bin` and the executable. All 64 Bink movies are under `fmv`. Shared audio comprises 39 wave banks, three each of KAD, SSF and XGS, and one LST. The remaining 291 files are localized.

| Locale folder | Files | Bytes | Wave banks | PLF files |
| --- | --- | --- | --- | --- |
| English | 41 | 151,728,622 | 23 | 16 |
| French | 41 | 159,680,594 | 23 | 16 |
| German | 41 | 165,301,208 | 23 | 16 |
| Italian | 41 | 171,584,907 | 23 | 16 |
| Japanese | 41 | 193,423,722 | 23 | 16 |
| Korean | 2 | 8,342,842 | 0 | 0 |
| Mexican | 41 | 176,928,398 | 23 | 16 |
| Spanish | 41 | 168,507,968 | 23 | 16 |
| TChinese | 2 | 8,446,846 | 0 | 0 |

Each locale includes one level and one string table. The eight archive language codes correspond to nine folders because Mexican and Spanish are separate. Their string tables and five PLF files match, while all 23 corresponding wave banks differ. Korean and Traditional Chinese have no dedicated wave banks or PLF files in their folders. File presence cannot establish menu selection, fallback audio or runtime censorship.

## Save and build compatibility

The common title ID, zero save ID and matching executable body are consistent with shared save logic. No save transfer or cross-region load was tested. Header differences can still matter to platform and update selection. There is no runtime verification here of update applicability, native launcher acceptance, DLC loading or identical behaviour under different console settings.

## Verification and fingerprints

Each archive contained one ISO and a separate text sidecar. DecompPipeline’s `tools/region_diff.py` compared the three ISOs in the order above in one run with all three pairs. A second pass compared physical sectors, exact file offsets and sizes, and XEX bytes on either side of the payload boundary. A separate SHA-256 pass checked the existing extracted tree. Only the game files enter the file counts.

| Release | ISO SHA-256 | default.xex SHA-256 |
| --- | --- | --- |
| Europe Rev 1 | `dcc6d49d7bddd067286ed845a58b6f553ea3459b6f02f369f1db970b77cb8142` | `124d812f75f465d393134a84792412bf01a135ea1d6ea4eafef82aa4a5f739c4` |
| Japan | `bafa38d865c81cb6135d396067dd4527ec15374b7aafa53804818aa557b0eba9` | `b3b8fd56ba7522b412b55414643dcdbcddbc87d32d571f0f5bc0f9f198875f9d` |
| USA/Canada | `93ebbb705120f8b0d12dbf2b61965f521fdfbe00107c107c5006e3b03b72a648` | `ee97524c13b781e7f7168bdd8de415866d81db4b0225f032fbf3a49c6d0d891f` |

| Release | Source 7z SHA-256 |
| --- | --- |
| Europe Rev 1 | `3ef61fa78770aa5f73200ed96e2184db36800e1b74e373399fba5671b1e9cafa` |
| Japan | `6fb83e1611276107679aa9a3ca1ed110d26ccab09edb41dc77f298ce61125215` |
| USA/Canada | `3749fd803163d756376c884aae68b56723b5c16acab0ebdd3eb4aaf0a5d55dfc` |
