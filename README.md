# Kameo: Elements of Power (Xbox 360) native port

This repository documents work on a native Windows port of Kameo using DecompPipeline’s Xbox 360 kit. It contains research notes only. There is no downloadable build here.

## Current progress

The local development build reaches the title screen and main menu. A recorded input test selected **Play**, reached the ice-wall tutorial and demonstrated climbing and leaping. The rest of the game remains unverified.

## Game files

Running the port requires files from your own Xbox 360 disc. The development build uses the European Rev 1 release. The repository includes no game files, DLC packages, generated code or executables.

## Research notes

- [Europe Rev 1, Japan and USA/Canada compared](docs/EUROPE_REV1_VS_JAPAN_VS_USA_CANADA_DIFFERENCES.md) — All 477 non-executable files match. Only the executable header differs among the files on the three discs. Cross-region saves and updates remain untested.
- [Regional evidence and datasets](docs/EVIDENCE.md) · [Audio and localisation](docs/LOCALISATION.md)
- [Downloadable content](docs/DLC.md) — An inventory of four game add-ons and one dashboard theme, including files shared between packs. The packages were inspected offline. Loading them in the port remains untested.
