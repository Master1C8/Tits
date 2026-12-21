# Source-only recovery for 0.1.7

The canonical editable checkout is `main` in `Master1C8/Tits`.
The archival build used `3bcc8c00bac53f73bd1189cec426f966b670ae16`. GitHub independently restored all 84 paths at this revision, including file modes and Git blob hashes.

## Restore the delivered packages

The [maintainer-only recovery draft](https://github.com/Master1C8/Tits/releases/tag/untagged-a9854dd6e83c3b46e10e) contains the exact delivered bytes.
Authenticate to GitHub as a maintainer, then download the required assets into a scratch directory.

```sh
gh release download source-recovery-0.1.7-3bcc8c0 --repo Master1C8/Tits --dir restored-release
shasum -a 256 restored-release/*
```

| Asset | Bytes | SHA-256 |
| --- | ---: | --- |
| `TiTS-Translator-macOS-0.1.7.zip` | 994067 | `cfbbff9fd5bb78a59596e21e6e3b5fe1c92b42c160eebc4f928d20b129cc960d` |
| `TiTS-Translator-Windows-0.1.7.zip` | 11576162 | `b7d8e2c29628c74c38f5bd47f3677d8e9a8d4879239d622efe27103f5ff1b60e` |
| `TiTS-0.1.6-Compatibility-Evidence.zip` | 1346160 | `0daf256268bfb77aa6abe516ed944fc50af6302bc97d09f4afe8fdd91db67eed` |

All listed assets were downloaded from the draft and independently verified by size, SHA-256, and archive integrity.

## Rebuild

Use the [documented build steps](docs/BUILD_TOOLCHAIN.md) with the current editable checkout.
The documented universal macOS and Windows x64 build passed with Swift 6.3.2, macOS SDK 26.5 and locked CPython 3.14.6. Product verification, 45 Node tests, 79 Python tests, browser smoke and the 31-language source check passed.
Existing runtime and visual acceptance remains tied to the delivered artifacts and their recorded environments.

The compatibility evidence retains the original macOS and Windows Russian main-menu captures for version 0.1.6 and the final review records. The earlier delivered gallery originals remain in the draft documented in [ARCHIVAL.md](ARCHIVAL.md).
