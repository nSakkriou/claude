---
name: contract-testing
description: >
  Concept, rationale, and strategy for contract testing on port interfaces in hexagonal architecture.
  Covers what a contract test is, why it matters, what to test, and how to structure the behavioral spec.
  Use this skill whenever discussing contract testing, port interface testing, adapter validation,
  behavioral specs, or why in-memory adapters are trustworthy. Applies to any programming language.
  Trigger even if the user doesn't say "contract test" — if they're asking how to test a port,
  an adapter, or how to ensure adapter interchangeability, this skill applies.
---

# Contract Testing — Port Interfaces

## What is a contract test?

A contract test is a **behavioral specification of an interface**. It describes what any implementation of a port must do to be considered valid — independent of how it does it.

In a hexagonal architecture, port interfaces decouple the domain from infrastructure (databases, external APIs, message brokers, secret managers, etc.). A contract test enforces that every adapter plugged into a port respects the same observable behavior.

## Why do we write contract tests?

**1. Safe implementation swaps**
When you replace an adapter (e.g., swap Vault for AWS Secrets Manager), running the contract against the new adapter immediately tells you if the behavioral contract is respected. No functional regression can go undetected.

**2. In-memory adapter as a first-class citizen**
Every port interface ships with an in-memory adapter that passes the contract. This means unit tests (use cases, domain logic) can use the in-memory adapter with full confidence — it is not a fake, it is a verified implementation. There is no risk of "the test passes but the real adapter behaves differently."

**3. The contract IS the specification**
The contract replaces prose documentation. Reading it tells you exactly what behavior is expected: which errors are returned, what isolation guarantees exist, what happens in edge cases. It is always up to date because it is executable.

**4. Consistency across implementations**
All adapters for the same port — in-memory, real, test doubles — share the same test suite. If a new edge case is discovered, adding it to the contract immediately validates all adapters.

---

## How to structure a contract

A contract is a behavioral spec organized around the interface's methods. For each method, cover:

- **Happy path** — expected output for a valid input
- **Error cases** — specific error codes, not just "an error occurred"
- **Edge cases** — empty input, duplicates, missing entities, etc.
- **Integration section** — a full lifecycle test (create → verify → delete) that cuts across multiple methods

The contract is **declarative**: it says what must happen, not how. It runs against any adapter that implements the interface.

### What to test (and what not to)

| Scenario | Include |
|---|---|
| Happy path for each method | Yes |
| Error cases with exact error code | Yes |
| Batch atomicity (all-or-nothing) | If the interface has batch operations |
| Idempotence | If the operation is expected to be idempotent |
| Isolation between entities (separate IDs) | If the interface partitions state by ID |
| Full lifecycle (Integration section) | Always |
| Performance / timing | No |
| Internal implementation details | No |
| Panics / nil safety | No |

### General rules

- Tests must run sequentially — never in parallel. Each test gets a fresh adapter instance via a `factory` function.
- State cleanup runs after every test via an `afterEach` hook. Log what is cleaned so failures are diagnosable.
- If an adapter requires real infrastructure, configure it via environment variables. Document the prerequisite in the test file. Never skip tests conditionally — a test that sometimes doesn't run is not a contract.
- Error assertions must be precise: verify the exact error code, not just that an error was returned.

---

## Anatomy of the contract/adapter pair

A contract typically lives in two files:

| File | Location | Role |
|---|---|---|
| `<name>_contract` | Same package as the interface | Declares the behavioral spec |
| `<adapter>_test` | Adapter package | Binds a concrete implementation to the spec |

The contract is written once and shared. Binding a new adapter to it requires no changes to the contract — only a new test file in the adapter package.

---

## Index — Language-Specific Implementation Guides

| Language | Reference file |
|---|---|
| Go | [references/golang.md](./references/golang.md) |
