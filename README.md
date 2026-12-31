# `cab_archive` (`Blood-Libs/cab-archive`)

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/cab-archive@v0.1.0 --name cab_archive` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

MIT License — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
