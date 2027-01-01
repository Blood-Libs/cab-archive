# `cab_archive` (`Blood-Libs/cab-archive`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/cab-archive/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/cab-archive/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/cab-archive@v0.1.0 --name cab_archive`
> **Docs & Benchmarks:** [blood-libs.github.io/cab-archive/](https://blood-libs.github.io/cab-archive/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.645 ms | 2.968 ms | **Blood 4.61× faster** |
| WASM32 `Oz` gz | 9.6 KiB | 38.1 KiB | -75% |
| Native ELF / RSS | 168.2 KiB / 1900 KiB | 365.0 KiB / 2416 KiB | -54% ELF |
| LLVM Tests | 36/36 passed (0.85s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) binary codec for **Microsoft Cabinet (`.cab`, MS-CAB v1.3)** archives —
covering `CFHEADER`, `CFFOLDER`, `CFFILE`, `CFDATA`, official `CSUMCompute` 32-bit XOR checksums,
MS-DOS dates/times and attributes, **NONE** (uncompressed) and **MSZIP** (RFC 1951 DEFLATE with
`"CK"` framing and persistent 32 KiB cross-block sliding dictionary) decompression & compression,
sequential-cursor `CabinetReader`, and canonical `CabinetWriter`.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, zero external
  dependencies (`std` only), 100% compatible with native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation header/index/uncompressed path:** `CabinetHeader.parse`, `FolderIter`,
  `FileIter`, `DataBlockIter`, `CSUMCompute`, `read_none_file_single_block_zero_alloc`, and
  `walk_none_cabinet_zero_alloc` run strictly inside `@budget(max_heap_allocs: 0)`.

## Features

- **MS-CAB `CSUMCompute` Checksum (`checksum.blood`):**
  - Bit-exact MS-CAB §3.4 32-bit XOR checksum over little-endian 4-byte words plus big-endian
    1..3-byte tail (`Checksum`, `csum_compute`, `cfdata_checksum`), 4× unrolled (16 B/iter) in
    the fast path.
- **MS-CAB v1.3 Structures & Zero-Alloc Cursors (`types.blood`):**
  - `CabinetHeader` (`"MSCF"` magic, `cbCabinet`, `coffFiles`, version `<= 1.3`, `num_folders`,
    `num_files`, `flags` [`PREV_CABINET`, `NEXT_CABINET`, `RESERVE_PRESENT`], `set_id`,
    `i_cabinet`, optional header/folder/data reserve regions, optional prev/next cabinet & disk
    strings).
  - `CompressionType` (`None = 0`, `MsZip = 1`, `Quantum = 2`, `Lzx = 3`, validated bitfields).
  - `FolderEntry`, `FileEntry` (MS-DOS `DosDateTime` with leap-year validation, clamping, and
    2-second rounding + attributes `RDONLY`, `HIDDEN`, `SYSTEM`, `ARCH`, `EXEC`, `NAME_IS_UTF`),
    and `DataBlockHeader` (`cb_uncomp <= 32768` anti-zip-bomb guard).
  - Zero-allocation `FolderIter`, `FileIter`, `DataBlockIter`, and O(1) `get_folder_zero_alloc`.
- **MSZIP Codec — RFC 1951 DEFLATE with `"CK"` Framing (`mszip.blood`):**
  - `MsZipDecompressor`: validates `"CK"` (`0x43 0x4B`), decodes stored (`BTYPE=0`), fixed
    Huffman (`BTYPE=1`), and dynamic Huffman (`BTYPE=2`) blocks using a 64-bit LSB-first
    bitstream reader and O(1) 2-level Huffman lookup tables (9-bit root + sub-tables up to 15
    bits), retaining a unified 64 KiB window so LZ77 back-references cross `CFDATA` block
    boundaries with zero synthetic replay.
  - `MsZipCompressor`: 4K-bucket chained hash LZ77 matcher over a persistent 32 KiB sliding
    window with fixed-Huffman (`BTYPE=1`) encoding and automatic stored-block (`BTYPE=0`)
    fallback for incompressible data (`<= input.len() + 7`).
- **Sequential-Cursor Reader & Canonical Writer (`reader.blood`, `writer.blood`):**
  - `Cabinet` + `CabinetReader`: caches active folder decompression state so sequential reads
    within a solid-compressed MSZIP folder inflate each `CFDATA` block once; includes streaming
    zero-copy `fold_file_entry` and `@budget(max_heap_allocs: 0)` uncompressed walkers.
  - `CabinetWriter`: builds canonical MS-CAB v1.3 `.cab` archives with multiple `None` and
    `MsZip` folders, multiple files per folder, MS-DOS timestamps/attributes, optional reserve
    regions, and exact `CSUMCompute` block checksums.

## Package Layout

| File | LOC | Purpose |
|---|---:|---|
| `package.blood` | 13 | Package manifest (`caps: []`) |
| `error.blood` | 51 | Zero-alloc `CabError` taxonomy |
| `checksum.blood` | 151 | 4×-unrolled MS-CAB §3.4 `CSUMCompute` (`Checksum`, `cfdata_checksum`) |
| `types.blood` | 769 | MS-CAB v1.3 structures, `DosDateTime`, zero-alloc cursors (`FolderIter`/`FileIter`/`DataBlockIter`) |
| `mszip.blood` | 1,112 | RFC 1951 DEFLATE `"CK"` 2-level O(1) Huffman decompressor + 4K-hash LZ77 compressor |
| `reader.blood` | 538 | `Cabinet`, sequential-cursor `CabinetReader`, zero-alloc `None` walkers |
| `writer.blood` | 494 | Canonical MS-CAB v1.3 `CabinetWriter` (`None` & `MsZip`) |
| `cab_tests.blood` | 823 | 17 unit tests (checksums, DOS datetime, `rust-cab` vectors, errors, writer round-trips) |
| `mszip_tests.blood` | 537 | 13 MSZIP/DEFLATE tests (dynamic >9b subtables, cross-block 32 KiB window, anti-zip-bomb) |
| `property_tests.blood` | 302 | 2 `@budget(max_heap_allocs: 0)` proofs + 4 `std.Tape` property & zero-trap fuzz suites |
| **Total** | **4,790** | **36 tests (100% pass), 0 lint findings** |

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cab` 0.6.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10764261139433134955`), ABBA interleaving, and `5×` liveness gates. Full harness and all 159 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 154-cab-archive Benchmark Workload (Microsoft Cabinet `.cab` MS-CAB v1.3 — `None` + Solid `MsZip` Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.645 ms/call | 2.968 ms/call | **Blood 4.61× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 2416 KiB | -21% |
| **Native ELF binary** (stripped release) | 168.2 KiB | 365.0 KiB | -54% |
| **Release build time** (cold) | 1.8s | 4.9s | 2.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.717 ms/call | 3.783 ms/call | **Blood 5.27× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 29.2 KiB / **12.9 KiB** | 106.1 KiB / 42.3 KiB | -70% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 18.8 KiB / **9.6 KiB** | 87.2 KiB / 38.1 KiB | -75% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (0.85s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.61× faster natively** (`0.645 ms` vs `2.968 ms`) and **Blood is 5.27× faster in WASM32** (-75% `Oz` gz), with `0 unsafe`, `caps: []`, -54% native ELF, and -21% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT License — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
