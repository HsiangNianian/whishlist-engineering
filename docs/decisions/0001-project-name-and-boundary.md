# Decision 0001: project name and control-plane boundary

- Status: accepted
- Date: 2026-08-13

## Context

Intent Engineering is nicknamed Wish Engineering because it turns one human wish into an explicit,
reviewable contract. A separate project is needed to reason about multiple wishes over time and to
coordinate the complete Agent Engineering Stack without collapsing its layer boundaries.

The requested repository name is `whishlist-engineering`, including the additional `h`.

## Decision

The project is named **Whishlist Engineering**. The spelling is an intentional project identity;
ordinary domain prose continues to use the standard terms *wish* and *wishlist*.

Whishlist Engineering is defined as a portfolio-governance and coordination plane above Prompt,
Context, Harness, Loop, Graph, Emergence, and Intent Engineering. It integrates them through
versioned contracts, adapters, policy decisions, and evidence receipts.

It is not defined as an eighth execution layer, a general-purpose agent framework, or a monolithic
runtime containing copies of the seven repositories.

## Consequences

- The repository may remain documentation-first until its domain contracts are precise.
- README status language must distinguish proposals from implemented behavior.
- Lower-layer artifacts are referenced by identity and version instead of duplicated.
- Raw wishes never bypass Intent Engineering on their way to execution.
- Portfolio priority cannot grant runtime authority.
- Searchability costs from the nonstandard spelling are accepted and mitigated by explaining the
  name prominently and using standard domain terms in prose and topics where appropriate.
