# Kameo: Elements of Power (Xbox 360)

Native Windows port. Contains no game data: it needs your own retail disc.

### Campaign checkpoints

Contact sheet of 24 campaign checkpoints, captured headless at 1280 × 720 on the port.

<a href="docs/previews/kameo-levels.png"><img src="docs/previews/kameo-levels.png" width="607" alt="Kameo campaign checkpoints"></a>

## Status

| | |
| :--- | :--- |
| **Latest Release** | [`v0.1.0-preview`](https://github.com/Phangrade-Ports/Kameo_X360_NativePort/releases/tag/v0.1.0-preview) |
| **Supported Discs** | **Europe Rev 1**, **USA/Canada** and **Japan**, accepted by the exact hash of each `default.xex`. Only Europe Rev 1 has been booted. |
| **Verified** | In the 17 December scene sweep, 25 of 28 sampled campaign scenes passed a short headless entry test and three did not (see Known limits). The whole game has not been played through. |
| **Performance** | Not at 60 FPS yet: 41 to 57 frames shown per second in the three scenes checked for this release. |

## How to Play

1. Download `Kameo-port-win64-<version>.zip` from [Releases](https://github.com/Phangrade-Ports/Kameo_X360_NativePort/releases).
2. Extract it to a writable folder and add your own disc files as `game\data\` (including `default.xex`) and the matching `game\image.bin`. The release notes give its SHA-256.
3. Run **`Play.cmd`**. Saves go in `save\` and the log in `run.log`.

## Known limits

- Thorn's Pass stops with a guest write to address 0x600. The Knight boss is untested, and one Water Temple run stopped on an unrecognised Direct3D resource.
- Cross-region saves, downloadable content and audible sound quality are untested.

## Region, language and content notes

- [Europe Rev 1, Japan and USA/Canada compared](docs/EUROPE_REV1_VS_JAPAN_VS_USA_CANADA_DIFFERENCES.md): all 477 non-executable files match byte for byte; only the executable header differs.
- [Audio and localisation](docs/LOCALISATION.md) · [Downloadable content](docs/DLC.md) · [Evidence and datasets](docs/EVIDENCE.md)

## Links

[Releases](https://github.com/Phangrade-Ports/Kameo_X360_NativePort/releases) · [PortPipeline](https://github.com/GeneralAtrox/PortPipeline)

This project is unofficial and unaffiliated with the game's publisher or developer.
