# J2EE / Jakarta EE Core Concepts & REST CRUD APIs — Usage & Comparison Guide

This fills the two gaps from the version-history overview: the core J2EE/Jakarta EE building blocks (what each one is *for*, not just when it shipped), and how CRUD actually maps onto REST. Each concept includes when to use it, when not to, and how it compares to its nearest alternative.

---

## 1. J2EE / Jakarta EE Core Concepts

### 1.1 Servlets
The foundational request/response handler — every other web-tier technology sits on top of it.
- **Use when**: you need raw control over HTTP request/response, or you're building the lowest layer that a framework (Spring MVC, JAX-RS) will sit on.
- **Don't use directly when**: you're building a modern REST API — JAX-RS/Spring give you routing, content negotiation, and parameter binding for free; hand-rolling a Servlet for this reinvents that.
- **Key annotation**: `@WebServlet("/path")`, replacing `web.xml` registration.

### 1.2 JSP / JSF
Server-side view rendering — JSP is template-based (HTML + embedded Java/EL), JSF is component-based MVC (like a Java equivalent of a UI framework with managed beans backing each view).
- **Use when**: server-rendered HTML pages are the actual requirement (internal admin tools, traditional web apps).
- **Don't use when**: you're building an API consumed by a JS frontend or mobile app — this is a REST/JSON job, not a view-rendering job. Most modern systems don't need JSP/JSF at all.

### 1.3 EJB — Enterprise JavaBeans
Managed business components that get transactions, security, concurrency, and pooling handled by the container automatically.

| Type | Behavior | Use when |
|---|---|---|
| **Stateless Session Bean** (`@Stateless`) | No client-specific state between calls; container pools instances | Most business logic — the default choice |
| **Stateful Session Bean** (`@Stateful`) | Holds conversational state per client across calls | Multi-step workflows tied to one client session (e.g. shopping cart) — rare in modern stateless REST design |
| **Singleton Session Bean** (`@Singleton`) | One instance per application | Shared application-wide state or startup initialization |
| **Message-Driven Bean (MDB)** | Consumes JMS messages asynchronously | Async processing off a queue/topic, container-managed |

- **Don't use when**: you're on Spring — Spring's `@Service` + `@Transactional` covers the same ground without an EJB container, and is the more common modern choice outside full Jakarta EE app servers.

### 1.4 CDI — Contexts and Dependency Injection
The general-purpose DI and lifecycle-management backbone across the whole platform (`@Inject`, `@Produces`, custom scopes, events via `@Observes`).
- **Use when**: you need DI, decoupled event handling, or custom bean lifecycles *outside* EJB-specific concerns (EJBs also participate in CDI).
- **Compares to**: Spring's `ApplicationContext` + `@Autowired` — same problem, different container. CDI is the Jakarta EE-native answer; Spring DI is the de facto standard outside full Jakarta EE servers.

### 1.5 JPA — Java Persistence API
Standardized ORM: `@Entity`, `@Table`, `EntityManager`, JPQL queries.
- **Use when**: your data is relational and you want object-relational mapping instead of hand-written SQL/JDBC.
- **Don't use when**: query complexity is high and hand-tuned SQL matters more than mapping convenience (reporting-heavy paths often bypass JPA for native queries or a lighter mapper), or your data store isn't relational at all.
- **Compares to**: raw JDBC (full control, more boilerplate) and MyBatis (SQL-first mapping, less "magic" than JPA's implicit query generation).

### 1.6 JMS — Java Message Service
Asynchronous messaging via queues (point-to-point) and topics (pub/sub).
- **Use when**: producer and consumer shouldn't be coupled to each other's availability, or work needs to be processed later/by multiple consumers.
- **Don't use when**: the caller needs an immediate synchronous answer — that's REST/gRPC territory, not messaging.
- **Compares to**: Kafka — JMS is the Java EE-native messaging API (typically backed by ActiveMQ/IBM MQ); Kafka is a distributed log built for high-throughput streaming and replay, and has become the more common default in modern microservice stacks regardless of JMS.

### 1.7 JTA — Java Transaction API
Manages distributed transactions across multiple resources (e.g. two databases, or a DB + a JMS send) with two-phase commit.
- **Use when**: a single business operation must atomically span more than one transactional resource.
- **Don't use when**: a single database transaction covers your operation — plain `@Transactional` (local transaction) is simpler and has none of the two-phase-commit overhead.

### 1.8 Bean Validation (JSR 380)
Declarative constraints on objects: `@NotNull`, `@Size`, `@Email`, etc., enforced via `@Valid`.
- **Use when**: validating DTOs at any layer boundary — most commonly the REST request boundary.
- **Best practice**: validate at the boundary (controller/resource entry), not scattered through service logic.

### 1.9 JAX-WS vs JAX-RS
Both expose Java methods as web services, but for fundamentally different styles — see the comparison table in Section 2.

### 1.10 MicroProfile
A companion spec (not part of core Jakarta EE) purpose-built for microservices: health checks, metrics, externalized config, and fault tolerance (`@Retry`, `@CircuitBreaker`, `@Timeout` — the Jakarta-native equivalent of Resilience4j).
- **Use when**: you're on a Jakarta EE stack (Quarkus, Open Liberty, Payara) and want microservice resilience patterns without pulling in Spring Cloud equivalents.

---

## 2. Comparison Tables

### 2.1 EJB vs CDI vs Spring Bean

| | EJB | CDI | Spring Bean |
|---|---|---|---|
| Container | Full Jakarta EE app server | Jakarta EE / CDI container | Spring context |
| Transactions | Built-in (`@Stateless` + container-managed) | Needs JTA or delegates to EJB | `@Transactional` |
| Typical use | Business logic in a full EE app server | General DI/events across the platform | De facto standard outside full EE servers |
| Modern prevalence | Declining outside legacy EE apps | Still core to Jakarta EE | Dominant in most new Java backend projects |

### 2.2 SOAP (JAX-WS) vs REST (JAX-RS)

| | SOAP / JAX-WS | REST / JAX-RS |
|---|---|---|
| Payload | Strict XML envelope | Typically JSON, also XML |
| Contract | WSDL — rigid, strongly typed | OpenAPI — looser, evolvable |
| Style | Operation/RPC-oriented | Resource/URI-oriented, HTTP-verb-driven |
| Statelessness | Not inherent | Core REST constraint |
| When to use | Legacy enterprise integration, formal contracts required (banking/insurance interop), WS-Security needs | Public/internal APIs, mobile/web clients, microservices |
| Modern default | Rare in new projects | Standard choice for new services |

### 2.3 Jakarta EE application server vs Spring Boot

| | Jakarta EE (WildFly, Payara, Open Liberty) | Spring Boot |
|---|---|---|
| Packaging | WAR/EAR deployed to an app server | Self-contained executable JAR with embedded server |
| DI | CDI | Spring DI |
| Persistence | JPA (implementation varies) | Spring Data JPA (wraps JPA) |
| REST | JAX-RS | Spring MVC/WebFlux |
| Best fit | Organizations standardized on a Jakarta EE app server, regulated environments with formal application-server support contracts | Cloud-native microservices, teams wanting fast iteration and minimal server config |

---

## 3. REST Service CRUD APIs — Deep Dive

### 3.1 CRUD → HTTP method → JAX-RS mapping

| CRUD operation | HTTP method | JAX-RS annotation | Typical success status |
|---|---|---|---|
| Create | POST | `@POST` | `201 Created` (with `Location` header) |
| Read (one) | GET | `@GET` + `@Path("/{id}")` | `200 OK` |
| Read (many) | GET | `@GET` (collection path) | `200 OK` |
| Update (full replace) | PUT | `@PUT` + `@Path("/{id}")` | `200 OK` or `204 No Content` |
| Update (partial) | PATCH | `@PATCH` + `@Path("/{id}")` | `200 OK` |
| Delete | DELETE | `@DELETE` + `@Path("/{id}")` | `204 No Content` |

### 3.2 Status codes worth using deliberately
- `200 OK` — successful GET/PUT/PATCH with a response body.
- `201 Created` — successful POST creating a resource; include `Location` header pointing to the new resource.
- `204 No Content` — successful operation with nothing to return (common for DELETE, sometimes PUT).
- `400 Bad Request` — validation failure.
- `404 Not Found` — resource doesn't exist.
- `409 Conflict` — state conflict (e.g. duplicate creation, optimistic-lock version mismatch).
- `422 Unprocessable Entity` — semantically invalid payload (well-formed but business-rule violation).

### 3.3 PUT vs PATCH
- **PUT** replaces the entire resource — the client sends the full representation; fields omitted are typically treated as cleared.
- **PATCH** applies a partial update — only the fields present in the payload change. Use JSON Patch (RFC 6902) or JSON Merge Patch (RFC 7396) for a standardized partial-update format rather than inventing an ad-hoc one.

### 3.4 Idempotency (matters for retries)

| Method | Idempotent? | Why it matters |
|---|---|---|
| GET | Yes | Safe to retry automatically on timeout |
| PUT | Yes | Repeating it produces the same end state |
| DELETE | Yes | Deleting twice ends in the same state (already gone) |
| PATCH | Not guaranteed | Depends on the patch semantics |
| POST | No | Retrying blindly can create duplicates — use an idempotency key for retry-safe creation |

### 3.5 Path params vs query params in CRUD
- **Path params** identify *which* resource: `/orders/{orderId}`.
- **Query params** filter, sort, or paginate a collection: `/orders?status=SHIPPED&page=2&size=20`.
- Never use query params to identify a specific resource (`/orders?id=123` instead of `/orders/123`) — it breaks REST's resource-addressing convention and caching behavior.

### 3.6 Example — full CRUD JAX-RS resource

```java
@Path("/orders")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public class OrderResource {

    @Inject
    OrderService orderService;

    @POST
    public Response create(@Valid OrderRequest request, @Context UriInfo uriInfo) {
        Order created = orderService.create(request);
        URI location = uriInfo.getAbsolutePathBuilder().path(created.getId().toString()).build();
        return Response.created(location).entity(created).build();
    }

    @GET
    @Path("/{id}")
    public Response getById(@PathParam("id") Long id) {
        return orderService.findById(id)
                .map(order -> Response.ok(order).build())
                .orElse(Response.status(Response.Status.NOT_FOUND).build());
    }

    @GET
    public Response list(@QueryParam("status") String status,
                          @QueryParam("page") @DefaultValue("0") int page,
                          @QueryParam("size") @DefaultValue("20") int size) {
        return Response.ok(orderService.search(status, page, size)).build();
    }

    @PUT
    @Path("/{id}")
    public Response replace(@PathParam("id") Long id, @Valid OrderRequest request) {
        return orderService.replace(id, request)
                .map(order -> Response.ok(order).build())
                .orElse(Response.status(Response.Status.NOT_FOUND).build());
    }

    @PATCH
    @Path("/{id}")
    public Response partialUpdate(@PathParam("id") Long id, JsonMergePatch patch) {
        return orderService.applyPatch(id, patch)
                .map(order -> Response.ok(order).build())
                .orElse(Response.status(Response.Status.NOT_FOUND).build());
    }

    @DELETE
    @Path("/{id}")
    public Response delete(@PathParam("id") Long id) {
        boolean removed = orderService.delete(id);
        return removed
                ? Response.noContent().build()
                : Response.status(Response.Status.NOT_FOUND).build();
    }
}
```

### 3.7 CRUD best practices checklist
- Never expose the JPA entity directly as the request/response body — use a DTO (ties back to the entity/DTO separation principle from the LLD wiki).
- Always paginate collection GETs; never ship an unbounded "list all" endpoint.
- Use optimistic locking (`@Version`) and return `409 Conflict` on version mismatch for concurrent updates.
- Validate at the boundary with Bean Validation, not inside the service.
- Make POST safe to retry via an idempotency key when clients may retry on timeout (common for payment/order creation).
- Version the API before the first external consumer exists — don't bolt versioning on after the fact.

---

## 4. Quick Decision Matrix

| If you need... | Use |
|---|---|
| Raw HTTP request handling | Servlet |
| Server-rendered HTML pages | JSP/JSF (or just don't — consider a JS frontend + REST API instead) |
| Business logic with container-managed transactions in a full EE server | EJB (`@Stateless`) |
| DI and decoupled events, framework-agnostic within Jakarta EE | CDI |
| DI and business logic outside a full EE app server | Spring `@Service` |
| ORM for relational data | JPA |
| Async, decoupled processing | JMS (EE-native) or Kafka (modern default) |
| Multi-resource atomic transactions | JTA |
| Public/internal HTTP API | JAX-RS (REST) |
| Formal contract-based enterprise integration (legacy/regulated) | JAX-WS (SOAP) |
| Microservice resilience on a Jakarta EE stack | MicroProfile Fault Tolerance |
