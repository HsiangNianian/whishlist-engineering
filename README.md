# Whishlist Engineering

> **活在未来，不是跳过现实。**
>
> A whishlist is a portfolio of possible futures. The system keeps those futures explicit,
> governed, and moving until evidence says that one of them has become real.

The spelling is intentional: **Whishlist Engineering** is the project name. Domain language
still uses the ordinary words *wish* and *wishlist*.

Whishlist Engineering explores an agent system above the Agent Engineering Stack: one that
captures many human wishes, turns them into governed work, coordinates the right engineering
layers, and closes each wish only when its required outcome is supported by evidence.

> Status: **design proposal**. This repository currently defines vocabulary, boundaries, and a
> research roadmap. It does not yet ship a package, scheduler, autonomous agent, or stack adapter.

## The dramatic claim

Most software waits in the present for a command. A Whishlist system lives between the present
and a set of desired futures. It remembers what has not happened yet, asks what those futures
would actually require, and keeps reorganizing bounded work around the gap.

That sounds like “make a wish and let the agents handle it.” The engineering begins where that
sentence stops being magical:

- a wish is not yet an executable instruction;
- urgency is not authority;
- activity is not progress;
- a successful workflow is not necessarily a fulfilled outcome;
- adaptation must not silently rewrite what the human asked for.

The objective is not an omnipotent agent. It is a legible system that can hold multiple desired
futures without confusing imagination, permission, execution, and proof.

## Wish Engineering versus Whishlist Engineering

[Intent Engineering](https://github.com/HsiangNianian/intent-engineering), also nicknamed
**Wish Engineering**, owns one transformation:

```text
one human wish → one explicit, reviewable Intent Contract
```

**Whishlist Engineering** owns the portfolio around many such contracts:

```text
many wishes → clarification → admission → prioritization → dispatch → evidence → new reality
```

Wish Engineering asks:

> What does this wish actually commit the system to?

Whishlist Engineering asks:

> Which wishes exist, which may run now, and what evidence can move each one toward fulfillment?

## Place above the Agent Engineering Stack

Whishlist Engineering is a portfolio-governance and coordination plane, not an eighth execution
layer and not a monolithic replacement for the repositories below it.

```text
human wishes and changing circumstances
                  │
                  ▼
        ┌───────────────────────┐
        │ Whishlist Engineering│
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

| Repository | Owns | Whishlist boundary |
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

Whishlist Engineering is not intended to:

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

## License

[MIT](LICENSE)
