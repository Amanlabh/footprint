# footprint

**Never lose your context.**

Switch from Claude Code to OpenCode — or start a fresh Claude session — and pick
up exactly where you left off. Optionally, footprint also fine-tunes a small local model
(LoRA) on how *you and Claude* work in your projects, and serves it as an
OpenAI-compatible API. When your Claude quota runs out, OpenCode (or Cursor,
or Codex CLI) keeps working in the same style — fully offline, on your machine.

```
trace → chat with claude → collect → train → install → /footprint in OpenCode
```

## Quick start — continue where you left off

No model download, no training. footprint reads your Claude Code **and** OpenCode
sessions and hands the next session — in either tool — where you left off.

```sh
npm install -g footprint-trace
footprint context install
```

Latest from GitHub (ahead of npm): `npm install -g https://github.com/Amanlabh/footprint/tarball/main`

- **Claude Code:** nothing to do — every new session (and `/clear`) starts with
  the previous session's state: goal, files touched, open todos, last error, where it ended.
- **OpenCode:** nothing to do — a plugin gives every new session the same state.
  Pick any model (`/models`, e.g. Big Pickle). In a session that was already open,
  type `/continue` or `/continue <next task>`.
- **Both ways:** switch Claude → OpenCode → Claude freely; the newest session in the
  project (from either tool) is what gets handed over.
- **Want the exact same chat in OpenCode?** `footprint switch` imports your latest
  Claude Code conversation into OpenCode (every message and tool call) and opens it.
- **Session memory:** every prompt (Claude Code and OpenCode) also gets the closest
  *past* tasks from all your sessions — what you asked, files touched, commands run,
  how it ended — so any model reuses how you solved it before. No training, no GPU;
  local index at `~/.footprint/memory.db` (SQLite, one file). Try it: `footprint recall <text>`
- **Claude parity benchmark:** `footprint bench harvest` picks tasks Claude finished in your
  repos (ended in a commit, with a passing check); `footprint bench run <provider/model>
  --memory=both` replays them with any model in an isolated copy and runs the same check;
  `footprint bench upload` puts the scores (numbers only) on your tracefootprint.space profile,
  with an opt-in public share link + README badge.
- Preview what gets handed over: `footprint context`

## Local model mode (optional)

Everything below trains and serves a small local model on your sessions —
offline and private. Not needed for continuity above.

## How it works

Your Claude Code and OpenCode session logs feed two tracks:

```
                     Your chat logs (Claude Code + OpenCode)
                 ┌──────────────────┴──────────────────┐
     Memory: what to know                 Personalisation: how to act
     facts · no training                  habits · LoRA fine-tuning
                 │                                      │
     Capture tasks                        1 Collect lessons
     ask, files, commands, outcome          redact, drop corrected turns
                 │                        2 Curate (data selection)
     Store and search                       near-copy · surprise · spread
     SQLite · keywords + meaning          3 Fit to machine
                 │                          RAM cap, trim oldest context
     Inject into chats                    4 Fine-tune (LoRA)
     hooks add notes, every prompt          last 14 of 28 layers · mlx-lm
                 │                        5 Test gate
                 │                          live only if it beats base + active
                 │                        6 Serve
                 │                          local API for OpenCode, Cursor
                 │                                      │
     Any model knows your facts           Qwen works your way
                 └──────────────────┬──────────────────┘
         Bench: replay your real tasks, score any model vs Claude
```

**Memory** (no GPU): every finished task — what you asked, files touched, commands run,
how it ended — goes into `~/.footprint/memory.db`. Hooks inject the closest past tasks
into every prompt, so any model reuses how you solved it before.

**Personalisation** (optional, local):
1. `footprint collect` turns transcripts into lessons; secrets redacted, turns with a refused file-tool call dropped.
2. `footprint train` curates them: drops near-copies, prefers lessons the untrained model
   gets most wrong (surprise), keeps them spread across topics.
3. Context length is capped to fit your RAM; oldest context is trimmed first.
4. LoRA fine-tunes the last half of the layers (14 of 28 on Qwen2.5-Coder-1.5B, 4-bit MLX).
5. The new adapter goes live only if its test loss beats both the base model and the active adapter, all scored on the same test set (older scores are re-measured).
6. `footprint install` bakes the adapter into Ollama's own `qwen2.5-coder:1.5b` file (only the trained
   layers change; ~20 s, ~1.3 GB) and builds Ollama model `footprint` at `http://127.0.0.1:11434/v1` for OpenCode, Cursor, or any
   OpenAI-compatible tool. Ollama starts itself at login; a new live adapter rebuilds the model.

**Bench:** `footprint bench` replays your real finished tasks with any model and scores it against Claude.

## Requirements

| | trace / collect | train / serve |
|---|---|---|
| **macOS (Apple Silicon)** | ✅ | ✅ MLX backend |
| **Linux** | ✅ | ✅ torch backend (CUDA or CPU) |
| **Windows** | ✅ | ✅ torch backend (CUDA or CPU) |
| **macOS (Intel)** | ✅ | ✅ torch backend (CPU) |

- [Claude Code](https://claude.com/claude-code) installed and used at least once
- Python 3.9+
- Node.js 18+ (only if installing via npm)
- [Ollama](https://ollama.com/download) (only for local model mode: it serves the trained model)

footprint picks the backend automatically: [MLX](https://github.com/ml-explore/mlx)
on Apple Silicon, PyTorch + PEFT everywhere else (uses CUDA when available;
CPU works but trains slowly — prefer a GPU or drop `FOOTPRINT_ITERS`).

## Install

### macOS

```sh
npm install -g footprint-trace
```

or from source:

```sh
git clone https://github.com/Amanlabh/footprint.git
cd footprint
python3 footprint.py setup
```

### Linux

```sh
npm install -g footprint-trace      # or the git clone above
```

First run installs the torch backend (one-time, ~2 GB). CUDA GPU picked up automatically.

### Windows

Use PowerShell (Python 3 from python.org or the Microsoft Store):

```powershell
npm install -g footprint-trace
```

Same as Linux: full trace/collect/train/serve via the torch backend. WSL2 also works.

## Getting started

**1. Arm tracing — before you start Claude.**

```sh
footprint trace
```

Claude Code already logs every session; the trace marker makes footprint train
only on sessions from this point on. (Skip this step — or delete
`~/.claude/footprint-trace` — to train on your entire history instead.)

**2. Use Claude Code normally.**

```sh
claude
```

Every session (your prompts, Claude's replies, tool calls) is captured automatically.

**3. Collect and train.**

```sh
footprint collect     # transcripts -> data/train.jsonl + data/valid.jsonl
footprint train       # LoRA fine-tune (~10 min, downloads ~1 GB base model first time)
```

**4. Install the always-on server.**

```sh
footprint install
```

This builds the `footprint` model in [Ollama](https://ollama.com/download): your adapter,
baked into Ollama's `qwen2.5-coder:1.5b` file (newer Ollama no longer loads separate LoRA adapters). Ollama starts at login, so you never run a
server by hand. A new live adapter (`train`, `adapter use`) rebuilds it. It also wires up OpenCode:

- provider `footprint` at `http://127.0.0.1:11434/v1`
- a `/footprint <task>` command inside OpenCode

**5. Claude quota over? Keep going.**

Open OpenCode and type:

```
/footprint fix the failing test in auth.py
```

Or point any OpenAI-compatible tool at the server:

| Tool | Setting |
|---|---|
| **Cursor** | Settings → Models → OpenAI base URL `http://127.0.0.1:11434/v1`, any API key, add model `footprint` |
| **Codex CLI** | custom provider with that base URL in `~/.codex/config.toml` |
| **anything else** | base URL `http://127.0.0.1:11434/v1`, API key: none |

## Commands

| Command | What it does |
|---|---|
| `footprint` | banner + status |
| `footprint trace` | arm tracing (run before starting Claude) |
| `footprint collect [dir]` | parse transcripts of a project (default: current dir; unknown dir = all projects) |
| `footprint train` | LoRA fine-tune on collected data |
| `footprint eval` | test loss + perplexity of the trained adapter on held-out data (lower = better) |
| `footprint install` | serve via Ollama (model `footprint`) + OpenCode integration |
| `footprint context install` | continuity: new Claude Code sessions start with the previous session's state (goal, files, todos, last error, where it ended) via a SessionStart hook; OpenCode via plugin (+ `/continue` for open sessions); works both ways |
| `footprint switch list` | this project's recent Claude Code sessions with ids, age, message count, topic |
| `footprint switch <id>` | open a specific one (first 8 chars of the id are enough) |
| `footprint switch` | open this project's latest Claude Code chat in OpenCode — the full conversation (prompts, replies, tool calls), not a summary |
| `footprint context` | preview what the next session will be handed |
| `footprint serve` | rebuild the Ollama model `footprint` from the live adapter (`install` and `adapter use` do this) |
| `footprint status` | model, example count, adapter, tracing, server state |

## Configuration

| Env var | Default | |
|---|---|---|
| `FOOTPRINT_MODEL` | `mlx-community/Qwen2.5-Coder-1.5B-Instruct-4bit` (mac) / `Qwen/Qwen2.5-Coder-1.5B-Instruct` | any chat model of the backend |
| `FOOTPRINT_ITERS` | auto | training iterations (unset = `EPOCHS` passes over the train set, capped at `ITERS_CAP`) |
| `FOOTPRINT_EPOCHS` | `2` | passes over the data when `FOOTPRINT_ITERS` is unset |
| `FOOTPRINT_LORA_LAYERS` | `half` | LoRA on the last half of the layers (`all`, or a number) |
| `FOOTPRINT_GRAD_CKPT` | `auto` | `on` / `off`; auto estimates training memory vs RAM, and an out-of-memory crash retries with it on |
| `FOOTPRINT_MAX_SEQ` | from RAM | max tokens per lesson; unset = what this machine can train without swapping (8 GB → 1792, 16 GB → 4096). Longer lessons lose their oldest context, never the answer |
| `FOOTPRINT_STEP_BUDGET` | `300` | most lessons `train` picks = most steps it runs. Training time stops growing with your history |
| `FOOTPRINT_SELECT` | `on` | `off` = train on every lesson (the old behaviour) |
| `FOOTPRINT_PATIENCE` | `2` | stop when the validation loss hasn't improved for this many checks in a row |
| `FOOTPRINT_COMPRESS` | off | `llmlingua` = shorten long tool outputs in train lessons with LLMLingua-2 (`pip install llmlingua`); `ctxprune` = the same call through a CPU-only drop-in (`pip install ctxprune`, ~143 MB model, never drops identifiers, paths or numbers). Opt-in: check the test loss |
| `FOOTPRINT_MIN_EVAL` | `10` | validation/test examples `collect` aims for; below it, `train` skips early stop |
| `FOOTPRINT_ITERS_CAP` | `2000` | ceiling on auto iterations |
| `FOOTPRINT_BATCH` | `1` | batch size for train + eval |
| `FOOTPRINT_TEST_BATCHES` | `25` | batches scored by `eval` (`-1` = whole test split) |
| `FOOTPRINT_OLLAMA_BASE` | from `FOOTPRINT_MODEL` (`qwen2.5-coder:1.5b`) | Ollama base model the adapter is applied to |
| `OLLAMA_HOST` | `127.0.0.1:11434` | where Ollama listens |
| `FOOTPRINT_NUM_CTX` | `32768` (16 GB+ RAM) / `16384` | context of the Ollama model; OpenCode's first prompt is ~12k tokens |
| `FOOTPRINT_KEEP_ALIVE` | `30m` | how long the model stays loaded after your last OpenCode message |
| `FOOTPRINT_CONTEXT_CAP` | `4000` | max chars of previous-session state injected (~1k tokens) |
| `FOOTPRINT_CONTEXT_MAX_AGE_H` | `168` | previous session older than this = stale, nothing injected |

`footprint train` fits to your machine (on 8 GB RAM, long lessons are shortened from the oldest context) and to your longest lesson, shows `step 40/126 · 32% · ~15 min left`,
and resumes from its last checkpoint if it was stopped (Ctrl-C, sleep, crash) — just run it again.

### Which lessons get trained on

With more lessons than `FOOTPRINT_STEP_BUDGET`, `train` picks the ones that teach the most (train split only):

1. **quality** — empty answers and refused file-tool calls are dropped
2. **near-copies** — same ask + same answer up to numbers, paths, hashes
3. **surprise** — the untrained model tries every lesson once; what it already gets right has nothing to teach
4. **spread** — the pick covers every kind of behaviour instead of 200 lookalike shell commands

Then it trains one pass over the pick and stops early once the validation loss stops improving.

## Troubleshooting

- **`no transcripts found`** — either you haven't used Claude Code in this project, or the trace marker is newer than all sessions. Chat first, or `rm ~/.claude/footprint-trace`.
- **server not responding** — footprint is served by Ollama: start the Ollama app (or `ollama serve`), then `footprint serve` to rebuild the model. `ollama list` should show `footprint`.
- **backend import fails** (`mlx_lm` / `torch`) — re-run `footprint setup`.
- **quality is rough** — more data beats more iterations: keep tracing, re-collect, re-train. 1.5B is small; try `FOOTPRINT_MODEL=mlx-community/Qwen2.5-Coder-7B-Instruct-4bit` if you have ≥16 GB RAM.

## Privacy

Everything stays on your machine. `data/` (your transcripts) and `adapters/`
(weights trained on them) are gitignored — never commit or publish them.

## License

MIT — see [LICENSE](LICENSE).
