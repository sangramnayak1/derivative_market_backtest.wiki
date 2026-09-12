# Java Microservices — High-Level Design, Low-Level Design & Code Architecture

This is the companion to the single-service engineering wiki — that one assumed "one Java REST service, one database." This one covers what changes once you have *many* services that must work together: decomposition, cross-service data consistency, resilience at the system level, and the code-level patterns (sagas, outbox, hexagonal architecture) that only show up in a distributed system.

---

## 1. High-Level Design — The System of Services

### 1.1 Service decomposition
- **Decompose by business capability / bounded context (DDD)**, not by technical layer — a service should own a coherent piece of the domain (Orders, Inventory, Payments), never "the database layer" or "the validation layer" as a standalone service.
- **Context mapping patterns** when two bounded contexts must interact:
  - *Shared kernel* — two teams share a small common model (use sparingly, it couples release cycles).
  - *Customer–supplier* — one team's service is upstream and drives the contract.
  - *Anti-corruption layer* — wrap a legacy or external system's model so it doesn't leak into your domain.
- **Size check**: if two services always deploy together and are never independently useful, they're probably one service artificially split — the "nanoservices" trap. A service should be small enough for one team to own, not small enough to fit in one file.
- **Conway's Law, deliberately** — align service boundaries with team boundaries on purpose; fighting this mapping causes constant cross-team coordination overhead.

### 1.2 Communication patterns

| Pattern | Use when | Trade-off |
|---|---|---|
| Synchronous REST/gRPC | Caller needs an immediate answer to proceed | Couples your availability to the callee's |
| Async events (Kafka) | Caller doesn't need to wait; multiple consumers may care | Eventual consistency, harder to trace end-to-end |
| API Gateway | Single entry point for external clients — routing, auth, rate limiting | Can become a bottleneck/single point of failure if not scaled |
| Backend-for-Frontend (BFF) | Different client types (web/mobile) need different aggregations of the same services | Extra service to maintain per client type |
| Service mesh (Istio/Linkerd) | Cross-cutting network concerns (mTLS, retries, traffic shaping) handled outside app code | Infra complexity, another moving part to operate |

### 1.3 Data management across services
- **Database-per-service** — each service owns its data exclusively; no other service touches it directly. Sharing a database across services is the single most common way microservices boundaries silently erode back into a monolith.
- **Polyglot persistence** — pick the data store per service's access pattern (relational for transactional data, document store for flexible schemas, time-series for metrics) rather than standardizing on one engine everywhere.
- **Cross-service consistency — the Saga pattern** (see Section 2 for code-level implementation):
  - *Choreography* — each service publishes events and reacts to others' events; no central coordinator. Simpler for a few steps, harder to reason about as steps grow.
  - *Orchestration* — a coordinator service explicitly calls each step and issues compensations on failure. Easier to reason about and monitor; the coordinator becomes a dependency itself.
- **CQRS** — separate the write model from the read model when read and write patterns diverge significantly (e.g. a heavily denormalized read view built from events). Adds real complexity — only reach for it when a single model is genuinely straining under mixed read/write demands, not by default.
- **Event sourcing** — store state as a sequence of events rather than current-state rows, when you need a full audit trail or the ability to rebuild state/projections from history. Significant complexity cost — most services don't need it even in a microservices architecture.

### 1.4 Service discovery
- **Client-side discovery** — the caller queries a registry (Eureka, Consul) and picks an instance itself.
- **Server-side discovery** — a load balancer/gateway queries the registry on the caller's behalf (common default in Kubernetes via its built-in service DNS).
- In Kubernetes environments, native service discovery usually removes the need for a separate registry like Eureka entirely.

### 1.5 Resilience at the system level
- Per-call: timeout, retry (idempotent calls only), circuit breaker, bulkhead — same primitives as a single service, but now applied at *every* service-to-service hop, not just at the system's external edge.
- Rate limiting at the API Gateway to protect the whole system from a single misbehaving client.
- **Chaos engineering** — deliberately inject failures (kill an instance, add latency) in a controlled environment to verify the resilience patterns actually work, rather than assuming they do.

### 1.6 Security architecture
- **Token propagation** — OAuth2/OIDC access token (JWT) issued once at the gateway/auth server, propagated (and re-validated) across service calls, so downstream services don't need to re-authenticate the end user from scratch.
- **mTLS between services** — usually delegated to a service mesh rather than hand-rolled per service.
- **Secrets management** — centralized (Vault/KMS), never per-service config files.

### 1.7 Observability at scale
- **Distributed tracing** (OpenTelemetry → Jaeger/Zipkin) — a single trace ID must propagate through every hop; without this, debugging a cross-service issue means manually correlating logs across a dozen services.
- **Centralized logging** (ELK/EFK) — logs from every service instance aggregated to one searchable place, correlated by trace ID.
- **Metrics aggregation** (Prometheus + Grafana) — per-service SLOs (latency, error rate) rolled up into a system-wide view, since a healthy-looking individual service can still be part of a failing user journey.

### 1.8 Deployment & infrastructure
- **Independent deployability is the core tenet** — if deploying Service A requires simultaneously deploying Service B, they're not truly independent services yet.
- Containers (Docker) + orchestration (Kubernetes) as the default runtime; each service scales and deploys on its own schedule.
- Config externalized per service, per environment (Config Server, Kubernetes ConfigMaps/Secrets).
- Canary/blue-green rollout **per service**, not as an all-or-nothing system-wide release.

### 1.9 HLD diagrams to produce

| Diagram | Purpose |
|---|---|
| Service topology | Which services exist, who calls whom, sync vs async links |
| Context map | Bounded contexts and their relationship type (shared kernel, ACL, etc.) |
| Saga sequence | Steps and compensations for a cross-service business transaction |
| Event flow | Producers, topics, consumers for the async backbone |
| Deployment/K8s diagram | Namespaces, pods, gateway, mesh sidecars |

---

## 2. Low-Level Design — Code Architecture Within a Service

### 2.1 Hexagonal (ports & adapters) architecture
Keeps the domain core ignorant of frameworks, databases, and transport — the opposite of a typical layered app where the domain accidentally depends on JPA annotations or Spring types.

```
order-service/
├── domain/              # pure business logic, no framework imports
│   ├── Order.java
│   ├── OrderRepository.java   (interface — a "port")
│   └── OrderPlacedEvent.java
├── application/          # use-case orchestration
│   └── PlaceOrderUseCase.java
├── infrastructure/       # adapters implementing the ports
│   ├── persistence/JpaOrderRepository.java
│   ├── messaging/KafkaOrderEventPublisher.java
│   └── web/OrderController.java
```
**Best suited when**: the domain logic is non-trivial and worth protecting from framework churn (framework upgrades, swapping Kafka for another broker) without rewriting business rules.

### 2.2 DDD tactical patterns
- **Aggregate** — a cluster of objects treated as one consistency boundary (an `Order` and its `OrderLines`); all changes go through the aggregate root, never by reaching into a child directly.
- **Entity vs Value Object** — an `Entity` has identity that persists across changes (`Order` with an ID); a `Value Object` is defined entirely by its attributes and is immutable (`Money`, `Address`).
- **Domain events** — `OrderPlacedEvent` raised by the aggregate itself, published after the transaction commits (see Outbox pattern below) so other services can react without the aggregate knowing who's listening.
- **Repository** — interface lives in the domain layer; the JPA/Mongo implementation lives in infrastructure. The domain never imports `EntityManager`.

### 2.3 Inter-service communication code

**Synchronous REST client with resilience (Spring + Resilience4j)**
```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "fallback")
@Retry(name = "inventoryService")
@TimeLimiter(name = "inventoryService")
public CompletableFuture<StockLevel> checkStock(String sku) {
    return CompletableFuture.supplyAsync(() ->
        inventoryClient.getStock(sku)); // Feign or WebClient underneath
}

private CompletableFuture<StockLevel> fallback(String sku, Throwable t) {
    return CompletableFuture.completedFuture(StockLevel.unknown());
}
```
**Best suited when**: any call to another service — never call a downstream service without a timeout, retry policy, and fallback defined explicitly.

**Event publishing (Kafka)**
```java
@KafkaListener(topics = "order-events", groupId = "inventory-service")
public void onOrderPlaced(OrderPlacedEvent event) {
    if (processedEventStore.alreadyProcessed(event.getEventId())) return; // idempotent consumer
    inventoryService.reserveStock(event.getOrderId(), event.getItems());
    processedEventStore.markProcessed(event.getEventId());
}
```
**Best suited when**: the consumer doesn't need an immediate response and should tolerate the producer being temporarily unavailable.

### 2.4 The Outbox pattern (solving the dual-write problem)
Writing to your own database *and* publishing an event are two separate operations — if the process crashes between them, you get an inconsistent state. The outbox pattern makes it atomic:

```java
@Transactional
public void placeOrder(Order order) {
    orderRepository.save(order);
    outboxRepository.save(new OutboxEvent(order.toEvent())); // same DB transaction
}
// A separate poller/CDC process reads the outbox table and publishes to Kafka,
// marking each row as sent — publishing is decoupled from the business transaction.
```
**Best suited when**: any service that must both persist state and reliably notify other services — which is most services in an event-driven microservices system. This is the standard fix for the dual-write problem; don't publish directly inside the same method without it.

### 2.5 Saga implementation skeleton (orchestration-based)
```java
public class PlaceOrderSaga {
    void execute(OrderRequest request) {
        try {
            String orderId = orderService.create(request);
            paymentService.charge(orderId, request.getAmount());
            inventoryService.reserve(orderId, request.getItems());
            shippingService.schedule(orderId);
        } catch (SagaStepFailedException e) {
            compensate(e.getFailedStep(), request);
        }
    }
    void compensate(SagaStep failedStep, OrderRequest request) {
        // undo completed steps in reverse order — refund payment, release inventory, etc.
    }
}
```
**Best suited when**: a business transaction spans multiple services and needs an explicit, traceable sequence with compensations — orchestration is easier to monitor and reason about than choreography once there are more than two or three steps.

### 2.6 API contracts & schema evolution
- **Consumer-driven contract tests (Pact)** — verify a service's API changes don't break real consumers, without needing every consumer deployed to test against.
- **Schema registry (Avro/Protobuf + Confluent Schema Registry)** for event payloads — enforces backward/forward compatibility rules on message schemas the same way OpenAPI versioning does for REST.

### 2.7 LLD diagrams to produce

| Diagram | Purpose |
|---|---|
| Component diagram (per service) | Hexagonal layers, ports, adapters |
| Saga sequence diagram | Steps and compensations for one business transaction |
| Aggregate class diagram | Aggregate root, entities, value objects, and their invariants |
| Event schema diagram | Event types and their fields, versioned |

---

## 3. Development, Testing & Deployment for Microservices

### 3.1 Extended testing pyramid

| Layer | Tool | What it verifies |
|---|---|---|
| Unit | JUnit, Mockito | Single class/method behavior |
| Integration | Testcontainers | Real DB/broker behavior for this service alone |
| Contract | Pact | This service's API/events match what consumers expect |
| Component | WireMock + Testcontainers | This service in isolation, with all dependencies mocked/stubbed |
| End-to-end | Small number, expensive | A few critical cross-service user journeys only |
| Resilience/chaos | Chaos Monkey-style tooling | Circuit breakers, retries, and fallbacks actually work under real failure |

Keep E2E tests few and critical-path only — a large E2E suite across many services becomes slow, flaky, and expensive to maintain; push verification down to contract and component tests wherever possible.

### 3.2 Independent CI/CD per service
- Each service has its own pipeline, its own versioning, and deploys on its own schedule — a shared "deploy everything together" pipeline defeats the point of microservices.
- Trunk-based development with short-lived branches supports this cadence better than long-lived release branches shared across services.
- A **contract test gate** runs before a service is allowed to deploy to a shared test environment — catches breaking changes before they reach other teams.

### 3.3 Environment strategy specifics
- **Service virtualization** — stub out dependent services that aren't ready or available in a given environment (WireMock, Hoverfly) so a service can be tested without needing the entire system deployed.
- **Canary per service** — roll out one service's new version to a small percentage of traffic; the rest of the system is unaffected, unlike a system-wide release.

---

## 4. Governance for a Microservices Ecosystem

- **Service catalog** — a registry of what services exist, who owns each, and their dependencies; without this, ownership and blast-radius questions become guesswork as the system grows.
- **API/schema registry** — the single source of truth for contracts (OpenAPI specs, event schemas), versioned and discoverable.
- **Paved-road service template** — a scaffold new services start from (logging, tracing, health checks, CI/CD pipeline already wired in) so standards are followed by default rather than enforced after the fact.
- **Architecture fitness functions** — automated checks (e.g. ArchUnit rules) that fail a build if a service starts depending on another service's internals, or if a bounded-context boundary is violated in code.

---

## 5. Quick Decision Matrix

| If you need... | Use |
|---|---|
| A response before the caller can proceed | Synchronous REST/gRPC |
| Fire-and-forget or multi-consumer notification | Async event (Kafka) |
| Cross-service transaction with a clear sequence | Saga — orchestration |
| Cross-service transaction with few steps, no central coordinator desired | Saga — choreography |
| Atomic "save + publish" | Outbox pattern |
| Read model shaped very differently from the write model | CQRS |
| Full audit/history of state changes | Event sourcing |
| Cross-cutting network resilience without app code | Service mesh |
| To verify an API change won't break consumers | Consumer-driven contract tests (Pact) |
| To test a service without deploying its dependencies | Service virtualization (WireMock) |

---

## Appendix: Diagram Templates (Mermaid)

**Saga orchestration (sequence)**
```
sequenceDiagram
  participant O as OrderSaga
  participant P as PaymentService
  participant I as InventoryService
  participant S as ShippingService
  O->>P: charge(orderId, amount)
  P-->>O: success
  O->>I: reserve(orderId, items)
  I-->>O: failure
  O->>P: refund(orderId)
  Note over O: compensation triggered
```

**Service topology**
```
flowchart LR
  Gateway --> OrderService
  Gateway --> InventoryService
  OrderService -- events --> Kafka
  Kafka --> InventoryService
  Kafka --> ShippingService
  OrderService --> OrderDB[(Order DB)]
  InventoryService --> InventoryDB[(Inventory DB)]
```

**Outbox flow**
```
flowchart LR
  Service -->|same transaction| OutboxTable[(Outbox table)]
  OutboxTable --> Poller
  Poller --> Kafka
```
