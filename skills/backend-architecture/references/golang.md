# Go Implementation Guide — Hexagonal Architecture + DDD

> This file is the Go-specific reference for the `backend-architecture` skill.
> For concepts and testing strategy, see [SKILL.md](../SKILL.md).
> For contract tests on ports, see the `contract-testing` skill.
> For idiomatic Go patterns, see the `golang-pattern` skill.

---

## Table of Contents

- [Folder Structure](#folder-structure)
- [Domain](#domain)
- [Use Cases](#use-cases)
- [Ports](#ports)
- [Adapters](#adapters)
- [Synchronous Controller (HTTP)](#synchronous-controller-http-api-first)
- [Asynchronous Controller (Event Consumer)](#asynchronous-controller-event-consumer)
- [Dependency Injection (cmd entrypoint)](#dependency-injection-cmd-entrypoint)
- [Configuration](#configuration)
- [Go-Specific Checklist](#go-specific-checklist)

---

## Folder Structure

```
{service}/
├── cmd/
│   └── {entrypoint}/         # DI wiring, startup, shutdown
├── config/
│   └── config.go             # Service-specific configuration struct
├── internal/
│   ├── domain/               # Entities, value objects, business rules, domain errors
│   ├── usecase/              # Use cases (one file per use case)
│   ├── port/                 # Port interfaces + contract tests
│   ├── adapter/              # Concrete adapter implementations
│   └── controller/           # HTTP handlers or event subscribers
└── gen/                      # Generated code (OpenAPI, proto, etc.)
```

---

## Domain

**Entities and value objects** are plain Go structs. No framework, no ORM tags, no infrastructure imports.

```go
// domain/gateway.go

// Entity — has identity and lifecycle
type Gateway struct {
    ID        GatewayID
    Name      GatewayName
    Status    GatewayStatus
    CreatedAt time.Time
    UpdatedAt time.Time
}

// Value objects — strong types, never raw primitives
type GatewayID uuid.UUID
type GatewayName string
type GatewayStatus string

const (
    GatewayStatusCreating GatewayStatus = "CREATING"
    GatewayStatusDone     GatewayStatus = "DONE"
    GatewayStatusFailed   GatewayStatus = "FAILED"
)
```

**Factory functions** enforce invariants at construction time. They return the value type and an error — never a pointer.

```go
// domain/gateway.go
func NewGatewayName(s string) (GatewayName, error) {
    if strings.TrimSpace(s) == "" {
        return "", ErrInvalidGatewayName
    }
    return GatewayName(s), nil
}
```

**Domain errors** are `var` declarations in the same file as the type they relate to:

```go
// domain/errors.go  (or inline in the relevant file)
var (
    ErrInvalidGatewayName = errors.New("gateway name cannot be empty")
    ErrInvalidGatewayID   = errors.New("gateway ID is not a valid UUID")
)
```

**Domain tests** are pure unit tests — no mocks, no adapters, no network:

```go
// domain/gateway_test.go
func TestNewGatewayName_RejectsEmptyString(t *testing.T) {
    _, err := NewGatewayName("  ")
    assert.ErrorIs(t, err, ErrInvalidGatewayName)
}

func TestNewGatewayName_AcceptsValidName(t *testing.T) {
    name, err := NewGatewayName("my-gateway")
    assert.Nil(t, err)
    assert.Equal(t, GatewayName("my-gateway"), name)
}
```

---

## Use Cases

One file per use case. One struct, one `Execute` method. Dependencies are injected as port interfaces.

**When parameters ≤ 2 (excluding `ctx`):** use direct parameters.

```go
// usecase/get_gateway_by_id.go
type GetGatewayByID struct {
    repository port.Repository
}

func NewGetGatewayByID(repository port.Repository) *GetGatewayByID {
    return &GetGatewayByID{repository: repository}
}

func (uc *GetGatewayByID) Execute(ctx context.Context, id domain.GatewayID) (*domain.Gateway, error) {
    return uc.repository.FindByID(ctx, id)
}
```

**When parameters ≥ 3 (excluding `ctx`):** use an Input struct.

```go
// usecase/create_gateway.go
type CreateGatewayInput struct {
    ProjectID uuid.UUID
    Name      domain.GatewayName
    Env       domain.Environment
}

type CreateGateway struct {
    repository port.Repository
    bus        port.EventBus
}

func NewCreateGateway(repository port.Repository, bus port.EventBus) *CreateGateway {
    return &CreateGateway{repository: repository, bus: bus}
}

func (uc *CreateGateway) Execute(ctx context.Context, input CreateGatewayInput) (*domain.Gateway, error) {
    exists, err := uc.repository.ExistByNameAndProjectID(ctx, input.Name, input.ProjectID)
    if err != nil {
        return nil, err
    }
    if exists {
        return nil, port.ErrGatewayAlreadyExists
    }

    gateway := domain.Gateway{
        ID:        domain.GatewayID(uuid.New()),
        Name:      input.Name,
        Status:    domain.GatewayStatusCreating,
        CreatedAt: time.Now(),
        UpdatedAt: time.Now(),
    }

    if err := uc.repository.Save(ctx, input.ProjectID, gateway); err != nil {
        return nil, err
    }

    return &gateway, nil
}
```

**Idempotent event-driven use case** — always check before acting:

```go
// usecase/create_oidc_client.go
func (uc *CreateOIDCClient) Execute(ctx context.Context, gatewayID domain.GatewayID) error {
    // Idempotence check — has this already been processed?
    exists, err := uc.secretManager.KeyExists(ctx, gatewayID, domain.ClientIDKey)
    if err != nil {
        return err
    }
    if exists {
        return nil // already processed — safe no-op
    }

    clientID, clientSecret, err := uc.oidc.CreateClient(ctx, domain.NewCreateClient(gatewayID))
    if err != nil {
        return err
    }

    return uc.secretManager.AddSecrets(ctx, gatewayID, map[string]any{
        domain.ClientIDKey:     clientID,
        domain.ClientSecretKey: clientSecret,
    })
}
```

### Use Case Tests

Use case tests inject in-memory adapters, never mocks. The in-memory adapter is trusted because it passes the port contract.

```go
// usecase/create_gateway_test.go
func TestCreateGateway_CreatesGatewaySuccessfully(t *testing.T) {
    // Given
    repo := adapter.NewRepositoryInMemory()
    bus := async.NewBusInMemory()
    uc := NewCreateGateway(repo, bus)

    input := CreateGatewayInput{
        ProjectID: uuid.New(),
        Name:      domain.GatewayName("my-gateway"),
    }

    // When
    gateway, err := uc.Execute(t.Context(), input)

    // Then
    assert.Nil(t, err)
    assert.NotNil(t, gateway)
    assert.Equal(t, domain.GatewayStatusCreating, gateway.Status)
}

func TestCreateGateway_ReturnsErrorWhenNameAlreadyExists(t *testing.T) {
    // Given
    repo := adapter.NewRepositoryInMemory()
    uc := NewCreateGateway(repo, async.NewBusInMemory())

    input := CreateGatewayInput{ProjectID: uuid.New(), Name: "my-gateway"}
    _, _ = uc.Execute(t.Context(), input)

    // When: same name, same project
    _, err := uc.Execute(t.Context(), input)

    // Then
    assert.ErrorIs(t, err, port.ErrGatewayAlreadyExists)
}

func TestCreateOIDCClient_IsIdempotent(t *testing.T) {
    // Given — event-driven use case
    uc := NewCreateOIDCClient(adapter.NewOIDCInMemory(), secret.NewInMemorySecretManager())
    id := domain.GatewayID(uuid.New())

    // When: called twice with the same ID
    err1 := uc.Execute(t.Context(), id)
    err2 := uc.Execute(t.Context(), id)

    // Then: second call is a no-op, no error
    assert.Nil(t, err1)
    assert.Nil(t, err2)
}
```

---

## Ports

Port interfaces live in `internal/port/`. Each file is named after the concept, not the technology. Errors that describe port contract violations are declared in the same file.

```go
// port/repository.go
package port

import (
    "context"
    "errors"
    "myservice/internal/domain"
    "github.com/google/uuid"
)

var (
    ErrGatewayNotFound      = errors.New("gateway not found")
    ErrGatewayAlreadyExists = errors.New("gateway already exists")
)

type Repository interface {
    Save(ctx context.Context, projectID uuid.UUID, gateway domain.Gateway) error
    FindByID(ctx context.Context, id domain.GatewayID) (*domain.Gateway, error)
    ExistByNameAndProjectID(ctx context.Context, name domain.GatewayName, projectID uuid.UUID) (bool, error)
}
```

Each port file must have a companion `_contract.go` file in the same package.

→ See the **`contract-testing`** skill for the full method and framework (Go implementation in `references/golang.md`).

```go
// port/repository_contract.go
var RepositoryContract = contract.Declare[Repository]().
    WithTestSuite(func(t *testing.T, factory func() Repository, beforeEach contract.BeforeEach, afterEach contract.AfterEach) {
        t.Run("FindByID", func(t *testing.T) {
            t.Run("Should return not found error when gateway does not exist", func(t *testing.T) {
                repo := factory()
                beforeEach(t)
                defer afterEach(t)

                _, err := repo.FindByID(t.Context(), domain.GatewayID(uuid.New()))

                assert.ErrorIs(t, err, ErrGatewayNotFound)
            })
        })

        t.Run("Integration", func(t *testing.T) {
            t.Run("Should save and retrieve a gateway", func(t *testing.T) {
                repo := factory()
                beforeEach(t)
                defer afterEach(t)

                // ... full lifecycle test
            })
        })
    })
```

---

## Adapters

### In-Memory Adapter

Required for every adapter with an external dependency. Must pass the port contract.

```go
// adapter/repository_inmemory.go
package adapter

type RepositoryInMemory struct {
    mu   sync.RWMutex
    data map[domain.GatewayID]domain.Gateway
}

func NewRepositoryInMemory() *RepositoryInMemory {
    return &RepositoryInMemory{data: make(map[domain.GatewayID]domain.Gateway)}
}

func (r *RepositoryInMemory) Save(_ context.Context, _ uuid.UUID, g domain.Gateway) error {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.data[g.ID] = g
    return nil
}

func (r *RepositoryInMemory) FindByID(_ context.Context, id domain.GatewayID) (*domain.Gateway, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()
    g, ok := r.data[id]
    if !ok {
        return nil, port.ErrGatewayNotFound
    }
    return &g, nil
}

func (r *RepositoryInMemory) ExistByNameAndProjectID(_ context.Context, name domain.GatewayName, projectID uuid.UUID) (bool, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()
    for _, g := range r.data {
        if g.Name == name {
            return true, nil
        }
    }
    return false, nil
}
```

### Real Adapter

Named after the technology it wraps:

```go
// adapter/repository_postgres.go
package adapter

type RepositoryPostgres struct{ db *sql.DB }

func NewRepositoryPostgres(db *sql.DB) *RepositoryPostgres {
    return &RepositoryPostgres{db: db}
}
// ... implements port.Repository
```

### Adapter Tests

Bind each adapter to the port contract in a `_test.go` file:

```go
// adapter/repository_inmemory_test.go
func TestRepositoryInMemory(t *testing.T) {
    port.RepositoryContract.
        WithFactory(func() port.Repository {
            return adapter.NewRepositoryInMemory()
        }).
        Build().
        IsValid(t)
}

// adapter/repository_postgres_test.go
func TestRepositoryPostgres(t *testing.T) {
    db := setupTestDB(t)

    port.RepositoryContract.
        WithFactory(func() port.Repository {
            return adapter.NewRepositoryPostgres(db)
        }).
        WithAfterEach(func(t *testing.T) {
            t.Log("[afterEach] truncating tables")
            db.Exec("TRUNCATE TABLE gateways")
        }).
        Build().
        IsValid(t)
}
```

---

## Synchronous Controller (HTTP, API-First)

### Spec First

Write the OpenAPI spec before writing any code. The spec must declare:
- All routes and HTTP methods
- All request body shapes (required fields, types, formats)
- All response shapes per status code
- All error responses, including `500 Internal Server Error` as a default catch-all

Generate the server interface and request/response types from the spec:

```bash
oapi-codegen -generate types,strict-server -o gen/api.gen.go api.yaml
```

### Controller Implementation

The handler struct implements the generated `StrictServerInterface`. No business logic here.

```go
// controller/http_handler.go
type HTTPHandler struct {
    createGateway *usecase.CreateGateway
    getGateway    *usecase.GetGatewayByID
}

func (h *HTTPHandler) CreateGateway(ctx context.Context, req CreateGatewayRequestObject) (CreateGatewayResponseObject, error) {
    name, err := domain.NewGatewayName(req.Body.Name)
    if err != nil {
        return CreateGateway400JSONResponse{Message: err.Error()}, nil
    }

    gateway, err := h.createGateway.Execute(ctx, usecase.CreateGatewayInput{
        ProjectID: req.Body.ProjectId,
        Name:      name,
    })
    if err != nil {
        return mapCreateGatewayError(err), nil
    }

    return CreateGateway201JSONResponse{Id: uuid.UUID(gateway.ID).String()}, nil
}
```

### Centralized Error Mapping

One mapping function per endpoint (or shared when errors are common). The default case must always return `500`.

```go
// controller/error_mapping.go
func mapCreateGatewayError(err error) CreateGatewayResponseObject {
    switch {
    case errors.Is(err, port.ErrGatewayAlreadyExists):
        return CreateGateway409JSONResponse{Message: err.Error()}
    default:
        return CreateGateway500JSONResponse{Message: "internal server error"}
    }
}
```

### Controller Tests — Spec-Driven

Delegate as much as possible to spec-generated validation. Hand-written tests focus only on error mapping.

Tools that test spec compliance automatically:
- **`schemathesis`** — fuzzes the API against the OpenAPI spec, verifies responses match declared schemas
- **`oapi-codegen` strict mode** — generated server validates request bodies against the spec before reaching the handler

What to test by hand:

```go
// controller/http_handler_test.go
func TestCreateGateway_Returns409WhenNameExists(t *testing.T) {
    // Given — pre-populate the in-memory repo
    repo := adapter.NewRepositoryInMemory()
    _ = repo.Save(t.Context(), projectID, existingGateway)
    handler := NewHTTPHandler(usecase.NewCreateGateway(repo, async.NewBusInMemory()), nil)

    // When
    resp, err := handler.CreateGateway(t.Context(), CreateGatewayRequestObject{
        Body: &CreateGatewayJSONRequestBody{Name: "existing-name", ProjectId: projectID},
    })

    // Then
    assert.Nil(t, err)
    _, ok := resp.(CreateGateway409JSONResponse)
    assert.True(t, ok, "expected 409 response")
}

func TestCreateGateway_Returns500OnUnexpectedError(t *testing.T) {
    // Given — inject a use case that always fails
    handler := NewHTTPHandler(failingUseCase{}, nil)

    // When
    resp, err := handler.CreateGateway(t.Context(), validRequest())

    // Then
    assert.Nil(t, err)
    _, ok := resp.(CreateGateway500JSONResponse)
    assert.True(t, ok, "expected 500 fallback response")
}
```

Do **not** retest business rules (name uniqueness, etc.) in controller tests. That belongs in use case tests.

---

## Asynchronous Controller (Event Consumer)

```go
// controller/event_consumer.go
type GatewayEventConsumer struct {
    bus           port.EventBus
    createGateway *usecase.CreateGateway
    deleteGateway *usecase.DeleteGateway
}

func (c *GatewayEventConsumer) Start(ctx context.Context) error {
    return c.bus.Subscribe(ctx, bus.SubscriberConfiguration{
        Subject:    subject.GatewayCreatedV1(env),
        QueueGroup: "my-service",
        Callback: func(ctx context.Context, evt event.Event) error {
            var payload events.GatewayCreatedPayload
            if err := json.Unmarshal(evt.Payload, &payload); err != nil {
                return err
            }
            return c.createGateway.Execute(ctx, payload.GatewayID)
        },
    })
}
```

### Async Controller Tests

Test only the deserialization and routing logic — not the use case behavior.

```go
func TestGatewayEventConsumer_RoutesCreatedEventToCreateUseCase(t *testing.T) {
    // Given
    called := false
    spy := &createGatewaySpy{onExecute: func(id domain.GatewayID) { called = true }}
    consumer := NewGatewayEventConsumer(async.NewBusInMemory(), spy, nil)

    // When: publish a created event
    payload, _ := json.Marshal(events.GatewayCreatedPayload{GatewayID: someID})
    consumer.handleEvent(t.Context(), event.Event{Payload: payload})

    // Then
    assert.True(t, called)
}
```

---

## Dependency Injection (cmd entrypoint)

```go
// cmd/cli/cli.go
func Start(ctx context.Context) error {
    // 1. Configuration
    cfg := config.Load("SERVICE_")

    // 2. Observability — before everything else
    otel.Setup(ctx, cfg.Otel)
    health.Start(cfg.Health)

    // 3. Adapters
    db := postgres.Connect(cfg.Database)
    repository := adapter.NewRepositoryPostgres(db)
    bus := nats.NewBus(cfg.Nats)

    // 4. Use cases
    createGateway := usecase.NewCreateGateway(repository, bus)
    getGateway    := usecase.NewGetGatewayByID(repository)

    // 5. Controllers
    httpHandler   := controller.NewHTTPHandler(createGateway, getGateway)
    eventConsumer := controller.NewGatewayEventConsumer(bus, createGateway, nil)
    router        := web.NewRouter(httpHandler, cfg.Auth)

    // 6. Start
    go eventConsumer.Start(ctx)
    server := http.NewServer(cfg.Http, router)
    return server.Start(ctx)
}
```

---

## Configuration

```go
// config/config.go
package config

type ServiceConfig struct {
    Common               // Embedded: NATS, OTEL, Health, Env, Version, Log
    Database DatabaseConfig
    Auth     AuthConfig
}

type DatabaseConfig struct {
    Host     string `mapstructure:"HOST"`
    Port     int    `mapstructure:"PORT"`
    Name     string `mapstructure:"NAME"`
    User     string `mapstructure:"USER"`
    Password string `mapstructure:"PASSWORD"`
}
```

- Configuration is loaded from environment variables with a service-specific prefix.
- Never passed to domain or use cases.
- Common base is embedded (not extended via inheritance — Go does not have inheritance).

---

## Go-Specific Checklist

**Domain:**
- [ ] No imports from `port`, `adapter`, `controller`, or infrastructure packages
- [ ] All business identifiers have their own Go type (no `string`, `int`, etc. in domain structs)
- [ ] Factory functions return `(T, error)`, not `(*T, error)` for value types
- [ ] Domain errors declared as `var Err... = errors.New(...)` close to their use

**Use Cases:**
- [ ] One struct per use case, one `Execute` method
- [ ] Input struct used when ≥ 3 parameters (excluding `ctx`)
- [ ] No HTTP, no database, no framework imports
- [ ] Event-driven use cases are idempotent (check before acting)
- [ ] Tests use in-memory adapters, not `gomock` or `testify/mock`

**Ports:**
- [ ] Interface defined in terms of domain types only
- [ ] Companion `_contract.go` exists in the same package
- [ ] Port errors declared as `var` in the port package, not in the adapter

**Adapters:**
- [ ] Named after the technology (`RepositoryPostgres`, not `RepositoryImpl`)
- [ ] In-memory adapter exists for every adapter with external dependency
- [ ] Both in-memory and real adapter bound to the port contract in `_test.go`
- [ ] `afterEach` in real adapter tests logs what it cleans up (helpful for debugging)
- [ ] In-memory adapter uses `sync.RWMutex` for concurrent read safety

**Controllers (HTTP):**
- [ ] OpenAPI spec written before the implementation
- [ ] All error responses declared in the spec, including `500`
- [ ] Handler code generated from the spec with `oapi-codegen`
- [ ] Error mapping centralized in `error_mapping.go`
- [ ] Controller tests focus only on error mapping, not business logic
- [ ] Spec compliance tested via `schemathesis` or equivalent

**Controllers (Async):**
- [ ] Thin: `json.Unmarshal` → call use case → return error
- [ ] Tests verify routing and deserialization only

**Entrypoint:**
- [ ] Observability initialized first (before adapters)
- [ ] Health endpoints started before accepting traffic
- [ ] Graceful shutdown handled (signal handling + context cancellation)
- [ ] Single wiring point — no `NewXxx` with side effects elsewhere

**Configuration:**
- [ ] One `Config` struct per service with a dedicated env var prefix
- [ ] Never injected into domain or use cases
- [ ] Common base embedded via struct composition, not global variables
