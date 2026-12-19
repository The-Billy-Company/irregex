# Bindings

Three idiomatic language bindings over one C ABI ([`include/irgx.h`](../include/irgx.h)): [Python](python/README.md), [Rust](rust/README.md), and [Go](go/README.md). Each binding presents the regex API its language already expects — so adopting `irregex` is an import swap — while sharing one internal layering underneath.

| Folder | Language | Layout notes |
| --- | --- | --- |
| [`python/`](python/README.md) | Python 3.12+ (`import irgx`) | [`python/irgx/README.md`](python/irgx/README.md) |
| [`rust/`](rust/README.md) | Rust (`use irgx::Regex;`) | [`rust/src/README.md`](rust/src/README.md) |
| [`go/`](go/README.md) | Go (`import "github.com/The-Billy-Company/irregex/bindings/go/v2"`) | Documented in file comments and the map below |

## The regex face is the root

Each binding serves two audiences: callers who want regex matching over a buffer, and sibling product bindings that import the shared analytic substrate. Regex callers are the vast majority, so they own the package root with no `regex` sub-namespace:

```python
import irgx
irgx.finditer(r"\w+", text)                  # Python
```

```rust
irgx::Regex::new(r"\w+")?.find_iter(text)    // Rust
```

```go
irgx.MustCompile(`\w+`).FindAllString(s, -1) // Go
```

Rust keeps regex modules as private `mod`s and reserves `pub mod` for the substrate; Go puts the regex face at the package root and the substrate under `analytic/` and `runtime/`; Python keeps regex modules underscore-private beside public `contract/`, `request.py`, and `runtime/`.

## One concern map

Dependencies flow strictly downward in all three bindings, and every row corresponds to the same seam across languages:

| Concern | Zig `src/surface/ffi/` | Rust `src/` | Go `go/` | Python `irgx/` |
| --- | --- | --- | --- | --- |
| C seam: types, signatures, ABI gate | `contract.zig`, `exports.zig` | `sys.rs` | `bridge.go` | `_abi.py` |
| Refusal vocabulary: status → typed error | `contract.zig` | `error.rs` | `errors.go` | `_abi.py` |
| Handle lifetime & thread-safe pooling | (host-owned) | `pool.rs` | `pattern.go` | `_pool.py` |
| Compiled pattern, flags, search verbs | `pattern.zig` | `pattern.rs` | `pattern.go` | `_pattern.py` |
| Match projection into caller coordinates | (host-owned) | `matches.rs` | `find.go` | `_match.py` |
| Replacement parsing & rendering | (host-owned) | `replace.rs` | `replace.go` | `_replace.py` |
| Public root face | `include/irgx.h` | `lib.rs` | `pattern.go` | `__init__.py` |
| Substrate: contracts & generated schema | `schema.gen.zig` | `contract/` | `analytic/` | `contract/` |
| Substrate: shared `SearchRequest` | — | `request.rs` | `analytic/request.go` | `request.py` |
| Substrate: rows, answers, transports | `rows.zig`, `answer.zig`, `corpus.zig` | `runtime/` | `runtime/` | `runtime/` |

## Where languages intentionally diverge

- **Names follow the host's incumbent**: Match projection is `matches.rs` in Rust (`regex::Matches`), `find.go` in Go (`regexp.Find*`), and `_match.py` in Python (`re.Match`).
- **Files split only where the language requires it**:
  - Rust links `libirgx`, so `sys.rs` has no load errors to report and splits cleanly from `error.rs`. Python loads the shared library dynamically, so `_abi.py` owns both loading and error translation.
  - Rust's `pool.rs` isolates mutex-leased `!Sync` handles and `unsafe impl Send`; Go's `sync.Pool` fits cleanly inside `pattern.go`.
  - Go's `bridge.go` holds every cgo call site alongside its preamble and build tag, whereas Rust calls `sys` freely from `pattern.rs`.

## The one non-negotiable rule

**Every match sequence comes from `irgx_find_all`, never from a loop over `irgx_captures`.** The engine alone defines match-sequence semantics — adjacent empty matches, end-of-buffer behavior, and word-boundary resumption. Each binding calls `irgx_find_all` once for authoritative spans, then calls `irgx_captures` per match only when the pattern has capture groups. As a result, iteration is eager in all three bindings: the sequence is one engine answer.
