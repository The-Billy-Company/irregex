# Contracts

Authoritative TOML contracts for `irregex`'s engine vocabulary, row schemas, public exports, cross-binding parity, and published evidence. Freezing these in one place keeps the Zig library, its Go/Python/Rust bindings, and sibling product faces from quietly drifting apart.

| File | What it freezes |
| --- | --- |
| [`engine.toml`](engine.toml) | `SearchRequest` options, `Match` kinds, process exit codes, C-ABI status/fault/decline codes, and version axes (`abi_version`, `engine_version`, `protocol_version`) |
| [`analytic.toml`](analytic.toml) | Self-describing analytic row schemas (`[row_enums]`, `[row_schemas]`), op codes, parameter families, and producer routing |
| [`exports.toml`](exports.toml) | Every symbol [`src/root.zig`](../src/root.zig) may export, tiered as `stable`, `provisional`, or `internal`, with a required `why` per row |
| [`bindings.toml`](bindings.toml) | Horizontal C-ABI coverage across Python, Rust, and Go (every exported symbol bound or explicitly waived) plus vendored archive freshness |
| [`kinship.toml`](kinship.toml) | Vendored copy of the sibling kinship package's compression-as-search vocabulary (`copies`, `twins`, `shapes`, grades, verbs) — do not edit here |
| [`performance_evidence.toml`](performance_evidence.toml) | Operational-envelope benchmark regimes, corpora, provenance, and `[[claim]]` bindings (distinct from the Dominance-and-Fit certificate) |
| [`crest_evidence.toml`](crest_evidence.toml) | Frozen proof inputs, profiles (`q1-b8` vs `q4-b8`), and package shape for the Crest sieve production proof |

## Import topology

[`../charter.zone`](../charter.zone) is the companion architectural contract at the repository root. It enforces the one-way dependency tiers and deep-module seals over `src/` via [`zoning`](https://github.com/The-Billy-Company/zoning) (`src/README.md` is its prose half).

## Gates & codegen

Nothing in `analytic.toml` is mirrored by hand: `tools/build_schema_tables.py` generates `src/surface/ffi/schema.gen.zig` and each binding's schema table, with a schema digest checked at load time.

```sh
python3 quality/surface/check.py                                  # check src/root.zig against exports.toml
python3 tools/build_schema_tables.py --check                      # check generated schema tables against analytic.toml
uv run --no-project --with zoning==1.3.1 zoning verify --complete # check src/ imports against charter.zone
```

## When to edit

- **New matcher or request option**: Add it to [`engine.toml`](engine.toml) first, then update the Zig `flag_catalog` ([`src/exec/cold/argv/args.zig`](../src/exec/cold/argv/args.zig)) and bindings in the same change. Treat widening `[request_options]` like an ABI change.
- **New public Zig export**: Add its tiered row and `why` to [`exports.toml`](exports.toml) in the same change that exports it from [`src/root.zig`](../src/root.zig).
- **Kinship vocabulary**: Edit in the sibling kinship repo and refresh here with `python3 tools/sync_contract.py`.
