# tb375fc-loader

Build the **pre-UEFI** `mtkloader` for the Lenovo TB375FC (MT6897) in GitHub Actions.

This is the coherent, publicly reproducible loader snapshot:

- base: `oosexgang/xnu-kernel-mtk-helio` @ `fa0e15fe6a991a0ec28157a934103c65b8f86038`
- patches: `patches/*.patch` (the 11 `mt6897` patches from
  `otti83/hackiOS-TB375FC-pub/src/loader-xnu-kernel-mtk-helio/patches/mt6897`)
- board: `devices/tb375fc/board.toml` (the local board file preserved in
  `otti83/hackiOS-TB375FC-pub/notes/pstore-analysis/board.toml`)

Output: `build/loader/mtkloader.bin` (+ `.elf`, + the generated
`hakios_platform.h`), uploaded as the `tb375fc-mtkloader` artifact.

## Scope

This builds the loader that boots XNU directly (the pre-UEFI path). The
`mt6897-uefi` patch series in the public snapshot does not apply cleanly
(`0013` fails against the public `0012`; the author's final branch was not
pushed), so the UEFI/DarwinBoot loader is not part of this workflow yet.

## Cache

`actions/cache` keeps the prepared `base` tree (clone + patches + board +
previous build) under a key derived from `patches/**` and `devices/**`.
