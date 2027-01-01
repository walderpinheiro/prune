<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
  <img alt="Prune" src="assets/logo-light.png" width="420">
</picture>

**Deterministic code hygiene, reduction, and maintenance engine for humans and coding agents.**

Zero AI. Zero network. Never executes the code it analyzes.

[Install](#installation) · [Quick start](#quick-start) · [What it detects](#what-prune-detects) · [Benchmarks](#benchmarks--precision) · [License](#license--author)

</div>

---

Prune finds dead code, orphan files, unused dependencies and assets, duplicated code, excessive complexity, and drift between code and documentation. It can plan changes, apply patches **only in an isolated staging copy**, validate them against your own baseline and gates, and only then export the result, always with traceable evidence.

It ships as a single native binary. This repository hosts the **README and prebuilt binaries (GitHub Releases)** only. The source code is closed.

## Why Prune

- **Deterministic by design.** No LLMs, no embeddings, no external providers, no telemetry. The same input produces the same output. Across 21 public repositories, scans were re-run and produced byte-identical output in **21/21** cases (after zeroing scan timestamps).
- **Never runs your code.** Analysis is static. A scan never executes anything from the repository it inspects.
- **Evidence over opinion.** Every finding carries evidence, risk, and eligibility. `prune explain` shows why a finding was reported. Findings are diagnostics, not verdicts: policy decides what may become a change.
- **Quiet CI.** `prune scan --diff <base>` separates *new* findings from existing debt, so only new findings fail the gate (exit code 1).
- **Built for agents.** A native MCP server (`prune mcp`, stdio) exposes scan, symbol/reference queries, impact analysis, similar-code search, and a safe patch workflow to coding agents. External agents deliver changes as unified diffs, which Prune validates as untrusted input.
- **Safe change pipeline.** Plans are immutable, changes are applied to a staging copy (never the original tree), validated by baseline and final gates that you declare, and the only command that writes to your tree is a local `commit` on a brand-new branch. Prune never pushes.
- **Standard outputs.** JSON, SARIF 2.1.0, Markdown, and JUnit reports.

## What Prune detects

| # | Category | Finding IDs | What it catches |
|---|---|---|---|
| 1 | **Dead code** | `dead-code.unused-local`, `dead-code.unused-import`, `dead-code.unused-export`, `dead-code.unused-member`, `dead-code.test-only` | Unused locals and imports, exports nobody uses, unused members, and code reachable only from tests |
| 2 | **Dead files** | `dead-files.unreachable-file` | Modules unreachable from the project graph |
| 3 | **Dependencies** | `deps.unused`, `deps.missing`, `deps.misplaced-dev` | Declared-but-unused, used-but-undeclared, and misplaced dev/production packages |
| 4 | **Unreferenced assets** | `assets.unreferenced` | Static assets nothing refers to |
| 5 | **Duplicates / clones** | `duplicates.exact`, `duplicates.renamed`, `duplicates.structural` | Structural clone detection (levels L1–L3) |
| 6 | **Complexity** | `complexity.cyclomatic`, `complexity.deep-nesting`, `complexity.long-function` | AST control-flow complexity and nesting |
| 7 | **Over-engineering & test quality** | `overengineering.trivial-wrapper`, `overengineering.redundant-comment`, `overengineering.near-duplicate-helper`, `test-quality.focused-or-skipped`, `test-quality.no-assertion` | Trivial wrappers, redundant comments, near-duplicate helpers, `.only`/`.skip` tests, tests without assertions |
| 8 | **Context drift** | `context-drift.missing-path`, `context-drift.missing-symbol`, `context-drift.missing-script`, `context-drift.broken-relative-import`, `context-drift.missing-anchor`, `context-drift.missing-route-name` | Docs and agent-context files that reference paths, symbols, scripts, imports, anchors, or routes that no longer exist |

Use `--only` to select rule IDs or groups, for example `prune scan --only dead-code,deps.unused`.

## Language & framework support

Prune is explicit about what it actually verifies. A capability that is not verified is treated as unknown, never as supported.

| Analysis level | Languages | Frameworks / ecosystems |
|---|---|---|
| **Project-level semantic analysis** (cross-file module resolution, aliases, re-exports, references) | JavaScript, TypeScript, JSX, TSX, Vue (SFC script) | React, Next, Node, Vue, Nuxt |
| **Syntactic diagnostic analysis** (syntax tree: declarations, textual references, complexity, clones; conservative evidence) | Ruby, Python, PHP, Elixir, Rust, Go | Rails, Python (Django, Flask, FastAPI), PHP (Laravel, WordPress), Elixir (Phoenix) |
| **Manifest-based dependency analysis** | npm, Cargo, Python, RubyGems, Composer, Hex, Go modules | `deps.unused`, `deps.missing`, `deps.misplaced-dev` |

Notes:

- Vue templates are analyzed syntactically; the script block is analyzed with project-level semantics.
- For the syntactic languages, results are diagnostic: findings are reported with conservative evidence levels.
- Today, Prune's own findings are **diagnostic-only**: no language is yet declared eligible for automatic application of its findings. Real changes go through the external-patch workflow (`prune apply --patch`), which validates a unified diff in staging.

## Benchmarks & precision

### Precision (manually audited sample)

| Metric | Result |
|---|---|
| Findings manually judged by code reading | **n = 127** |
| True positives / false positives | **124 TP / 3 FP** |
| Precision on the audited sample | **97.6%** (Wilson 95% interval: 93.3% – 99.2%) |
| Determinism (scan re-run, identical output byte for byte) | **21/21** public repositories |

How to read this: the sample was judged by reading code across 21 public open-source repositories. It is an audited sample, **not** a global precision estimate over every finding Prune can emit, and it is not a random sample. During development, false positives exposed by this review were fixed and the sample was re-judged. The numbers above are for the current sample after those fixes. Precision varies by rule; the sample is dominated by `dead-code.unused-export` (78 of 127) and `deps.unused` (20 of 127).

### Performance (10,000-file synthetic corpus)

Measured with the project's benchmark harness on a **synthetic** corpus of 10,201 TypeScript files (101 MiB, deterministic generator, fixed seed). 10 repetitions per metric; with 10 repetitions the p95 equals the maximum. Times in milliseconds, memory is peak RSS.

| Operation (10k files) | Median | p95 | Peak RSS |
|---|---:|---:|---:|
| Cold index | 2,236 ms | 2,283 ms | 471 MiB |
| Incremental index (3 files changed) | 137 ms | 241 ms | 29 MiB |
| No-op index (nothing changed) | 127 ms | 136 ms | — |
| `query references` (index/snapshot current) | 122 ms | 137 ms | 24 MiB |
| Full `scan` (JSON output) | 32,677 ms | 38,841 ms | 4,382 MiB |

Also measured:

- **Oxc JS/TS parser:** 73 ms median for a 2 MiB input on an idle machine.
- **Earlier optimization round (same corpus):** incremental index p95 169 ms and `query references` p95 120 ms with 22 MiB RSS.
- **A query run directly after a change, without re-indexing first,** pays for a fresh analysis: p95 574 ms (8 logical CPUs) / 692 ms (28 logical CPUs) at 10k files.

Test machine: Intel Core i7-14700F (28 logical CPUs), 47 GiB RAM, Ubuntu 26.04 on WSL2, a shared development machine (not dedicated). Synthetic numbers are not a promise for your repository: real projects differ in size, structure, and dynamic code. A full scan of a very large repository is memory-hungry (see the table).

## Installation

Current release: **[v1.0.0](https://github.com/walderpinheiro/prune/releases/tag/v1.0.0)**. It ships prebuilt binaries for four platforms:

| Platform | Binary | Verification |
|---|---|---|
| Linux x86_64 | `linux-x64` | Built natively; the full test suite (4,141 tests) and an npm smoke test passed. Requires glibc 2.34 or newer |
| macOS Apple Silicon | `darwin-arm64` | Built natively; the full test suite (4,134 tests) and an npm smoke test passed |
| macOS Intel | `darwin-x64` | **Cross-compiled** (Mach-O x86_64) on Apple Silicon. It has not been run on Intel hardware |
| Windows x64 | `win32-x64` | Built natively; the full test suite (4,033 tests) and an npm smoke test passed |

### npm

```bash
# run without installing
npx @wpinheiro/prune@1.0.0 --version

# or install globally
npm install -g @wpinheiro/prune@1.0.0
```

The npm package (`@wpinheiro/prune` `1.0.0`) installs the native binary that matches your platform. Requires Node.js 18 or newer. `prune --version` prints `prune 1.0.0`.

When run through npm, Prune keeps its index and runs in the project's `.prune/` folder. The standalone binary keeps them in your user cache instead and writes nothing to the project. Set `PRUNE_STATE_DIR` to choose another folder.

### GitHub Releases

Every binary is attached to the [v1.0.0 release](https://github.com/walderpinheiro/prune/releases/tag/v1.0.0) together with `SHA256SUMS.txt`:

| Platform | Release asset |
|---|---|
| Linux x64 | `prune-1.0.0-linux-x64` |
| macOS Apple Silicon | `prune-1.0.0-darwin-arm64` |
| macOS Intel | `prune-1.0.0-darwin-x64` |
| Windows x64 | `prune-1.0.0-win32-x64.exe` |

1. Download the asset for your platform and `SHA256SUMS.txt` from the v1.0.0 release page.
2. Verify the checksum (the command checks every file listed that is present in the folder):

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt        # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS.txt    # macOS
```

On Windows (PowerShell), compare `Get-FileHash .\prune-1.0.0-win32-x64.exe -Algorithm SHA256` with the matching line in `SHA256SUMS.txt`.

3. Rename it to `prune`, make it executable (Linux/macOS), and put it on your `PATH`:

```bash
mv prune-1.0.0-linux-x64 prune      # use the asset name for your platform
chmod +x prune
./prune --version                   # prune 1.0.0
```

Release binaries are not code-signed or notarized. macOS Gatekeeper and Windows SmartScreen may warn on first run, so check the SHA-256 checksums before running.

## Quick start

Run these from the root of the project you want to analyze (or pass `--root <dir>`).

```bash
prune --version                  # prune 1.0.0
prune init                       # create a conservative .prune.toml
prune doctor                     # check environment, adapters, and capabilities

prune scan                       # read-only scan (text output)
prune scan --diff main           # CI gate: only findings new relative to a git base fail
prune scan --format sarif --output ../prune-out/prune.sarif
prune scan --format json   --output ../prune-out/scan.json
```

If you run Prune through npm, add `.prune/` to your `.gitignore`. Write output files outside the workspace (or under `.prune/out/`), because Prune derives the workspace revision from file contents.

Scan formats are `text`, `json`, `sarif`, and `markdown`. JUnit is available for run reports (`prune report --format junit`).

### Query before you edit

```bash
prune query symbol --name formatPrice
prune query references --symbol formatPrice
prune query similar --file src/utils/price.ts
prune impact --diff main
prune explain <finding-id> --scan <scan-id>
```

### Safe change pipeline: plan, apply, verify

Declare your validation gates in `.prune.toml` first (without gates, `apply` blocks at the baseline):

```toml
schema_version = 1

[validation.commands.unit]
argv = ["npm", "test"]
```

```bash
prune plan   --from <scan-id> --max-risk low
prune apply  --plan <plan-id> --sandbox staging     # staging copy only; your tree is never written
prune verify --run <run-id> --sandbox staging
prune report --run <run-id> --format markdown
prune export --run <run-id> --patch ../prune-out/prune-run.diff
prune commit --run <run-id> --branch prune/cleanup  # local commit on a new branch; never pushes
prune undo   --run <run-id>
```

To validate a change produced by another tool or agent, use `prune apply --patch <file.diff>` (optionally with `--scope` globs and `--objective`).

### Use with coding agents (MCP)

`prune mcp` starts a Model Context Protocol server on stdio. Example client entry:

```json
{
  "mcpServers": {
    "prune": {
      "command": "prune",
      "args": ["--root", "/path/to/project", "mcp"]
    }
  }
}
```

Read-only tools cover scan, symbol queries, references, similar code, impact, context packs, and reports. Mutating tools (plan, apply, apply-patch) run under the same staging, baseline, and gate rules as the CLI.

### Commands

`init` · `doctor` · `index` · `scan` · `query` · `explain` · `impact` · `plan` · `apply` · `verify` · `report` · `export` · `commit` · `undo` · `mcp`. Every command has `--help`.

## License & author

Prune is **free to use, personal and commercial**, in its compiled binary form. The source code is closed and all rights in it are reserved. See [`LICENSE`](LICENSE) for the full terms.

Created by **Walder Pinheiro**, [walderpinheiro.com.br](https://walderpinheiro.com.br).
