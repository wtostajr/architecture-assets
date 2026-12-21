# Architecture Assets

**Visual explanations of software architecture, Domain-Driven Design, distributed systems, and AI-enabled enterprise platforms.**

This repository contains diagrams and supporting visual assets for my public architecture notes, GitHub Gists, and technical discussions.

The goal is to make complex architectural decisions easier to understand, communicate, and challenge.

> Architecture should make complexity understandable, ownership explicit, and change easier.

## Why this repository exists

Enterprise architecture is not simply about choosing technologies, defining services, or drawing system boundaries.

It is about making deliberate decisions concerning:

- **Business ownership** — who owns decisions, rules, state, and invariants?
- **Domain boundaries** — where should responsibilities begin and end?
- **Integration** — how should independent capabilities collaborate?
- **Change** — how can systems evolve without compromising historical integrity?
- **Coordination** — how should long-running processes operate across distributed systems?
- **Intelligence and automation** — where should AI participate without obscuring accountability?

These questions become particularly important in complex, regulated, and transaction-intensive environments.

The diagrams in this repository explore these challenges through practical examples, frequently drawing on insurance and financial services.

The underlying principles apply across industries.

## Architecture principles

The work published here is guided by several principles.

### Business ownership before technical decomposition

Identify who owns business decisions, rules, and invariants before determining service or deployment boundaries.

### Domain boundaries before integration contracts

Understand responsibilities and dependencies before designing APIs, events, or shared services.

### Business outcomes over internal implementation details

Integrations should communicate meaningful business facts without unnecessarily exposing internal domain models.

### Coordination without ownership confusion

Orchestration and workflow engines can coordinate activities without assuming authority over the business decisions of participating domains.

### Evolution without rewriting history

Versioning, temporal modeling, and decision traceability should allow business systems to evolve while preserving historical explainability.

### Architectural intent backed by evidence

Architectural quality should be evaluated through explicit fitness criteria and observable evidence, ensuring that the system continues to deliver its intended properties as it evolves.

### AI with explicit accountability

AI agents and models can provide intelligence and execute authorized tasks, but their participation must respect business authority, policies, and control boundaries.

### Abstraction in service of change

Introduce shared abstractions when they reduce the total cost of change without unnecessarily coupling independently evolving responsibilities.

### Authorization aligned with business authority

Keep ownership of business authorization policies with the responsible capability, while enforcing access consistently across trust boundaries.

### Bounded authority over implicit trust

Constrain the authority of each identity by mandate, scope, and validity, limiting the business consequences of compromised identities and preventing unintended privilege amplification across trust boundaries.

### Business observability beyond technical health

Make expected business outcomes, milestones, and deadlines observable across domain boundaries, correlating business facts with technical evidence without transferring authority over business state.

### Business continuity through deliberate degradation

Define how each dependency failure affects the business operation, choosing degradation, deferred execution, suspension, or fail-closed behavior according to the guarantees that must be preserved.

### Deployment autonomy justified by evidence

Separate deployment boundaries when measurable gains in change autonomy, scalability, or failure isolation justify the recurring cost of distribution and the capability is ready for independent operation.

### Modernization through explicit authority transfer

Replace legacy capabilities incrementally when safe migration boundaries can be established, transferring business decisions, authoritative state, and operational accountability explicitly while designing coexistence and its eventual removal.

## Architecture notes and diagrams

The repository supports a growing collection of public GitHub Gists.

| Topic | Architectural question |
|---|---|
| Who Owns the Invariant? | Which bounded context has authority over a business rule? |
| Rule or Outcome? | Does a consuming context need the rule or only its outcome? |
| Choreography or Orchestration? | When is explicit process coordination necessary? |
| Design Events That Survive Change | How can integration contracts remain stable as systems evolve? |
| A Bounded Context Is Not a Microservice | How do domain boundaries differ from deployment boundaries? |
| Where Does AI Belong in the Architecture? | How can AI contribute without assuming business authority? |
| An AI Agent Is Not a Business Process | How should agent autonomy relate to business process ownership? |
| When Does a Shared Capability Become a Bounded Context? | When does technical reuse justify independent domain ownership? |
| What Happens When Business Rules Change? | How should rule versions and historical decisions be managed? |
| Who Owns the State of a Long-Running Business Process? | How does coordination state differ from authoritative business state? |
| What Happens When a Cross-Domain Process Fails? | How should independent domains recover when a distributed business process partially succeeds? |
| When Is a Retry Actually Safe? | How can repeated attempts preserve one intended business effect? |
| When Is Eventual Consistency Acceptable? | When can consumers tolerate stale information without compromising business invariants? |
| Who Owns the Truth When Data Is Replicated? | Who can authoritatively change a business fact, and how should downstream representations be corrected? |
| How Do You Know an Architecture Is Working? | How can architectural goals be translated into measurable fitness criteria and validated through observable evidence? |
| When Does an Abstraction Become a Liability? | When does the cost of abstraction and coordination outweigh the cost of duplication? |
| Where Should Authorization Decisions Live? | How should business policy ownership and authorization enforcement be distributed across trust boundaries? |
| What Does Zero Trust Mean Inside an Application? | How can bounded authority limit the blast radius of a compromised identity across service boundaries? |
| Can You Observe a Business Outcome Across Services? | How can expected business outcomes and overdue milestones be observed across services, even when technical health indicators remain normal? |
| What Happens When a Dependency Becomes Unavailable? | When should an operation degrade, defer work, remain pending, or fail closed when a dependency becomes unavailable? |
| When Should You Split a System? | When do measurable gains in autonomy justify independent deployment and the recurring cost of distribution? |
| How Do You Modernize Without a Big-Bang Rewrite? | How can legacy capabilities be progressively replaced while preserving business continuity and transferring authority explicitly? |

Each diagram is intended to communicate one architectural distinction clearly.

The accompanying Gists provide additional reasoning, examples, trade-offs, and practical design questions.

## Repository organization

```text
architecture-assets/
├── gist-images/
│   ├── who-owns-the-invariant.svg
│   ├── rule-or-outcome.svg
│   ├── choreography-or-orchestration.svg
│   ├── design-events-that-survive-change.svg
│   ├── bounded-context-is-not-a-microservice.svg
│   ├── where-does-ai-belong-in-the-architecture.svg
│   ├── an-ai-agent-is-not-a-business-process.svg
│   ├── shared-capability-or-bounded-context.svg
│   ├── business-rule-versioning-and-effective-dates.svg
│   ├── process-coordination-vs-business-state.svg
│   ├── cross-domain-failure-and-recovery.svg
│   ├── when-is-a-retry-actually-safe.svg
│   ├── when-is-eventual-consistency-acceptable.svg
│   ├── who-owns-the-truth-when-data-is-replicated.svg
│   ├── how-do-you-know-an-architecture-is-working.svg
│   ├── when-does-an-abstraction-become-a-liability.svg
│   ├── what-does-zero-trust-mean-inside-an-application.svg
│   ├── can-you-observe-a-business-outcome-across-services.svg
│   ├── what-happens-when-a-dependency-becomes-unavailable.svg
│   ├── when-should-you-split-a-system.svg
│   └── how-do-you-modernize-without-a-big-bang-rewrite.svg
└── README.md
```

The SVG assets are designed for direct embedding in GitHub Markdown and other technical documentation.

They use a consistent, minimalist visual language to prioritize architectural clarity over decoration.

## Topics

- Domain-Driven Design (DDD)
- Enterprise Architecture
- Event-Driven Architecture
- Distributed Systems
- Bounded Contexts and Domain Ownership
- Business Process Coordination
- Distributed Recovery and Compensation
- Consistency Guarantees and Business Invariants
- Data Authority, Replication, and Reconciliation
- Architectural Quality, Fitness Functions, and Evolution
- Abstraction, Reuse, and Change Coupling
- Authorization, Tenant Isolation, and Security Governance
- Temporal Modeling and Rule Versioning
- AI Agents and Enterprise Systems
- Business and Technology Alignment
- Zero Trust, Bounded Authority, and Trust Blast Radius
- Business Observability, Outcome Monitoring, and Exception Visibility
- Dependency Resilience, Graceful Degradation, and Business Continuity
- Modular Monoliths, Deployment Autonomy, and Architectural Evolution
- Incremental Modernization, Transition Architecture, and Authority Transfer

## Using these assets

These diagrams are published as visual companions to architectural discussions.

They can be explored directly in this repository or through the associated public Gists.

When referencing or reusing an asset, please preserve the intended architectural meaning and provide attribution to the repository.

The diagrams illustrate conceptual patterns and trade-offs. They are not intended as universal implementation prescriptions.

## About the author

**Walter Tosta**

*Systems engineer at heart. Building at the intersection of technology, AI, and business.*

My work combines enterprise technology, business operations, and transformation leadership.

I am particularly interested in how clear domain boundaries, explicit accountability, and pragmatic architectural decisions help organizations simplify complexity and evolve their capabilities.

These notes reflect an ongoing exploration of architecture as a bridge between business strategy and executable technology.

---

**Good architecture is not about maximizing abstraction. It is about making responsibilities clear, decisions explainable, and change manageable.**
