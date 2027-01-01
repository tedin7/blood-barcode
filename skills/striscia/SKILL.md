---
name: striscia
description: Pure-Blood commercial 1D barcode encoder (EAN-13, EAN-8, UPC-A, Code 128 auto B/C, GS1-128) with Bar Width Reduction (bwr_mm) SVG output, 8-bit grayscale bitmap rendering, and barcode.wasm cdylib. Use when generating retail/shipping barcodes in Blood with caps: [] or integrating barcode_ean13_svg / barcode_code128_svg in WebAssembly.
---

# striscia (`barcode`)

Zero-capability (`caps: []`), zero-`unsafe`, zero-FFI 1D barcode library for Blood (verified on Blood 0.0.28).

## Install

```sh
blood pkg add github:tedin7/striscia@v0.1.1 --name barcode
```

Inspect live signatures with:

```sh
blood map --sig
```

## Core API (`namespace barcode`)

| Task | Call |
| --- | --- |
| Encode EAN-13 (12 or 13 digits -> 95 modules) | `barcode.encode_ean13(digits)?` |
| Encode EAN-8 (7 or 8 digits -> 67 modules) | `barcode.encode_ean8(digits)?` |
| Encode UPC-A (11 or 12 digits -> 95 modules) | `barcode.encode_upca(digits)?` |
| Encode Code 128 (auto B/C + `0x1D` FNC1) | `barcode.encode_code128(text)?` |
| Encode GS1-128 (Start + FNC1 + data) | `barcode.encode_gs1_128(data)?` |
| Check digits | `ean13_check_digit(d12)?`, `ean8_check_digit(d7)?`, `upca_check_digit(d11)?` |
| Render BWR-compensated SVG | `barcode.to_svg(bars, barcode.RenderOptions { bwr_mm: 0.04, .. })` |
| Render 8-bit grayscale raster | `barcode.to_bitmap(bars, scale_x, height, quiet_modules)` |
| Add quiet zones manually | `barcode.with_quiet_zones(bars, left, right)` |

### Important Rules

- Encoders return **raw symbol modules** (`true` = dark bar, `false` = light space) without quiet zones. `to_svg` and `to_bitmap` apply `quiet_modules` automatically so do not double-pad.
- `to_svg` merges contiguous dark modules into single `<rect>` elements so `bwr_mm` compensates ink spread once per physical bar (`bwr_mm / 2` per edge) with bar centers locked to the module grid.
- Error type: `BarcodeError` (`EmptyInput`, `InvalidLength`, `InvalidDigit`, `InvalidCheckDigit`, `UnsupportedChar`).

## WebAssembly (`wasm/`)

Exports `barcode_ean13_svg(digits_ptr, digits_len, bwr_mm, out_ptr, out_len)` and `barcode_code128_svg(text_ptr, text_len, bwr_mm, out_ptr, out_len)` returning UTF-8 byte count (`>= 0`) or negative error code.

## Verify Changes

```sh
blood check --all-errors
blood test
blood lint
```
