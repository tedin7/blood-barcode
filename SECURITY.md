# Security Policy

`striscia` (`barcode`) is a pure-Blood, zero-capability (`caps: []`), zero-`unsafe`, zero-FFI 1D barcode encoding and rendering library.

## Scope & Guarantees

- **No system capabilities:** `package.blood` declares `caps: []` — no filesystem, network, clock, random, or process access.
- **Input validation:** All encoders validate input lengths, numeric/ASCII ranges, and check digits before emitting modules.
- **XML escaping:** `to_svg` escapes label text before embedding in SVG output.
- **WebAssembly isolation:** All FFI exports are isolated inside the separate `wasm/` package (`barcode_wasm`).

## Reporting a Vulnerability

Please report security issues privately through GitHub Security Advisories at:
https://github.com/tedin7/striscia/security/advisories/new

Include a minimal reproducing input, expected vs. actual behavior, and Blood compiler version.
