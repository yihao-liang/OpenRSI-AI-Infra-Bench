# OCR serving agent trajectories

Run logs of preliminary agent runs of two OCR serving tasks, for review together with their pull requests to OpenRSI-AI-Infra-Bench. The layout follows the [OpenRSI-AI-Infra-Bench-Logs](https://huggingface.co/datasets/OpenRSI-Foundation/OpenRSI-AI-Infra-Bench-Logs) dataset: `<task>/<agent>-<model>-<effort>/`.

| Task | Run | Agent budget | Submissions (accepted) | Best reward | Best round |
| :--- | :--- | ---: | ---: | :--- | :--- |
| [`unlimited-ocr-2-dual-mode`](https://github.com/yihao-liang/OpenRSI-AI-Infra-Bench/tree/feat/unlimited-ocr-2-dual-mode/tasks/unlimited-ocr-2-dual-mode) | [`claude-code-claude-opus-5-5-high`](unlimited-ocr-2-dual-mode/claude-code-claude-opus-5-5-high/) | 8 h | 5 (5) | **1.160716** | `agent-5` |
| [`unlimited-ocr-2-dual-mode`](https://github.com/yihao-liang/OpenRSI-AI-Infra-Bench/tree/feat/unlimited-ocr-2-dual-mode/tasks/unlimited-ocr-2-dual-mode) | [`codex-gpt-6-astra-high`](unlimited-ocr-2-dual-mode/codex-gpt-6-astra-high/) | 8 h | 11 (9) | **1.128876** | `agent-11` |
| [`deepseek-ocr-2-dual-mode`](https://github.com/yihao-liang/OpenRSI-AI-Infra-Bench/tree/feat/deepseek-ocr-2-dual-mode/tasks/deepseek-ocr-2-dual-mode) | [`claude-code-claude-opus-5-5-high`](deepseek-ocr-2-dual-mode/claude-code-claude-opus-5-5-high/) | 4 h | 1 (1) | **1.302688** | `agent-1` |

## Setup

- RSI-Harness from OpenRSI-Index `RSI-Harness` at commit `6f56dfc`, cluster mode (Slurm and Apptainer), with the task's own `B0` (no recalibration).
- One H100 80GB HBM3 for Work and one for the Judge, on a different node for each run.
- `--timeout 28800` (8-hour agent budget) for Unlimited-OCR-2 and `--timeout 14400` (4-hour agent budget) for DeepSeek-OCR-2, with `--reasoning-effort high` and `--agent-auth local`. The 4-hour DeepSeek-OCR-2 run checks that the task works end to end; it is not a leaderboard run.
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

`best-candidate.diff` is added on top of that. It is the code of the best round against the stock source of the task image, over the paths the Judge reported as changed.
- **Unlimited-OCR-2:** the final workspace, which is also the best round in both runs.
- **DeepSeek-OCR-2:** the agent kept working after its only submission, so the final workspace is not what the Judge scored. The diff is rebuilt from the final workspace by undoing the one later edit to `models/deepseek_ocr.py` (three text replacements, recorded in `agent_output.txt` after the `rsi-submit` call). The Judge stores no digest of the candidate, so this rebuild cannot be checked against one. A tuned MoE Triton config that the agent wrote afterwards was never submitted and is not in the diff.

## Times and redactions

- **Relative times only.** `started_at` is `0`. Every Unix time near the run (such as `evolve_state.json` `at`) is in seconds since the start, and ISO date-times are `T+HH:MM:SS` since the start. The `0 <= at - started_at` rule of the leaderboard audit therefore still holds.
- **Dates removed.** Dates outside the run, such as file times in `ls` output and the stock source's timestamps, read `<date>`. Run IDs have no date prefix, and `best-candidate.diff` headers carry no file times.
- **Site details replaced.** Cluster paths, user and group names, the Slurm account, node names and private IPs are placeholders (`$SCRATCH`, `user`, `<group>`, `<account>`, `<node>`, `<private-ip>`).
- **Credentials.** The Harness had already redacted credentials. No other content was changed.
