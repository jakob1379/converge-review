# Experiment 005 · GPT-6.2 Sol validation run

Recorded on 2026-12-16 in Asia/Bangkok (UTC+07:00). This run contains **91 / 181 findings** across 28 complete PR ledgers. The comparison covers **91** findings.

## Pins and isolation

| Item | Value |
| --- | --- |
| Source repository | `jakob1379/converge-review` |
| `git rev-parse HEAD` before execution | `e633427bc802d4243341e64cc91ded0174c36eed` |
| `codex --version` | `codex-cli 0.169.0` |
| Requested model and reasoning effort | `gpt-6.2-sol` / `high` |
| Provider-resolved model ID | Unavailable in retained usage events |
| Runtime | ChatGPT subscription, Ubuntu 24.04.5 on WSL2, Bubblewrap outer isolation, Codex read-only sandbox |
| Linux `verify.py` SHA-256 | `c4158585e46f79d6a8c45c26a0ee08da5f75b0bfc246435b7498198100dcc603` |
| Fixed sample SHA-256 | `48254a6eccedc13b103fd26c143b15c7e75144381777f625ef8c68a28e00aa20` |
| Frozen raw result commit | `5cb4e7d5ce6ce15f44e846e38221f1a8c2cf4a35` |

The December 16 preflight verified a successful file read, a denied write and an inaccessible out-of-scope file inside the runner. All 48 staged sample ledgers matched the pinned Git bytes, and all 50 cached PR merge bases matched. The four pilot verdicts and their ledger retained their original SHA-256 values. Claude comparison data was opened after the raw commit. The Gemini PR stayed unopened during preparation.

## Client agreement and protocol deviations

The December 6 pilot used Sol under an internal owner waiver before the exact model ID was communicated to Jakob. The December 16 resumption instruction records Jakob's subsequent acceptance of Sol, permission to continue within the unused subscription allowance at zero additional cost, and acceptance of partial results. An earlier internal waiver on the budget step preceded that agreement. The continuation began on December 16.

The continuation used the verifier’s existing `--only` option in manifest order to check usage between PR batches. README step 9 describes one unfiltered invocation. After batch 08, dispatch paused until the delayed quota response arrived at 18:09:31 ICT. The guest retained its 17:52 ICT boot. Per-PR concurrency was then reduced to two to limit memory pressure.

## Commands and execution record

Inside the isolated runner, the working directory was `/home/slop/exp005/pilot` and `BENCH_WORK` was `/home/slop/exp005/work-sol`. `RUN` was `/home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06`.

### Pilot (December 6)

```bash
python verify.py --cli codex --model gpt-6.2-sol --effort high \
  --ledgers validation/sample --out "$RUN" --only calcom__cal.com__8330
```

The first attempt started at 13:41:26 ICT. The WSL guest restarted after four child launches. The first resume dispatch failed with `Wsl/Service/E_UNEXPECTED` before the shell started. The interrupted attempt produced zero verdicts, and its usage is unknown. The successful retry ran 13:45:56–13:46:53 ICT. The verifier, log pipeline and all four child exits observed by an external process trace were `0`.

### Sol continuation (December 16)

| Batch | Start (ICT) | End (ICT) | Verifier / log exit | 5-hour / weekly used (%) after batch |
| --- | --- | --- | ---: | ---: |
| 01 | 2026-12-16T17:54:07+07:00 | 2026-12-16T17:55:56+07:00 | 0 / 0 | 11 / 69 |
| 02 | 2026-12-16T17:56:54+07:00 | 2026-12-16T17:58:05+07:00 | 0 / 0 | 22 / 71 |
| 03 | 2026-12-16T17:58:10+07:00 | 2026-12-16T17:59:28+07:00 | 0 / 0 | 29 / 72 |
| 04 | 2026-12-16T17:59:34+07:00 | 2026-12-16T18:00:57+07:00 | 0 / 0 | 33 / 72 |
| 05 | 2026-12-16T18:01:01+07:00 | 2026-12-16T18:02:55+07:00 | 0 / 0 | 46 / 74 |
| 06 | 2026-12-16T18:03:01+07:00 | 2026-12-16T18:04:47+07:00 | 0 / 0 | 54 / 76 |
| 07 | 2026-12-16T18:04:54+07:00 | 2026-12-16T18:06:09+07:00 | 0 / 0 | 56 / 76 |
| 08 | 2026-12-16T18:06:17+07:00 | 2026-12-16T18:08:15+07:00 | 0 / 0 | 60 / 77 |
| 09 | 2026-12-16T18:10:21+07:00 | 2026-12-16T18:11:50+07:00 | 0 / 0 | 70 / 78 |
| 10 | 2026-12-16T18:11:53+07:00 | 2026-12-16T18:12:50+07:00 | 0 / 0 | 75 / 79 |
| 11 | 2026-12-16T18:12:54+07:00 | 2026-12-16T18:13:36+07:00 | 0 / 0 | 77 / 79 |
| 12 | 2026-12-16T18:13:42+07:00 | 2026-12-16T18:14:52+07:00 | 0 / 0 | 81 / 80 |
| 13 | 2026-12-16T18:14:56+07:00 | 2026-12-16T18:16:16+07:00 | 0 / 0 | 87 / 81 |
| 14 | 2026-12-16T18:16:20+07:00 | 2026-12-16T18:16:59+07:00 | 0 / 0 | 92 / 82 |

```bash
# Batch 01
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only keycloak__keycloak__37429 2>&1 | tee -a "$RUN/verify.log"

# Batch 02
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only keycloak__keycloak__37634 keycloak__keycloak__38446 2>&1 | tee -a "$RUN/verify.log"

# Batch 03
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only keycloak__keycloak__36880 keycloak__keycloak__37038 2>&1 | tee -a "$RUN/verify.log"

# Batch 04
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only keycloak__keycloak__33832 keycloak__keycloak__40940 2>&1 | tee -a "$RUN/verify.log"

# Batch 05
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only getsentry__sentry__93824 ai-code-review-evaluation__sentry-greptile__5 2>&1 | tee -a "$RUN/verify.log"

# Batch 06
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only ai-code-review-evaluation__sentry-greptile__1 grafana__grafana__97529 2>&1 | tee -a "$RUN/verify.log"

# Batch 07
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only getsentry__sentry__80168 getsentry__sentry__80528 2>&1 | tee -a "$RUN/verify.log"

# Batch 08
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only getsentry__sentry__77754 getsentry__sentry__95633 2>&1 | tee -a "$RUN/verify.log"

# Batch 09
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --jobs 2 --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only ai-code-review-evaluation__sentry-greptile__2 ai-code-review-evaluation__sentry-greptile__3 2>&1 | tee -a "$RUN/verify.log"

# Batch 10
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --jobs 2 --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only grafana__grafana__103633 getsentry__sentry__67876 2>&1 | tee -a "$RUN/verify.log"

# Batch 11
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --jobs 2 --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only keycloak__keycloak__32918 grafana__grafana__94942 2>&1 | tee -a "$RUN/verify.log"

# Batch 12
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --jobs 2 --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only grafana__grafana__90939 grafana__grafana__80329 2>&1 | tee -a "$RUN/verify.log"

# Batch 13
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --jobs 2 --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only grafana__grafana__90045 grafana__grafana__106778 2>&1 | tee -a "$RUN/verify.log"

# Batch 14
python3 verify.py --cli codex --model gpt-6.2-sol --effort high --jobs 2 --ledgers validation/sample --out /home/slop/exp005/pilot/validation/runs/flamehaven-gpt-6.2-sol-2026-12-06 --only grafana__grafana__107534 grafana__grafana__79265 2>&1 | tee -a "$RUN/verify.log"
```

All 14 continuation batches finished with verifier and log exits of 0. The continuation produced zero finding failure markers and required zero finding retries. The delayed quota response followed a completed batch and triggered a dispatch pause.

Active continuation batch time totaled 1,131 seconds. The successful pilot took 57 seconds. The run stopped at 92% five-hour usage, with 82% weekly usage. The next five-finding PR fell outside the remaining headroom under the estimate derived from observed batches. The client accepted partial delivery.

## Token usage

| Metric | Completed pilot | Continuation | Recorded total |
| --- | ---: | ---: | ---: |
| Input tokens | 408,853 | 12,159,086 | 12,567,939 |
| Cached input (included in input) | 351,232 | 10,137,227 | 10,488,459 |
| Non-cached input | 57,621 | 2,021,859 | 2,079,480 |
| Output tokens | 2,474 | 65,848 | 68,322 |
| Reasoning output (included in output) | 452 | 8,016 | 8,468 |
| Input and output total | 411,327 | 12,224,934 | 12,636,261 |

Usage comes from the Codex usage event retained by the original verifier. The first interrupted pilot had unmeasured usage. Every retained Sol verdict includes measured input and output tokens.

The subscription meter moved from 3% to 92% on the five-hour window and from 68% to 82% on the weekly window. The observed paid credit balance was zero. Batch admission used subscription meter changes and accounted for in-flight work. Token totals use a separate unit.

## Comparison and coverage

After committing the raw run, the pinned comparison script was executed from `benchmark` with Python 3.12 in UTF-8 mode. Its stdout was saved as `external.txt`. The first attempt stopped at import because the worktree lacked the benchmark's vendor dependency. The successful attempt used the source analysis module from the already prepared vendor checkout pinned at `e616e849755441da38f18bf3adba2c9583b03803`.

```powershell
python -I -X utf8 experiments/005-pooled-truth/run.py external validation/runs/flamehaven-gpt-6.2-sol-2026-12-06
```

Across 91 comparable findings, agreement with Fable was 94.5% (Cohen’s κ 0.73) and agreement with Opus was 93.4% (κ 0.66). The comparison data contain per-tool denominators and confirmed shares. The statistics describe the observed subset processed in manifest order. 90 findings remain.

[CLI comparison](external.txt) · [Comparison data](comparison.json) · [HTML report](report.html)
