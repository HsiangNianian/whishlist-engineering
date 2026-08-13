# Concepts and vocabulary

Wishlist Engineering separates a desired future from the machinery that may eventually produce
it. The separation prevents a raw request from becoming accidental authority.

This document is the beginner-facing vocabulary path. Each term should remain understandable
without a specific Agent framework, while the proposed contracts make its consequences precise
enough for advanced readers to test.

## Core terms

### Wish

A human expression of a desired future. It may be ambiguous, contradictory, infeasible, or outside
the system's authority. A wish is source material, not an executable instruction.

### Intent Contract

The reviewed output of Intent Engineering: outcome, evidence requirements, constraints, priorities,
authority boundaries, and ambiguity policy for one wish. Only an approved version is eligible for
dispatch.

### Wishlist

A versioned portfolio of wishes, their contracts, relationships, lifecycle states, and evidence.
It preserves both active and unresolved futures rather than reducing them to a work queue.

### Portfolio policy

Explicit rules governing admission, priority, fairness, capacity, work in progress, approvals, and
state transitions. Policy must be versioned because a plan is meaningful only under the rules that
produced it.

### Dispatch plan

A side-effect-free proposal identifying which approved work is eligible to start and why other work
is deferred, blocked, rejected, or awaiting clarification. Execution belongs to lower layers.

### Evidence receipt

An attributable record connecting an exact run to claimed outcomes and Intent Contract acceptance
criteria. A receipt may support fulfillment, rejection, revision, or further verification.

## Important distinctions

| Concept | Not equivalent to |
| --- | --- |
| Wish | Command or permission |
| Priority | Authority |
| Dispatch | Execution |
| Workflow completion | Outcome fulfillment |
| Model confidence | Accepted evidence |
| Adaptation | Permission to rewrite intent or policy |
| Portfolio | FIFO task queue |

## Relationship types

The initial model should distinguish at least:

- `depends_on`: one wish cannot become ready until another condition is satisfied;
- `conflicts_with`: two wishes cannot be fulfilled together under current constraints;
- `supersedes`: a later wish replaces an earlier one without erasing its history;
- `duplicates`: two records describe materially the same desired future;
- `contributes_to`: fulfillment provides evidence or progress for a broader wish.

Relationships are versioned assertions with provenance, not timeless facts.

## Lifecycle questions

Every state transition should be able to answer:

1. Which wish revision moved?
2. Who or what proposed and approved the transition?
3. Under which policy version?
4. Which contract, dependency, dispatch, run, and evidence revisions were considered?
5. Why was the transition valid?
6. What would invalidate it?

If the system cannot answer those questions, it is tracking activity rather than governing futures.

Future examples should pair every successful transition with a nearby counterexample. The purpose
is to teach why a transition is valid, not merely demonstrate that a schema accepts it.
