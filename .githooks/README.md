# Git hooks

Checked-in hooks for this repository. Enable them once per clone:

```sh
git config core.hooksPath .githooks
```

## What runs

- **[`pre-push`](pre-push)** — Inspects the exact commits being pushed (via `git archive`, never your dirty working tree) using the pinned `mise` toolchain from that same snapshot:
  - Runs `zig ast-check` on every added or modified `*.zig` file.
  - Runs `markdownlint-cli2` against `.markdownlint-cli2.jsonc` on every added or modified `*.md` file.
