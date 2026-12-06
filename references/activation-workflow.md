# App Activation Engine

Optimize verified user value, not merely finishing screens. The goal-gradient idea from the user-supplied @timbuildingapps video is a useful hypothesis: people may persist more when the finish is clear and attainable. Apply it ethically and measure it rather than guaranteeing uplift.

## 1. Define activation before redesign

Describe user segment, promise, initial intent, constraints, and the first observable valuable outcome after signup (e.g., a usable first saved task, successful document export, delivered analysis). Use that event as activation; completing onboarding alone is not sufficient unless genuinely valuable.

Map the existing path from entry to value: step, purpose, required/optional, time/effort, privacy burden, failure rate if measured, exits and dependencies. Identify the biggest friction and time-to-value opportunities. Skip enrollment steps that do not help the user now. Prefer teaching via immediate interaction over a long product tour.

## 2. Apply the five video rules with honesty

| Rule | Operational design |
|---|---|
| A01 Show the goal | At entry, show the meaningful outcome, actual next action and known remaining work. |
| A02 Start with momentum | Recognize a real completed action (e.g., chose a goal) or clearly labeled welcome credit. Never imply an unperformed task is complete. |
| A03 Quickest useful step first | Reorder optional independent actions so a low-effort, meaningful action yields real value quickly; respect security, privacy and dependency order. |
| A04 Show what remains | State the remaining required tasks or next milestone, with honest effort estimates if known. Provide accessible text, not color alone. |
| A05 Begin the next level | After genuine achievement, recognize it and offer an optional next goal or valid carried-forward work; allow exit and pause. No moving goalposts. |

Read [behavioral-evidence.md](behavioral-evidence.md) for the supporting research, limits, and safe interpretation. Do not pretend arbitrary fake progress is evidence-based design.

## 3. Model the journey

- Design for cold start, returning user, partial completion, skipped optional items, changed choice, error/retry, expired session, offline/slow connection, and successful finish.
- Separate progress toward a user goal from progress through an onboarding checklist and duration of background processing.
- Use determinate status only when denominator is known; use milestone labels, unknown/indeterminate loading, or conditional ranges otherwise. Count only real completed required actions or transparently awarded credits. Recompute when the legitimate goal changes and communicate the reason.
- Keep the indicator aligned to actual route/state and durable data; avoid jumps to arbitrary percentages, misleading ease, fake completion, penalizing breaks or endless mandatory streaks.
- Defer notifications, permissions, account creation, lengthy preferences and payment so far as product/security constraints permit. Ask when contextual benefit is clear. Always provide transparent terms and genuine skip/back/exit if feasible.

Read [implementation-and-experiments.md](implementation-and-experiments.md) for state design, instrumentation, examples and test criteria.

## 4. Prioritize and validate

Evaluate each existing step by actual user value, necessity, effort, dependency, and evidence of friction; remove, defer, merge, simplify or keep. Select the smallest change likely to speed first value. If asked to implement, modify the actual project, preserve unrelated functionality, implement durable progress and accessible status, and run tests at the applicable platform sizes and states. Do not deploy live experiments or tracking without authorization.

Define baseline and experiment:
- Primary: activation rate within a predefined window among eligible entrants, or time-to-first-value including non-activators appropriately.
- Diagnostic: stage conversion, step time, errors, recovery and skip rate.
- Guardrail: opt-outs, support contacts, privacy/consent, refunds/cancellations if relevant, and later meaningful return/retention.
- Randomize by stable eligible unit, predefine variants and stopping/sample plan, use confidence intervals, and avoid peeking/overclaiming. If volume is low, use user observation and qualitative iteration; label results accordingly.

## 5. Deliver

Provide as appropriate: activation definition, existing journey and evidence gaps, revised journey with screen copy and state transitions, truthful progress formula, ranked friction fixes, event/experiment plan, acceptance criteria and implementation/testing results. Distinguish measured data from hypotheses and proposed events. State exactly what is not tested.

Reject manipulative designs (fake progress, hidden fees, coerced consent, difficult cancellation, misleading urgency or shame). User success beats a short-term conversion metric.
