# Discoveries, bugs, and fixes

A running account of real failure modes found while building a reasoning-core/writer split, effort-tiered,
tool-using local system — written in enough technical detail to be checked, without naming the specific
foundation model(s) involved (see the README's note on why).

## The GPU graph-capture hang

The writer's denoising loop can be compiled once into a fixed-shape CUDA execution graph for speed, then
replayed on every subsequent request instead of re-tracing the computation each time. The failure mode: a
*second* request whose denoising control flow didn't match the exact shape the graph was captured on could
deadlock — not a slow spin, a genuine wait on a GPU stream event that would never fire, because the replayed
graph's operations didn't match what the new request actually needed. Confirmed by running two back-to-back
identical requests successfully (each completing in the same time) where the second had previously hung
indefinitely. Fixed, for now, by disabling graph capture entirely; a proper per-shape recapture strategy is
future work, since running ungraphed gives up some decode speed.

## The "it went blank at maximum effort" bug

Running the system's most expensive effort tier (every quality knob maxed: self-verification, multi-part
decomposition, deeper writer revision passes) against a multi-step benchmark produced a striking result: **every
single step, across every question, reasoned to the exactly correct answer in its private scratchpad, then
returned a completely empty visible answer.** Not wrong — *empty*. Every time.

Reproducing it directly (bypassing the benchmark harness) initially succeeded on identical-looking single-turn
questions, which was the key clue once we noticed it. The difference: the benchmark's actual requests always
included a system-level instruction describing the multi-step task format, and our manual reproduction attempts
initially didn't. Adding one back reproduced the failure immediately — a silently dying stream, right after the
self-verification step's log line, every time a system message was present.

Root cause: the self-verification routine called into the reasoning function with its arguments passed
positionally, including the system-prompt argument — but the target function's signature had a different
parameter in that exact position. As long as no system prompt was supplied, that mis-routed value was empty and
fell back to a harmless default. The moment a real system prompt was supplied — which real usage always does —
that string landed in a parameter expected to hold a token-budget *integer*, and a downstream arithmetic
expression (`some_int + this_string`) raised a type error deep inside request setup, before the network call
even began. That exception propagated out of a streaming code path with no handler, silently dropping the
connection mid-response. From the outside, "an unhandled exception killed the stream before any content shipped"
and "the model generated nothing" are indistinguishable — which is exactly why this looked like a capability
ceiling (effort tier is "too ambitious to actually answer") when it was a three-line argument-order bug.

Fixed by passing the arguments as explicit keywords instead of positionally. Re-ran the exact same benchmark
sample that had previously scored a flat 0 and gotten 100% on every step.

Two related, lower-severity issues were found and fixed in the same pass, neither of which was the actual cause
of this particular failure but both of which are real, independent risks worth closing:

- A text-postprocessing step that detects "the model is repeating itself and should stop early" was treating two
  consecutive *blank lines* as evidence of looping, which could truncate a genuine answer down to nothing if it
  happened to start with a blank line.
- The writer's optional revision pass (re-examining its own least-confident already-committed tokens with full
  context) could legally re-select an end-of-answer marker during that re-examination — meaning enough revision
  rounds could, in principle, remask the answer's very first token and revise it straight into an immediate stop,
  wiping the whole answer. Fixed by excluding the end marker from what a revision pass is allowed to choose,
  since revision's job is refining already-written content, not re-deciding whether to stop.

## A routing regression we introduced and caught ourselves

Adding a new routing "situation" for multi-step chain tasks (see `ARCHITECTURE.md`'s prompt-projector section)
caused one benchmark category's score to nearly halve overnight. The cause: a downstream check responsible for
"does this look like a tool call the user asked for, in which case don't rephrase it into natural prose" was
keyed off the *route label* a question had been assigned (only treating `"tool"`-routed answers as pass-through
candidates) rather than the *shape of the answer itself*. Once chain-step questions started being routed under
the new label instead of the old one, every tool call produced during a chain step got "helpfully" rephrased
into conversational prose instead of being passed through as the literal function call it was supposed to be —
across several different kinds of tool calls, not just one.

Fixed by replacing the route-label check with a check on the answer's own text shape (does it look like
`function_name(args...)`), which is correct regardless of which routing path produced it — a more general fix
than just patching the one route that happened to regress.

## The UX illusion: "finished," then a long wait

The dashboard's live "watch the answer get written" panel deliberately slow-replays each denoising pass at a
legible, watchable pace — reasonable, for passes that are actually going to ship. The bug: it did this for the
writer's *first* draft too, even though the system's default copy mode can throw that whole draft away and
regenerate a second, fully constrained pass if the first one disagrees with the reasoning core's conclusion.
Users could watch what looked like a complete, finished answer render — then sit through an entire second full
generation pass, replayed at the same deliberate pace, before anything was actually final. The "it's rendered,
but takes forever to actually finish" complaint this produced was entirely real and reproducible: an "explain
briefly" style question reliably triggered the discard-and-retry path, with the retry taking comparable time to
the original (discarded) attempt.

Fixed by replaying only the *confirmed-final* pass sequence at the legible pace, and any pass that might still
get discarded as fast as the UI thread allows — which surfaced a second, subtler bug in the process: replaying
instantly let the local playback queue briefly empty out *between* network updates while generation was still
genuinely ongoing, which the existing "queue is empty, so reveal the answer" logic misread as "finished." Fixed
by gating that reveal on the stream's own actual completion signal, not just "nothing queued locally right now."

## Finding the real quantization floor, instead of assuming one

Common wisdom says a model "can probably be quantized one more notch." We measured it instead of assuming it,
against a fixed 350-question benchmark: going from a higher-precision build down to the next step cost a small
but real, precisely measured accuracy loss. The only data point we have at an even more aggressive compression
level comes from a *smaller* base model built specifically for that bit depth — not the same model pushed one
notch further — because the smaller, more redundant network was expected to be necessary to stay usable at that
level at all. In other words: our own evidence for "what very aggressive quantization looks like" already
required swapping to a smaller base model to make it work, which is itself evidence against assuming the
original model could simply be pushed one more step on its own. Building and testing an even-more-compressed
variant of the *original* model, to settle this precisely rather than by analogy, is explicitly future work we
haven't done yet — and we're saying so rather than rounding our evidence up to a conclusion it doesn't support.

---

We're publishing this level of detail because a leaderboard number doesn't tell you any of this, and the next
person building a similar reasoning-core/writer split, effort-tiered, tool-using system is going to hit some of
the same bugs. If you find more, or you've hit something similar building your own system, open an issue — we'd
rather compare notes than pretend this was all smooth.
