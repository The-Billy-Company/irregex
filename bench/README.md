# Bench

Benchmark harnesses, hardware-bound audits, and Dominance-and-Fit certificates for `irregex`. No engine code lives here — everything under `bench/` links [`src/`](../src/README.md) from the outside.

Each package in the ecosystem certifies what it builds. Because `irregex` is a library with no CLI binary, its benchmarks measure what can be proven by linking the engine directly: distance from microarchitectural port limits, memory bandwidth, the information-theoretic candidate-byte floor, and per-mechanism production proofs. End-to-end CLI races and product-face layers live in the exact-search and kinship sibling repositories.

| Folder | Contents |
| --- | --- |
| [`apparatus/`](apparatus/README.md) | Shared Zig instruments (`probes`, `pmu`, `stats`), PMU privilege helpers, and the vendored shell/Python floor shared across all sibling repos |
| [`bounds/`](bounds/README.md) | Physical and information-theoretic limits: [`port/`](bounds/port/README.md) (`llvm-mca` + on-machine cycles), [`roofline/`](bounds/roofline/README.md) (memory ceiling), and [`lowerbound/`](bounds/lowerbound/README.md) (candidate-byte floor) |
| [`rungs/`](rungs/README.md) | Per-mechanism production proofs: [`crest/`](rungs/crest/README.md), [`sieve/`](rungs/sieve/README.md), [`shuffle/`](rungs/shuffle/README.md), [`parabix/`](rungs/parabix/README.md), [`sliver/`](rungs/sliver/README.md), [`automata/`](rungs/automata/README.md), [`patternid/`](rungs/patternid/README.md), [`lowering/`](rungs/lowering/README.md), [`sweep/`](rungs/sweep/README.md), [`price/`](rungs/price/README.md), [`census/`](rungs/census/bench.zig), and [`partition/`](rungs/partition/README.md) |
| `certificate/` | This package's Dominance-and-Fit bundle: `mint/` runner, `report/` splicers, `guard/` checks, `ledger/` history, and frozen published receipts in `artifact/` |

## Running lanes

Every lane has its own `zig build` step, and `zig build lab` installs all 16 measurement binaries (5 certificate layers and 11 production rungs) into `zig-out/bin`:

```sh
zig build lab                                    # install all 16 → zig-out/bin
zig build -Doptimize=ReleaseFast crest           # one production rung
zig build -Doptimize=ReleaseFast roofline        # one certificate layer
zig build -Doptimize=ReleaseFast portbound       # Layer B′ with real cycles
```

Each step runs with cwd at the repository root, so path arguments are repo-relative.

- **Build modes matter**: Certificate layers honor `-Doptimize` because cycles/byte and bandwidth numbers are claims about *this* build; always pass `-Doptimize=ReleaseFast` (`bounds/roofline/` refuses to run unoptimized rather than publish meaningless numbers). Production rungs default to `-Dlab-optimize=ReleaseFast` so every accelerator races the shipped ladder under the same optimization posture.
- **Competitor boundary**: End-to-end CLI races, rival rosters, and product-level fairness rules live in the exact-search face's `bench/dominance/README.md`. The shared timing and corpus-scoping floor lives in [`apparatus/field.sh`](apparatus/README.md).

## Dominance-and-Fit Certificate (Layers A–L)

Raw timings report means and ratios; the certificate turns them into checkable claims with 95% bootstrap confidence intervals and Mann–Whitney tests against named rivals. Twelve layers span the three sibling packages, each minted over its own corpus with its own ledger:

| Layer | What it proves | Owner |
| --- | --- | --- |
| **A** | Empirical dominance over ripgrep on registered workloads | Exact-search face |
| **B / B′** | Static (`llvm-mca`) and on-machine measured microarchitectural port bounds | `irregex` |
| **C** | Memory bandwidth ceiling and the fraction reached by scanning | `irregex` |
| **D** | Information-theoretic candidate-byte floor for trigram filtering | `irregex` |
| **E** | Crest sieve: fail-closed pruning on literal-free class repetitions | `irregex` |
| **F** | Codex FM-index: compression below order-0 entropy with byte-exact decode | Kinship face |
| **G** | Retrieval contract: boundary, recall@1, and anti-redundant packing | Kinship face |
| **H** | Portability matrix graded by executed targets | Exact-search face |
| **I** | Scanner mode (no index) on ripgrep's home turf | Exact-search face |
| **J** | Sub-trigram and positional index tiers at scale, including declined tiers | `irregex` |
| **K** | Multi-pattern simultaneous matching against Hyperscan/Vectorscan | Kinship face |
| **L** | Index selectivity head-to-head against `csearch` | `irregex` |

This package mints Layers **B, B′, C, D, E, J, and L** via `bench/certificate/mint/mint.sh` and publishes frozen receipts to `bench/certificate/artifact/` (history in `bench/certificate/ledger/LEDGER.md`):

```sh
# Full mint of Layers B/B′/C/D/E/J/L (wall-clock only for B′, no sudo):
bash bench/certificate/mint/mint.sh

# Include Layer B′ measured cycles/byte (see apparatus/privilege/README.md):
CERT_SUDO=1 bash bench/certificate/mint/mint.sh

# Mint and publish frozen receipts:
CERT_PUBLISH_DIR=bench/certificate/artifact CERT_SUDO=1 \
  bash bench/certificate/mint/mint.sh
```

### Mint rules

- **Clean tree**: Run publishable mints from a clean checkout or isolated worktree. `CERT_ALLOW_DIRTY=1` allows local exploratory runs only.
- **Corpus selection**: `CERT_CORPUS_ID` picks a declared corpus from `bench/certificate/corpus.toml` (default `ecosystem-v1`, needed so every Layer J/L probe class discriminates); `GIST_CORPUS_ROOT` points at an existing tree on disk.
- **Loud degradation, never fabrication**: `CERT_SUDO=auto` (default) uses passwordless `sudo -n` if configured, `CERT_SUDO=1` prompts once, and `CERT_SUDO=0` skips escalation. Missing `llvm-mca` or `sudo` records a documented skip or cross-check label in the artifact — never a fabricated Apple Silicon model or a wall-clock-derived cycle estimate (see [`bounds/port/README.md`](bounds/port/README.md)).
