# Kameo audio and localisation

[Regional report](EUROPE_REV1_VS_JAPAN_VS_USA_CANADA_DIFFERENCES.md) · [Evidence guide](EVIDENCE.md) · [Locale totals](data/locales.csv) · [File hashes](data/files.csv)

All three discs have the same 291 files under nine locale folders. The folder name is the locale key. The [locale table](data/locales.csv) counts files and bytes by extension. Each folder contains one level and one string table.

| Folder | Files | LVL bytes | STR bytes | PLF bytes | XWB bytes | Total bytes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `English` | 41 | 8,384,040 | 513,110 | 6,340,464 | 136,491,008 | 151,728,622 |
| `French` | 41 | 8,383,928 | 578,486 | 6,770,404 | 143,947,776 | 159,680,594 |
| `German` | 41 | 8,384,046 | 582,182 | 7,734,148 | 148,600,832 | 165,301,208 |
| `Italian` | 41 | 8,383,945 | 563,226 | 8,222,632 | 154,415,104 | 171,584,907 |
| `Japanese` | 41 | 8,384,050 | 294,888 | 7,525,200 | 177,219,584 | 193,423,722 |
| `Korean` | 2 | 8,029,950 | 312,892 | — | — | 8,342,842 |
| `Mexican` | 41 | 8,383,944 | 556,458 | 7,662,364 | 160,325,632 | 176,928,398 |
| `Spanish` | 41 | 8,383,950 | 556,458 | 7,929,544 | 151,638,016 | 168,507,968 |
| `TChinese` | 2 | 8,218,522 | 228,324 | — | — | 8,446,846 |
| **Total** | 291 | 74,936,375 | 4,186,024 | 52,184,756 | 1,072,637,952 | 1,203,945,107 |

## Where the audio sits

Seven folders each contain 23 wave banks and 16 PLF files. The 161 localized banks occupy 1,072,637,952 bytes. The other 39 banks in `audio` occupy 386,451,456 bytes. Together these account for all 200 `.xwb` files in the [category totals](data/categories.csv). A dash marks an absent file type. Neither `Korean` nor `TChinese` has a dedicated PLF or XWB file in its folder.

## Mexican and Spanish

Remove the folder prefix and join the two lists by exact filename. The 41 paths in each folder have corresponding names. Their string tables and five PLF files share hashes. All 23 corresponding wave banks differ. These are differences between folders on **one disc**, repeated unchanged on the other two releases.

The comparison does not identify the language selected by a console, audio fallback, changes within compressed streams or the meaning of individual strings.
