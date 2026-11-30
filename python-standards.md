---
name: python-standards
description: "uv, click, pytest, ruff `select = [\"ALL\"]`, mypy strict; this repo is the reference config other projects copy; justfile shape — bare tool names on the direnv PATH (never `uv run` or `./.venv/bin/foo`), `sync` as a `bash_prolog` function guarded by `[ -w /tmp ]` (`just sync` must not be created), and a file-size gate (`home`'s 400-line `scripts/check_line_limits.sh`) that ruff's C901/PLR0912/PLR0915 do not substitute for"
metadata:
  node_type: memory
  type: reference
  originSessionId: 7f02d4b7-7d30-4ec0-9d73-2ba01637933b
  modified: 2026-11-28T19:17:46.569Z
---

This repo's `pyproject.toml` is the reference for Python lint and type
settings that other projects copy (dev tooling only: `package = false`).

Key points: uv-managed project; click for CLIs (preferred over argparse for all
but the simplest scripts); pytest (+pytest-mock) over stdlib unittest;
`ruff select = ["ALL"]` with this repo's curated ignore list; `mypy strict =
true` + `extra_checks`; docformatter with 80-col wrap; pydocstyle via ruff's D
rules (pep257 convention); a `green` recipe pattern in the sibling repos (format → ruff →
docformatter -c → mypy → pytest with input-hash sentinel). "No pip
dependencies" is NOT a standing constraint — dependency-using code held to
these standards is preferred over stdlib-only austerity.

**Justfile shape** (pytest-md and ghmem agree; verified by reading both
justfiles; edify's own justfile exports PATH inside each recipe instead):

- Recipes call tools by **bare name** (`ruff`, `mypy`, `pytest`,
  `docformatter`) — they come from the direnv-activated venv on PATH. Never
  `./.venv/bin/foo` and never `uv run foo`. The `.envrc` does
  `PATH_add "$PWD/.venv/bin"`.
- `sync` is a **bash function in the shared `bash_prolog`**, called bare at the
  top of recipes that need fresh deps — never a `just` recipe. `just sync` does
  not exist in these projects and must not be created. Body:
  `sync () { if [ -w /tmp ]; then uv sync -q; fi; }` — the `[ -w /tmp ]` probe
  is the sandbox guard (Claude Code's uv cache is read-only), and it works:
  /tmp is genuinely unwritable in-sandbox. Do not reinvent this with
  `$SANDBOX_RUNTIME`.
- `setup` is the name for the public one-time dep/install job, if one is needed
  at all.
- Prolog also carries `safe`/`end-safe` (run every check, report all failures,
  still exit non-zero) and `show`/`visible`/`fail`.
- **A file-size gate** — `home` wires a hard 400-line `wc -l` gate,
  `scripts/check_line_limits.sh`, into its gate recipe; the toolkit repos use
  `check-size`, a byte cap. Ungated repos drift to 600–1200 lines. Ruff's complexity
  rules (C901/PLR0912/PLR0915, active under `select=ALL`) do NOT substitute — a
  file can be 1200 lines of small functions and pass them all. Only a file-line
  gate catches breadth.
- Two tiers run in pytest-md and ghmem: `green`/`lint` relax complexity rules
  for red/green TDD iteration; `precommit`/`release` enforce them plus the
  size cap.

When a file hits the size gate, `craft:plan-contracts` says how to split it.
