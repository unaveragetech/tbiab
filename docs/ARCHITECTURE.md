# Architecture

This describes how TBIAB/Allby is put together, at the level that matters for understanding its behavior and
trade-offs — without naming the specific foundation weights inside it (see the note in the main README on why).

## The two stages

```
  user question
       │
       ▼
┌─────────────────┐     picks a "route" (recall / compute / deduce / tool / chain /
│ Prompt Projector │ ──  explain / open-ended / identity / roleplay / support / ...)
└─────────────────┘     and hands the reasoning core a strategy prompt + length budget
       │
       ▼
┌─────────────────┐     reasons privately in a scratchpad (tool planning, arithmetic,
│ Reasoning Core   │ ──  multi-step logic), then produces a worked-out conclusion.
└─────────────────┘     The scratchpad is never the final answer.
       │
       ▼
┌─────────────────┐     a small, fast writer model renders the VISIBLE answer by
│ Writer / Body    │ ──  denoising a block of masked positions in parallel, biased
└─────────────────┘     toward (not forced to) the reasoning core's conclusion.
       │
       ▼
   visible answer
```

### The prompt projector

Before the reasoning core sees a question, a lightweight embedding-based classifier (plus a handful of
explicit pattern rules checked first, for cases a classifier shouldn't have to guess at — like "this text
contains an explicit numbered `Step N:` marker") decides which of several **situations** the question falls
into: a simple recall/fact lookup, an arithmetic computation, a logical deduction, a tool call, a multi-step
chain step, an open-ended explanation, a creative/roleplay request, an identity question about the assistant
itself, and a few others. Each situation gets its own strategy prompt (what the reasoning core should prioritize)
and its own answer-length budget, rather than one generic "be helpful" instruction covering every case equally
badly.

This matters because a one-word factual answer, a four-step tool-calling sequence, and an open-ended
explanation genuinely need different amounts of thinking budget and different final-answer shapes — routing
that decision up front, instead of letting one undifferentiated prompt try to cover all of them, is a
meaningfully different design choice from most single-prompt chat assistants.

### The reasoning core

Thinks in a visible-to-the-system (but not necessarily visible-to-the-user) scratchpad with **dynamic budget
forcing**: it reasons until it naturally finishes, or until a token budget for its *route* is hit, at which
point its scratchpad is closed and it's required to answer from what it has rather than being allowed to run
indefinitely. Three self-monitoring signals cut this phase short safely before the budget: if it's silently
stalled (no output for a timeout window), if it's visibly looping (repeating itself), or if it naturally
concludes. Each is handled distinctly, so a stall doesn't look identical to a natural finish in the system's own
telemetry.

At higher effort settings, the reasoning core can additionally:
- **Decompose a multi-part request** into independent sub-questions, each answered by a focused sub-agent with
  its own fresh context (never bleeding another sub-agent's work into its own), with findings handed back to the
  main reasoning pass to incorporate.
- **Run a self-check pass** on its own draft answer before finalizing — a focused "here's a draft, check it
  carefully" re-prompt with its own short scratchpad.

### The writer ("body")

This is the part that's least like a standard chat model. Instead of generating the visible answer one token
at a time, left to right, the writer:

1. Lays out a fixed-size block of masked positions for the answer.
2. Each pass, predicts a distribution over every masked position *simultaneously*, and commits the
   highest-confidence predictions in parallel (not all of them — only the ones confident enough, or up to a
   per-pass cap), leaving the rest masked for the next pass.
3. Repeats until every position is committed or an end marker is reached.
4. Optionally **revises**: re-masks the least-confident already-committed tokens in a finished block and
   re-predicts them with the full context of everything else already visible — a second look, in effect.

Layered on top of that raw denoising process are two mechanisms that connect the writer back to the reasoning
core's conclusion, without forcing a literal copy:

- **Copy bias**: every token that appears in the reasoning core's conclusion (and the end-of-answer marker) gets
  a logit boost during the writer's own free generation, so it's nudged toward restating the conclusion rather
  than drifting from it — but it can still disagree if its own prediction is confident enough.
- **Coarse-to-fine draft projection**: the reasoning core's conclusion is laid directly over the answer's masked
  positions as a draft. Any position where the writer's own prediction *agrees* with that draft gets committed
  immediately, in parallel, regardless of pass order — so an agreed-upon answer can land in one or two passes
  instead of one pass per token. Disagreements are still denoised normally.

If the writer's free (biased, not forced) attempt still ends up disagreeing with the reasoning core's actual
conclusion once it's finished, the system can fall back to a **faithful mode**: a second pass where every answer
position is constrained to only the conclusion's own tokenization (then an end marker), so the output exactly
reproduces the conclusion verbatim. This is the fallback that was costing unnecessary latency before a recent
fix — see `DISCOVERIES.md`.

## Effort tiers

The same model, same weights, same pipeline — but how hard it works is a selectable dial, not a fixed
constant. Lower tiers skip self-verification and decomposition entirely and cap the reasoning core's thinking
budget tightly; higher tiers add self-checking, multi-part decomposition, and additional writer revision passes,
at a real and significant latency cost. This is exposed as a simple per-request model-name suffix, so a client
picks the effort level per call rather than the system having one fixed personality.

## Working memory (not long-term memory)

A lightweight, in-process memory system augments a *single run*: it tracks what's already been concluded and
what tools have already been called earlier in the same conversation, and surfaces the relevant pieces back to
the reasoning core when a later step needs them — without re-deriving earlier results from scratch. Critically,
this is explicitly **not** a persistent knowledge store: nothing survives a process restart, by design. Its job
is continuity within a task, not accumulating facts across sessions. Entries are kept encoded in memory (not as
plaintext) and are written on a background thread so storing a new entry never blocks the reply that triggered
it, while recall stays synchronous and fast enough to use on every turn.

## Packaging

The shipped build is a single frozen executable bundling: the serving layer, the inference engine for the
reasoning core, the writer model's runtime, and all of Allby's own code and model-adjacent assets — the latter
sealed in an encrypted, in-house encoded form rather than shipped as plain, readable source or a plain
on-disk model file. The goal is that running TBIAB never requires a separate install step, model download, or
configuration pass: the executable already *is* the fully configured system.
