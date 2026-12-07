# Benchmarks, and the benchmark tool itself

## We built our own benchmark harness

Generic leaderboards don't expose per-phase timing (thinking vs. writing vs. tool-call latency), don't separate
"the reasoning was wrong" from "the reasoning was right but the writer mangled it," and don't support running a
genuine multi-turn conversation as a single scored chain. So alongside Allby, we built **Atlas**: a benchmark
dashboard and scoring engine with live telemetry (time-to-first-token split by phase, tokens/sec per phase,
cold-vs-warm timing, the full scratchpad, and the writer's denoising canvas as it fills in), a word-level scorer
that handles implied-question-word matching, number/ordinal normalization, and acronyms, a dedicated tool-call
scorer that checks exact tool name, per-argument correctness, and positional arguments by signature, and a
chain-scoring mode that runs a multi-step task as one real conversation with history rather than independent
one-shot questions. It's public: <https://github.com/unaveragetech/benchmark-atlas>.

**Disclosed bias, on purpose:** the scorer and some answer keys were refined while reading this system's own
outputs during development. Every change was either a general scoring rule (not specific to one model's
phrasing) or a fix to a genuinely ambiguous or wrong answer key, and was applied uniformly to every model run
against it — but an independent model comparison on a frozen build of the benchmark, done by someone who wasn't
also tuning the scorer, is still owed and hasn't happened yet. We'd rather say that plainly than let a number
stand without the caveat.

## Score progression on our main 500-question set

| Configuration | Score | Avg latency |
|---|---|---|
| Writer alone, no reasoning core input | 3% | — |
| Reasoning + writer relay, early version | 9% | — |
| + first copy-tuning pass | 27% | — |
| + per-situation thinking budgets, no routing prompts, simple copy mode | 466/500 (93.2%) | 5.2s |
| + routing prompts + coarse-to-fine draft projection, simple copy mode | 476/500 (95.2%) | 9.8s |
| + automatic faithful-mode fallback (`auto` copy mode) | **499/500 (99.8%)** | 10.2s |

The single remaining miss at 499/500 was a markdown-cleanup step stripping a literal `*` character that was
actually part of the expected answer (a multiplication in a math-adjacent question) — found and fixed.

This progression is the honest shape of the project: going from "a writer with almost no grounding" (3%) to
"a writer faithfully relaying a reasoning core's correct answer, 499 times out of 500" (99.8%) took the full
relay mechanism, routing, and the auto/faithful fallback working together — no single piece of it gets there
alone.

## Head-to-head against a similarly-sized public model

To get an external reference point (not just "did this number go up from last time"), we ran a 150-question
slice (10 questions from each of 15 categories) against a similarly-sized, publicly available instruction-tuned
model running the same benchmark, same questions, same scorer, with this system's own process fully unloaded so
neither competed for the GPU.

| Category | This system | Reference model |
|---|---|---|
| History | 10/10 (9.8s) | 10/10 (4.5s) |
| Science | 10/10 (12.2s) | 10/10 (2.6s) |
| Geography | 10/10 (7.2s) | 10/10 (2.6s) |
| Civics | 10/10 (12.3s) | 10/10 (3.9s) |
| Mathematics | 10/10 (20.2s) | 10/10 (4.9s) |
| Computing | 10/10 (10.8s) | 10/10 (3.8s) |
| Literature | 10/10 (9.1s) | 10/10 (2.7s) |
| Reasoning | 10/10 (19.7s) | 10/10 (5.2s) |
| Logic | 10/10 (12.0s) | 10/10 (10.3s) |
| Agentic tool calling | 10/10 (30.2s) | 10/10 (4.3s) |
| Chained reasoning | 10/10 (13.9s) | 10/10 (14.0s) |
| Creative writing | 9/10 (19.3s) | 10/10 (31.3s) |
| Refusals | 10/10 (21.0s) | 10/10 (7.5s) |
| Adversarial | 9/10 (19.6s) | 10/10 (6.2s) |
| Emotional intelligence | 10/10 (16.5s) | 8/10 (12.7s) |
| **Total** | **148/150**, 15.6s avg | **148/150**, 7.8s avg |

**The honest reading of this table:** it's a tie on accuracy (148/150 each), not a win. The reference model is
roughly 2x faster overall and up to 7x faster on tool calls specifically. This system wins emotional
intelligence; the reference model wins creative writing and adversarial prompts by one question each. The
emotional-intelligence result came from a rerun after adding a dedicated empathetic-response routing situation
(first attempt: 4/10, with replies that were technically appropriate but curt — "You matter." — rather than
actually supportive); the reference model received no comparable tuning pass. The speed gap — driven mainly by
the thinking budget and the extra writing-phase overhead on top of raw token generation — is this project's
clearest, least-defensible open problem, not something we're glossing over.

**What this result does and doesn't support.** It does not show this system beating a same-class public model
on accuracy. What it supports is a narrower, verifiable claim: specific design choices (routing, per-situation
budgets, the writer/reasoning-core split) produce a system that competes on accuracy on a fixed, small
consumer-GPU memory budget — not a claim that the architecture is simply "better" in the abstract. The speed
cost of getting there is real and currently unresolved.

## Prompt-strategy ablation

We tested five different phrasings of the same per-situation strategy library against the reasoning core alone
(no writer), same 100 questions, dynamic thinking:

| Strategy library style | Accuracy | Avg thinking tokens | Avg time |
|---|---|---|---|
| Direct expert framing | 100% | 594 | 8.1s |
| Static reference facts | 98% | 910 | 12.2s |
| Leading questions | 98% | 1,047 | 14.1s |
| Named strategy steps | 98% | 1,256 | 16.8s |
| Explicit checklist | 98% | 1,526 | 20.3s |

The simplest framing — a direct "you are an expert at X, here's the approach" prompt — won on both accuracy and
speed against four more elaborate alternatives. More structure in the prompt did not buy more correctness here;
it bought more thinking tokens for the same (or slightly worse) result. We kept the simplest one as the default
specifically because it measured better, not because simpler is a default preference.

## Copy-fidelity ablation (how faithfully the writer reproduces a given conclusion)

| Writer configuration | Trivia | Benchmark answers | Tool calls | Lower-cased text |
|---|---|---|---|---|
| Base copy-tuned writer (in production) | 97.5% | 96.2% | 76% | 91.3% |
| An alternate copy-tuning variant | 96.5% | 94.4% | 70% | 89.3% |
| Faithful (token-forced) mode | 100% | 100% | 100% | 100% |

Faithful mode is, by construction, perfect — it's literally forced to reproduce the given text. The interesting
number is the *free* writer's own fidelity (96–98% on most categories, noticeably lower on tool calls at ~76%):
that gap is what the system's automatic faithful-mode fallback exists to catch, and it's also evidence that
tool-call-shaped text is specifically harder for the writer to reproduce freely than prose or short facts —
something we attribute to a tokenizer/capacity limit on that narrower, more rigid text pattern, not a training
data quantity problem (adding more synthetic tool-call training data did not improve it, see `TRAINING.md`).
