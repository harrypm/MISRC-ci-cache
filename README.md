# MISRC-ci-cache

Dedicated cache blob repository for `harrypm/MISRC` CI.

Stores prebuilt static dependencies used by the GitHub Actions workflows in
[harrypm/MISRC](https://github.com/harrypm/MISRC), so Linux AppImage builds do
not have to rebuild slow third-party libraries from source on every run.

## Contents

### `flac-1.5.0-linux`

Prebuilt static **libFLAC 1.5.0** for the Linux AppImage jobs. Ubuntu 22.04's
`libflac-dev` apt package is stuck at 1.3.3, but `misrc_tools/meson.build`
requires libFLAC >= 1.5.0 for the multithreaded encoder
(`FLAC__stream_encoder_set_num_threads`, libFLAC API v14).

Built on Linux Mint 21.3 (== Ubuntu 22.04 jammy, glibc 2.35, gcc 11.4) so the
static `.a` is ABI-compatible with the `ubuntu-22.04` / `ubuntu-22.04-arm`
GitHub Actions runners.

Assets:
- `flac-1.5.0.tar.xz` — upstream source tarball (sha256 `f2c1c76592a82ffff8413ba3c4a1299b6c7ab06c734dee03fd88630485c2b920`, matches xiph/flac release 1.5.0).
- `flac-1.5.0-prebuilt-linux-x86_64.tar.xz` — lean prebuilt static lib (libFLAC.a + FLAC/*.h + relocatable flac.pc). sha256 `9cc49929496f00b7a91836d23b117b31e4193150037b6ffa9282a0d84e1e0155`.
- `*.sha256` — sha256sum sidecar files.

The arm64 (`aarch64`) prebuilt tarball is produced by a one-off
`workflow_dispatch` job in the main repo and uploaded to this release on first
run; until then the Linux arm64 job falls back to building from the cached
source tarball.

### Extraction layout (prebuilt tarball)

Extracted with `--strip-components=1` into a prefix, yields:
```
<prefix>/lib/libFLAC.a
<prefix>/lib/pkgconfig/flac.pc   (relocatable: prefix=${pcfiledir}/../..)
<prefix>/include/FLAC/*.h
```

### `mwadc-ffi-<tree>` (used by harrypm/MISRC-GUI)

Prebuilt **mwadc_ffi.dll**, the Magewell Pro Capture raw-ADC driver
(`third_party/mwadc` in MISRC-GUI, a mirror of
[JonasCz/mwadc](https://github.com/JonasCz/mwadc)), for the MISRC-GUI Windows
jobs, which bundle it inside `MISRC.exe`. `<tree>` is the first 12 characters of
`git rev-parse HEAD:third_party/mwadc`, so every mwadc sync gets its own release.

Built by MISRC-GUI's `.github/workflows/mwadc-cache.yml` (`scripts/build-mwadc-ffi.ps1`:
Rust MSVC toolchain, `+crt-static`, so no VC++ runtime is needed). Run it after an
mwadc sync; until a release exists for the new tree, the Windows jobs build the DLL
with cargo themselves.

Assets:
- `mwadc_ffi-windows-x86_64.dll`, `mwadc_ffi-windows-arm64.dll`
- `*.sha256` — sha256sum sidecar files (the jobs check them).
