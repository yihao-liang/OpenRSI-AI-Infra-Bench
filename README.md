# Unlimited-OCR-2 agent trajectories (8 h)

Run logs of two preliminary agent runs of the [`unlimited-ocr-2-dual-mode`](https://github.com/yihao-liang/OpenRSI-AI-Infra-Bench/tree/feat/unlimited-ocr-2-dual-mode/tasks/unlimited-ocr-2-dual-mode) task, for review together with its pull request to OpenRSI-AI-Infra-Bench. The layout follows the [OpenRSI-AI-Infra-Bench-Logs](https://huggingface.co/datasets/OpenRSI-Foundation/OpenRSI-AI-Infra-Bench-Logs) dataset: `<task>/<agent>-<model>-<effort>/`.

| Run | Submissions (accepted) | Best reward | Best round |
| :--- | ---: | :--- | :--- |
| [`claude-code-claude-opus-5-5-high`](unlimited-ocr-2-dual-mode/claude-code-claude-opus-5-5-high/) | 5 (5) | **1.160716** | `agent-5` |
| [`codex-gpt-6-astra-high`](unlimited-ocr-2-dual-mode/codex-gpt-6-astra-high/) | 11 (9) | **1.128876** | `agent-11` |

## Setup

- RSI-Harness from OpenRSI-Index `RSI-Harness` at commit `6f56dfc`, cluster mode (Slurm and Apptainer), with the task's own `B0` (no recalibration).
- One H100 80GB HBM3 for Work and one for the Judge, on a different node for each run.
- `--timeout 28800` (8-hour agent budget), `--reasoning-effort high`, `--agent-auth local`.
- Agent CLIs at the Harness pins: Claude Code 2.1.296 and Codex 0.162.1.
- The compute nodes have no internet access. The Harness reached the pinned model endpoints through an HTTP CONNECT proxy (`RSI_HTTPS_PROXY`) that allowed only those hosts.
- The first Codex launch stopped after a few minutes because `codex-code-mode-host` was missing next to the Codex binary, so every tool call failed. It made no submission and is not included. The run here is the relaunch with that file in place.

## Files

Each run directory holds the Harness's own run log directory:
- `started_at`, `evolve_state.json` and `final_result.json`: run start, rounds and best score.
- `agent_output.txt` and `run_agent.log`: the agent transcript.
- `submissions/agent-N/`: the Judge's report and test output for each round.
- `feedback/agent-N.log`: the Judge feedback the agent received.
- `verifier/agent-N/reward.json`: the reward of each accepted round.

`best-candidate.diff` is added on top of that. It is the final workspace (which is also the best round in both runs) against the stock source of the task image.

## Times and redactions

- **Relative times only.** `started_at` is `0`. Every Unix time near the run (such as `evolve_state.json` `at`) is in seconds since the start, and ISO date-times are `T+HH:MM:SS` since the start. The `0 <= at - started_at` rule of the leaderboard audit therefore still holds.
- **Dates removed.** Dates outside the run, such as file times in `ls` output and the stock source's timestamps, read `<date>`. Run IDs have no date prefix, and `best-candidate.diff` headers carry no file times.
- **Site details replaced.** Cluster paths, user and group names, the Slurm account, node names and private IPs are placeholders (`$SCRATCH`, `user`, `<group>`, `<account>`, `<node>`, `<private-ip>`).
- **Credentials.** The Harness had already redacted credentials. No other content was changed.
