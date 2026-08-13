# Proposed integration architecture

Whishlist Engineering should integrate the Agent Engineering Stack without absorbing it. Its core is
a deterministic portfolio state machine surrounded by explicit adapters.

```text
wish sources
    │
    ▼
intake adapter ──→ WishRecord revisions
                         │
                         ▼
                 portfolio state machine ←── PortfolioPolicy
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
      clarification  dispatch plan  lifecycle view
             │           │
             ▼           ▼
      Intent adapter   stack adapters
             │           │
             └─────┬─────┘
                   ▼
       versioned lower-layer contracts
                   │
                   ▼
          evidence receipt adapter
                   │
                   ▼
             PortfolioEvent log
```

## Deterministic core

Given the same portfolio state, policy version, and time input, the core should produce the same:

- transition decisions;
- eligibility set;
- dependency and conflict analysis;
- capacity allocation;
- explained dispatch plan;
- stale-reference findings.

Models may draft wishes, classifications, relationships, or plans outside this core. Their outputs
remain proposals until validated under explicit policy.

## Layer adapters

### Intent Engineering

Input: a `WishRecord` revision requiring clarification or compilation.

Output: an approved, rejected, or clarification-required Intent Contract reference.

Invariant: no other adapter may convert raw wish text into execution authority.

### Graph Engineering

Input: an approved contract plus a requested delivery boundary.

Output: a versioned graph specification or planning failure.

Invariant: graph structure organizes work but does not redefine portfolio priority or intent.

### Harness Engineering

Input: a dispatch envelope and lower-layer execution request.

Output: authorization decision, audit trail, run identity, and execution events.

Invariant: Whishlist may request capabilities but cannot grant them.

### Loop Engineering

Input: bounded work inside an approved run.

Output: observations, attempts, verification, recovery, and stop reasons.

Invariant: local iteration budgets do not alter portfolio policy.

### Context Engineering

Input: versioned portfolio facts and provenance appropriate to a decision.

Output: a bounded context bundle with inclusion and exclusion audit.

Invariant: context assembly cannot mutate portfolio state.

### Prompt Engineering

Input: approved contract fragments and bounded context.

Output: model-facing instruction artifacts and experiment evidence.

Invariant: prompt wording is never the canonical source of wishes, policy, or authority.

### Emergence Engineering

Input: a mutation envelope bounded by the approved contract and runtime policy.

Output: audited topology or role changes and their evidence.

Invariant: self-organization cannot revise a wish, Intent Contract, or PortfolioPolicy.

## Event log and projections

Portfolio mutation should produce append-only `PortfolioEvent` records. Human-facing lists,
dashboards, dependency graphs, and metrics are projections that can be rebuilt from the log.

This design keeps history visible, supports replay, and prevents a mutable “current status” field
from becoming the only account of why the system believes a future was fulfilled.

## Failure boundary

Adapters are expected to fail, time out, return stale versions, or disagree. Integration should be
idempotent and reject stale evidence instead of silently applying it. A lower-layer failure changes
portfolio evidence or lifecycle state; it does not permit the control plane to improvise authority.
