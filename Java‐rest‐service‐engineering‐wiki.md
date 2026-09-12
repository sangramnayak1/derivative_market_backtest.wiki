# Java REST Service — End-to-End Engineering Wiki

A single reference for how to think, architect, design, develop, integrate, test, and deploy a Java REST service across dev, test, and prod. Organized by lifecycle stage; each stage links conceptually to the next.

---

## 1. How to Think — Guiding Principles

Before any design or code decision, these principles should be the default lens:

- **SOLID** — Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion. Apply at class *and* module level.
- **DRY, KISS, YAGNI** — don't duplicate logic, prefer the simplest design that works, don't build for hypothetical future requirements.
- **12-Factor App** — config in environment, stateless processes, explicit dependencies, logs as event streams, dev/prod parity.
- **Domain-Driven Design (lightweight)** — identify bounded contexts and a shared ubiquitous language with the business before drawing service boundaries; don't let database tables define your domain model.
- **Conway's Law awareness** — your system's boundaries will mirror your team's communication structure whether you plan for it or not. Decide service boundaries with team structure in mind, not despite it.
- **Design for failure, not just for success** — every external call, every dependency, every downstream system *will* fail eventually. Decide the behavior before it happens, not during the incident.
- **Document decisions, not just code** — an Architecture Decision Record (ADR) capturing *why* beats a comment explaining *what*. Code shows what; only humans remember why.

---

## 2. High-Level Design (System Architecture)

HLD is where you decide how this service behaves as a node in a larger system — before any Java code exists.

### 2.1 Requirements
- **Functional** — what the service does, for whom, and the core use cases.
- **Non-functional** — expected QPS, latency SLOs (p50/p95/p99), availability target (99.9% vs 99.99% has very different design implications), data volume and growth rate.

### 2.2 Capacity estimation (back-of-envelope)
- Peak QPS = daily requests / seconds in a day × peak-to-average ratio (commonly 2–3×).
- Storage growth = records/day × average record size × retention period.
- Bandwidth = QPS × average payload size.
Do this early — it decides whether you need horizontal scaling, caching, or a different data store at all.

### 2.3 Service boundaries
- Use DDD bounded contexts to decide what belongs in this service vs a neighboring one.
- A boundary is usually right when the service has its own data ownership, its own release cadence, and a cohesive team that can reason about it independently.
- Resist splitting prematurely — a well-layered monolith is easier to split later than a poorly-drawn set of microservices is to merge.

### 2.4 Communication patterns

| Pattern | Use when | Trade-off |
|---|---|---|
| Synchronous REST | Caller needs an immediate response | Couples availability of caller to callee |
| Async messaging (Kafka/RabbitMQ) | Fire-and-forget, eventual processing acceptable | Adds infra complexity, harder to trace |
| Event-driven (pub/sub) | Multiple consumers care about the same event | Requires schema governance across consumers |
| gRPC | Internal service-to-service, high throughput/low latency | Less human-readable, needs proto tooling |

### 2.5 Data architecture
- SQL vs NoSQL — pick based on query patterns (joins/transactions → SQL; flexible schema/massive scale → NoSQL), not familiarity alone.
- Replication for read scaling; sharding/partitioning when a single node can't hold the data or the write volume.
- Decide the **consistency model** explicitly: strong consistency where correctness matters (payments, inventory), eventual consistency where staleness is acceptable (activity feeds, counters). This is where CAP trade-offs become concrete decisions, not theory.

### 2.6 Resilience patterns (system-level)
- **Timeout** — every outbound call has one; no exceptions.
- **Retry with backoff** — only for idempotent operations.
- **Circuit breaker** — stop calling a failing dependency before it takes you down too.
- **Bulkhead** — isolate resource pools (thread pools, connections) per dependency so one slow dependency can't starve the others.

### 2.7 API contract & versioning
- Design the OpenAPI spec before the code.
- Pick a versioning strategy (URI, header, or content-negotiation based) before the first external consumer exists — changing this later is a coordination problem, not a code change.

### 2.8 Security architecture
- AuthN/AuthZ approach (OAuth2/OIDC, JWT, mTLS for service-to-service).
- Network segmentation — what's internet-facing vs internal-only.
- Secrets management (Vault, cloud KMS) — never in config files or source control.

### 2.9 Observability architecture
- Structured logging with correlation/trace IDs propagated across every service boundary — decide this before you have a multi-service call to debug.
- Metrics and distributed tracing (OpenTelemetry) planned at design time, not bolted on after an incident.

### 2.10 HLD diagrams to produce

| Diagram | Purpose | Format |
|---|---|---|
| System context | External actors, upstream/downstream systems | Mermaid flowchart / C4 L1 |
| Container diagram | App, DB, cache, broker, external APIs | C4 L2 |
| Deployment diagram | Infra topology, environments | C4 deployment |
| Data flow diagram | Async/batch/messaging paths | Mermaid flowchart |

---

## 3. Low-Level Design (Code & Object Design)

LLD assumes the HLD is settled and focuses on building *this* service well in Java/Spring.

### Priority order (P0 = get right from day one, hardest to retrofit)

**P0**
1. **Entity/DTO separation** — never expose JPA entities over REST; decide the mapping approach (MapStruct/manual) up front.
2. **Layering discipline** — controller (HTTP only) → service (business logic, transaction boundary) → repository (data access only). The moment logic leaks across a boundary, erosion compounds.
3. **Transaction boundaries** — `@Transactional` on service methods; decide propagation/isolation defaults early.
4. **Exception handling** — one global handler (`@ControllerAdvice`), one error shape (consider RFC 7807).
5. **API contract discipline** — spec before code; versioning decided before the first external consumer.

**P1**
6. Validation at the boundary (Bean Validation on DTOs, not scattered in services).
7. Constructor injection over field injection.
8. Concurrency safety of singleton beans — no mutable instance state on `@Service`/`@Component`.
9. Resilience on every outbound call (Resilience4j: timeout, retry, circuit breaker).
10. Correlation IDs and structured logging from the start.

**P2**
11. N+1 prevention (fetch joins, DTO projections, `@EntityGraph`).
12. Pagination conventions — no unbounded "get all" endpoints.
13. Immutability (`record`s for DTOs), `Optional` only as a return type, never a field/parameter.
14. Caching mechanism decided early (Caffeine/Redis) even if invalidation logic comes later.
15. Testing pyramid shape decided before coverage skews to one type.

**P3 — continuous hygiene**
- Static analysis gates (Checkstyle, SpotBugs, SonarQube) in CI
- Dependency/CVE scanning
- Config externalization (12-factor)
- Rate limiting

### 3.1 Design patterns worth knowing (apply, don't force)
- **Strategy** — varying business rules (pricing, discount, eligibility) without if/else chains.
- **Builder** — complex object construction with optional fields.
- **Factory** — abstracting object creation when the concrete type varies by context.
- **Adapter** — isolating external/legacy system integration from your domain model.
- **Decorator** — cross-cutting behavior (logging, caching) without modifying core logic.
- **Repository** — abstracting persistence so services don't know about JPA/SQL specifics.

Use these where they reduce complexity, not as a checklist to satisfy — an if/else with three branches doesn't need a Strategy pattern.

### 3.2 Data structures & algorithm awareness
- Don't document every POJO — only objects that cross layer boundaries, carry business meaning, have non-trivial structure (trees, graphs, recursive), or are performance-sensitive.
- Flag complexity anti-patterns explicitly: O(n²) loops that should be a `Set`/`Map` lookup, in-memory joins that should be DB queries, unbounded in-memory collections, recursive structures without cycle detection.

### 3.3 LLD diagrams to produce

| Diagram | Purpose | Format |
|---|---|---|
| Component diagram | Controller/service/repository/DTO structure | C4 L3 |
| Sequence diagram | Request flow for a specific use case, including error paths | Mermaid `sequenceDiagram` |
| Class/domain diagram | Core entities and relationships flagged above | Mermaid `classDiagram` |
| ERD | Database schema | Mermaid `erDiagram` |

---

## 4. Development Practices

- **Coding standards** — enforced via Checkstyle/SpotBugs in CI, not code review comments alone.
- **Branching strategy** — trunk-based with short-lived feature branches, or GitFlow if release trains require it; pick one and document it, don't mix.
- **Commit hygiene** — small, atomic commits with meaningful messages; PRs sized for a single reviewable concern.
- **Code review checklist** — correctness, layering discipline, test coverage for the change, no leaked entities, no new hardcoded config.
- **Documentation-as-code** — Javadoc on public APIs, a living README per service, ADRs for any decision that would confuse a future engineer ("why Kafka and not RabbitMQ here").
- **Dependency management** — lockfiles/version pinning, scheduled CVE scanning (Dependabot/Snyk), a policy for updating vs freezing versions.

---

## 5. Integration

- **Contract testing** — consumer-driven contracts (Pact) so API changes are caught against real consumer expectations, not just your own test suite.
- **Internal integration** — decide sync REST vs event-driven per integration point based on the communication-pattern table in Section 2.4, not by default habit.
- **External/third-party integration** — always behind an adapter, always with timeout + retry + circuit breaker, always mocked in tests (WireMock) rather than hitting the real system.
- **Backward compatibility** — additive-only changes to a live contract (new optional fields, new endpoints); breaking changes require a new version and a deprecation window, communicated to consumers in advance.

---

## 6. Testing Strategy (Dev Testing)

| Layer | Tool | Speed | Scope |
|---|---|---|---|
| Unit | JUnit 5, Mockito | Fast (ms) | Single class/method behavior, no I/O |
| Integration | Testcontainers | Medium (s) | Real DB/broker behavior, no mocks for infra |
| Contract | Pact | Medium | API compatibility with real consumers |
| End-to-end | REST-assured / Cucumber | Slow | Full request path through a deployed instance |
| Performance/load | JMeter, Gatling | Slow, run pre-prod | Latency/throughput under expected and peak load |
| Security | OWASP ZAP (DAST), SonarQube/Snyk (SAST) | CI-integrated | Injection, auth bypass, known-CVE dependencies |

- **Unit tests** — one behavior per test, no branching logic inside the test itself, fast enough to run on every save.
- **Integration tests** — use Testcontainers for real database/broker behavior rather than H2/in-memory substitutes that mask real SQL dialect issues.
- **Test data** — synthetic or anonymized data in lower environments; never copy production PII into dev/test.
- **Coverage as a signal, not a target** — a test suite with 90% coverage that doesn't assert meaningful behavior is worse than 70% that does.

---

## 7. Environments: Dev → Test → Staging → Prod

| Environment | Purpose | Data | Config source | Deploy frequency |
|---|---|---|---|---|
| Dev | Active development, fast iteration | Synthetic/minimal | Local profile/env vars | Continuous |
| Test/QA | Functional & integration verification | Synthetic, production-like shape | Shared config server | Per build/PR |
| Staging | Final pre-prod validation, load testing | Anonymized production-like volume | Prod-mirrored config (different secrets) | Per release candidate |
| Prod | Live traffic | Real | Vault/KMS-managed secrets | Controlled, gated |

- **Config externalization** — Spring profiles per environment, secrets pulled from Vault/KMS, never baked into the artifact.
- **Environment parity** — staging should mirror prod's topology (same DB engine, same messaging infra) even if scaled down; the goal is that "works in staging" is a real signal.
- **Feature flags** — decouple deployment from release; ship code to prod dark, enable progressively.
- **Promotion pipeline** — the same build artifact should move dev → test → staging → prod unchanged; only configuration changes between environments, never the binary.

---

## 8. CI/CD & Deployment

### Pipeline stages
1. Compile & unit test
2. Static analysis (Checkstyle/SpotBugs/SonarQube quality gate)
3. Dependency/CVE scan
4. Package (build the artifact once)
5. Integration/contract tests (Testcontainers, Pact)
6. Deploy to test → staging (same artifact, different config)
7. Smoke tests / health checks post-deploy
8. Manual or automated gate → prod deploy

### Deployment strategies

| Strategy | How | Best for |
|---|---|---|
| Rolling | Replace instances gradually | Low-risk, stateless services |
| Blue-green | Full parallel environment, switch traffic at once | Instant rollback need |
| Canary | Route a small % of traffic to new version first | High-risk changes, want real-traffic validation |

- **Rollback strategy** decided *before* deployment, not improvised during an incident — know the previous artifact version and the DB migration rollback path.
- **Post-deploy verification** — automated smoke tests and health checks before traffic is fully shifted, not just "deploy succeeded."

---

## 9. Production Observability & Operations

- **Monitoring & alerting** — dashboards on the SLOs defined in Section 2.1 (latency, error rate, saturation), alerts tied to user-facing impact, not just raw metric thresholds.
- **Runbooks** — a documented response for every alert that can fire; if there's no runbook, the alert isn't ready for prod.
- **Incident response** — clear severity levels, an on-call rotation, and a blameless postmortem process that feeds back into Section 10.
- **Capacity/scaling triggers** — defined thresholds for when to scale horizontally, backed by the capacity estimation from Section 2.2.

---

## 10. Governance & Continuous Improvement

- **Architecture Decision Records (ADRs)** — one per significant decision (framework choice, data store choice, sync vs async), stored alongside the code, never verbal-only.
- **Tech debt register** — tracked explicitly, not just known informally by whoever's been on the team longest.
- **Architecture review cadence** — periodic (quarterly is common) review of whether service boundaries, data architecture, and resilience patterns still fit actual traffic and team shape.
- **Wiki maintenance** — assign ownership; a wiki nobody updates becomes actively misleading faster than having no wiki at all.

---

## Appendix: Diagram Templates (Mermaid)

**Request flow (sequence diagram)**
```
sequenceDiagram
  participant C as Client
  participant Ctrl as Controller
  participant Svc as Service
  participant Repo as Repository
  participant DB as Database
  C->>Ctrl: HTTP request
  Ctrl->>Svc: validated DTO
  Svc->>Repo: query/command
  Repo->>DB: SQL/ORM call
  DB-->>Repo: result
  Repo-->>Svc: entity
  Svc-->>Ctrl: response DTO
  Ctrl-->>C: HTTP response
```

**Domain relationships (ERD)**
```
erDiagram
  ORDER ||--o{ ORDER_ITEM : contains
  ORDER }o--|| CUSTOMER : placed_by
  ORDER_ITEM }o--|| PRODUCT : references
```

**Layered architecture (flowchart)**
```
flowchart TD
  Client --> Controller
  Controller --> Service
  Service --> Repository
  Service --> ExternalServices[External services]
  Repository --> Database
```

Keep these as text-based diagram-as-code committed with the wiki page, not static images — they stay accurate as the code changes and can be diffed like any other file.
