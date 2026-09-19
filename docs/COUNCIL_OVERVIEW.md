# Council OS and Decision Memory

[Quick start](../README.md)

### 🏛️ Council OS decision mode

`council_os` is the decision-oriented council pipeline. It routes 4-5 relevant business experts from Strategy, Marketing, Sales, Offer & Pricing, Product & Customer, Growth, and Operations. Red Team, Evidence Judge, and Chairman run as separate review roles after the domain experts.

The sequence is fixed:

```text
problem profile and expert routing
→ deterministic Framework Selector
→ per-expert framework-aware private RAG
→ blind independent memos
→ user-scoped Decision Memory learning (authenticated runs only)
→ peer rebuttals
→ Red Team
→ Evidence Judge
→ Chairman
→ GO / NO-GO / TEST / DEFER
```

Framework Selector chooses a sparse set of analytical lenses from a versioned registry before retrieval and the blind round. Selection is deterministic, requires a score of at least `5`, is capped at `3` frameworks per decision and `2` per expert, and never reads Decision Memory history or private RAG chunks. Framework-aware retrieval first uses the selected `framework_tags`; a `no_matches` result falls back once to the existing expert/domain retrieval, while `unavailable` is preserved without a retry.

Each domain expert gets its own knowledge filters and completes the first memo before seeing peer opinions or historical Decision Memory signals. Frameworks organize analysis; they do not establish facts. Material framework-derived claims use `FMW`, while `F` is reserved for claims supported independently by supplied evidence. Red Team checks framework applicability and correlated reasoning, Evidence Judge can reject a framework or flag a misclassified fact claim, and Chairman receives only the framework set left active after that review.

If more than 80% of successful blind votes point in the same direction, Red Team is explicitly required to construct a credible contrarian case. The Chairman runs last and returns a typed verdict with confidence, consensus, the main disagreement, minority report, assumptions, evidence gaps, conditions that would change the decision, and an optional experiment with a metric, threshold, timeline, and kill criteria.

When every role uses the same provider and model, Council OS still makes separate blind calls with isolated prompts. That reduces prompt-level groupthink, but it does not create independent models. Different providers can be wired in later without changing the decision contract.

### 🧠 Decision Memory

Authenticated `council_os` streams can persist a sanitized decision record. Send the existing `X-User-Session` header and a successful capture adds `decision_id` to the `council_os_result` SSE event. Anonymous and invalid-session runs still work, but they are not stored and do not receive historical learning context.

Decision Memory records the business question, problem profile, routed role ids, blind and revised votes, confidence, knowledge status, Chairman verdict, assumptions, evidence-gap labels, the next experiment, controlled learning diagnostics, and the sanitized Framework Selector summary. It does not store raw RAG passages, source inventories, Drive IDs, full expert memo prose, full rebuttal prose, or book text in framework diagnostics.

Outcomes are user-authored and can be revised as evidence matures. A record can hold an operational status (`success`, `failure`, `mixed`, or `inconclusive`), an optional hindsight `resolved_vote`, experiment result, postmortem, and notes.

Calibration is computed only for decisions with a non-null `resolved_vote`. Domain experts are scored from their blind vote; the Chairman is scored from the final verdict. Reports expose sample size, hit rate, mean confidence, and a `brier_like_error`.

For authenticated runs, resolved history can inform later deliberations only after the blind round. The learning layer uses sanitized metadata, fixed sample gates (`0-4 = none`, `5-14 = weak`, `15+ = normal`), and at most 3 deterministic analog decisions. Evidence Judge decides which historical analogies and calibration signals may reach the Chairman. Current-case evidence has priority, and historical queries, postmortems, notes, memo prose, raw RAG text, source inventories, and book text are not injected into prompts.
