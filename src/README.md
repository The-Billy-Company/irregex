# Source layout

The prose companion to [`../charter.zone`](../charter.zone). `src/` is the Zig library that `libirgx` ([`../include/irgx.h`](../include/irgx.h)) and the sibling product faces stand on, arranged in five strict layers where imports only point downward.

**One-sentence summary**: the kernel answers, the corpus supplies, exec executes, the surface speaks, and the floor instruments.

```text
surface/  (cli/ · api.zig · ffi/)
   │
exec/     (cold/ one-shot pipeline · session/ resident warm core)
   │
corpus/   (scope/ · read/ · tree/ · fresh/ · index/)
   │
kernel/   (math · codex · scan · regex · anatomy · query · rank · slate)
   │
floor     (mark.zig · portal.zig · assay/ · fault.zig · corpus/index/frame/)
```

| Layer | Contents |
| --- | --- |
| **Floor** | Shared vocabulary (`mark.zig`), OS seam (`portal.zig`), std-only instrumentation ([`assay/`](assay/README.md)), error taxonomy (`fault.zig`), and wire framing ([`corpus/index/frame/`](corpus/index/frame/README.md)) |
| [`kernel/`](kernel/README.md) | Pure compute — no argv, file walks, or stdout. Eight ordered tiers: `math` → `codex` → `scan` → `regex` → `anatomy` → `query` → `rank` → `slate` |
| [`corpus/`](corpus/README.md) | Byte eligibility and persisted shadows: `scope/` (charter, ignore, filter), `read/` (encodings, inode), `tree/` (walk, stdout drain), `fresh/` (dual-clock anchor, journal, sweep), and `index/` (trigrams, postings, crest, content, phantom, shelf) |
| [`exec/`](exec/README.md) | Two runtimes: `cold/` (one-shot argv → engine → emit) and `session/` (warm resident core; the daemon transport lives in the face repo) |
| [`surface/`](surface/README.md) | Shared CLI vocabulary (`cli/`), hosted Zig API (`api.zig`), and the `libirgx` C-ABI plane (`ffi/`) |

[`root.zig`](root.zig) is the module facade that re-exports the library's public surface (governed by [`../contract/exports.toml`](../contract/exports.toml)) and aggregates the test suite.

## Anatomy of a query

1. **Parse intent** (`exec/cold/argv/`): One flag catalog drives both argv parsing and `--schema`; unsupported flags fail loud with exit 2.
2. **Compile once** (`kernel/query/query.zig`): Lowers the pattern into an immutable `CompiledQuery` producing both the live matcher and the sound prefilter. Compilation is fail-closed (`error.Unsupported` / `error.OutOfMemory`), never fatal.
3. **Walk eligible files** (`corpus/tree/haystack.zig` + `exec/cold/`): One walk skeleton with deliberate ripgrep ignore parity.
4. **Skip reads, never answers** (`corpus/index/trigrams/` + `math.crest`): Fresh indexes prune files before `open(2)`, but an index is strictly an accelerator — never an authority over live bytes.
5. **Match** (`kernel/regex/` + `kernel/scan/`): Runs the cheapest exact rung on the ladder.
6. **Emit** (`exec/cold/emit/`): ripgrep-shaped stdout and stderr diagnostics.

Warm queries via `exec/session/` short-circuit steps 3–4 by holding corpus bytes and indexes resident in memory, falling back to the cold path on any doubt.

## Floor details

- **`portal.zig` & CPU width**: All parallel stages size shards via `portal.cpuCount()` instead of `std.Thread.getCpuCount()`. On Windows, std reports only the primary processor group (at most 64 logical CPUs); `portal` checks `GetProcessGroupAffinity` so multi-group processes use the whole machine without overcounting single-group ones.
- **Deep module seals**: [`charter.zone`](../charter.zone) seals `assay/`, `exec/cold/emit/output/`, `kernel/regex/`, `kernel/query/`, and `exec/session/watch/` behind their entry files so internal representations and secondary grammars cannot leak or fork.

## Verification spine

- **Regex**: Checked against an independent AST backtracking oracle ([`kernel/regex/oracle/`](kernel/regex/oracle/README.md)), DFA↔Pike differentials, and live `rg` differentials.
- **Codex FM-index**: Every succinct layer is differentially checked against a naive oracle.
- **Product surface**: Held to ripgrep parity, elision parity, and stream contracts under [`../bench/`](../bench/README.md).
