# Roadmap — `blood-barcode`

> Pure-Blood EAN-13, EAN-8, UPC-A, Code 128 (auto B/C), and GS1-128 encoder with BWR-aware SVG and grayscale bitmap renderers (plus WebAssembly cdylib).

## What It Does Today

- Zero-capability (`caps: []`), zero-`unsafe` 1D barcode encoder covering EAN-13, EAN-8, UPC-A, Code 128B/C, and GS1-128.
- Merged dark-bar SVG `<rect>` elements so `bwr_mm` compensates ink spread accurately once per bar.
- 8-bit grayscale bitmap renderer and standalone `barcode.wasm` `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, zero external deps; optional barcode_wasm cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `ean.blood` | `encode_ean13`, `encode_ean8`, `encode_upca` and check-digit calculators. |
| `code128.blood` | `encode_code128`, `encode_gs1_128`, `encode_code128_values`, `code128_checksum` with automatic B/C switching and FNC1 (`0x1D`). |
| `render.blood` | `RenderOptions`, `with_quiet_zones`, merged-run `to_svg` with Bar Width Reduction (`bwr_mm`), and `to_bitmap` 8-bit grayscale renderer. |
| `lib.blood` | Public package exports. |
| `wasm/lib.blood` | Standalone `wasm32-unknown-unknown` exports (`barcode_ean13_svg`, `barcode_code128_svg`). |

## How We're Expanding It

### Code 128A & Additional 1D Symbologies

- Add Code 128A control character support (ASCII `0..=31`, e.g., CR/LF/TAB in industrial labels).
- Explore ITF-14 (Interleaved 2 of 5) and Code 39 for logistics/warehouse labels.

### Retail-Grade SVG Guard Bars & Labels

- Add optional human-readable EAN-13/EAN-8/UPC-A digit grouping around extended guard bars in `to_svg`.

### WASM Surface Parity

- Expose `barcode_gs1_128_svg` and `barcode_ean8_svg` / `barcode_upca_svg` in `wasm/lib.blood` alongside existing exports.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-barcode/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-barcode/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
