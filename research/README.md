# Research

`irregex`'s research dossiers — not production code. Each dossier separates three questions that engineering prose usually blurs together: what we built, what the world already knew, and what test would prove our claim wrong. Production implementations live under [`src/`](../src/README.md), and executable benchmarks live under [`bench/`](../bench/README.md).

| Dossier | Question & focus | Key files |
| --- | --- | --- |
| [`crest/`](crest/README.md) | Forced class-run sieve for literal-free patterns (`[0-9a-f]{12}`) | [PROOF](crest/PROOF.md) · [PRIOR_ART](crest/PRIOR_ART.md) · [TESTING](crest/TESTING.md) |
| [`ceiling/`](ceiling/README.md) | Physical scan speed limit and closed routes (defends no shipped feature; saves rediscovering dead ends) | [PRIOR_ART](ceiling/PRIOR_ART.md) · [CLOSED](ceiling/CLOSED.md) · [LOWERING](ceiling/LOWERING.md) |
| [`automata/`](automata/README.md) | Machine algebra, dissection of `regex-automata`, and what belongs to `irregex` | [CLAIM](automata/CLAIM.md) · [PRIOR_ART](automata/PRIOR_ART.md) · [TESTING](automata/TESTING.md) |
| [`pincer/`](pincer/README.md) | Choosing which two bytes the SIMD scanner compares, and per-buffer calibration | [PROOF](pincer/PROOF.md) · [PRIOR_ART](pincer/PRIOR_ART.md) · [TESTING](pincer/TESTING.md) |
| [`seams/`](seams/README.md) | Audit of non-owning byte views across the tree to prevent memory leaks into persisted artifacts | [PREDICTION](seams/PREDICTION-1-seams.md) · [RESULT](seams/RESULT-1-seams.md) |
| [`transplant/`](transplant/README.md) | Why copied/containerized corpora trip `ctime` freshness and invalidate persisted indexes | [PROOF](transplant/PROOF.md) · [PRIOR_ART](transplant/PRIOR_ART.md) · [TESTING](transplant/TESTING.md) |

Product-level dossiers for agent-loop exact search and compression-as-search live in the exact-search and kinship sibling repositories (`research/{CLAIM,PRIOR_ART,TESTING}.md`).

## Where code and evidence live

- **Crest**: Production math at [`src/kernel/math/crest.zig`](../src/kernel/math/crest.zig) and sidecar at [`src/corpus/index/crest/`](../src/corpus/index/crest/README.md); benchmark harness at [`bench/rungs/crest/`](../bench/rungs/crest/README.md) (`zig build crest`).
- **Transplant / freshness**: Freshness law at [`src/corpus/fresh/`](../src/corpus/fresh/README.md).
- **Rule of thumb**: When behavior changes, update production code first, then revise a dossier only where its claim or evidence actually moved.
