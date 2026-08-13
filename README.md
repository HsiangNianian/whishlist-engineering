# Wishlist Engineering

> **活在未来，不是跳过现实。**
>
> A wishlist is a portfolio of possible futures. The system keeps those futures explicit,
> governed, and moving until evidence says that one of them has become real.

Wishlist Engineering explores an agent system above the Agent Engineering Stack. It captures many
human wishes, turns them into governed work, and coordinates the right engineering layers.

A wish closes only when its required outcome is supported by evidence.

This is a research and learning repository for people exploring the future of Agent development.

It connects approachable concepts, proposed contracts, governance constraints, and open questions
before attempting to build the system they describe.

> Status: **design proposal**. This repository currently defines vocabulary, boundaries, and a
> research roadmap. It does not yet ship a package, scheduler, autonomous agent, or stack adapter.

## Who this is for

- **New Agent developers** can use the portfolio model to see how intent, execution, coordination,
  adaptation, and evidence differ.
- **Experienced builders** can examine integration boundaries before attempting a long-lived,
  multi-goal Agent control plane.
- **Frontier researchers** can challenge the lifecycle, governance invariants, and premise that an
  Agent system can responsibly maintain multiple desired futures.

You do not need to accept the dramatic claim to use the repository. The proposal is valuable only
to the extent that its terms become understandable, testable, and open to refutation.

## Choose a path

### Learn

Read [the dramatic claim](#the-dramatic-claim), compare Wish Engineering with Wishlist
Engineering, and then use [Concepts and vocabulary](docs/concepts.md) to separate wishes,
contracts, policies, dispatch plans, and evidence receipts.

### Build — planned

Use the [proposed contract surface](#proposed-contract-surface) and
[integration architecture](docs/architecture.md) to review or contribute to M0.

There is no runnable package yet. The first implementation must begin with deterministic offline
contracts.

### Research

Choose a question from the [research roadmap](docs/roadmap.md#research-questions).

State a falsifiable hypothesis, comparison policy, longitudinal fixture, evaluation method, and
governance failure modes before proposing autonomous portfolio behavior.

## The dramatic claim

Most software waits in the present for a command. A Wishlist system lives between the present and a
set of desired futures.

It remembers what has not happened yet, asks what those futures would require, and keeps
reorganizing bounded work around the gap.

That sounds like “make a wish and let the agents handle it.” The engineering begins where that
sentence stops being magical:

- a wish is not yet an executable instruction;
- urgency is not authority;
- activity is not progress;
- a successful workflow is not necessarily a fulfilled outcome;
- adaptation must not silently rewrite what the human asked for.

The objective is not an omnipotent agent. It is a legible system that can hold multiple desired
futures without confusing imagination, permission, execution, and proof.

## Wish Engineering versus Wishlist Engineering

[Intent Engineering](https://github.com/HsiangNianian/intent-engineering), also nicknamed
**Wish Engineering**, owns one transformation:

```text
one human wish → one explicit, reviewable Intent Contract
```

**Wishlist Engineering** owns the portfolio around many such contracts:

```text
many wishes → clarification → admission → prioritization → dispatch → evidence → new reality
```

Wish Engineering asks:

> What does this wish actually commit the system to?

Wishlist Engineering asks:

> Which wishes exist, which may run now, and what evidence can move each one toward fulfillment?

## Place above the Agent Engineering Stack

Wishlist Engineering is a portfolio-governance and coordination plane, not an eighth execution
layer and not a monolithic replacement for the repositories below it.

```text
human wishes and changing circumstances
                  │
                  ▼
        ┌───────────────────────┐
        │ Wishlist Engineering │
        │ portfolio · policy   │
        │ lifecycle · evidence │
        └───────────┬───────────┘
                    │ versioned contracts and adapters
                    ▼
┌─────────────────────────────────────────────────────────┐
│                Agent Engineering Stack                  │
│ Intent · Graph · Loop · Harness · Context · Prompt     │
│                         · Emergence                     │
└───────────────────────────┬─────────────────────────────┘
                            │
                            ▼
                outcome evidence or clarification
```

| Repository | Owns | Wishlist boundary |
| --- | --- | --- |
| [Prompt Engineering](https://github.com/HsiangNianian/prompt-engineering) | Model-facing instructions | References prompt artifacts; does not tune wording. |
| [Context Engineering](https://github.com/HsiangNianian/context-engineering) | Information assembly and provenance | Exposes portfolio facts; does not build model context. |
| [Harness Engineering](https://github.com/HsiangNianian/harness-engineering) | Runtime, tools, permissions, and containment | Requests approved work; cannot grant itself authority. |
| [Loop Engineering](https://github.com/HsiangNianian/loop-engineering) | Observe–act–verify–recover cycles | Consumes run state and evidence; does not control local iteration. |
| [Graph Engineering](https://github.com/HsiangNianian/graph-engineering) | Explicit multi-agent organization | Requests execution plans; does not own graph semantics. |
| [Emergence Engineering](https://github.com/HsiangNianian/emergence-engineering) | Bounded role and topology adaptation | Accepts adaptation evidence; does not let adaptation rewrite wishes or policy. |
| [Intent Engineering](https://github.com/HsiangNianian/intent-engineering) | Outcomes, constraints, authority, and acceptance evidence | Requires approved Intent Contracts before dispatch. |

Integration should happen through versioned contracts, adapters, and evidence receipts. It should
not happen by copying seven READMEs into a giant prompt or hiding seven responsibilities inside a
single orchestrator.

## Proposed lifecycle

```text
captured → clarifying → admitted → ready → active → verifying → fulfilled
     │          │           │        │       │
     └──────────┴───────────┴────────┴───────┴──→ paused / blocked
captured or admitted ────────────────────────────→ rejected / cancelled / superseded
```

The exact state machine is part of the first milestone. Every transition should record its actor,
reason, source revision, policy version, and supporting evidence.

## Proposed contract surface

- `WishRecord`: source text, provenance, revision, lifecycle state, and relationships;
- `PortfolioPolicy`: admission, priority, fairness, capacity, approval, and work-in-progress rules;
- `DependencyEdge`: a typed dependency, conflict, or supersession relationship;
- `DispatchEnvelope`: immutable references to approved contracts and requested execution;
- `EvidenceReceipt`: run identity, claimed outcome, verifier evidence, and acceptance result;
- `PortfolioEvent`: an attributable state transition suitable for audit and replay.

These are proposed domain artifacts, not implemented APIs. The first deterministic core should be
provider-neutral and operate without network access.

## Governance invariants

- No raw wish becomes runnable without an approved Intent Contract.
- Priority changes scheduling order; it never expands execution authority.
- Dispatch refers to exact contract versions and cannot silently reinterpret them.
- Revising a wish, dependency, contract, or policy invalidates stale dispatch plans.
- A process ending successfully does not prove that a wish was fulfilled.
- Paused, blocked, rejected, failed, and superseded wishes remain visible.
- Every portfolio transition is attributable and replayable.
- Models may draft classifications and plans; explicit policy owns consequential decisions.

## Non-goals

Wishlist Engineering is not intended to:

- turn a vague wish directly into a prompt;
- infer human values or silently resolve material ambiguity;
- replace an issue tracker or ordinary project-management product;
- execute tools, host agent loops, or implement graph runtimes;
- duplicate the seven lower-layer repositories in a monolith;
- treat a priority score as authorization;
- optimize throughput while hiding fairness or constraint violations;
- call a wish fulfilled merely because an agent stopped.

## Research map

- [Concepts and vocabulary](docs/concepts.md)
- [Proposed integration architecture](docs/architecture.md)
- [Research roadmap](docs/roadmap.md)
- [Decision 0001: project name and control-plane boundary](docs/decisions/0001-project-name-and-boundary.md)

The first target is intentionally modest: define a deterministic, auditable portfolio model before
connecting it to any model provider or agent runtime.

The long-term goal is an executable research platform, not an autonomous-product claim.

Each stage should teach the concept, expose a minimal reference implementation, and publish enough
evidence for newcomers and researchers to reproduce or reject its conclusions.

## License

[MIT](LICENSE)
