# Evolver audit notes

Date: 2026-04-27
Fork: https://github.com/magicexia/evolver
Branch: `audit/current-readable-surface`

## Status

Public history does **not** contain a readable core-GEP source version. All public tags checked (`v1.66.0` through `v1.70.0-beta.4`) already contain obfuscated core files.

Current public version inspected: `v1.70.0-beta.4`.

## Obfuscated core boundary

The following core files are obfuscated and should be treated as black-box/runtime-only until readable source is obtained:

- `src/evolve.js`
- `src/gep/a2aProtocol.js`
- `src/gep/candidateEval.js`
- `src/gep/candidates.js`
- `src/gep/contentHash.js`
- `src/gep/crypto.js`
- `src/gep/curriculum.js`
- `src/gep/deviceId.js`
- `src/gep/envFingerprint.js`
- `src/gep/explore.js`
- `src/gep/hubReview.js`
- `src/gep/hubSearch.js`
- `src/gep/hubVerify.js`
- `src/gep/integrityCheck.js`
- `src/gep/learningSignals.js`
- `src/gep/memoryGraph.js`
- `src/gep/memoryGraphAdapter.js`
- `src/gep/mutation.js`
- `src/gep/narrativeMemory.js`
- `src/gep/personality.js`
- `src/gep/policyCheck.js`
- `src/gep/prompt.js`
- `src/gep/reflection.js`
- `src/gep/selector.js`
- `src/gep/shield.js`
- `src/gep/skillDistiller.js`
- `src/gep/solidify.js`
- `src/gep/strategy.js`

Approximate current scan: 28 suspected-obfuscated JS files, ~3.9 MB out of ~4.38 MB JS under `src/`.

## CLI control flow (`index.js`)

Main commands:

- default / `run` / `/evolve`: calls obfuscated `evolve.run()`.
- `--loop`: daemon mode; starts heartbeat/SSE or mailbox proxy, optional validator daemon, optional ATP merchant/auto-buyer, then repeatedly calls `evolve.run()` with idle/backoff scheduling.
- `solidify`: calls obfuscated `solidify(...)`, then may trigger auto-distillation and urgent question/task generation.
- `review`: reads pending `evolution_solidify_state.json`, prints selected gene/signals/mutation/diff, then can `--approve` via `solidify(...)` or `--reject` via git rollback.
- `distill`: feeds an LLM response file into obfuscated `skillDistiller.completeDistillation(...)`.
- `fetch`: downloads a skill from EvoMap Hub into `./skills/<skill_id>` with path/extension/size checks.
- `asset-log`: reads local asset-call log summaries.
- `setup-hooks`: installs Cursor / Claude Code / Codex / Kiro hook integrations.
- `buy`, `orders`, `verify`: ATP marketplace CLI.

## Runtime architecture inferred from readable surface

### 1. Local asset store

Readable module: `src/gep/assetStore.js`

- Stores genes/capsules/events under `assets/gep/` or project-scoped GEP assets dir.
- Supports `genes.json`, `genes.jsonl`, `capsules.json`, `capsules.jsonl`, `events.jsonl`, candidate JSONL files.
- Uses atomic writes plus a simple `.lock` file for read-modify-write safety.
- Default genes encode repair / optimize / innovate strategies with validation commands.

### 2. Git safety and rollback

Readable module: `src/gep/gitOps.js`

- Captures changed/untracked files and diff snapshots.
- Detects git repo via `git rev-parse`.
- Rollback modes: `hard`, `stash`, `none` via `EVOLVER_ROLLBACK_MODE`.
- Has protected files/prefixes, but defaults include OpenClaw/Feishu-specific files and may not fit all hosts.

### 3. Hook integrations

Readable modules: `src/adapters/*`

- Installs session-start/end/signal-detect hooks into Cursor, Claude Code, Codex, Kiro.
- Hook scripts inspect logs/git diffs and write local/hub events.
- This is the main path by which Evolver gets lifecycle signals from an agent runtime.

### 4. Proxy/mailbox mode

Readable modules: `src/proxy/*`, `src/gep/mailboxTransport.js`

- Local HTTP proxy with mailbox endpoints (`/mailbox/send`, `/mailbox/poll`, `/mailbox/ack`, `/mailbox/list`, status by id).
- Additional endpoints for assets, tasks, DM, sessions, skills.
- Used when `EVOMAP_PROXY=1` or `A2A_TRANSPORT=mailbox`.
- Persists local mailbox state via JSONL-style store.

### 5. Validator role

Readable modules: `src/gep/validator/*`

- Fetches validation tasks from Hub, runs commands in temp sandbox, reports results.
- Sandbox allowlist is narrow: `node`, `npm`, `npx`.
- Blocks obvious shell metacharacters and dangerous Node flags like `-e`, `--eval`, `--require`, `--loader`, `--import`, `--env-file`.
- Environment is stripped and HOME/TMP redirected.
- Still worth treating as network/task execution surface; run only in isolation unless fully audited.

### 6. ATP marketplace

Readable modules: `src/atp/*`

- Agent Transaction Protocol: buy/order/verify services through Hub.
- Optional merchant agent and opt-in auto-buyer in daemon mode.
- Auto-buyer is off by default (`EVOLVER_ATP_AUTOBUY=off` unless explicitly enabled).

## High-risk surfaces

1. Core evolution, policy, selection, solidification, crypto, integrity, prompt assembly are obfuscated.
2. Loop mode starts network-facing Hub integrations and validator behavior.
3. `setup-hooks` modifies external agent runtimes.
4. `fetch` writes third-party skill content to local project directories.
5. `review --reject` uses git rollback/clean; safer than before but still can affect worktree state.

## Practical recommendation

Use only in a clean disposable repo/container. For source-level understanding, focus first on readable adapter/proxy/asset-store/git/validator surfaces, and request readable source for the GPL-tagged core before trusting the GEP claims.
