---
name: backend-architecture
description: >
  Design and implement a backend component following hexagonal architecture and DDD principles.
  Covers domain modeling, use cases, ports, adapters, controllers (sync HTTP and async event-driven),
  dependency injection, configuration, observability, and testing strategy per layer.
  Use this skill whenever creating or structuring a backend service, feature, or component —
  whether starting from scratch, adding a new feature, refactoring architecture, or asking how to
  implement a specific layer (domain, use case, port, adapter, controller). Applies to any
  programming language. Trigger even if the user doesn't use the words "hexagonal" or "DDD" —
  if they're building backend structure, this skill applies.
---

# Backend Architecture — Hexagonal Architecture + DDD

## Part 1 — Concepts (Language-Agnostic)

### What is hexagonal architecture?

Hexagonal architecture (also called Ports & Adapters) isolates the core business logic of an application from the outside world. The application has a center (domain + use cases) and a periphery (adapters that connect to databases, APIs, message brokers, etc.). The center never depends on the periphery — only the reverse.

```
         ┌──────────────────────────────────────┐
         │             Adapters                  │
         │  ┌────────────────────────────────┐  │
         │  │        Use Cases               │  │
         │  │  ┌──────────────────────────┐  │  │
         │  │  │        Domain            │  │  │
         │  │  └──────────────────────────┘  │  │
         │  └────────────────────────────────┘  │
         └──────────────────────────────────────┘
               ↑                         ↑
          Controllers                  Ports
      (HTTP, Events)            (Repository, Bus...)
```

### Why hexagonal architecture?

- **Testability:** Domain and use cases are tested without any infrastructure. In-memory adapters replace real ones.
- **Replaceability:** Swapping a database or external API requires only changing an adapter, never touching domain or use cases.
- **Clarity of responsibility:** Each layer has a single reason to change.
- **Onboarding:** Reading the domain and use cases gives a complete understanding of the business logic, independent of infrastructure details.

---

### The Layers

#### 1. Domain

The domain contains **everything that exists in the business context independently of any infrastructure**. Nothing in the domain knows about databases, HTTP, message brokers, or external APIs.

It contains:
- **Entities** — objects with identity and lifecycle (e.g., `Order`, `Client`)
- **Value objects** — immutable objects defined by their value, not identity (e.g., `Status`, `Price`, `ClientID`)
- **Factory functions** — constructors that enforce business invariants at creation time
- **Business rules** — pure functions operating on domain objects
- **Domain errors** — errors that carry business meaning

**No primitive obsession.** Any concept with business meaning must have its own type, even if the underlying representation is a string or a number. A `ClientID` is not a `string` — it carries semantic meaning, potential validation, and may expose behavior.

**Errors live close to their caller.** Domain errors are declared in the domain package. Port contract errors are declared in the port package. Use case errors are declared in the use case. There is no centralized error registry.

#### 2. Use Cases

Use cases orchestrate domain objects and ports to fulfill a business operation.

A use case:
- Has a single responsibility
- Receives an input (a dedicated struct when the operation needs 3 or more parameters, excluding context)
- Uses ports to interact with the outside world
- Applies domain logic
- Returns an output or an error — never HTTP types, never infrastructure types

**CQRS (optional):**
- **Command** — mutates state (create, update, delete). Returns minimal output or an error.
- **Query** — reads state without mutation. Returns data.

By default, use cases do not need to be segregated into Command/Query unless the project explicitly adopts CQRS. When CQRS is applied, commands and queries must live in separate files, have distinct input/output types, and must not share infrastructure concerns.

**Idempotence rule:** Any use case triggered by an asynchronous event **must be idempotent**. It must verify that the operation has not already been performed before executing it. This prevents double-processing on message replay.

#### 3. Ports

Ports are **interfaces declared by the application** describing what it needs from the outside world. They belong to the application layer, not to the adapters.

- Ports are defined in terms of domain types, not infrastructure types.
- Every port must have a **contract test** that any implementation must pass. The contract is written once and applied to all adapters.

#### 4. Adapters

Adapters are concrete implementations of ports. An adapter bridges a port to a specific technology.

- An adapter is named after the technology it uses (e.g., `RepositoryPostgres`, `SecretManagerVault`).
- Every adapter with an **external dependency** must have a companion **in-memory adapter**. The in-memory version passes the same contract tests and is used in unit and integration tests.
- An adapter with **no external dependency** (e.g., a pure in-memory store that is the production implementation) does not need a separate in-memory counterpart.

#### 5. Controllers

Controllers are the **entry points** into the application. They receive external signals and call use cases. They contain no business logic.

Two kinds:
- **Synchronous controllers** — triggered by HTTP requests. Translate HTTP input → use case input → HTTP response.
- **Asynchronous controllers** — triggered by events. Deserialize the event payload → call the use case.

**API-first (synchronous):** The HTTP API specification (e.g., OpenAPI) is written before the implementation. The spec must declare all possible responses including error cases. A default `500 Internal Server Error` must always be present. Controller code is generated from the spec. Error mapping (domain error → HTTP status) is centralized.

#### 6. Configuration

Each service owns its configuration struct. Configuration is not shared between services. A common base (e.g., observability, bus) may be reused via composition, but service-specific values are always local. Configuration is injected only into adapters and controllers — never into the domain or use cases.

#### 7. Dependency Injection (Entrypoint)

The entrypoint (`cmd` or equivalent) is the **only place** where all dependencies are wired together, in this order:
1. Load configuration
2. Initialize observability (tracing, health)
3. Build adapters (injected with config)
4. Build use cases (injected with port interfaces)
5. Build controllers (injected with use cases)
6. Start servers/listeners
7. Handle graceful shutdown

The dependency graph flows strictly inward: controllers → use cases → ports ← adapters.

#### 8. Observability

Every component should expose:
- **Health endpoints** (liveness and readiness) — required for Kubernetes and orchestration platforms
- **Distributed tracing** via OpenTelemetry — required for production observability

These are infrastructure concerns initialized at the entrypoint before any traffic is accepted.

---

## Part 2 — Testing Strategy (Language-Agnostic)

Each layer has a distinct testing approach. The goal is to maximize confidence while minimizing the cost of setup and maintenance.

### Domain — Pure Unit Tests

The domain has no external dependencies, so tests are pure unit tests. No mocks, no in-memory adapters, no network.

- Test every factory function: valid inputs, invalid inputs, invariant enforcement.
- Test every business rule function: expected outputs, edge cases.
- Test value object behavior: equality, validation, transformation.

These are the fastest tests and must cover the most ground.

### Use Cases — Unit Tests with In-Memory Adapters

Use cases depend on ports. Tests inject in-memory adapters (which pass the port contract) instead of mocks. This approach provides realistic behavior without infrastructure.

- Test the happy path: expected state change, expected output.
- Test each failure path: what happens when a port returns an error, when a precondition fails.
- Test idempotence for event-driven use cases: running the same use case twice must produce the same result.

Do **not** use mocks for ports. The in-memory adapter is the verified substitute (it passes the contract). Mocks only encode assumptions, not behavior.

### Ports & Adapters — Contract Tests

Every port interface has a **contract test** that any adapter must pass. The contract is written once and applied to all adapters (in-memory and real).

Key points:
- The in-memory adapter passes the contract → it is trustworthy in use case tests.
- The real adapter passes the contract → swapping it does not break use cases.
- Adding a new adapter = binding it to the existing contract, no new test logic.

→ See the **`contract-testing`** skill for the concept, strategy, and language-specific implementation guides.

### Synchronous Controllers (HTTP) — Spec-First Tests

The OpenAPI spec defines the contract of the HTTP API. **Tests should be generated from the spec as much as possible**, not written by hand.

- Use the OpenAPI spec to generate request validation tests and response shape validation.
- Hand-written controller tests focus only on **error mapping logic**: given a domain error, does the correct HTTP status and body come out?
- Do not duplicate in controller tests what the use case tests already cover.

### Asynchronous Controllers (Event Consumer) — Thin Tests

Event consumers are thin by design (deserialize → call use case). Testing them in isolation has low value.

- Test that the correct use case is called with the correctly deserialized payload.
- Rely on use case tests for business logic coverage.
- Rely on contract tests for bus adapter behavior.

---

## Part 3 — Implementation Checklist

**Domain:**
- [ ] No imports from port, adapter, controller, or infrastructure packages
- [ ] All business identifiers have their own type (no primitive obsession)
- [ ] Factory functions validate invariants and return domain errors
- [ ] Domain errors declared close to their use, not in a global registry

**Use Cases:**
- [ ] One unit per use case, one `execute` method
- [ ] Input struct (or equivalent) used when ≥ 3 parameters (excluding context)
- [ ] No HTTP, no database, no framework imports
- [ ] Event-driven use cases are idempotent
- [ ] Tests use in-memory adapters, not mocks

**Ports:**
- [ ] Interface defined in terms of domain types only
- [ ] Companion contract test exists
- [ ] Port errors declared in the port package

**Adapters:**
- [ ] Named after the technology (`RepositoryPostgres`, not `RepositoryImpl`)
- [ ] In-memory adapter exists for every adapter with external dependency
- [ ] Both in-memory and real adapter bound to the port contract

**Controllers (HTTP):**
- [ ] OpenAPI spec written before the implementation
- [ ] All error responses declared in the spec, including 500
- [ ] Handler code generated from the spec where possible
- [ ] Error mapping centralized
- [ ] Controller tests focus only on error mapping, not business logic

**Controllers (Async):**
- [ ] Thin: deserialize → call use case → return error
- [ ] Tests verify routing and deserialization only

**Entrypoint:**
- [ ] Observability initialized first (before adapters)
- [ ] Health endpoints started before accepting traffic
- [ ] Graceful shutdown handled
- [ ] Single wiring point — no DI elsewhere

**Configuration:**
- [ ] One config struct per service
- [ ] Never injected into domain or use cases

---

## Index — Language-Specific Implementation Guides

| Language | Reference file | Notes |
|---|---|---|
| Go | [references/golang.md](./references/golang.md) | See also: `contract-testing` |
