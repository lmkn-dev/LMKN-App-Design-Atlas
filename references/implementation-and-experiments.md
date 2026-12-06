# Implementation and experiment playbook

## State model
Define versioned steps with stable IDs, required/optional flag, eligibility/dependencies, meaningful completion predicate and source of truth. Persist state for returning users; protect per-user access, validate on the server when required; use idempotent event IDs, avoid duplicate progression on retries. Derive completion from actual data, not solely button clicks. Reconcile interrupted writes. Distinguish:
- Goal progress: C/T, C = count of verified achieved eligible milestones, T = total required milestones if known. Show C of T; never count skipped optional tasks as required successes. For transparently granted credit show credit separately; total remaining real actions is explicit.
- Onboarding flow position: current stage / known required stages; branching may change denominator, so use labels until route known.
- Async operations: determinate only when measurable; use indeterminate status if unavailable. Completion requires a successful outcome.

A task with uneven effort is not estimated time simply because its step count is known. If necessary show honest time ranges from evidence. Announce progress accessibly with text/state, use focus management and reduced motion.

## Example redesign: productivity PWA
Before: email signup → employment details → reminder permissions → tutorial → choose goals → dashboard → create task.
After: clear promise → choose first goal (real choice, step 1 of 2) → create actual first task (step 2 of 2) → show saved task and the user-visible value. Defer email/reminder permissions if account model permits; otherwise explain the required account step, protect private data and offer an appropriate preview. Optional next milestone: create a schedule; dismissible. Activation = saved and visible first task, not tour completion.

## Example redesign: certificate SaaS
Before: account → marketing survey → subscription prompt → catalogue → test.
After: explain certificate terms and accreditation truthfully → choose relevant certificate → preview format and requirements → transparent signup/payment where necessary → complete meaningful first assessment step. Activation event depends on product goal (e.g., started a valid assessment or completed first practice item), not a paid click. Show remaining required items accurately, protect test integrity, allow pause where rules allow, display total cost before payment.

## Event contract
Use consent-respecting minimal telemetry and stable eligibility cohorts:
- onboarding_entered: variant, flow version, anonymous/pseudonymous eligible identifier, timestamp
- step_viewed/completed/skipped/failed: step ID, attempt ID, reason category, elapsed time, variant
- activated: semantic outcome ID, flow version, server verification when appropriate
- onboarding_exited/resumed: stage, reason if volunteered, no sensitive input
Avoid logging free-text, secrets, unnecessary PII or sensitive answers. Deduplicate upon retries and reconcile identity changes without covert tracking.

## Experiment
- Write hypothesis: real first win + remaining-work display decreases time-to-value while maintaining activation, trust and downstream use.
- Control = current honest flow; treatment = one defined change or clearly labeled bundle. Equal access, price, required work and substantive terms across arms unless explicitly testing a legitimate difference.
- Determine eligible cohort and randomization unit; ensure stable assignment. Primary metric denominator includes all eligible randomized entrants (intent-to-treat). Define activation window before launch. For time-to-value, account for users who never activate (e.g., survival analysis or report fixed-window activation plus time among activators without confusing conditional averages with causal impact).
- Estimate sample size from baseline, minimum detectable effect, power and significance level before launch; do not invent sample size when baseline missing. Specify fixed stopping rule or correctly designed sequential method.
- Check missing/duplicate events and instrumentation consistency; report uncertainty, absolute and relative difference, guardrails, and practical significance. If guardrails worsen, do not ship solely on activation uplift.
- Low traffic: use usability sessions with consent and structured qualitative evidence; treat as hypothesis generation, not statistically significant lift.

## Regression tests
- New user zero progress with no earned credit; completed real first action updates and survives refresh; resume progress after closing app.
- Conditional branches maintain honest labels; skipping optional step never prevents completion or fabricates success.
- Failed/replayed/duplicate submit does not advance progress; retry safely; undo or invalidated prerequisite updates state honestly.
- Screen reader announces labels, errors and status; reduced motion and keyboard/back work; large text fits mobile.
- Real completion leads to actual promised value; next goal optional; cancellation/exit visible; no artificial urgency or coerced notifications.
- Analytics fires exactly once per semantic event; variants remain stable; no sensitive data in telemetry.
