# ADR 0010: Add a Cross-Model Review Mode to `review-pr`

- **Status:** Accepted
- **Date:** 2026-12-03
- **Refines:** [ADR 0009](0009-merge-review-coordination-into-review-pr.md)

## Context

Some pull requests warrant two complete, independent reviews from different models, followed by one verified result. Until now, the user asked for this in free text each time. `review-pr` already supported independent reviewers and an evidence review, but it had no defined way to run two full reviews on chosen models. ADR 0006 and ADR 0009 also stated that the repository distributes no model routing, and the output contract prohibited model attribution.

## Decision

`review-pr` gets a cross-model mode. It starts only when the user asks for a double, dual, two-agent, or cross-model review, or names two reviewer models. A plain review request keeps the single-agent workflow and its delegation sizing.

In this mode, the current agent pins one snapshot and collects previous feedback. Two reviewers each run the complete single review on that snapshot, without seeing each other's conclusions, and return internal handoffs. The current agent then rechecks every candidate against the source, keeps a supported finding that only one reviewer reported, removes a finding that the source contradicts, normalizes severity, and delivers one review.

The skill names no models. It uses the models that the user names. When the user names none, it uses the current model and a model from a different provider if the host offers one. When the host cannot run a named model or cannot spawn subagents, the agent asks before it substitutes a model or runs a single review. When a reviewer fails, the agent says that only one review completed.

The final review names the two reviewer models once in its metadata line. Findings carry no model attribution.

## Consequences

- A separate skill is not needed. Routing to `review-pr` is already reliable for "review <link>", and the mode is selected from the request inside the skill. This avoids the two-skill routing problem that ADR 0009 removed.
- Model selection comes from the user or the host at run time. The repository still distributes no custom agents and no fixed model routing.
- The `review-pr` description grows by a few bytes. The body grows by one section that a plain review does not use.
- `self-review-pr` and `iterate-pr-review` do not get this mode. Add it there only when a real need appears.
