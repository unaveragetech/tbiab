# Routing: deciding how to think before thinking

Every request goes through a fixed pipeline before a single visible token is written. This is the end-to-end
path, current as of this write-up, with the real tuning problems that shaped each stage.

```mermaid
flowchart TD
    Q([request: messages, system, tools, options]) --> S[server: apply per-request options, restored after]
    S --> IDQ{"asks about the assistant's own identity?<br/>(pattern match, not embedding)"}
    IDQ -->|match| IDA["pre-filled identity answer<br/>reasoning core NOT called -- ~0.3s"]
    IDQ -->|no match| PJ["prompt router: small CPU embedding model, ~20ms<br/>nearest of ~12 situations' example questions"]
    PJ --> AP["approach = strategy prompt for the situation<br/>length budget + thinking sub-cap, both per-situation"]
    AP --> TH["reasoning core THINKS (private scratchpad)<br/>stops on its own, or is cut by one of three guards below"]
    TH --> LG{"loop guard: a line repeated<br/>3x in the last 30?"}
    LG -->|yes| CUT["close thinking: 'I have what I need'"]
    TH --> CAP{"per-situation thinking budget reached?"}
    CAP -->|yes| FORCE["close thinking: 'time is up, best answer now'"]
    TH --> STALL{"60s with no new token?"}
    STALL -->|yes| DROP["stop, keep what was produced, flag stalled -- never hang the request queue"]
    TH -->|stopped itself| CON
    CUT --> CON
    FORCE --> CON
    CON["CONCLUDE: thinking closed, worked-out answer only"] --> VER{"effort tier runs self-check?"}
    VER -->|yes| SC["self-check pass: here's a draft, find mistakes,<br/>give the corrected final answer"] --> PH
    VER -->|no| PH
    PH{"route needs rephrasing?"}
    PH -->|"answer is already shaped like a tool call"| BODY
    PH -->|"identity pre-fill"| BODY
    PH -->|otherwise| PHR["PHRASING pass (no thinking)<br/>writes the answer in the configured style/length"]
    PHR --> BODY
    IDA --> BODY
    BODY["WRITER denoises the visible answer<br/>biased toward (not forced to) the conclusion"] --> SAME{"writer's free attempt<br/>matches the conclusion?"}
    SAME -->|yes| OUT([answer, streamed])
    SAME -->|no| FAITH["faithful pass: forced to the conclusion's exact tokens"] --> OUT
```

## The situations

A small CPU-side embedding classifier (not the reasoning core itself — this runs in milliseconds, before the
expensive model is ever invoked) picks the nearest of roughly a dozen **situations** a question can fall into:
a plain recall/fact lookup, an arithmetic computation, a logical deduction, a pattern/puzzle question, a tool
call, an open-ended explanation, a creative/roleplay request, an emotionally sensitive question, a question
about the assistant's own identity, and — added specifically to fix a regression described below — a dedicated
situation for one step of an explicit multi-step chain. A handful of these are matched by explicit pattern rules
checked *before* the embedding classifier runs at all, because some categories are reliably recognizable by
surface pattern and shouldn't be left to a similarity guess.

Each situation carries its own strategy prompt, its own answer-length target, and its own thinking-token budget
— tuned independently, because a one-word recall question and a four-step tool-calling sequence have nothing in
common in how much reasoning they need or how long the final answer should be.

## Three ways thinking gets cut short, on purpose

The reasoning core's scratchpad is meant to stop itself naturally once it's reached a conclusion, but three
independent safety nets exist so a request never hangs or runs away:

1. **Loop guard.** If a normalized line of the scratchpad repeats three times within the last 30 lines, thinking
   is closed immediately with "I have what I need" — this specifically fixed an early failure mode where the
   model would get stuck re-deriving the same intermediate step over and over instead of concluding.
2. **Per-situation budget.** Each situation has its own thinking-token ceiling; hitting it force-closes the
   scratchpad with "time is up, answering now" rather than truncating mid-thought silently.
3. **Stall timeout.** If 60 seconds pass with no new token at all (the timer resets on every token, so slow-but-
   steady output is never penalized), the request is dropped rather than left hanging — freeing the whole
   request queue behind it instead of blocking it indefinitely.

Getting the thinking-length story right took several iterations before landing on per-situation budgets.
Earlier attempts included: no length rule at all (simple factual questions could balloon to the full safety cap
and loop); adding an explicit "think as long as needed, then stop" instruction (the model would quote and
re-litigate the rule itself inside its own scratchpad, still looping); and a blanket "be concise" instruction
applied globally (made answers inconsistent — anywhere from a few hundred to several thousand thinking tokens
depending on the question, with no relationship to how hard the question actually was). The fix that actually
worked was giving each *situation* its own budget, rather than trying to find one global instruction that
covered every kind of question equally.

## Effort tiers

The thinking budget, whether a multi-part request gets decomposed into parallel sub-questions, whether a
self-check pass runs on the draft answer, and how many extra refinement passes the writer gets are all gated
together behind a single "effort" dial, selectable per request:

| Tier | Thinking budget | Decomposition | Self-check | Writer refinement passes |
|---|---|---|---|---|
| low | 0.25x | off | off | 0 |
| medium (default) | 1x | off | off | 0 |
| high | 2x | automatic, when needed | off | 1 |
| hyper | 4x | automatic, when needed | 1 round | 2 |
| maximum (experimental) | 8x | automatic, up to 6 parallel sub-agents | 2 rounds | 4 |

The decomposition step, when active, runs a cheap planning call first (no scratchpad, ~200 tokens) that either
lists up to the tier's cap of independent sub-questions, or says there's nothing to split. Each sub-question is
answered by its own focused pass with a fresh context (the sub-question, plus a short excerpt of the original
request as background) — never another sub-agent's output, so unrelated parts of a request don't bleed into
each other. Findings come back into the main reasoning pass to incorporate and check, rather than being
concatenated blind.

On one deliberately multi-part timing probe (a three-part question combining an arrival-time calculation, a
percentage, and a comparison), the five tiers took roughly 9s / 28s / 78s / 200s / 440s respectively — all five
produced the same correct answer. The higher tiers' main proven value isn't on questions the lower tiers already
get right; it's for genuinely harder cases, and quantifying exactly how much accuracy the higher tiers buy on a
benchmark hard enough for the default tier to actually miss is still open work.

## Why this is a different bet than "a single model, same compute per question"

A single dense model spends the same compute per token on every request and needs enough memory to hold the
whole thing resident for every kind of question it might get asked, simple or hard. This system instead
separates **deciding how to approach a question** (millisecond-scale, on the CPU) from **how hard to think about
it** (a budget set per situation, scaled further by an explicit effort dial) from **writing the final answer**
(handed to a small, fast model specifically tuned for faithful reproduction, not asked to re-derive the answer
from scratch). The bet is that most of a conversation's requests don't need the same amount of machinery as the
hardest ones, and that separating "think" from "write" lets each be sized and tuned for its own job rather than
compromising on one model trying to do both.
