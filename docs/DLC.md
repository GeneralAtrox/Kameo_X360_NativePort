# Kameo downloadable content on Xbox 360

Four packages target Kameo. The fifth is a dashboard theme. The [three retail builds](EUROPE_REV1_VS_JAPAN_VS_USA_CANADA_DIFFERENCES.md) all carry title ID `4D5307D2`. None of these five archives supplies a title update or a separate executable.

## Package identity

Each 7z contains one STFS package and a separate text sidecar. Counts below exclude directories, packaging overhead and sidecars. Magic, title and content type come from the package header and agree with the archive directory IDs.

| Pack | Magic | Title ID | Type | Package bytes | Files | File bytes |
| --- | --- | --- | --- | --- | --- | --- |
| Add-On Pack | LIVE | `4D5307D2` | `00000002` | 27,185,152 | 42 | 26,887,509 |
| Design-A-Skin Pack | LIVE | `4D5307D2` | `00000002` | 6,561,792 | 12 | 6,443,870 |
| Power Pack | LIVE | `4D5307D2` | `00000002` | 48,640,000 | 34 | 48,235,539 |
| Theme Pack | PIRS | `FFFE07D1` | `00030000` | 4,980,736 | 6 | 4,882,482 |
| Winter Warrior Pack | LIVE | `4D5307D2` | `00000002` | 6,676,480 | 12 | 6,557,636 |

## Add-On Pack

The English package description advertises action-level co-op over Xbox Live and System Link. The inventory contains 32 models (suffixes 46–66 and eleven `_xmas1` variants), nine localized string tables and `KameoDLCList.txt` with content version 0. There is no separate network executable or level file. The description alone cannot establish network availability or which game update implements co-op.

## Design-A-Skin Pack

Eleven model variants numbered 67–77 and a version 2 manifest. No levels, audio or localized tables. All eleven model hashes are unique to this pack among the supplied files.

## Power Pack

The version 1 manifest accompanies eleven models numbered 35–45, nine string tables, eight CAFF level containers and five audio files. The level stems are `0108F4B0`, `06D418B3`, `06D4F577`, `0AF36CC3`, `0BC69A74`, `0BE8BDF5`, `0D4A8BA2` and `0D71C0C3`. These are file counts, not a count of playable stages. Audio includes the KAD and SSF cue files, `M_DLCsfx.xwb`, `kameo_sfx_xenon.xgs` and `wavebanks.lst`.

## Theme Pack

The PIRS member `kameotheme` has dashboard title ID `FFFE07D1` and theme type `00030000`. Its contents are a four-byte `DashStyle`, a PNG guide tile and four PNG wallpapers. No Kameo game assets or DLC manifest appear here. Dashboard support was not tested.

## Winter Warrior Pack

Eleven seasonal models and a 220-byte model list without an explicit content version. All eleven models (6,557,416 bytes) also appear under the same names in Add-On with identical hashes. Add-On has a different list and 30 additional files. The packages are distinct even though the seasonal model set is duplicated.

## Overlap and compatibility

All ten package pairs were compared by case-insensitive full path and by SHA-256 independent of name. The seasonal set is the only cross-package file duplication. All four game packs have different manifests at the same path. Add-On and Power also share nine string paths with different bytes at each. Within each of these packs the Mexican and Spanish tables are identical.

Against each disc, Add-On and Power match the nine locale string paths. Power also matches the XGS and LST audio paths named above. Every one of these collisions differs in bytes. No package member matches any retail file by SHA-256. Design-A-Skin, Winter Warrior and Theme have no retail path collisions. These results do not establish load order or whether combining packs preserves every feature.

Type `00000002` and the shared title ID tie the four LIVE packages to this game. Media ID, version and base version in all five package headers are zero. The manifest versions above are internal content markers, not minimum title-update numbers. No region-specific compatibility matrix follows from those zeros or the World archive labels. Required updates, entitlements, coexistence, save effects and support on each console region or native build remain unverified. No package was installed or run.

## Integrity and identification

DecompPipeline’s STFS reader enumerated and read each file. All lengths and allocated data-block SHA-1 values checked against the package tables. The SHA-1 of bytes from offset `0x344` to the aligned header end matched the stored header digest in each package. This checks internal consistency only. Signatures and licenses were not authenticated.

| Pack | Stored header SHA-1 | Package SHA-256 |
| --- | --- | --- |
| Add-On Pack | `e1f6b20f16687b8028cb97722c81ad89a7ad0047` | `216704046b2abd3ac3c282fd0ed2acf461365be9178343a92a9813a59b2a15e5` |
| Design-A-Skin Pack | `3315297f7eff0b5b4589a164c1ea9ae17fc81ec0` | `b21066ebdd9d069b6ce1537ae4ddff82f4ada759f1163d89b0a5e2767c539290` |
| Power Pack | `c9352f191bb6ab00a54e312e4cc1cd8152f41f62` | `fd4437eb4a5288a22076795c7216e21668355b34efc4a151f635469d392a0113` |
| Theme Pack | `291dbc6ed7586c0305e5b84f5aa84c97c326e0d6` | `36eae183e95e6dbb14f89dfee53fa097caecc24d2f702e276058ffb6fa3529e6` |
| Winter Warrior Pack | `ad0f339921fd08510166957cbd19322f0c6ecfec` | `d55dcb7b6e581364ed652f215ec387a80a3219265350a9a107899ec99f42f020` |

| Pack | Source 7z SHA-256 |
| --- | --- |
| Add-On Pack | `98ddd9542672ba934e43d645f41634a6744766af054b00fcfaf50ce14181a72d` |
| Design-A-Skin Pack | `50cb67c4a77d67dd33bce863fec5d6adf49c3e723d683a8014b62714af0be95e` |
| Power Pack | `06d1e2de50b50d7df275726d9194820fb354ba14a3c5b7bf89043962d83ef87f` |
| Theme Pack | `43c459980152fdbac250f898160406298d89fcf7f1130570c3c608e7f4692c8a` |
| Winter Warrior Pack | `8270c5f01f3187167374b866cbd2d3aaeca3095e7e6014d3af82b37ce3b6037c` |
