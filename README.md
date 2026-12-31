---
license: mit
pretty_name: Terminal-Bench 4.1 + Terminal-Bench-Science — Codex CLI + Muse Glimmer 1.5 rollouts
tags:
  - terminal-bench
  - terminal-bench-science
  - codex-cli
  - muse-glimmer-1.5
  - agent-rollouts
---

# Terminal-Bench 4.1 + Terminal-Bench-Science — Codex CLI + Muse Glimmer 1.5 rollouts

A small, reproducible **pilot** of [Terminal-Bench 4.1](https://github.com/laude-institute/terminal-bench) and [Terminal-Bench-Science](https://github.com/laude-institute/terminal-bench-science) tasks run with **Codex CLI** driving locally deployed **Meta Muse Glimmer 1.5** (30B dense).

This is **not** the full 164-task benchmark. It contains 12 scored rollouts (10 from Terminal-Bench 4.1 and 2 from Terminal-Bench-Science) collected on 2026-12-31 as a feasibility pilot. Every completed rollout retains the ATIF trajectory, native Codex session log, raw Codex JSONL output, verifier output, and collected artifacts.

## Results

| Benchmark | Task | Codex | Reward | Steps | Input tokens | Cached input | Output tokens |
|---|---|---|---:|---:|---:|---:|---:|
| terminal-bench | embedding-drift-monitor | 0.175.0 | **1.0** | 15 | 123,984 | 116,896 | 4,556 |
| terminal-bench | embedding-drift-monitor (sample 2, RTX 5090) | 0.180.0 | **1.0** | 17 | 176,267 | 154,525 | 6,010 |
| terminal-bench | html-js-filter | 0.175.0 | 0.0 | 6 | 25,323 | 24,800 | 4,925 |
| terminal-bench | music-harmony | 0.175.0 | 0.0 | 22 | 217,900 | 205,493 | 1,906 |
| terminal-bench | mvcc-lsm-compaction | 0.175.0 | 0.0 | 12 | 82,813 | 75,763 | 2,132 |
| terminal-bench | payments-pipeline-fix | 0.175.0 | 0.0 | 31 | 503,225 | 487,447 | 11,161 |
| terminal-bench | session-window-debug | 0.175.0 | 0.0 | 11 | 96,372 | 90,800 | 4,743 |
| terminal-bench | vllm-deepseek-streaming | 0.180.0 | 0.0 | 24 | 309,989 | 287,248 | 6,048 |
| terminal-bench | data-anonymization | 0.180.0 | 0.0 | 30 | 491,250 | 470,144 | 9,843 |
| terminal-bench | protein-autointerp-disulfide | 0.180.0 | 0.0 | 64 | 930,600 | 915,564 | 9,260 |
| terminal-bench-science | ehr-error-detection | 0.175.0 | 0.0 | 45 | 2,228,939 | 2,158,580 | 22,238 |
| terminal-bench-science | symbolic-regression | 0.175.0 | 0.0 | 45 | 592,210 | 570,207 | 11,131 |

- **Pass rate on scored rollouts:** 2/12 = 16.7% (pass@1, embedding-drift-monitor passed twice on two samples/setups)
- `music-harmony` has `exception_info` recorded (the trial aborted before producing `/app/harmony.mxl`; Harbor still recorded a valid 0.0 verdict).
- Input token counts are cumulative over multi-turn agent loops; 88–98% were prompt-cache hits.
- Codex CLI was upgraded from 0.175.0 to 0.180.0 midway; each trial records its exact Codex version in `manifest.json` and `result.json`.

## Harness / model setup

- **Harness:** Harbor CLI. Task containers ran with a prebuilt Linux arm64 Codex binary bind-mounted at `/usr/local/bin/codex`.
- **RTX 4080 32GB runs (first 11 scored rollouts):** Lium RTX 4080 32GB pod ($0.30/h), llama.cpp master, `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, `-c 524288 -np 2 -ngl 99 -fa on --cache-type-k q8_0 --cache-type-v q4_0 -ub 512 -t 12` (per-slot 256K context).
- **RTX 5090 32GB sample 2 (`embedding-drift-monitor`, Codex 0.180.0):** Lium RTX 5090 32GB pod ($0.50/h), **Muse Inference** with `cuda-nvfp4-text` (NVFP4 + DFlash2), served bound to localhost behind an SSH tunnel, bridged to Codex's required `/v1/responses` API through a LiteLLM 1.116 proxy (`custom_openai` → `/v1/chat/completions`) with `reasoning_effort=low` forwarded.
- **Codex CLI:** 0.175.0 for the first eight scored trials, 0.180.0 for the later four; `model_reasoning_effort=low`, OpenAI Responses API (`wire_api = "responses"`).
  - A custom `model_providers.muse` entry was used because the default OpenAI provider attempted a WebSocket Responses endpoint that neither backend serves. See `config/codex_muse.example.toml`.
- **Timeouts:** agent timeout multiplier 0.08–0.1 during the pilot; verifier timeout multipliers 0.3 on the first two jobs and default 1.0 afterwards.

### Reproduce a trial

```bash
export MUSE_API_KEY='<your-local-muse-key>'
harbor run \
  -p <task-directory> \
  --agent codex --model muse-glimmer-1.5 \
  --base-url http://<muse-host>:<port>/v1 \
  --api-format openai_responses --api-key-name MUSE_API_KEY \
  --ak reasoning_effort=low --ak config=config/codex_muse.example.toml \
  --n-concurrent 1 --jobs-dir ./runs --yes \
  --mounts '[{"type":"bind","source":"/path/to/codex","target":"/usr/local/bin/codex","read_only":true}]'
```

## Layout

```
manifest.json / manifest.jsonl     # one record per scored rollout
rollouts/<benchmark>/<task>/<trial>/
  agent/trajectory.json            # Harbor ATIF trajectory
  agent/codex.txt                  # raw Codex JSONL event stream
  agent/sessions/...jsonl          # native Codex session rollout
  artifacts/                       # files collected from the task container
  verifier/                        # reward, CTRF results, verifier stdout
  result.json                      # Harbor trial result (tokens, timing, reward)
  config.json, lock.json, trial.log
aborted/pde-discovery/             # partial logs of an aborted long-tail trial
config/codex_muse.example.toml     # minimal Codex provider config template
```

## Aborted / failed attempts

- **pde-discovery (Terminal-Bench-Science):** multiple long attempts (4080 and 5090) ran 48–60 minutes without producing `/app/pde_result.json`; one timed out at 48 minutes (`AgentTimeoutError`, 1.70M input / 14.7k output), another exited on a worker/model failure after 1.57M input. Partial logs are under `aborted/pde-discovery/`. Not included in scored rollouts.
- **cumulative-layout-shift:** the agent completed a 105-step fix (5.43M cumulative input / 32.1k output, patch saved), but the prebuilt amd64 verifier fails on macOS Docker/Rosetta with `OSError: [Errno 38] Function not implemented` from `os.pidfd_open`, so no reward was produced (`RewardFileNotFoundError`). Also one earlier attempt failed during Docker image extraction when local disk was full.
- **ehr-error-detection build attempts:** four earlier attempts failed during Docker environment build (registry token EOF / Debian apt 502 via proxy) before the agent started; the fifth attempt succeeded and is the scored rollout above.
- **Early misconfiguration:** one initial html-js-filter attempt used the default Codex provider and failed on the WebSocket Responses endpoint; it was discarded.

## Notes and limitations

- This is a **pilot**, not a leaderboard submission. Each task is `n_samples=1` except `embedding-drift-monitor` (2 samples); the official Terminal-Bench 4.1 configuration uses 5 samples per task, and full Terminal-Bench-Science has 98 tasks.
- Container egress and Docker registry/disk capacity were occasionally flaky; those failures are noted above.
- No API keys or credentials are included. Task prompts and benchmark artifacts retain their original benchmark canary strings and belong to their respective benchmark authors.

## License

Our rollout artifacts are released under MIT. Terminal-Bench and Terminal-Bench-Science tasks and verifier material remain subject to their upstream licenses.
