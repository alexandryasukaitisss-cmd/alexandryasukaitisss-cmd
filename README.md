# Aliaksandr Yasiukaitsis

I build small, local-first tools that run on your own machine: native macOS Swift apps, blind-evaluation and verification infrastructure for AI agents, and the boring parts of software that need to be reliable.

Most of my projects start with the same question: **what can stay on the machine, work without an account, and give a result you can verify?**

---

## Start Here (2 Flagships)

### 1. [PurrCore](https://github.com/alexandryasukaitisss-cmd/purrcore) · *macOS menu-bar pet & zero-root hardware monitor* (`Swift 6 · GPLv3`)
Keep **your own pet** right on your screen all day — turn any photo, GIF, or AI sprite sheet into a smooth menu-bar companion running at the pace of your Mac (`0.0–0.1% CPU`, `~25 MB RAM`, built-in **Pet Studio**). Underneath sits a native RunCat alternative with `P`/`E` core load, plain-English explanations of ~65 macOS processes, and a zero-root **Hardware & Ports** inspector (USB-C/Thunderbolt topology, E-Marker cable ratings, EDID refresh diagnostics, Dock A→B check, and honest watts).

```sh
brew install --cask alexandryasukaitisss-cmd/tap/purrcore
```

### 2. [Codex Blind Eval](https://github.com/alexandryasukaitisss-cmd/codex-blind-eval) · *Blind A/B testing for `AGENTS.md` & `CLAUDE.md`* (`Python · MIT · zero deps`)
Stop guessing whether a prompt or instruction edit helped. Run two configurations on the same tasks in isolated directories with per-task randomized **A/B** labels across Codex CLI, Claude Code (`--runner claude`), or any custom LLM CLI (`--runner command`), judge blind, and export Markdown reports with collapsed reveals.

- **[Live 12-task blind benchmark: Owner Lens vs Empty Baseline →](https://github.com/alexandryasukaitisss-cmd/codex-blind-eval/blob/main/benchmarks/owner-lens-ab/README.md)** (`4–3–5` consensus, `+21.9%` verbosity cost, 3 unanimous wins and 2 regressions found in this blind run).
- **[Owner Lens starter kit (`<= 40` lines + `owner-lens-tally.py`) →](https://github.com/alexandryasukaitisss-cmd/codex-blind-eval/tree/main/examples/owner-lens)**

---

## 5 Engineering Principles Behind These Tools

1. **Bounded rules + right to object (`<= 40` lines, `>= 2` sessions).** Promote an agent rule only after repeated misses across independent sessions, replace an older line at the cap, and blind-test whether it actually beats an empty baseline ([Codex Blind Eval & Owner Lens](https://github.com/alexandryasukaitisss-cmd/codex-blind-eval/tree/main/examples/owner-lens)).
2. **Two-phase memory with the right to stay silent.** Filter by permission and scope *before* ranking, separate search from full reads, track temporal supersession, and abstain instead of guessing when evidence is thin ([MemPalace Retrieval](https://github.com/alexandryasukaitisss-cmd/mempalace-retrieval), [Memory Ledger](https://github.com/alexandryasukaitisss-cmd/memory-ledger), [Embedding Contract](https://github.com/alexandryasukaitisss-cmd/embedding-contract)).
3. **Cache-preserving execution vs fresh-context acceptance.** Keep iterative coding work in one warm context, then evaluate or review the output in a fresh, unprimed context that never wrote the code ([Codex Blind Eval](https://github.com/alexandryasukaitisss-cmd/codex-blind-eval)).
4. **Action-completion verification for UI.** Walk visible flows from intent to confirmed outcome — including browser timeouts, reloads, and recovery paths where server acceptance is unknown ([UX/UI Quality](https://github.com/alexandryasukaitisss-cmd/ux-ui-quality), [Browser Guard MCP](https://github.com/alexandryasukaitisss-cmd/browser-guard-mcp)).
5. **Stop-capable verification gates.** Autonomous fix loops need hard stop conditions: stall detection, scope-growth budgets, read-only git tree hashes, and honest reporting of what passed, failed, or was not run ([Agent Verification Gates](https://github.com/alexandryasukaitisss-cmd/agent-verification-gates)).

---

## Workshop

### More Native macOS Apps (Swift 6 · Zero Electron)

Install via [Homebrew Tap](https://github.com/alexandryasukaitisss-cmd/homebrew-tap):

```sh
brew tap alexandryasukaitisss-cmd/tap
brew install --cask purrcore raptor-macos cadence worklight ambientdisplay ha-pip-cam
```

| App | What it does |
| --- | --- |
| **[Raptor](https://github.com/alexandryasukaitisss-cmd/raptor-macos)** | Calm native companion for [Rex](https://www.superlogical.com/rex) terminal sessions, [Hermes Agent](https://github.com/NousResearch/hermes-agent), and local loopback LLMs (`⌘J` jumps straight to blocked panels; strict local-only privacy mode; `~4.4 MB`). |
| **[Cadence](https://github.com/alexandryasukaitisss-cmd/cadence-macos)** | Fast native Apple Music controller with instant lyrics, favorites, and zero idle wakeups. Playback stays in Music.app. |
| **[WorkLight](https://github.com/alexandryasukaitisss-cmd/worklight-macos)** | Menu bar On-Air / Busy Light controller for any Home Assistant RGB lamp — with optional CoreAudio auto-busy when your mic is active. |
| **[AmbientDisplay](https://github.com/alexandryasukaitisss-cmd/ambient-display-macos)** | Webcam-based hardware DDC auto-brightness for external monitors on macOS via BetterDisplay, with eye-friendly evening caps. |
| **[HA PiP Cam](https://github.com/alexandryasukaitisss-cmd/ha-pip-cam-macos)** | Always-on-top Picture-in-Picture live camera viewer for `go2rtc` / HLS streams, with 0–400% audio boost and optional Home Assistant sensors. |

### AI Agent Safety, Memory & Verification

| Project | What it does |
| --- | --- |
| **[Browser Guard MCP](https://github.com/alexandryasukaitisss-cmd/browser-guard-mcp)** | Sandboxed Playwright MCP browser for AI agents: public pages only, localhost/private-IP blocking, explicit confirmation for passwords/payments. [Docs](https://alexandryasukaitisss-cmd.github.io/browser-guard-mcp/). |
| **[Agent Verification Gates](https://github.com/alexandryasukaitisss-cmd/agent-verification-gates)** | Zero-dependency Node.js guardrails for autonomous coding-agent fix loops: finding ledger, anti-loop stall detection, scope growth budgets, read-only git tree hashes & UI evidence checks. |
| **[Memory Ledger](https://github.com/alexandryasukaitisss-cmd/memory-ledger)** | Append-only local SQLite temporal fact ledger for AI agents: provenance, `A → B → A` supersession, conflict rollback vs retraction. |
| **[MemPalace Retrieval](https://github.com/alexandryasukaitisss-cmd/mempalace-retrieval)** | Standalone permission-first hybrid retrieval for Python RAG/agent memory: scope filtering before ranking, Reciprocal Rank Fusion, stale-fact rejection & abstention. |
| **[Embedding Contract](https://github.com/alexandryasukaitisss-cmd/embedding-contract)** | Keeps vectors from different embedding models from silently mixing — local Gemma via Ollama & optional Gemini adapter. |
| **[UX/UI Quality](https://github.com/alexandryasukaitisss-cmd/ux-ui-quality)** | Portable `SKILL.md` UX/UI verification skill for Codex, Claude Code, Cursor & Antigravity — scope-proportionate UI audits. |
| **[personal-context-mcp](https://github.com/alexandryasukaitisss-cmd/personal-context-mcp)** | Read-only MCP server letting ChatGPT or local clients query allowlisted local Codex & MemPalace context. |

### Local-First Web

| Project | What it does |
| --- | --- |
| **[Apartment Studio](https://github.com/alexandryasukaitisss-cmd/apartment-studio)** | Local-first 2D/3D apartment renovation planner, material/work estimator & contractor brief exporter in the browser. [Live demo](https://alexandryasukaitisss-cmd.github.io/apartment-studio/). |

---

## Elsewhere

- [All repositories](https://github.com/alexandryasukaitisss-cmd?tab=repositories) · [Homebrew Tap](https://github.com/alexandryasukaitisss-cmd/homebrew-tap)
