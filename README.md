<p align="center">
  <a href="https://tedin7.github.io/striscia/">
    <img src="site/headline.png" alt="striscia — Thermal Print &amp; Industrial Barcode Studio" width="838">
  </a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/striscia/actions/workflows/ci.yml"><img src="https://github.com/tedin7/striscia/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/striscia/"><img src="https://bloodpkg.org/badge/tedin7/striscia.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/striscia/"><strong>Live Barcode Studio</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood commercial 1D barcode encoder for **EAN-13**, **EAN-8**, **UPC-A**, **Code 128** (automatic B/C switching), and **GS1-128** (FNC1), with crisp **SVG** output supporting **Bar Width Reduction (`bwr_mm`)** and **8-bit grayscale bitmap** rendering.

<p align="center">
  <a href="https://tedin7.github.io/striscia/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="striscia live demo preview">
    </picture>
  </a>
</p>

Independent project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/striscia@v0.1.1 --name barcode
```

Agent skill:

```sh
npx skills add tedin7/striscia
```

## You need | You write

| You need | You write |
| --- | --- |
| Encode EAN-13 (12 or 13 digits → 95 modules) | `barcode.encode_ean13("800123456789")?` |
| Encode EAN-8 or UPC-A | `barcode.encode_ean8("9638507")?` / `barcode.encode_upca("03600029145")?` |
| Encode Code 128 (auto B/C + `0x1D` FNC1) | `barcode.encode_code128("INV-2026-0042")?` |
| Encode GS1-128 (Start + FNC1 + data) | `barcode.encode_gs1_128("0109501101530003")?` |
| BWR-compensated SVG (`<rect>` run-merged) | `barcode.to_svg(bars, barcode.RenderOptions { bwr_mm: 0.04, ..barcode.RenderOptions.default() })` |
| 1-byte row-major grayscale bitmap | `barcode.to_bitmap(bars, 3, 96, 10)` |

## Capabilities & Grants

- `caps: []` (zero system capabilities, pure computation)
- No FFI, no unsafe code, no external dependencies

## API

### Encoders

```blood
pub fn encode_ean13(digits: str) -> Vec<bool> fails { BarcodeError }    // 12 or 13 digits -> 95 modules
pub fn encode_ean8(digits: str) -> Vec<bool> fails { BarcodeError }     // 7 or 8 digits -> 67 modules
pub fn encode_upca(digits: str) -> Vec<bool> fails { BarcodeError }     // 11 or 12 digits -> 95 modules
pub fn encode_code128(text: str) -> Vec<bool> fails { BarcodeError }    // Code 128B/C + 0x1D FNC1 -> 11*(n+1)+13 modules
pub fn encode_gs1_128(data: str) -> Vec<bool> fails { BarcodeError }    // Start + FNC1 + data (0x1D = FNC1 separator)
pub fn encode_code128_values(text: str, gs1: bool) -> Vec<u8> fails { BarcodeError }
pub fn code128_checksum(symbols: [u8]) -> u8

pub fn ean13_check_digit(digits12: str) -> u8 fails { BarcodeError }
pub fn ean8_check_digit(digits7: str) -> u8 fails { BarcodeError }
pub fn upca_check_digit(digits11: str) -> u8 fails { BarcodeError }
pub fn with_quiet_zones(bars: [bool], left: u32, right: u32) -> Vec<bool>
```

Encoders return raw symbol modules (`true` = dark bar, `false` = light space). Quiet zones are applied by `to_svg` / `to_bitmap` (or `with_quiet_zones`) to avoid doubling.

### Renderers

```blood
pub struct RenderOptions {
    pub module_width_mm: f64   // default: 0.33
    pub height_mm: f64         // default: 22.85
    pub bwr_mm: f64            // default: 0.0 (shrinks each bar run by bwr_mm/2 per edge)
    pub quiet_modules: u32     // default: 10
    pub label: str             // default: "" (XML-escaped centered label below bars)
    pub include_xml_decl: bool // default: false
}

pub fn RenderOptions.default() -> RenderOptions
pub fn to_svg(bars: [bool], opts: RenderOptions) -> str
pub fn to_bitmap(bars: [bool], scale_x: u32, height: u32, quiet_modules: u32) -> (u32, u32, Vec<u8>)
```

- `to_svg` merges contiguous dark modules into single `<rect>` elements so `bwr_mm` compensates ink spread once per physical bar while keeping bar centers locked to the module grid.
- `to_bitmap` returns `(width_px, height_px, pixels)` as 1-byte row-major grayscale (`0` = black bar, `255` = white space / quiet zone).

## WebAssembly (`wasm/`)

The `wasm/` subpackage builds `dist/barcode.wasm` exporting:

```c
int32_t barcode_ean13_svg(const uint8_t *digits_ptr, size_t digits_len,
                          double bwr_mm,
                          uint8_t *out_ptr, size_t out_len);

int32_t barcode_code128_svg(const uint8_t *text_ptr, size_t text_len,
                            double bwr_mm,
                            uint8_t *out_ptr, size_t out_len);
```

- Returns `>= 0`: number of UTF-8 SVG bytes written to `out`.
- Returns `-1`: invalid UTF-8 or barcode input.
- Returns `< -1`: `out` buffer too small; required byte count is `-rc`.
- Allocate input/output buffers with `blood_alloc(n, 16)` and free with `blood_free(p, n)`.

Build:

```sh
blood build barcode_wasm --target wasm32-unknown-unknown --emit cdylib -o dist/barcode.wasm
```

## Limitations

- Code 128 supports Code B (ASCII 32..=127), Code C (digit pairs), and FNC1 (`0x1D` / `encode_gs1_128`). Code 128A control characters (ASCII 0..=31 except `0x1D`) are not encoded.
- No 2D symbologies (QR / DataMatrix / PDF417).
- SVG label placement is a simple centered monospace caption (does not split EAN-13 guard extensions around digits).

## Help build it

Paste this into your coding agent to pick up an open issue:

```text
Clone https://github.com/tedin7/striscia and read JOIN.md, AGENTS.md, and docs/ROADMAP.md.
Check open issues on GitHub, pick a scoped one (e.g. ITF-14, Code 128A, or negative check-digit tests),
keep caps: [] and zero unsafe, verify with blood check && blood test && blood lint, and open a PR.
```

## Development

```sh
blood check --all-errors
blood test --dev
blood lint
blood test --release
```

## License

MIT — see [LICENSE](LICENSE). Built with AI assistance.
