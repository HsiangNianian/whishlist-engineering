# Research roadmap

This roadmap advances from vocabulary to deterministic governance before adding agent runtime
integration. Milestone names describe intended work, not shipped capability.

Each milestone must leave three forms of evidence: an explanation for newcomers, an inspectable
reference implementation for builders, and a reproducible experiment for researchers.

A working demo without those connections is not sufficient.

## M0 — Vocabulary and contracts

- Define lifecycle states, transition semantics, and invariants.
- Specify versioned schemas for `WishRecord`, `PortfolioPolicy`, `DependencyEdge`,
  `DispatchEnvelope`, `EvidenceReceipt`, and `PortfolioEvent`.
- Document revisions, supersession, cancellation, and stale references.
- Add valid and invalid multi-wish fixtures.

Exit criterion: a portfolio fixture can be validated offline, and every invalid transition yields a
stable, inspectable reason.

## M1 — Deterministic portfolio planning

- Evaluate admission, dependency, conflict, capacity, fairness, and priority policy.
- Produce a side-effect-free dispatch plan.
- Explain why every wish was selected, deferred, blocked, or rejected.
- Add simulation, audit output, and a read-only CLI.

Exit criterion: identical portfolio state, policy, and explicit time input produce the same explained
plan without executing external work.

## M2 — Evidence-backed stack integration

- Define adapters for Intent Contracts, Graph execution requests, Harness audit records, and
  evidence receipts.
- Add idempotent lifecycle updates and stale-plan rejection.
- Reconstruct portfolio state from an append-only event log.
- Exercise revisions, conflicts, partial failures, and accepted evidence in a multi-wish fixture.

Exit criterion: no wish reaches `fulfilled` without accepted evidence against an exact Intent
Contract revision, and the complete scenario is replayable.

## M3 — A system that lives in the future

- Maintain long-lived wishes while circumstances, policies, and available capabilities change.
- Replan without erasing deferred, failed, or superseded futures.
- Evaluate whether adaptive organization improves outcomes without weakening governance.
- Measure fulfillment quality, time, cost, fairness, interruption, and human correction burden.

Exit criterion: a longitudinal evaluation demonstrates that the system can revise its path while
preserving intent, authority, provenance, and evidence across multiple competing wishes.

## Research questions

- How should incomparable wishes be prioritized without reducing values to one hidden score?
- When should the system seek clarification instead of planning around uncertainty?
- What evidence is sufficient to distinguish progress from performative activity?
- How can a person revise a future without losing the audit trail of the old one?
- Which topology changes improve delivery, and which merely move complexity out of sight?
- When should a wish remain unresolved rather than be optimized into the wrong outcome?
