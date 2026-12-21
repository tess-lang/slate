# `slate` — Portable Immediate-Mode UI Framework for Tess

Standalone freestanding (`base/`-only) immediate-mode UI framework, Unicode layout engine, OpenType complex script shaper, and pure-Tess font rasterizer.

See [docs/slate/design.md](../docs/slate/design.md) for the full architectural specification.

## Verification Commands

```sh
# Regenerate Unicode 18.0.0 binary trie tables (cached under .tess-cache/ucd/18.0.0/)
tess build ucd-gen

# Run freestanding unit tests on native and wasm32
tess build test-native
tess build test-wasm

# Run official Unicode 18.0.0 Bidi & LineBreak conformance suites
tess build test-conformance

# Run libharfbuzz.so.0 differential shaping oracle across installed Noto/DejaVu fonts
tess build test-hb-oracle

# Run full verification gate
tess build
```
