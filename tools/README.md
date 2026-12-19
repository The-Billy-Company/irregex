---
doc_radar:
  sentinels:
    - file: tools/archives.py
      contains: ['target.zig, target.cpu', 'version not in parity["stamped"](blob)', 'destination.write_bytes(blob)']
    - file: bindings/python/scripts/build_wheels.py
      contains: ['destination = args.native_archives.resolve() / target.name / archive.name']
---

# Tools

Deterministic table generators, empirical measurements, parity gates, and release helpers for `irregex`. Regenerating tables or refreshing artifacts is always an explicit, reviewed step — never edit `*.gen.zig` or `*.gen.*` files by hand.

## Table generators

All four are hermetic (stdlib-only, reading vendored inputs) and expose a `--check` drift gate:

| Script | Input | Output |
| --- | --- | --- |
| [`build_unicode_tables.py`](build_unicode_tables.py) | [`ucd/`](ucd/README.md) (pinned Unicode 17.0.0) | `src/kernel/regex/unicode/tables.gen.zig` (Perl classes, `C+S` case folds, `\p{…}`) |
| [`build_unicode_names.py`](build_unicode_names.py) | [`ucd/`](ucd/README.md) (pinned Unicode 17.0.0) | `src/kernel/regex/unicode/names.gen.zig` (front-coded `\N{NAME}` table) |
| [`build_encoding_tables.py`](build_encoding_tables.py) | [`whatwg/`](whatwg/README.md) | `src/corpus/read/encoding_tables.gen.zig` |
| [`build_schema_tables.py`](build_schema_tables.py) | [`../contract/analytic.toml`](../contract/analytic.toml) | `src/surface/ffi/schema.gen.zig` + Go/Python/Rust generated tables |

```sh
python3 tools/build_unicode_tables.py --check
python3 tools/build_unicode_names.py --check
python3 tools/build_encoding_tables.py --check
python3 tools/build_schema_tables.py --check
```

Drop `--check` to regenerate.

## Empirical measurement

- **[`build_rarity_table.py`](build_rarity_table.py)** — Scans a real source tree to produce the byte-density table pasted into `src/kernel/scan/rarity.zig`. Because its contract is *ordering* (not saturation), run it and review the diff manually:

```sh
python3 tools/build_rarity_table.py --report   # census diagnostics only
python3 tools/build_rarity_table.py            # zig-fmt canonical declaration
```

## Parity & discipline gates

- **[`version_parity.py`](version_parity.py)** — Verifies every `x-release-please-version` mirror agrees with `build.zig.zon`'s `.version` and is registered in `release-please-config.json`.
- **[`mint_artifacts.py`](mint_artifacts.py)** — Checks and re-mints committed artifacts whose version is baked into bytes rather than a text line (vendored engine archives from `contract/bindings.toml`, oracle corpora, and lockfiles).
- **[`sync_contract.py`](sync_contract.py)** — Syncs and checks the vendored copy of `contract/kinship.toml` from the private kinship sibling repo (the `--check` gate runs from the kinship repo's CI).
- **[`registry_readme.py`](registry_readme.py)** — Verifies every relative link in `README.md` resolves on disk, and rewrites relative links to absolute GitHub URLs for PyPI (at wheel-build time via `bindings/python/hatch_readme.py`) and crates.io (minting the gitignored `bindings/rust/PROJECT_README.md` immediately before `cargo package`).
- **[`copyright/`](copyright/README.md)** — Checks and adds Billy Company copyright headers across tracked source files.

```sh
python3 tools/version_parity.py                # CI `version` job
python3 tools/mint_artifacts.py --check        # check stamped archives/corpora/lockfiles
python3 tools/sync_contract.py --check         # verify vendored kinship.toml
python3 tools/registry_readme.py --check       # verify README relative links
python3 tools/copyright/check.py               # verify copyright headers
```

## Release & archive helpers

- **[`archives.py`](archives.py)** — Lets the Go and Rust vendoring scripts reuse a downloaded release export by resolving the wheel producer's target/CPU matrix, checking the stamped version via `version_parity`, and copying bytes into private staging while leaving the producer artifact intact.
- **[`archive_diagnostic.py`](archive_diagnostic.py)** — Windows ARM64 diagnostic comparing committed vs. freshly built archives under both compiler strip postures.
- **[`recover_crate.py`](recover_crate.py)** — Preserves a verified Cargo tar stream while re-encoding only its gzip stream for crates.io publication.

## When to edit

- Bumping the pinned Unicode 17.0.0 or WHATWG tables (update provenance/hashes in `ucd/` or `whatwg/`, then regenerate).
- Extending encodings to maintain `encoding_rs` / `rg -E` parity.
- Re-measuring byte density after a major corpus shift (review `src/kernel/scan/rarity.zig` first so ordering stays sound).
