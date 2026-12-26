# Delavar Engineering Lab

A portfolio of independent, reusable engineering projects designed to explore programming paradigms, build production-quality components, and combine proven capabilities in larger systems.

**Current status:** documentation foundation and active discovery. The six project tracks are proposals, not implemented or production-ready software.

**Current focus:** Knowledge Graph Engine (priority 1) and Image Compute Engine (priority 2). Both remain behind their G0 evidence gates; this priority does not claim implementation approval.

## Mission

Build real, independently useful software that turns architectural ideas and programming paradigms into reusable engineering assets. Each project must be understandable, testable, operable, and consumable through an explicit interface.

## Project portfolio

| Project | Priority | Primary paradigms | Candidate implementation | Reusable asset |
|---|---:|---|---|---|
| Knowledge Graph Engine | 1 | Functional, logic-oriented querying, scripting | Clojure core; optional Python ingestion through a language-neutral interface | Immutable graph query and traversal library |
| Image Compute Engine | 2 | Imperative, functional, FFI | Rust + Python/PyO3 | Focused native image-processing kernels |
| DevOps Automation Engine | Deferred | Scripting, object-oriented | Python | Declarative pipeline runner and plugin contract |
| Business Rule Engine | Deferred | Logic, object-oriented integration | Prolog + Python or Java | Explainable rule evaluation service |
| Distributed Compute Lab | Deferred | Concurrent, functional | Elixir/Erlang; Go comparison | Supervised workers and message-processing patterns |
| Embedded Real-Time Controller | Deferred | Imperative, concurrent | C or Rust; target selected during discovery | Deterministic task and hardware abstraction patterns |

## Documentation lifecycle

All six candidates have initial briefs, architecture, development, operations, contract/verification, and discovery documents. Each priority project has an eight-document handbook (`00`–`07`), including its decision log and dedicated G0 evidence-collection playbook. See the [documentation map](docs/README.md), [priority tracks](docs/PRIORITY_TRACKS.md), and [portfolio discovery register](docs/DISCOVERY_REGISTER.md).

## Working principles

- Keep projects independently buildable and useful.
- Standardize contracts at boundaries; do not force identical internal technologies.
- Prefer the simplest integration that satisfies a measured requirement.
- Do not introduce distributed infrastructure, databases, containers, or extra languages without a documented need.
- Treat security, tests, observability, and documentation as product requirements.
- Mark assumptions, proposals, and verified implementation facts distinctly.
- Integrate projects only after standalone acceptance and an explicit integration use case.
- Do not start implementation until G0 discovery has validated a real scenario and compared credible alternatives.

## Status and next steps

See the [portfolio charter](docs/PORTFOLIO_CHARTER.md), [roadmap](docs/PORTFOLIO_ROADMAP.md), [priority tracks](docs/PRIORITY_TRACKS.md), [discovery register](docs/DISCOVERY_REGISTER.md), and [composition architecture](docs/COMPOSITION_ARCHITECTURE.md).

No software implementation, benchmark result, deployment, or integration is claimed by this documentation-only foundation.
