# Spring Boot Design Principles — Detailed Examples

Expanding each principle from the overview into a concrete before/after or working example.

---

## Part 1: Framework Core Design Principles

### 1.1 Convention over Configuration (CoC)
Add a dependency, and Spring Boot infers the configuration from what's on the classpath — no explicit bean wiring needed.

```java
// pom.xml just needs: spring-boot-starter-data-jpa + com.h2database:h2
@Entity
public class Product {
    @Id @GeneratedValue
    private Long id;
    private String name;
}

public interface ProductRepository extends JpaRepository<Product, Long> { }
```
No `DataSource` bean, no `EntityManagerFactory`, no transaction manager is defined anywhere in this project — Spring Boot detected JPA + H2 on the classpath and auto-configured an in-memory database, a connection pool, and Hibernate as the JPA provider. In pre-Boot Spring, this same setup required explicit `DataSource`, `LocalContainerEntityManagerFactoryBean`, and `PlatformTransactionManager` bean definitions.

### 1.2 Opinionated Defaults
```properties
# application.properties — this is often all that's needed
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=app
spring.datasource.password=secret
```
Boot has already picked Tomcat as the embedded server, Jackson for JSON serialization, and Hibernate as the JPA implementation — all overridable, but chosen so a developer doesn't have to decide among them just to start a project. Overriding one is explicit and localized, e.g. swapping in Jetty:
```xml
<exclusion><artifactId>spring-boot-starter-tomcat</artifactId></exclusion>
<dependency><artifactId>spring-boot-starter-jetty</artifactId></dependency>
```

### 1.3 Inversion of Control (IoC) & Dependency Injection (DI)
```java
public interface PaymentGateway {
    void charge(String accountId, BigDecimal amount);
}

@Component
public class StripePaymentGateway implements PaymentGateway {
    public void charge(String accountId, BigDecimal amount) { /* Stripe API call */ }
}

@Service
public class OrderService {
    private final PaymentGateway paymentGateway; // depends on the interface, not a concrete class

    public OrderService(PaymentGateway paymentGateway) { // constructor injection
        this.paymentGateway = paymentGateway;
    }
}
```
`OrderService` never calls `new StripePaymentGateway()` — the Spring IoC container instantiates `StripePaymentGateway`, sees that `OrderService` needs a `PaymentGateway`, and wires it in automatically. Swapping to a different provider means adding a new `@Component` and removing the old one; `OrderService` doesn't change at all. Manual instantiation (`new StripePaymentGateway()` inside `OrderService`) would hardcode the dependency and make substituting a mock in tests far more awkward.

### 1.4 Separation of Concerns (Layered Architecture)
```java
@RestController
@RequestMapping("/orders")
public class OrderController {           // HTTP concerns only
    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> create(@RequestBody @Valid OrderRequest request) {
        return ResponseEntity.ok(orderService.placeOrder(request));
    }
}

@Service
public class OrderService {              // business logic + transaction boundary
    private final OrderRepository orderRepository;

    @Transactional
    public OrderResponse placeOrder(OrderRequest request) {
        Order order = new Order(request.getItems());
        orderRepository.save(order);
        return OrderResponse.from(order);
    }
}

public interface OrderRepository extends JpaRepository<Order, Long> { }  // data access only
```
Each layer has exactly one reason to change: the controller changes if the HTTP contract changes, the service changes if business rules change, the repository changes if the persistence mechanism changes.

---

## Part 2: SOLID Principles in Spring Boot

### 2.1 Single Responsibility Principle (SRP)
```java
// Violates SRP — the controller does business math AND persistence
@RestController
public class BadOrderController {
    @PostMapping("/orders")
    public Order create(@RequestBody OrderRequest req) {
        Order order = new Order();
        order.setTotal(req.getItems().stream().mapToDouble(Item::getPrice).sum()); // business logic here
        entityManager.persist(order);                                              // persistence here too
        return order;
    }
}

// Follows SRP — the controller only routes
@RestController
public class OrderController {
    private final OrderService orderService;

    @PostMapping("/orders")
    public Order create(@RequestBody OrderRequest req) {
        return orderService.placeOrder(req);
    }
}
```

### 2.2 Open/Closed Principle (OCP)
```java
public interface DiscountStrategy {
    BigDecimal apply(BigDecimal price);
}

@Component("blackFriday")
public class BlackFridayDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal price) { return price.multiply(BigDecimal.valueOf(0.5)); }
}

@Component("loyalty")
public class LoyaltyDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal price) { return price.multiply(BigDecimal.valueOf(0.9)); }
}

@Service
public class PricingService {
    private final Map<String, DiscountStrategy> strategies; // Spring injects every bean of this type, keyed by bean name

    public PricingService(Map<String, DiscountStrategy> strategies) {
        this.strategies = strategies;
    }

    public BigDecimal price(BigDecimal base, String discountType) {
        return strategies.getOrDefault(discountType, price -> price).apply(base);
    }
}
```
Adding a new discount type means adding a new `@Component` class — `PricingService` is never modified, only extended.

### 2.3 Liskov Substitution Principle (LSP)
```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByCategory(String category);
}
// Anywhere a JpaRepository<Product, Long> is expected, a ProductRepository works correctly —
// save(), findById(), delete() all behave exactly as the base contract promises.
```
A violation would look like this:
```java
// Violates LSP — silently breaks the contract callers rely on
public class ReadOnlyProductRepository implements ProductRepository {
    @Override
    public Product save(Product product) {
        throw new UnsupportedOperationException("read-only"); // callers expecting normal save() behavior will break
    }
}
```
Any code written against `ProductRepository` (or `JpaRepository`) that calls `save()` will now fail unexpectedly for this implementation — the substitution isn't safe.

### 2.4 Interface Segregation Principle (ISP)
```java
// Violates ISP — one bloated interface forces unrelated dependencies
public interface OrderOperations {
    Order create(OrderRequest req);
    Order update(Long id, OrderRequest req);
    void delete(Long id);
    void refund(Long id);
    void generateInvoicePdf(Long id);
}

// Follows ISP — segregated by concern
public interface OrderWriter {
    Order create(OrderRequest req);
    Order update(Long id, OrderRequest req);
    void delete(Long id);
}
public interface RefundHandler {
    void refund(Long id);
}
public interface InvoiceGenerator {
    void generateInvoicePdf(Long id);
}
```
A class that only prints invoices depends solely on `InvoiceGenerator` — it never needs to know about `refund()` or `create()`, and mocking it in a test means implementing one method, not five.

### 2.5 Dependency Inversion Principle (DIP)
```java
public interface MessageSender {
    void send(String userId, String message);
}

@Component
public class EmailSender implements MessageSender {
    public void send(String userId, String message) { /* SMTP call */ }
}

@Service
public class NotificationService {          // high-level module
    private final MessageSender messageSender; // depends on the abstraction

    public NotificationService(MessageSender messageSender) {
        this.messageSender = messageSender;
    }

    public void notifyUser(String userId, String message) {
        messageSender.send(userId, message);
    }
}
```
`NotificationService` (high-level policy) depends only on the `MessageSender` interface, never on `EmailSender` (low-level detail). Swapping in `SmsSender` or `PushNotificationSender` requires zero changes to `NotificationService`.

---

## Part 3: Production Best Practices

### 3.1 Externalized Configuration (12-Factor)
```yaml
# application.yml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```
```java
@ConfigurationProperties(prefix = "payment")
public record PaymentProperties(String apiKey, Duration timeout) { }
```
`DB_URL`, `DB_USER`, `DB_PASSWORD` are resolved from environment variables or a secrets manager (Vault, AWS Secrets Manager) at runtime — never hardcoded, never committed to source control. Per-environment overrides live in `application-dev.yml` / `application-prod.yml`, activated via `spring.profiles.active`, so the same build artifact runs correctly in every environment with only its configuration changing (the promotion-pipeline principle from the environments wiki).

### 3.2 Aspect-Oriented Programming (AOP)
```java
@Aspect
@Component
public class LoggingAspect {
    @Around("@annotation(Loggable)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed(); // actually invokes the intercepted method
        log.info("{} executed in {}ms", joinPoint.getSignature(), System.currentTimeMillis() - start);
        return result;
    }
}

@Loggable
@Service
public class OrderService {
    public Order placeOrder(OrderRequest request) { /* business logic, untouched by logging concerns */ }
}
```
The logging concern lives entirely in `LoggingAspect` — `OrderService` has no idea it's being timed and logged. This is Spring's native mechanism for the same problem the CDI `@AroundInvoke` method interceptor solves: wrapping business methods with cross-cutting behavior (logging, security checks, retry) without cluttering the method itself.

---

## Part 4: Internal Design Patterns Spring Boot Uses *(added — missing from the original)*

The framework itself is built from classic GoF patterns. Recognizing them makes Spring's behavior far less "magic."

### 4.1 Front Controller Pattern (`DispatcherServlet`)
A single entry point receives every HTTP request and routes it to the right handler, instead of each endpoint parsing and dispatching independently.
```java
// You never write this — Spring Boot auto-configures DispatcherServlet as the single front controller.
// Your controllers are just handlers it dispatches to:
@RestController
public class OrderController {
    @GetMapping("/orders/{id}")
    public Order get(@PathVariable Long id) { /* ... */ }
}
```

### 4.2 Template Method Pattern (`JdbcTemplate`, `RestTemplate`)
Defines the skeleton of an operation (acquire resource, execute, handle exceptions, release resource) while you supply only the part that varies.
```java
jdbcTemplate.query("SELECT * FROM orders WHERE status = ?",
    (rs, rowNum) -> new Order(rs.getLong("id"), rs.getString("status")),
    "SHIPPED");
// JdbcTemplate handles connection acquisition, exception translation, and cleanup;
// you supply only the RowMapper.
```

### 4.3 Builder Pattern
```java
RestClient client = RestClient.builder()
    .baseUrl("https://api.example.com")
    .defaultHeader("Authorization", "Bearer token")
    .build();
```

### 4.4 Singleton Scope + Proxy Pattern (how `@Transactional` actually works)
Every bean is a singleton by default, and Spring wraps many of them in a dynamic proxy to add behavior transparently.
```java
@Service
public class OrderService {
    @Transactional
    public void placeOrder(Order order) { /* ... */ }
}
// Spring hands callers a PROXY around OrderService, not the raw instance.
// The proxy opens a transaction, calls the real method, then commits/rolls back —
// OrderService itself has no transaction-handling code in it.
```
**Common gotcha this explains**: calling an `@Transactional` method from *within the same class* bypasses the proxy entirely (self-invocation) — a frequent source of "why isn't my transaction working" bugs.

---

## Part 5: Bean Lifecycle & Scopes *(added — missing from the original)*

### 5.1 Scopes
| Scope | Lifetime | Best suited when |
|---|---|---|
| `singleton` (default) | One instance per `ApplicationContext` | Stateless services — the vast majority of beans |
| `prototype` | New instance every time it's requested | Stateful, short-lived objects (uncommon) |
| `request` | One instance per HTTP request | Web-tier state scoped to a single request |
| `session` | One instance per HTTP session | Per-user state in a traditional web app — ties back to the `HttpSession` pattern |

### 5.2 Lifecycle callbacks
```java
@Component
public class CacheWarmer {
    @PostConstruct
    public void warmUp() { log.info("Warming cache after injection completes"); }

    @PreDestroy
    public void cleanup() { log.info("Releasing resources before context shutdown"); }
}
```
This is the Spring-managed counterpart to the JVM shutdown hook covered earlier — scoped to one bean's lifecycle rather than the whole JVM.

---

## Part 6: Auto-Configuration Mechanics *(added — explains how Section 1.1 actually works)*

Starters ship `@Configuration` classes guarded by `@Conditional` annotations that only activate under specific conditions.
```java
@Configuration
@ConditionalOnClass(DataSource.class)          // only if a DataSource type is on the classpath
@ConditionalOnMissingBean(DataSource.class)    // only if the developer hasn't defined their own
@ConditionalOnProperty(prefix = "spring.datasource", name = "url")
public class MyAutoConfiguration {
    @Bean
    public DataSource dataSource(DataSourceProperties properties) {
        return properties.initializeDataSourceBuilder().build();
    }
}
```
This is exactly the mechanism behind the H2 auto-configuration in Section 1.1 — it backs off the moment a developer defines their own `DataSource` bean, which is why "convention" never removes the ability to override explicitly. Understanding this matters most when debugging why something *didn't* auto-configure.

---

## Part 7: Production Readiness — Spring Boot Actuator *(added — a real gap)*

The design principles above cover code structure; Actuator is what makes a service *operable* once running — directly implementing the observability practices from the HLD/LLD engineering wiki.
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
```properties
management.endpoints.web.exposure.include=health,metrics,info
management.endpoint.health.show-details=when-authorized
```
```java
@Component
public class DownstreamHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        return isDownstreamReachable()
                ? Health.up().build()
                : Health.down().withDetail("reason", "downstream unreachable").build();
    }
}
```
Exposes `/actuator/health`, `/actuator/metrics`, `/actuator/info` out of the box. **Best suited when**: any service headed to production — Kubernetes readiness/liveness probes typically point directly at `/actuator/health`.

---

## Part 8: Testing Support *(added — missing from the original)*

Spring Boot provides "test slices" that load only the part of the context relevant to what's being tested.
```java
@SpringBootTest // full application context — true integration tests
class OrderServiceIntegrationTest { }

@WebMvcTest(OrderController.class) // web layer only — no service/repository beans loaded
class OrderControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean OrderService orderService; // mocked, not real
}

@DataJpaTest // JPA layer only — repository, entity manager, embedded DB
class OrderRepositoryTest { }
```
Combined with Testcontainers for real database behavior in `@DataJpaTest`, this scopes each test to exactly what it verifies instead of loading the entire application for every test class.

---

## Quick Reference (Complete)

| Principle / Pattern | Spring mechanism | What it buys you |
|---|---|---|
| Convention over Configuration | Auto-configuration (`@EnableAutoConfiguration`) | No boilerplate bean wiring for common setups |
| Opinionated Defaults | Starter dependencies | One decision (which starter) instead of many |
| IoC / DI | `ApplicationContext`, constructor injection | Loose coupling, testable classes |
| Layered architecture | Controller / Service / Repository convention | Each layer has one reason to change |
| SRP | One `@Component`/`@Service` per responsibility | Smaller, focused, easier-to-test classes |
| OCP | Interface + multiple `@Component` implementations | Add behavior without modifying existing code |
| LSP | Spring Data repository interfaces | Substitutable implementations without broken contracts |
| ISP | Small, focused interfaces | Consumers depend only on what they use |
| DIP | High-level classes depend on interfaces | Swappable low-level implementations |
| Externalized config | `application.yml` + env vars/profiles | Same artifact, different config per environment |
| AOP | `@Aspect`, `@Around` | Cross-cutting concerns kept out of business logic |
| Front Controller | `DispatcherServlet` | Centralized request routing |
| Template Method | `JdbcTemplate`, `RestTemplate` | Boilerplate (connections, exceptions) handled for you |
| Builder | `RestClient.builder()`, `ResponseEntity.builder()` | Readable construction of objects with many optional parts |
| Singleton + Proxy | Default bean scope + AOP proxying | `@Transactional`/`@Cacheable` applied transparently |
| Bean scopes | `singleton`/`prototype`/`request`/`session` | Right lifetime for the right kind of state |
| Lifecycle callbacks | `@PostConstruct`/`@PreDestroy` | Per-bean init/cleanup without a constructor/finalizer |
| Auto-configuration mechanics | `@ConditionalOnClass`/`@ConditionalOnMissingBean` | Explains exactly when and why auto-config activates or backs off |
| Actuator | `spring-boot-starter-actuator` | Health/metrics/info endpoints out of the box |
| Test slices | `@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest` | Fast, precisely-scoped tests |
