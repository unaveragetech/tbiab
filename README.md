# TBIAB — The Brain In A Box

**A competent model and a complete inference engine, shipped as one executable, run with one click.**

TBIAB is a self-contained local AI system: double-click `TBIAB.exe`, and in seconds you have a capable
conversational model with tool use, multi-step reasoning, and adjustable effort, running entirely on your own
GPU — no account, no API key, no network call, no Python install, no separate model download-and-configure
step. The model underneath it is called **Allby**.

This repository is the public face of the project: what it is, what makes it architecturally different from
"download a GGUF and run it," what we've found while building it, and where it's going. It does not contain
Allby's source code, weights, or the specific foundation model it's built on — those stay closed for now. What's
here is the real story of the engineering, written so it can be checked and judged on its own merits.

> **On the model identity.** We're deliberately not naming the specific foundation model(s) inside Allby in this
> repository yet. That identification is Allby's own to make, at the point we're ready for a full release — not
> something we want to pre-empt in a marketing repo. Nothing below depends on knowing it: every claim here is
> about the *system* built around a reasoning core, not about the core's brand name.

---

## The one-click pitch

Most "run an LLM locally" stories still assume you're comfortable with a terminal, a model zoo, a quantization
format, and a runtime flag for every knob. TBIAB's goal is different: **a single build artifact that is already a
decided, tuned, working system** — the model weights, the inference engine, the serving layer, and the product
decisions about how it should behave are all sealed into one package before it ever reaches a user.

- `TBIAB.exe` — double-click it, and a local server is listening at `http://127.0.0.1:11500` within seconds.
- An Ollama-compatible API (`/api/chat`, `/api/generate`, `/api/tags`, `/api/show`) *and* an OpenAI-compatible one
  (`/v1/chat/completions`, `/v1/models`) — so it's a drop-in backend for anything already speaking either
  protocol.
- A built-in dashboard (just open the URL in a browser) to chat with it directly and watch it think and write in
  real time.
- Runs fully offline once built. Nothing phones home.

The target hardware is a single consumer GPU (development and testing has been on an 8 GB card) — the whole
point is that "a genuinely useful local model" shouldn't require a rack.

---

## What makes Allby different from "a quantized LLM in a wrapper"

A standard local-LLM setup is one model: you send it a prompt, it autoregressively emits tokens, and whatever it
emits first is what you see, warts and all. Allby is built differently, as a **two-stage system** with a division
of labor between reasoning and writing:

1. **A reasoning core** thinks through the problem in a private scratchpad — tool-call planning, arithmetic,
   multi-step logic — and reaches a conclusion. None of that scratchpad reasoning is the final answer, and by
   default it's never shown verbatim.
2. **A separate, much smaller writer model** takes that conclusion and *renders* the visible answer — not by
   re-deriving it, but through a non-autoregressive, block-parallel denoising process (think: filling in a
   redacted document all at once and iteratively refining it, rather than typing it out word by word). This
   writer is biased — but not rigidly forced — toward reproducing the reasoning core's conclusion faithfully, via
   a copy mechanism and a coarse-to-fine draft projection, and it can fall back to an exact-reproduction mode if
   its free attempt disagrees with the conclusion it was given.

Why bother with two stages instead of one model? A few concrete reasons that came out of actually building this:

- **The visible answer and the reasoning are decoupled.** The scratchpad can be as messy, exploratory, or
  verbose as it needs to be to get a problem right, without that messiness leaking into what the user reads.
- **The writer is cheap and fast relative to the reasoning core**, so the "last mile" of turning a correct
  conclusion into readable prose doesn't cost nearly as much as generating it would with one model doing both
  jobs end to end.
- **A routing layer picks *how* a question should be approached** before the reasoning core even starts — a
  recall question, a multi-step "do X then Y" chain, a tool call, an open-ended explanation, and a few other
  shapes are each handled with a different strategy prompt and length budget, rather than one generic system
  prompt trying to cover every case.
- **Effort is a dial, not a fixed cost.** The same model can run at a fast/cheap tier for simple questions or
  escalate — self-verification passes, sub-agent decomposition of multi-part requests, deeper revision passes in
  the writer — for harder ones, selectable per request.
- **It keeps working state *within* a single run**, separate from long-term memory. A lightweight, in-memory
  scratchpad tracks what it's already concluded and what tools it's already called in this conversation, so a
  multi-step task doesn't have to re-derive earlier results from scratch at every step — without persisting
  anything to disk, and without pretending to be a long-term knowledge store.

None of this makes Allby magic — it makes a specific set of trade-offs, on purpose, and we've been finding (and
fixing) the real bugs that come with trade-offs like these. That's the next section.

For the full routing pipeline end to end — the dozen "situations" a question can be classified into, the three
independent safety nets that keep the reasoning core's thinking from running away or stalling, and the effort
dial that trades speed for self-verification and deeper decomposition — see [`docs/ROUTING.md`](docs/ROUTING.md).
For how the writer model was actually trained, including the pre-training run, the 61 tuning rounds that mostly
didn't work and why, and the distillation idea we abandoned in favor of something simpler, see
[`docs/TRAINING.md`](docs/TRAINING.md).

---

## Numbers, not just claims

We built our own benchmark harness (open source:
[`unaveragetech/benchmark-atlas`](https://github.com/unaveragetech/benchmark-atlas)) because generic leaderboards
don't expose per-phase timing or separate "the reasoning was wrong" from "the reasoning was right but got
mangled on the way to text." On our 500-question internal set, accuracy moved from 3% (the writer alone, no
grounding) through 27% (early relay + first copy-tuning) to **499/500 (99.8%)** once routing, the coarse-to-fine
draft projection, and the automatic faithful-mode fallback were all working together. Against a similarly-sized
public reference model on a 150-question slice, the result was a **148/150 tie on accuracy, at roughly half the
speed** — a real, currently-unresolved cost, not something we're glossing over. Full tables, the prompt-strategy
ablation, and the copy-fidelity numbers behind the "auto" fallback are in
[`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).

---

## What we've actually found, building this

This isn't a repo that claims a finished, bug-free system. It's the opposite: a running account of real failure
modes found in a two-stage, effort-tiered, tool-using architecture like this one, because that's the kind of
thing that doesn't show up in a single-model benchmark table. A few highlights (full detail in
[`docs/DISCOVERIES.md`](docs/DISCOVERIES.md)):

- **A GPU graph-capture hang.** The writer's decode loop could be compiled into a fixed-shape execution graph for
  speed — but a second request whose denoising path didn't match the exact shape the graph was captured on could
  deadlock waiting on a GPU stream that would never signal. Traced to a genuine capture/replay mismatch, not a
  spin-loop; fixed by disabling graph capture pending a per-shape recapture strategy.
- **A silent crash that looked like "the model went blank."** Pushing the system's effort dial to its maximum
  setting made the reasoning core solve every step correctly in its scratchpad, and then the visible answer came
  back completely empty — every time, with no error. The actual cause was a one-character-class bug: an internal
  self-check routine passed an argument positionally into the wrong parameter slot, which only broke once a
  system prompt was present — which real usage always provides. Looked like a capability ceiling; was a
  three-line fix.
- **A routing regression we caused and caught ourselves.** Adding a new "multi-step chain" routing strategy
  dropped a benchmark category's score by nearly half, because a downstream "does this look like a tool call"
  check kept checking the *old* route label instead of the shape of the answer itself. Fixed by making that check
  robust to whichever route produced a tool call, not just the one we'd originally written it for.
- **A UX illusion we didn't realize we'd built.** The dashboard's "watch the answer get written" animation played
  at a deliberately slow, legible pace — including on a first draft that the system might fully discard and
  redo. That meant users could watch what looked like a finished answer, then wait through a second full
  generation pass before anything was final. Fixed by only slow-replaying the pass sequence once it's actually
  confirmed final.
- **Finding where quantization actually stops paying off**, with real measured numbers rather than a vibe: each
  step down in bit-depth was benchmarked against the same fixed question set, and the point past which further
  compression needs a smaller, more redundant base model (not just "the same model, fewer bits") is identified
  from that data, not assumed.
- **An identity question that couldn't be fixed by just telling the model not to answer it.** Asked directly who
  made it, the reasoning core would sometimes name the wrong company, or — worse — give a misleading answer when
  asked point-blank whether it was some other specific model. Fixed by never asking the reasoning core at all for
  these questions: identity questions are pattern-matched and answered from a fixed, pre-written response
  instead, consistent by construction and three orders of magnitude faster.
- **A GPU utilization bug caught by watching the GPU, not the benchmark.** Some requests took ten times longer
  than expected, GPU idle, CPU maxed — the inference engine's own automatic "how many layers fit in VRAM"
  estimate was simply wrong for this architecture at longer context windows, offloading most layers back to CPU
  for no real memory reason. Fixed by disabling that specific heuristic; confirmed full GPU utilization and a
  10x+ latency recovery.

Full detail, including a creative-writing name-collapse bug and a tool-routing bug caught in the very first
packaged-build smoke test, in [`docs/DISCOVERIES.md`](docs/DISCOVERIES.md).

We're publishing this kind of detail because it's a more honest signal of how a system like this actually
behaves than a leaderboard score — and because the next person building a reasoning-core/writer split
architecture will hit some of the same bugs.

---

## Status

TBIAB builds and runs today: a sealed, single-executable Windows build (PyInstaller-frozen, with an encrypted
asset vault and the in-house code shipped in a proprietary encoded form) that starts its own serving layer, its
own inference engine, and the Allby model, with zero setup beyond "run the exe." It's an active research and
engineering project, not a finished product release — expect the specifics in this repo to be revised as the
system changes.

## Roadmap (directional, not a promise)

- Resolve the writer's graph-capture hang properly (per-shape recapture) instead of running ungraphed.
- Reduce the reasoning-core/writer disagreement rate that triggers the slower exact-reproduction fallback.
- Expand the working-memory system's "what's worth remembering" judgment.
- A public benchmark write-up, once we're ready to also name what's under the hood.

## License

Allby ships under a source-available license with commercial-use attribution terms (free for personal,
educational, and non-profit use; attribution required for commercial deployments). Full terms will be published
alongside the first public release. This repository itself is documentation and discussion only — no licensed
source is included here.

---

*Questions, interest in early access, or just want to see it break something? Open an issue.*
