# Contributing to `blood-barcode`

Thanks for contributing to `blood-barcode`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `ean.blood` | `encode_ean13`, `encode_ean8`, `encode_upca` and check-digit calculators. |
| `code128.blood` | `encode_code128`, `encode_gs1_128`, `encode_code128_values`, `code128_checksum` with automatic B/C switching and FNC1 (`0x1D`). |
| `render.blood` | `RenderOptions`, `with_quiet_zones`, merged-run `to_svg` with Bar Width Reduction (`bwr_mm`), and `to_bitmap` 8-bit grayscale renderer. |
| `lib.blood` | Public package exports. |
| `wasm/lib.blood` | Standalone `wasm32-unknown-unknown` exports (`barcode_ean13_svg`, `barcode_code128_svg`). |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI, zero external deps; optional barcode_wasm cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
