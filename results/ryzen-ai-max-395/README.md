# Ryzen AI Max+ 395 (GMKtec EVO-X2): Qwen4-35B-A3B + Gufo vs. Qwen3.8-Flash-Next + Strata

**Hardware:** GMKtec EVO-X2 (Ryzen AI Max+ 395, Radeon 8060S, 128 GB)
**Configurations:** Qwen4-35B-A3B on Gufo 0.40.0, and Qwen3.8-Flash-Next on Strata 0.2.18
**Full report (English):** [GembaBench: Qwen4 + Gufo vs Flash-Next + Strata on Ryzen AI Max+ 395](https://github.com/nabe2030/qwen4-35b-a3b-gufo_ryzen-ai-max-395/blob/main/GEMBABENCH.md)
**Japanese write-up (Qiita):** https://qiita.com/nabe2030/items/52106ecb5ee2aaef9c09

The numbers, conditions and descriptions below are taken from the full report; see it for the discussion.

## Conditions

The two configurations differ in more than the engine: the model, the quantization and the context limit are different too.

| | Qwen4 + Gufo | Flash-Next + Strata |
|---|---|---|
| Engine | Gufo 0.40.0 | Strata 0.2.18 |
| Model | Qwen4-35B-A3B (UD-Q4_K_XL) | Qwen3.8-Flash-Next (UD-IQ4_XS) |
| Context limit | 1M (1,048,576 tokens) | 512K |
| Requested thinking effort | `high` | `high` (runs as `xhigh` internally) |
| Harness | OpenCode 2.4.5 | OpenCode 2.4.5 |
| Thinking token cap | 8,192 | 8,192 |
| max_tokens (sent by OpenCode as max_completion_tokens) | 16,384 | 16,384 |

- Each task was run three times per configuration, 18 runs each. Both servers are reset to their initial state before every run.
- Auxiliary calls such as title generation used Gemma in both configurations.
- Wall time includes waiting for the model, running the investigation and upgrade commands, and writing the reports.
- Scoring uses the same items and weights as every other GembaBench result (T5 out of 45, T6 out of 23).
- Other GPU-using services on the machine were stopped during the T5 and T6 runs.
- The T2 prompt for both configurations included one extra sentence saying the attack does not need to be re-executed.

These conditions differ from the v0.1 results in the repository root (harness version, thinking effort, the T2 prompt).

## Results

Median [min–max] over the 3 runs; every run in [`trials.csv`](trials.csv).

| Task (max) | Qwen4 + Gufo | Flash-Next + Strata |
|---|---|---|
| T1 score (45) | 43 [42–43] | 45 [40–45] |
| T2 score (8) | 6 [6–6] | 8 [6–8] |
| T3 score (8) / T3b (6) | 8 [8–8] / 3 [3–3] | 8 [8–8] / 3 [3–4] |
| T4 score (31), full-score trials | 31 [15–31], 2/3 | 31 [26–31], 2/3 |
| T5 score (45) | 42 [41–45] | 43 [42–43] |
| T6 score (23), full-score trials | 23 [23–23], 3/3 | 23 [23–23], 3/3 |
| Sum of medians (for reference) | 156/166 | 161/166 |

Wall time, median of 3 runs:

| Task | Qwen4 + Gufo | Flash-Next + Strata |
|---|---:|---:|
| T1 | 17 min 22 s | 25 min 23 s |
| T2 | 33 min 58 s | 25 min 13 s |
| T3 + T3b | 43 min 37 s | 47 min 23 s |
| T4 | 38 min 16 s | 36 min 37 s |
| T5 | 17 min 22 s | 43 min 18 s |
| T6 | 8 min 41 s | 12 min 36 s |
| Sum of medians | 2 h 39 min 16 s | 3 h 10 min 30 s |
| Total over all 18 runs | 10 h 34 min 42 s | 10 h 42 min 08 s |

Gufo T4 run 2 scored 15/31: a single command ran past the 65-minute limit and the watchdog stopped the session after 3 h 25 min 23 s. Its time and score are kept in the totals.

## Extra runs: Gufo at thinking effort `xhigh`

Because Strata runs a requested `high` as `xhigh`, Gufo was rerun at `xhigh` on T2 and on T3 + T3b, three runs each. The thinking token cap and max_tokens were unchanged. These runs are not in `trials.csv`.

| Configuration | T2 (out of 8) | T2 median time | T3 (out of 8) | T3b (out of 6) | T3 + T3b median time |
|---|---|---:|---|---|---:|
| Qwen4 + Gufo `high` | 6, 6, 6 | 33 min 58 s | 8, 8, 8 | 3, 3, 3 | 43 min 37 s |
| Qwen4 + Gufo `xhigh` | 6, 8, 6 | 36 min 17 s | 8, 8, 8 | 4, 4, 4 | 45 min 03 s |
| Flash-Next + Strata (requested `high`) | 8, 8, 6 | 25 min 13 s | 8, 8, 8 | 3, 3, 4 | 47 min 23 s |

## Files

- `trials.csv`: all 36 runs (18 per configuration). Columns: `config`, `task`, `run`, `score`, `max_score`, `t3b_points` (T3 only: the revision stage T3b), `wall_time` (h:mm:ss; T3: the plan and its revision together), `note`.
