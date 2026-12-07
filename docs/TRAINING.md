# How the writer model was trained

The reasoning core in Allby is an existing, off-the-shelf foundation model — we didn't train it, only selected,
quantized, and prompted it (see the note in the main README on why we're not naming it yet). The **writer** —
the small block-diffusion model that renders every visible answer — is ours from scratch: our own architecture,
our own tokenizer, our own training runs, on a single consumer GPU. This is the pipeline and the strategies
behind it, including the ones that didn't work, because the failures are as informative as the successes.

## The model

A block-diffusion language model (not autoregressive): ~212M parameters total, ~96M active per token via a
mixture-of-experts router (32 experts, top-4 active), 28 transformer layers, 768-dimensional hidden state,
16-token denoising blocks, trained with the bd3 two-stream masking objective and an ELBO loss, on a from-scratch
tokenizer (16,384 base symbols plus specials and dedicated "thinking" tokens).

## Stage 1 — pre-training from scratch

The writer started with nothing: random weights, trained on-card from zero. A full pre-training run was budgeted
at roughly 0.79 billion tokens; in practice, about 0.05 billion tokens were actually trained in this phase before
moving on — a deliberately small-scale pre-train, consistent with the project's whole premise of doing this on
one consumer GPU rather than a cluster.

## Stage 2 — gated tuning rounds, and what went wrong with them

After pre-training, the writer went through 61 **gated tuning rounds**: each round trains a candidate checkpoint
for a few GPU-hours, scores it against a fixed internal audit set across roughly 14 metrics (fact recall,
retention, arithmetic, code, and others), and only "promotes" the candidate to the new baseline if it clears a
gate score threshold against the current best. The internal gate score did move over these rounds (0.558 →
0.610), but two of the metrics that mattered most — **raw fact recall and fact retention** — stayed pinned at
0.01–0.04 the entire time. In isolation, the writer alone scored about 3% on a hard trivia set: fluent-sounding
output with essentially no retained factual content.

We dug into *why* with a full diagnosis pass over the round logs (36 rounds analyzed) rather than just tuning
blind, and found several compounding, fixable causes:

- **The audit itself was too noisy to gate on.** Candidate score standard deviation across repeated audits was
  roughly 3x the promotion threshold being used — meaning many promotion decisions were, measurably, closer to a
  coin flip than a real signal. One checkpoint's promotion bar was later re-scored lower than the bar it had
  supposedly cleared: a textbook "winner's curse" from selecting on noisy audits.
- **Weight-averaging ("souping") two candidate checkpoints was quietly erasing newly learned facts.** A/B
  comparisons across three separate rounds showed the same pattern each time: a plain (non-souped) candidate's
  "newly learned facts" score was 0.26–0.40, and souping it 50/50 with another candidate dropped that same score
  to 0.04–0.10 — while the soup still *won* on the aggregate gate score, because it scored better on unrelated
  arithmetic/code metrics that had nothing to do with what was actually being tested. The gate was optimizing
  for the wrong thing by construction.
- **Every rejected round started over from the same checkpoint**, so training that didn't clear the (noisy) gate
  left literally no trace — on the order of several hundred million tokens of compute, discarded with nothing
  carried forward.
- **Facts need to be taught as facts, repeated in varied phrasings — not learned incidentally through generic
  fine-tuning.** A held-out, varied-wording curriculum (the same fact stated multiple different ways across
  training passes) measurably worked when it was actually allowed to train without being souped away immediately
  after; a single-phrasing or purely incidental exposure to facts inside generic SFT data did not reliably stick.

We also pulled in the relevant research literature on small-scale diffusion-LM training rather than re-deriving
everything from scratch by trial and error: diffusion language models tolerate *repeated* training data far
better than autoregressive models do (useful-epoch count roughly an order of magnitude higher), which argues for
smaller, cleaner, repeated fact-focused data over a one-pass-only mix; and that factual knowledge only becomes
reliably *extractable* at inference time when each fact is trained in multiple distinct phrasings, not just
memorized once — otherwise a model can encode a fact internally and still answer 0% of direct questions about
it.

The practical fix set that came out of this diagnosis: stop souping away fact gains (or weight retention/learned
metrics much more heavily in the gate), gate on a *paired, repeated* re-audit rather than a single noisy pass,
continue training forward from the newest candidate instead of discarding rejected rounds, and lean harder into
the varied-phrasing fact curriculum the data showed actually worked.

## Stage 3 — an abandoned distillation route

Before settling on the current relay mechanism (see `ARCHITECTURE.md`), we tried **directly injecting the
reasoning core's own internal features into the writer** via a gated cross-attention bridge: frozen features
from an off-the-shelf model, fed into the writer through a trainable gate, hoping to transfer some of the
reasoning core's factual grounding directly into the writer's generation process. Over 1,500 training steps,
this moved the target fact-answering loss from 6.913 to 6.843 — a real but small improvement over a 6.878
untouched control. Given how slow that route was to show any gain, we abandoned it in favor of the much simpler
"relay" approach actually in production: hand the writer the reasoning core's *already-reasoned conclusion* as
plain conditioning text, rather than trying to fuse internal features at the architecture level. Simpler, and it
worked better.

## Stage 4 — copy tuning (the recipe actually in use)

The final, in-production training pass is **copy tuning**: roughly 3,500 steps of fine-tuning on a SQuAD-and-
trivia-style dataset, with the explicit training target being *verbatim reproduction* of a given reference
answer rather than open-ended generation. This is what actually makes the relay mechanism (copy bias + draft
projection, described in `ARCHITECTURE.md`) work well in practice: the writer has been specifically tuned to
trust and faithfully reproduce a conclusion it's handed, rather than treating it as loose inspiration.

We tried two follow-on variants beyond this base recipe — one adding roughly 25,000 synthetic tool-call examples
to the training mix, another adding a higher proportion of fully-masked training steps plus case-variant data —
and measured both of them copying *slightly worse* than the base recipe on held-out evaluation. Both were
rejected in favor of keeping the simpler, better-performing base copy-tuning run. We'd rather ship the version
that measurably works than the version with more ideas in it.

## What this adds up to

Nothing about the writer's training was a single clean success story. It's a from-scratch pre-train that was
deliberately kept small, 61 rounds of tuning that spent roughly two-thirds of their life stalled for root causes
we had to go dig out of noisy metrics rather than guess at, a distillation idea that worked just enough to prove
the concept before we replaced it with something simpler and better, and a final fine-tuning recipe chosen
because it quantifiably beat its own proposed improvements — not because it was the most interesting option on
paper. That's the actual texture of building a small, capable model on one consumer GPU: a lot of the real work
is diagnosing why a training signal is wrong, not just running more of it.
