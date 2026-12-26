<div align="center">
  <img src="docs/readme/hero.png" alt="SKEIN — fail-closed orchestration for local agent swarms, with an epoch fence that rejects late results" width="100%">
  <p><strong>Fail-closed orchestration for local agent swarms.</strong></p>
  <p>Explicit task graphs · bounded concurrency · persistent epoch fence · MIT</p>
  <p>
    <a href="#install">Install</a> ·
    <a href="#run">Run</a> ·
    <a href="#what-the-stop-does--and-what-it-does-not">Stop boundary</a> ·
    <a href="#measurements">Measurements</a> ·
    <a href="BENCHMARKS.md">Benchmarks</a> ·
    <a href="https://paritet.dev/skein/">Website</a> ·
    <a href="README_RU.md">Русский</a>
  </p>
  <p>
    <a href="https://github.com/Balanov/skein/actions/workflows/ci.yml"><img src="https://github.com/Balanov/skein/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
    <a href="https://github.com/Balanov/skein/releases/latest"><img src="https://img.shields.io/github/v/release/Balanov/skein" alt="Latest release"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT license"></a>
    <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&logoColor=white" alt="Go 1.26+"></a>
    <a href="https://github.com/Balanov/skein"><img src="https://img.shields.io/github/stars/Balanov/skein?style=social" alt="GitHub stars"></a>
  </p>
</div>

**The problem.** Swarm orchestration fails quietly: a late task writes into an epoch that finished long ago, and nobody notices until the result is wrong.

**What you get.**

- Explicit task graphs - the work is a plan, not an emergent mess.
- An epoch fence: an emergency stop invalidates queued work immediately.
- Late completions are rejected instead of merged.
- Bounded concurrency - the fan-out is a number you set.
- A persistent store, so a restart does not lose the queue.
- One static binary, no dependencies, MIT.


<div align="center">
  <img src="docs/readme/demo.gif" alt="Recorded SKEIN stop proof: 160 of 160 real parent and child trees stopped, 160 of 160 heartbeats frozen, with median 141.663 ms" width="100%">
  <p><sub>Recorded stop proof from <a href="bench/results/windows-amd64-stop.json">windows-amd64-stop.json</a> · 20 runs · <a href="bench/README.md">Reproduce the proof</a>.</sub></p>
</div>

Skein executes explicit task graphs with bounded concurrency and a persistent **epoch fence**. An emergency stop invalidates queued work and rejects late completions from the old epoch instead of merely labeling a task canceled.

Independent open-source project by [Paritet](https://paritet.dev/). Skein is an execution control plane, not an agent framework or a model runtime. Version 0.2.2 is an early release: exercise the stop proof against your own workloads before relying on it operationally.

[Architecture](docs/ARCHITECTURE.md) · [Security boundary](SECURITY.md) · [Integration](docs/INTEGRATION.md) · [Benchmarks](BENCHMARKS.md) · [Landing source](site/)

## Install

Linux and macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/Balanov/skein/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/Balanov/skein/main/install.ps1 | iex
```

Both scripts pick the binary for the current OS and architecture (Linux, macOS, Windows × amd64, arm64), verify it against `SHA256SUMS` and install into a user directory. Set `SKEIN_INSTALL_DIR` to override. Alternatively, download binaries from [releases](https://github.com/Balanov/skein/releases/latest) or build from source with Go 1.26+:

```sh
go build -trimpath -o bin/skein ./cmd/skein
```

Or install the command with the Go toolchain, pinned to this release:

```sh
go install github.com/Balanov/skein/cmd/skein@v0.2.2
```

The binary is static, needs no daemon, database or runtime dependencies.

**Track it.** [Star the repository](https://github.com/Balanov/skein) if the control plane does its job · [Releases](https://github.com/Balanov/skein/releases) · [Live page](https://paritet.dev/skein/) · [Benchmarks](BENCHMARKS.md)

## Run

```sh
skein run --state .skein --workers 2 --include-tasks examples/fanout.json
skein stop --state .skein --reason "manual emergency stop"
skein status --state .skein   # {"stopped":true,"epoch":2}
skein reset --state .skein    # inspect first; epoch is never reused
```

A run stores `report.json`, `events.jsonl`, leases and payload data under `.skein/runs/<run-id>/`. Exit codes: `0` success, `3` a task failed, `4` the run was stopped, `1` operational error, `2` usage error.

Manifests are JSON: argv arrays without an implicit shell, dependency graphs, reusable multi-pass blocks, worker and pass limits, per-pass timeouts. See [docs/INTEGRATION.md](docs/INTEGRATION.md) for the full contract and the Go embedding API (`go get github.com/Balanov/skein@v0.2.2`, `import skein "github.com/Balanov/skein"`, runnable example in `examples/embed-go/`).

## What the stop does — and what it does not

**Covered:** scheduling within one local run; a persistent idempotent stop latch; epoch-fenced queued work; rejection of late completions; termination of tracked local process trees on Linux, macOS and Windows.

**Not covered:** sandboxing arbitrary commands; authentication or signed leases; semantic validation of agent output; exactly-once external side effects; automatic crash recovery; distributed consensus; remote or detached work, and side effects that already crossed an external boundary.

A lease is a fencing token, not a credential — external systems honor it only through a gateway that checks it. Manifest commands keep the OS user's permissions; use an OS sandbox for untrusted workloads. See [SECURITY.md](SECURITY.md).

<div align="center">
  <img src="docs/readme/architecture.png" alt="SKEIN stop state transition: persistent latch, new epoch, tracked process-tree termination, and late-result rejection" width="100%">
  <p><sub>The stop changes scheduling state; it does not create a sandbox, remote stop, or exactly-once external-effect guarantee. <a href="docs/ARCHITECTURE.md">Full architecture</a> · <a href="SECURITY.md">Security boundary</a>.</sub></p>
</div>

## Measurements

Recorded on Windows 11 / Ryzen 9 5950X; each warm result is the median of 15 interleaved samples on identical graphs.

| 1,000-node graph | Skein | Python asyncio | LangGraph |
| --- | ---: | ---: | ---: |
| Independent | **1.580 ms** | 3.530 ms | 876.910 ms |
| Serial chain | **3.272 ms** | 4.479 ms | 534.907 ms |
| Fan-out / join | **2.080 ms** | 3.795 ms | 892.522 ms |

A separate cold-process test launched 24 real Python SHA-256 workers per run. Over 15 fresh-process runs, Skein's median was **156.463 ms** versus **288.644 ms** for asyncio and **998.010 ms** for LangGraph, with **360 / 360 results verified for every candidate**. The stop proof terminated **160 / 160 real parent/child trees** and froze **160 / 160 child heartbeats** in **141.663 ms** median over 20 runs.

Skein is not ahead everywhere: at 100 independent tasks asyncio had a lower median (**0.740 ms versus 1.040 ms**). These are local observations, not universal rankings or model-quality results. Full methodology, p95, scaling and reproduction commands: [BENCHMARKS.md](BENCHMARKS.md).

## Checks

```sh
go test -count=1 ./...
go vet ./...
go test -race -count=1 ./... # requires CGO and a C compiler
```

CI runs formatting, tests, vet, the Linux race detector, six cross-compile targets, the frontend build, and real functional plus parent/child stop proofs on six native runners (Linux, Windows, macOS × amd64, arm64). Tagged releases build each binary on its native platform and re-run both proofs per binary before publishing.

## Related projects

- [uncut](https://github.com/Balanov/uncut) — the lossless, headless coding-agent harness.
- [shim](https://github.com/Balanov/shim) — a local-first harness for any model, MCP servers and Agent Skills.
- [equal](https://github.com/Balanov/equal) — turns real API traffic into a local sandbox and an OpenAPI spec.
- [until](https://github.com/Balanov/until) — evidence-gated autonomous product operations.
- [ghost-research](https://github.com/Balanov/ghost-research) - GHOST: a local source scanner that finds repeated work in Python and 17 more languages, with reproducible timing experiments.
- [setti](https://github.com/Balanov/setti) - Setti: a native Windows settings launcher with fuzzy search over 220 Windows Settings pages and 25 native toggles, one 3.4 MB executable.
- [chunk-fold](https://github.com/Balanov/chunk-fold) - chunk-fold: group JSONL logs for AI agents, fold repeated stack traces losslessly and find the one different failure in 100 logs.
- [machine-labor-atlas](https://github.com/Balanov/machine-labor-atlas) - machine-labor-atlas: where AI-assisted code goes - 131 links to 33 open-source projects, with the data to reuse.
- [one-byte-apart](https://github.com/Balanov/one-byte-apart) - one-byte-apart: a crash test for coding agents: catch missing tool output even when the benchmark score stays the same.


## Related

- [pact](https://github.com/Balanov/pact) — a tiny contract for agent-initiated payments: quote, consent, commit, receipt, chained by digests.
- [attest](https://github.com/Balanov/attest) — offline verifier for PACT trails: one static Go binary, standard library only.

- [pact-conformance](https://github.com/Balanov/pact-conformance) — a GitHub Action that verifies a payment trail in CI and ships a badge.
- [awesome-pact](https://github.com/Balanov/awesome-pact) — implementations, merchants, adapters and writing about verifiable agent payments. Add yours in one line.
- [balanov.pro](https://balanov.pro/ai-agent-system/) - the wider ecosystem: practical pages on AI agents, contracts and verification (in Russian).

## License

MIT © 2026 Balanov. Machine-readable citation: [CITATION.cff](CITATION.cff).
