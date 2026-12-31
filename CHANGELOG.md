# Changelog

All notable changes to `cab_archive` (`Blood-Libs/cab-archive`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **MS-CAB §3.4 Checksum (`checksum.blood`):**
  - Incremental `Checksum` and one-shot `csum_compute` / `cfdata_checksum` implementing
    official `CSUMCompute` (4×-unrolled little-endian 32-bit XOR + big-endian 1..3-byte tail),
    verified against the MS-CAB specification and `rust-cab` vectors.
- **MS-CAB v1.3 Structures & Zero-Allocation Parsers (`types.blood`):**
  - `CabinetHeader`, `FolderEntry`, `FileEntry`, `DataBlockHeader`, `CompressionType`
    (`None`, `MsZip`, `Quantum`, `Lzx`), `DosDateTime` (full calendar & leap-year validation,
    1980..=2107 clamping, 2-second carry rounding), and zero-allocation iterators (`FolderIter`,
    `FileIter`, `DataBlockIter`).
- **Pure Blood MSZIP / RFC 1951 DEFLATE Codec (`mszip.blood`):**
  - `MsZipDecompressor` supporting `"CK"` signature validation, stored (`BTYPE=0`), fixed
    Huffman (`BTYPE=1`), and dynamic Huffman (`BTYPE=2`) blocks via a 64-bit LSB-first
    bitstream reader, O(1) 2-level 9-bit Huffman lookup tables, persistent 32 KiB cross-block
    sliding window, and anti-zip-bomb guards (`cb_uncomp <= 32768`, bounds & distance checks).
  - `MsZipCompressor` with 4K chained-hash LZ77 matching across the persistent 32 KiB sliding
    window, fixed-Huffman (`BTYPE=1`) output, and automatic RFC 1951 stored-block fallback.
- **Cabinet Reader & Canonical Writer (`reader.blood`, `writer.blood`):**
  - `Cabinet`, sequential-cursor `CabinetReader` (inflating each solid MSZIP `CFDATA` block
    once across consecutive files in the same folder + streaming `fold_file_entry`),
    zero-allocation `None` extraction helpers (`read_none_file_single_block_zero_alloc`,
    `walk_none_cabinet_zero_alloc`), and canonical MS-CAB v1.3 `CabinetWriter`.
- **Test & Verification Suite (`*_tests.blood`):**
  - 36 tests covering `CSUMCompute`, official `rust-cab` binary vectors, dynamic Huffman
    >9-bit sub-tables, explicit cross-block 32 KiB back-references, `@budget(max_heap_allocs: 0)`
    proofs, and `std.Tape` property/fuzz suites (`0` traps, `0` lint findings).
