# Decision 0001: project name and control-plane boundary

- Status: accepted
- Date: 2026-08-13

## Context

Intent Engineering is nicknamed Wish Engineering because it turns one human wish into an explicit,
reviewable contract. A separate project is needed to reason about multiple wishes over time and to
coordinate the complete Agent Engineering Stack without collapsing its layer boundaries.

An initial draft used a nonstandard spelling. The standard English noun is *wishlist*, formed from
*wish* and *list*.

## Decision

The project is named **Wishlist Engineering**, and its repository slug is `wishlist-engineering`.

Wishlist Engineering is defined as a portfolio-governance and coordination plane above Prompt,
Context, Harness, Loop, Graph, Emergence, and Intent Engineering. It integrates them through
versioned contracts, adapters, policy decisions, and evidence receipts.

It is not defined as an eighth execution layer, a general-purpose agent framework, or a monolithic
runtime containing copies of the seven repositories.

## Consequences

- The project, repository, current documentation, and external links use the standard spelling.
- Published Git history may retain the initial misspelling; correcting it does not justify rewriting
  shared history.
- The repository may remain documentation-first until its domain contracts are precise.
- README status language must distinguish proposals from implemented behavior.
- Lower-layer artifacts are referenced by identity and version instead of duplicated.
- Raw wishes never bypass Intent Engineering on their way to execution.
- Portfolio priority cannot grant runtime authority.
