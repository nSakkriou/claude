# Go Implementation Guide — Contract Testing

> This file is the Go-specific reference for the `contract-testing` skill.
> For the concept and strategy, see [SKILL.md](../SKILL.md).

---

## Anatomy

A contract is made of two files:

| File | Location | Role |
|---|---|---|
| `<name>_contract.go` | Same package as the interface | Declares the behavioral spec |
| `<adapter>_test.go` | Adapter package (`_test` suffix) | Binds a concrete implementation to the spec |

---

## Step 1 — Declare the contract

In the **same package as the port interface**, create `<name>_contract.go`.

```go
package port

import (
    "gg/libs/contract"
    "testing"
    "github.com/stretchr/testify/assert"
)

var MyPortContract = contract.Declare[MyPort]().
    WithTestSuite(func(t *testing.T, factory func() MyPort, beforeEach contract.BeforeEach, afterEach contract.AfterEach) {
        // test cases go here
    })
```

**Rules:**
- The variable is exported (`MyPortContract`)
- `contract.Declare[T]()` is generic over the interface type
- `WithTestSuite` receives a `factory` (fresh instance per test), `beforeEach`, and `afterEach`

---

## Step 2 — Structure the test suite

Organize tests by **method**, then by **scenario**. Always use `t.Run`.

```go
t.Run("MethodName", func(t *testing.T) {
    t.Run("Should <expected behavior> when <condition>", func(t *testing.T) {
        // Given
        adapter := factory()
        beforeEach(t)
        defer afterEach(t)

        // When
        result, err := adapter.MethodName(t.Context(), ...)

        // Then
        assert.Nil(t, err)
        assert.Equal(t, expected, result)
    })
})
```

**Rules:**
- Test names must be in English
- Follow the form `Should <behavior> when <condition>` where applicable
- Always use `// Given`, `// When`, `// Then` comments
- `factory()` is called at the start of each test — never shared across tests
- `beforeEach(t)` is called immediately after `factory()`
- `defer afterEach(t)` is placed right after `beforeEach(t)` so cleanup always runs

---

## Step 3 — Define helpers as closures inside the test suite

Helpers that prepare state or assert shared conditions must be defined **inside** the `WithTestSuite` closure, never exported.

```go
WithTestSuite(func(t *testing.T, factory func() MyPort, beforeEach contract.BeforeEach, afterEach contract.AfterEach) {

    createEntity := func(t *testing.T, adapter MyPort, input Input) EntityID {
        t.Helper()
        id, err := adapter.Create(t.Context(), input)
        require.Nil(t, err)
        return id
    }

    assertEntityExists := func(t *testing.T, adapter MyPort, id EntityID) {
        t.Helper()
        exists, err := adapter.Exists(t.Context(), id)
        assert.Nil(t, err)
        assert.True(t, exists)
    }

    // ... test cases using these helpers
})
```

---

## Step 4 — Add an Integration section

Every contract **must** contain an `Integration` section that covers the full lifecycle of the resource.

```go
t.Run("Integration", func(t *testing.T) {
    t.Run("Should create, verify existence, and delete a resource", func(t *testing.T) {
        // Given
        adapter := factory()
        beforeEach(t)
        defer afterEach(t)

        // When: Create
        id := createEntity(t, adapter, validInput)

        // Then
        assertEntityExists(t, adapter, id)

        // When: Delete
        err := adapter.Delete(t.Context(), id)

        // Then
        assert.Nil(t, err)

        exists, err := adapter.Exists(t.Context(), id)
        assert.Nil(t, err)
        assert.False(t, exists)
    })
})
```

---

## Step 5 — Verify typed error codes, never just error presence

Always assert on the specific error code, not just `assert.NotNil(t, err)`.

```go
// Bad
assert.NotNil(t, err)

// Good
assert.NotNil(t, err)
assert.Equal(t, code.ResourceNotFound, err.Code())
```

---

## Step 6 — Cleanup in afterEach with logging

The `afterEach` passed to `WithAfterEach` in the adapter test must clean state **and log what it cleans**.

```go
secret.ManagerContract.
    WithFactory(func() secret.Manager {
        return getInstance()
    }).
    WithAfterEach(func(t *testing.T) {
        keys, err := cleanInstance.ListSecretKeys(t.Context(), contractID)
        if err != nil {
            t.Logf("[afterEach] failed to list keys: %v", err)
            return
        }
        if len(keys) > 0 {
            t.Logf("[afterEach] deleting keys: %v", keys)
            if err := cleanInstance.DeleteSecrets(t.Context(), contractID, keys...); err != nil {
                t.Fatalf("[afterEach] failed to delete keys: %v", err)
            }
        }
    }).
    Build().
    IsValid(t)
```

**Rule:** never use `t.Skip()`. If the adapter requires real infrastructure, configure it via environment variables and document the prerequisite in the test file header comment.

---

## Step 7 — Bind an adapter to the contract

In the adapter package, create `<adapter>_test.go`:

```go
package adapter_test

import (
    "myapp/internal/port"
    "myapp/internal/adapter"
    "testing"
)

func TestMyAdapterInMemory(t *testing.T) {
    port.MyPortContract.
        WithFactory(func() port.MyPort {
            return adapter.NewInMemory()
        }).
        Build().
        IsValid(t)
}
```

For adapters needing shared setup (e.g., a single connection):

```go
func TestMyAdapterReal(t *testing.T) {
    sharedClient := setupClient(t)

    port.MyPortContract.
        WithFactory(func() port.MyPort {
            return adapter.New(sharedClient)
        }).
        WithBeforeAll(func(t *testing.T) {
            // optional: warm up
        }).
        WithAfterEach(func(t *testing.T) {
            t.Log("[afterEach] cleaning up state")
            // clean state
        }).
        Build().
        IsValid(t)
}
```

---

## Checklist before submitting a contract

- [ ] Contract file is in the same package as the interface
- [ ] Tests are organized by method, then by scenario
- [ ] Each test calls `factory()`, `beforeEach(t)`, `defer afterEach(t)` in that order
- [ ] Test names are in English and follow `Should ... when ...`
- [ ] GWT comments (`// Given`, `// When`, `// Then`) are present
- [ ] Error cases verify the exact error code, not just `!= nil`
- [ ] Helpers are closures inside `WithTestSuite`, not exported functions
- [ ] An `Integration` section covers the full lifecycle
- [ ] Idempotence and isolation are tested **only** where semantically relevant
- [ ] `afterEach` in adapter tests logs what it cleans
- [ ] No `t.Skip()` — infrastructure requirements are documented instead
- [ ] No `t.Parallel()` — contract tests run sequentially
