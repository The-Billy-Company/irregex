---
doc_radar:
  sentinels:
    - file: tools/build_unicode_tables.py
      contains: ['UNICODE_VERSION = "17.0.0"']
    - file: vendor/pcre2/src/pcre2.h
      contains: ['#define PCRE2_MINOR           49']
---

# irregex

irregex is a search engine toolkit written in Zig. It is designed around two goals:

- **Bounded matching, honest acceleration**: Patterns compile through one grammar into a linear-time machine that reads each byte once, with SIMD literal scans, symbolic determinization, and bit-parallel kernels stepping in only where they are provably exact. Indexes may skip files, never invent or omit a match.
- **Parts, not a product**: Every layer — regex automata, SIMD scanners, candidate indexes, freshness tracking, an FM-index, and cold or warm search runtimes — is usable on its own behind a single C ABI (`libirgx` and [`include/irgx.h`](include/irgx.h)). No CLI binary ships here; product faces live in separate packages.

We built irregex because search tools keep re-implementing the same pieces — a matcher, a prefilter, a file walker, a candidate index — and letting them drift apart. Here, one compiled query drives both index pruning and live matching, and one freshness rule keeps days-old indexes right under a tree people are actively editing.

| Folder | Contents |
| --- | --- |
| [`src/`](src/README.md) | The Zig library across four dependency-enforced tiers (`kernel`, `corpus`, `exec`, `surface`) plus `assay` |
| [`include/irgx.h`](include/irgx.h) | Single-header C99/C++17 ABI for `libirgx` (ABI v2) |
| [`bindings/`](bindings/README.md) | Native-feeling [Python](bindings/python/README.md), [Rust](bindings/rust/README.md), and [Go](bindings/go/README.md) bindings shipping prebuilt libraries |
| [`contract/`](contract/README.md) | Authoritative TOML contracts for exported planes, row schemas, and evidence gates |
| [`bench/`](bench/README.md) | Dominance-and-Fit benchmark harnesses, PMU/roofline bounds, and frozen certificates |
| [`research/`](research/README.md) | Theory dossiers separating what we built, prior art, and falsification tests |
| [`quality/`](quality/ratchets/README.md) | Cross-binding parity checks, C/C++ header checks, and five baseline-guarded ratchets |
| [`tools/`](tools/README.md) | Deterministic table builders for pinned Unicode 17.0.0, WHATWG encodings, and row schemas |
| [`vendor/`](vendor/README.md) | Physically vendored PCRE2 10.49 and `libsais` 2.10.4 for offline, hermetic builds |

## Overview

irregex is split into four strict tiers enforced against the real `@import` graph by [`charter.zone`](charter.zone). Nothing below may import anything above, and deep modules like [`src/kernel/regex/`](src/kernel/regex/README.md) and [`src/kernel/query/`](src/kernel/query/README.md) are sealed behind a single entry file so a second grammar can never silently diverge.

```text
surface/  (hosted Zig api, C ABI in ffi/, shared CLI vocabulary)
   │
exec/     (cold/ one-shot pipeline · session/ resident warm engine)
   │
corpus/   (scope/ · read/ · tree/ · fresh/ · index/{trigrams,crest,phantom,content,shelf})
   │
kernel/   (math · codex · scan · regex · anatomy · query · rank · slate)
   └── built over mark · portal · assay · fault · index/frame ──┘
```

At the center sits [`CompiledQuery`](src/kernel/query/README.md): one lowering produces both the sound prefilter an index uses to skip files and the live matcher that verifies bytes. Inside [`kernel/regex/`](src/kernel/regex/README.md), a pattern flows through parsing, a hash-consed analysis DAG, Thompson NFA lowering, and a priced execution ladder that automatically picks the cheapest exact machine:

1. **Zero-width end-of-line** certainty (`\d*$`) — no scan at all.
2. **Literal engine** — rare-byte-pair `memmem` for one needle, Teddy SIMD buckets up to 64 needles, and sparse Aho–Corasick beyond.
3. **Class-run kernel** — SIMD scan for consecutive byte-class runs (`\w+`, `[a-z]{3,}`).
4. **Escape rungs** — cost-auctioned vector/bit-parallel accelerators: SIMD table-shuffle DFAs (`shuffle/`), Parabix bitstream transposition (`parabix/`), and SP-quotient sieves (`sieve/`).
5. **Eager or lazy DFA** — byte-class DFAs (discovered via symbolic minterms for Unicode classes so `\w+X` pays ASCII-scale determinization cost).
6. **Pike VM** — handles multiline, Unicode word boundaries, captures (when the one-pass capture DFA declines), and serves as the in-family reference.

Patterns that require backtracking — lookaround, backreferences, or atomic groups — are never silently emulated. The linear tier declines them explicitly so callers can opt into the vendored PCRE2 10.49 JIT with hard resource caps.

## Highlights

### Matching & scanning

- **[Linear regex engine](src/kernel/regex/README.md)** — One recursive-descent grammar with pinned Unicode 17.0.0 tables (`C+S` simple case folding) and `(?-u)` byte mode. Captures use a determinized one-pass engine when unambiguous and fall back to the Pike VM; spans use a two-jaw forward/backward DFA (`caliper/`).
- **[Symbolic determinization & escape rungs](src/kernel/regex/linear/README.md)** — Determinizes Unicode patterns over scalar-range minterms before transcribing back to a byte DFA, avoiding UTF-8 trie blowup. Optional SIMD shuffle, Parabix, and SP-quotient rungs arm only when calibrated and measured faster than the DFA.
- **[SIMD literal & multi-pattern scanners](src/kernel/scan/README.md)** — Unifies `memmem`, Teddy, and sparse Aho–Corasick behind one `Authority` return (`.exact` decides; `.candidate` only nominates), with per-buffer anchor calibration (`calibrate.zig`) and exact per-pattern attribution across many patterns in one walk ([`slate/`](src/kernel/slate/README.md), `Chorus`, and maximal-munch `Munch`).
- **[Opt-in PCRE2 with linear shadow](src/kernel/regex/pcre2/README.md)** — Vendored PCRE2 10.49 JIT runs with hard match, depth, and JIT-stack caps. `shadow.zig` builds a language-growing linear over-approximation so even lookaround queries can still extract required literals and ride the prefilter.

### Corpus, indexes & runtimes

- **[Trigrams & the Crest sieve](src/corpus/index/README.md)** — Persisted trigram indexes (plus a sliver tier for 1–2 byte needles and incremental codicil appends) prune files that lack required substrings. For literal-free patterns like `[0-9a-f]{12}`, the **Crest sieve** ([`research/crest/`](research/crest/README.md)) indexes each document's longest run per character class and prunes any file that never reaches the pattern's forced run length.
- **[Freshness & index authority](src/corpus/fresh/README.md)** — Every persisted artifact stamps a dual-clock build anchor *before* reading the corpus; any file whose `mtime` or `ctime` reaches that anchor is re-verified live. A missing, stale, or corrupt index always degrades to slower, byte-identical answers.
- **[Codex FM-index](src/kernel/codex/README.md)** — Pure-compute self-index built over `libsais`, Burrows–Wheeler transform, Huffman wavelet trees, and RRR compressed bitvectors for `count`, `locate`, and `restore` without keeping raw text, wrapped into multi-document shelves (`corpus/index/shelf/`).
- **[Cold & warm runtimes](src/exec/README.md)** — `exec/cold/` provides a ripgrep-parity one-shot pipeline (serial, work-stealing swarm, and RRF definition-first ranking); `exec/session/` holds corpus bytes and indexes resident across queries while re-deriving its file set from the same walk and failing open to cold on any doubt.

### Verification & measurement

- **[Independent oracle & ratchets](src/kernel/regex/oracle/README.md)** — An independent AST memoizing backtracker sharing only `syntax/` catches lowering bugs that in-family DFA-vs-Pike fuzzing cannot see, paired with brute-force prefilter soundness checks, `rg`/`grep -oP` differentials, and five baseline-guarded code ratchets in [`quality/ratchets/`](quality/ratchets/README.md).
- **[Dominance-and-Fit benchmarks](bench/README.md)** — Measures kernels against `llvm-mca` port bounds, hardware PMU cycles, memory roofline, and the information-theoretic candidate-byte floor, publishing losses alongside wins and refusing to report numbers on uncalibrated builds.

## Getting Started

Prebuilt bindings ship the native library with no Zig toolchain required:

- **Python**: `pip install irregex` (3.12+), then `import irgx` ([docs](bindings/python/README.md))
- **Rust**: `cargo add irgx`, then `use irgx::Regex;` ([docs](bindings/rust/README.md))
- **Go**: `go get github.com/The-Billy-Company/irregex/bindings/go/v2` ([docs](bindings/go/README.md))
- **Zig**: add `irregex` to `build.zig.zon` and `@import("irregex")` ([`src/root.zig`](src/root.zig))
- **C / C++ / FFI**: run `zig build` and link `libirgx` with [`include/irgx.h`](include/irgx.h)

```zig
const irregex = @import("irregex");

var pat = try irregex.Pattern.compile(gpa, "\\bacme[A-Za-z_]*");
defer pat.deinit();

if (try pat.find(line)) |span| {
    // span.start .. span.end
}
```

From C, patterns outside the linear grammar return `IRGX_STALE` so you can opt into PCRE2 explicitly without treating it as a hard error:

```c
#include "irgx.h"

irgx_regex *re = NULL;
int32_t rc = irgx_compile(pat, pat_len, 0, &re);
if (rc == IRGX_STALE)
  rc = irgx_compile(pat, pat_len, IRGX_PCRE, &re);
if (rc != IRGX_OK) {
  irgx_fault f = { .struct_size = sizeof f };
  irgx_last_fault(&f);
  return rc;
}
int32_t hit = irgx_is_match(re, text, text_len); /* IRGX_MATCH or IRGX_OK */
irgx_free(re);
```

## Build & Test

Requires Zig 0.16.0 (pinned in [`.mise.toml`](.mise.toml)) and no network access — PCRE2 10.49, `libsais` 2.10.4, Unicode 17.0.0, and WHATWG encoding tables are vendored in the tree.

```sh
zig build                                    # build libirgx + install include/irgx.h
zig build check                              # type-check everything without running tests
zig build test                               # full sharded suite (ReleaseSafe, via brigade)
zig build test-quick                         # full suite minus declared long-running tests
zig build header                             # verify include/irgx.h parses clean as C99 and C++17
```

Narrow test runs with `-Dtest-filter=<substring>` or run in one process with `-Dtest-shards=1`. Build and run benchmark harnesses with:

```sh
zig build lab                                # install all benchmark binaries → zig-out/bin
zig build -Doptimize=ReleaseFast crest       # run the Crest sieve harness
zig build -Doptimize=ReleaseFast portbound   # run the µarch port-bound harness
```

## Contracts & Guarantees

- **Indexes accelerate, never answer**: Every pruning structure (trigram candidate sets, Crest swells, `.candidate` literal covers) may only over-approximate. Caseless queries decline literal prefilters when folding would risk a false negative.
- **Refusals are statuses, not crashes**: Every entry point returns a typed status instead of aborting. Declinatures (`IRGX_STALE`, `Error::NeedsPcre`, `UnsupportedPattern`, `ErrNeedsPCRE`, `api.Answer.declined`) leave the output handle untouched and the fault slot silent; hard faults populate a per-thread, `struct_size`-guarded `irgx_fault` record with the exact offset space (`IRGX_AT_FILE` vs. `IRGX_AT_PATTERN`).
- **Explicit thread affinity**: Compilation is pure, while compiled handles and scratch buffers (`Regex.Sim`, `CompiledQuery.Scratch`, `PatternSet.Scratch`) are single-threaded. The hosted `api.Engine` is the shareable exception, with thread-safe `CancelToken` cancellation.
- **Three version axes**: `irgx_abi_version()` (currently `2`), `irgx_version()` (engine semver), and `irgx_pcre2_version()` (`10.49`) are queried independently. Gate compatibility on the ABI integer, not struct size.
- **Hard ceilings decline cleanly**: Parser repetition (`1000`), determinizer states/visits (`4096` / `750_000`), symbolic minterms (`512`), alternation covers (`64`), and one-pass captures (`2048` states / `16384` transitions) all fall through to a slower exact tier rather than weakening answers. PCRE2 enforces a 10M match limit, 10k depth limit, and 10 MiB JIT stack.

## Ideas & Prior Art

irregex builds on decades of automata, string-matching, and indexing research. We owe the most to:

- **Automata & regex engines**: Ken Thompson's 1968 NFA construction; Russ Cox's linear-time DFA/Pike packaging, one-pass captures, and `codesearch` trigram indexing (RE2); Rust's `regex` / `regex-automata` syntax-scan-meta split and `memchr`'s rare-byte-pair (`packedpair`) prefilter; and Andrew Gallant's `ripgrep` CLI conventions and mined integration-test oracle.
- **Symbolic, SIMD & bit-parallel matching**: Veanes et al. (2010) symbolic automata and RE# (2024) minterm/derivative alphabets; Intel Hyperscan's Teddy vector bucket scan and Geoff Langdale's Sheng shuffle DFA; Cameron et al.'s Parabix / icGrep bitstream transposition (PACT 2014); Hartmanis & Stearns's SP-closed DFA quotients (1966); Aho–Corasick (1975); and Sunday's Optimal Mismatch alongside Zoekt's selective n-gram heuristics.
- **Indexing & succinct data structures**: Ferragina & Manzini's FM-index, Ilya Grebnov's `libsais` (SA-IS), Raman–Raman–Rao (RRR) bitvectors, and Huffman-shaped wavelet trees; `pg_trgm`, Zoekt, and GitHub Blackbird for n-gram presence indexing, which our Crest class-run sieve complements on literal-free patterns.
- **Vendored & pinned upstreams**: PCRE2 10.49 (University of Cambridge / Zoltan Herczeg), `libsais` 2.10.4, Unicode Character Database 17.0.0, and the WHATWG Encoding Standard tables.

See [`NOTICE`](NOTICE) and the `PRIOR_ART.md` dossiers under [`research/`](research/README.md) for full provenance and third-party attributions.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). Vendored components and pinned upstream data keep their own licenses; see [`NOTICE`](NOTICE).
