# GOAT 1 releases

This repository keeps the **binary releases** of GOAT 1. Development moved to GOAT 2: get it from [trygoat.ai/download](https://trygoat.ai/download/) or [goat2-releases](https://github.com/goat-si/goat2-releases/releases), and bring your threads over with [this guide](https://github.com/goat-si/goat/blob/goat2/docs/user-guides/moving-from-goat1.md). GOAT 1's source is on the [`dev` branch](https://github.com/goat-si/goat/tree/dev) of goat-si/goat.

## Status

The last Stable release is [v0.1.20](https://github.com/goat-si/goat-releases/releases/tag/v0.1.20) (2026-12-04) and the last Nightly is [v0.1.21-nightly.20261207.445](https://github.com/goat-si/goat-releases/releases/tag/v0.1.21-nightly.20261207.445) (2026-12-07).

## Platforms and signing

| Platform | Artifacts | Signing |
|---|---|---|
| macOS (Apple Silicon, Intel) | DMG, ZIP | Signed with a Developer ID and notarized by Apple |
| Windows (x64, arm64) | NSIS installer | Not signed yet; Windows SmartScreen will warn |
| Linux (x64, arm64) | AppImage, DEB | Not signed; verify with `SHA256SUMS` |

Every release includes a `SHA256SUMS` file. Verify downloads against it.

## License

GOAT binaries are proprietary and provided for your own use; see [LICENSE.md](LICENSE.md) for the terms.

GOAT includes software derived from [T3 Code](https://github.com/pingdotgg/t3code), which is distributed under the MIT License. Its copyright and permission notice is reproduced in [NOTICE.md](NOTICE.md).

