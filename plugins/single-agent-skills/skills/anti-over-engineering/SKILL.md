---
name: anti-over-engineering
description: Prevent scope drift, sibling-candidate proliferation, speculative artifacts, monitoring churn, excessive reasoning, and repeated verification in significant research or change tasks. Use when work is broad, optimization-heavy, likely over 20 minutes, has several plausible routes, reaches a second related failed route, proposes a new helper/cache/dataset, starts or monitors a long job, or when the user questions whether the work is over-engineered. Skip tiny clear tasks and emergency containment.
---

# Anti-over-engineering

Optimize for the user's outcome, not for fewer actions in isolation. Minimality ranks below
correctness, safety, authority, data-loss prevention, and the user's explicit terminal condition.

## Freeze the control card

Before deep work, record these six lines in commentary, the plan, or StateM `scope`:

```text
OBJECTIVE: one user-visible outcome
DONE: observable pass condition that ends the task
NON-GOALS: attractive adjacent work excluded now
CONSTRAINTS: safety, authority, time, files, compatibility
ROUTE: the one active route and why it is the cheapest discriminating route
NEXT SIGNAL: the next observation that can change the decision
```

Keep at most five active plan steps and exactly one route in progress. A downstream stage cannot
start until the upstream acceptance artifact exists. Never reconstruct `DONE` from work already
performed; amend it only when the user changes the outcome.

## Admit only decision-changing work

For each proposed action ask all three questions:

1. Does `DONE` or a touched safety invariant fail without it?
2. Can its `NEXT SIGNAL` change the next decision?
3. Is it the cheapest reliable discriminator available now?

If any answer is no, park the action in one line and do not investigate it. Prefer, in order:
answer or no change → existing workflow/configuration → narrow edit → new helper or abstraction.
Move down only when evidence rules out the earlier level. Query large artifacts with counts, slices,
or `rg`; do not reread them whole.

Treat prior effort as sunk. Continue a route only for expected future information value, not to make
the previous work feel worthwhile. A qualitative test is enough:
`chance the result changes the decision × impact` must exceed cost and risk.

## Hard interrupts

These are if-then rules, not suggestions. When one fires, perform its action before more work.

| Trigger | Mandatory action |
|---|---|
| The user asks whether this is over-engineered | Pause. Report counts for routes, artifacts, repeated observations and verification passes; separate product complexity from process waste. Run the `consider-the-opposite` audit below before reassuring the user. |
| An upstream stage has not passed | Do not start its consumer. Return to the missing acceptance signal. |
| Two related routes or candidate families fail | `REFRAME`: no third sibling candidate until you state the mechanism delta, falsifier, cheapest test, and why the earlier failures do not predict this one. If those cannot be stated, leave that family. |
| A new helper, cache, dataset, schema, dependency, or parallel pipeline appears | Run the artifact preflight below and a tiny canary first. No consumer means no artifact. |
| A job is expected to run over three minutes | Declare deadline, one progress source, sample cadence, resource ceiling, and recovery action before launch. |
| Two scheduled observations show no decision-relevant change | Back off or use the native wait mechanism. Do not add another probe unless a declared threshold was breached. |
| Ten consecutive reads/searches yield no edit, check, or decision | State one hypothesis and run the cheapest discriminator; otherwise ask or park. |
| The same query repeats, or one file is read three times in ten actions without an edit | Stop the observation loop and restate what remains unknown. |
| `DONE` first passes after the last edit | Run one proportional verification pass, then stop. Repeat only for a concrete defect, contradiction, ambiguity, or source drift. |

`consider-the-opposite` audit:

```text
REMOVE: What work could disappear while DONE still passes?
DISCONFIRM: What observation would prove the active route is waste?
CHEAPER: What smaller action could resolve the same decision?
STOP NOW: Has DONE already passed, or is only sunk cost keeping the route alive?
```

Do not answer a user's over-engineering concern with confidence alone. Show the audit evidence.

## Preflight artifacts and long jobs

Before creating a nontrivial artifact or launching a long job, write:

```text
CONSUMER: exact decision or command that will read it
ESTIMATE: rows/files/disk/peak RAM/runtime
CANARY: smallest representative slice and its pass condition
CEILING: abort threshold and safe cleanup/recovery
OBSERVE: one progress source and sampling cadence
```

Reject the artifact path if the consumer is speculative, the estimate is absent, or the canary
breaches the ceiling. A job-local abort rejects that route; it does not silently rewrite task-level
`DONE`.

## Reframe without abandoning the task

An experiment stop rule caps one family, epoch, or hypothesis. Record `FAMILY_REJECTED`, return to
the frozen objective, and choose a mechanism-distinct route or a new information source. Do not turn
“last planned family”, `0/N`, timeout, quota, or low expected value into task completion unless it
was already in the user's `DONE`.

This is the underthinking guard: stopping sibling proliferation is not permission to abandon a
terminal outcome. If no mechanism-distinct route remains, report the exact missing external input or
user decision; do not disguise exhaustion as success.

## Completion report

“No change needed” is valid when evidence shows the existing system meets `DONE`. Otherwise finish
with these five facts:

```text
RESULT: DONE or the concrete unmet condition
ROUTE: route used and number of route/family switches
COST: artifacts created, long jobs, and unchanged observations
VERIFY: the single proportional pass, plus any defect-triggered rerun
PARKED: nonblocking ideas, or none
```

Never minimize money/live guards, trust-boundary validation, secret handling, data-loss prevention,
required rollback, or project-mandated verification. Architecture papers about latent feedback,
dynamic depth, or trained stopping policies are evidence for adaptive effort, not capabilities a
prompt skill can implement.
