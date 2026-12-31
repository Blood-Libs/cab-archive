# NOTICE

`cab_archive` (`Blood-Libs/cab-archive`) is an independent, clean-room pure Blood
implementation of the Microsoft Cabinet (`.cab`) archive format (MS-CAB v1.3) and
MSZIP (RFC 1951 DEFLATE with `"CK"` block framing and cross-block 32 KiB sliding
dictionary).

## Upstream Reference Studied

- **Project:** `rust-cab` (`mdsteele/rust-cab`)
- **Repository:** <https://github.com/mdsteele/rust-cab>
- **Repository HEAD SHA studied:** `7664ee33acd4d0d07d830e1407a228e4967e887f` (2026-12-31)
- **Rust crate studied & benchmarked:** `cab` `0.6.0` (crates.io, VCS SHA `1675e33776a38c3706b5b4679a178a16382295d9`, 8.6M+ downloads)
- **Original Author:** Matthew D. Steele (`mdsteele@alum.mit.edu`)
- **Original License:** MIT License

## Standards & Specifications Implemented

- **Microsoft Cabinet File Format Specification (MS-CAB v1.3):** `CFHEADER`,
  `CFFOLDER`, `CFFILE`, `CFDATA`, `CSUMCompute` 32-bit XOR data block checksum,
  MS-DOS file attributes and packed timestamps, and `NONE` / `MSZIP` folder codecs.
- **MS-MCI (Microsoft CAB MSZIP Compression Format) & RFC 1951 (DEFLATE Compressed
  Data Format Specification v1.3):** `"CK"` (`0x43 0x4B`) block signature, stored
  (`BTYPE=0`), fixed Huffman (`BTYPE=1`), and dynamic Huffman (`BTYPE=2`) blocks,
  with 32 KiB sliding window preserved across consecutive `CFDATA` blocks in the
  same `CFFOLDER`.

This repository contains no code copied verbatim from `rust-cab`; all Blood source
files are original implementations written to conform byte-for-byte with MS-CAB v1.3
and RFC 1951 and are licensed under the MIT License (see `LICENSE`).
