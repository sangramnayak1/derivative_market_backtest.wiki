# Java Core Language Features (J2SE) — Examples & Best-Use Guide

For each feature: a minimal working example, when it's the right tool, and — where it matters — when to be careful with it. Organized by the release that introduced it, matching the version history.

---

## Java 5 (2004) — the generics/concurrency turning point

### Generics
```java
List<String> names = new ArrayList<>();
names.add("Alice");
String first = names.get(0); // no cast needed
```
**Best suited when**: any collection or reusable container class — compile-time type safety should be the default, not an afterthought.

### Enhanced for-each loop
```java
for (String name : names) {
    System.out.println(name);
}
```
**Best suited when**: iterating without needing the index or an `Iterator` directly. Fall back to an indexed loop only when you need the position or must remove elements mid-iteration.

### Autoboxing / Unboxing
```java
List<Integer> scores = new ArrayList<>();
scores.add(95); // int auto-boxed to Integer
int total = scores.get(0); // unboxed back to int
```
**Best suited when**: storing primitives in generic collections. **Be careful**: unboxing a `null` `Integer` throws `NullPointerException` — don't rely on autoboxing in tight loops where primitive `int[]` would avoid boxing overhead entirely.

### Annotations
```java
@Override
public String toString() { return "Order"; }

@Deprecated
public void oldMethod() { }
```
**Best suited when**: expressing metadata that tooling/frameworks act on (compile-time checks, DI wiring, ORM mapping) instead of encoding the same intent in comments or naming conventions.

### Enums
```java
public enum OrderStatus { PENDING, SHIPPED, DELIVERED, CANCELLED }

OrderStatus status = OrderStatus.SHIPPED;
```
**Best suited when**: a fixed, known set of values (status codes, days of week) — always prefer this over `String` or `int` constants for type safety and exhaustive `switch` checking.

### Varargs
```java
public int sum(int... numbers) {
    int total = 0;
    for (int n : numbers) total += n;
    return total;
}
sum(1, 2, 3); // or sum() with zero args
```
**Best suited when**: a method genuinely takes an arbitrary number of same-typed arguments (`String.format`, logging methods). Avoid overloading varargs with similarly-typed fixed-arity methods — it creates ambiguous call resolution.

### Concurrency Utilities (`java.util.concurrent`)
```java
ExecutorService executor = Executors.newFixedThreadPool(4);
Future<Integer> result = executor.submit(() -> computeValue());
int value = result.get();
executor.shutdown();
```
**Best suited when**: any multi-threaded work — this replaced manual `Thread`/`synchronized` management. Use thread pools sized to the workload (CPU-bound vs I/O-bound) rather than spawning raw threads per task.

---

## Java 6 (2006)

### Scripting Language Support (`javax.script`)
```java
ScriptEngine engine = new ScriptEngineManager().getEngineByName("JavaScript");
engine.eval("print('hello from script')");
```
**Best suited when**: embedding user-configurable rules/scripts inside a Java app without recompiling (rules engines, plugin logic). Rare in modern services — largely superseded by dedicated rule engines or externalized config.

### Pluggable Annotation Processors
```java
@SupportedAnnotationTypes("com.example.GenerateBuilder")
public class BuilderProcessor extends AbstractProcessor {
    // generates code at compile time
}
```
**Best suited when**: generating boilerplate at compile time (Lombok, MapStruct, Dagger all build on this). Use when you're building a library/tool, not typical application code.

### JDBC 4.0
```java
// driver auto-discovered via META-INF/services — no Class.forName() needed
try (Connection conn = DriverManager.getConnection(url, user, pass)) {
    // use connection
}
```
**Best suited when**: direct database access without an ORM. In modern code this is usually wrapped by JPA/Spring Data rather than used raw, except for performance-critical native queries.

---

## Java 7 (2011)

### String in switch
```java
switch (status) {
    case "PENDING" -> processPending();
    case "SHIPPED" -> processShipped();
    default -> throw new IllegalStateException("Unknown: " + status);
}
```
**Best suited when**: dispatching on a fixed set of string codes. Prefer an `enum` instead if you control the values — it gives compiler-checked exhaustiveness that a `String` switch can't.

### Try-with-resources
```java
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    return reader.readLine();
} // reader.close() called automatically, even on exception
```
**Best suited when**: any `AutoCloseable` resource — files, streams, DB connections, locks. Should be the default over manual `finally` blocks; manual close-in-finally is a common source of resource leaks.

### Diamond operator
```java
Map<String, List<Order>> ordersByCustomer = new HashMap<>();
```
**Best suited when**: always, on the right-hand side of a generic instantiation — purely reduces verbosity with zero downside.

### Multi-catch
```java
try {
    riskyOperation();
} catch (IOException | SQLException e) {
    log.error("Operation failed", e);
}
```
**Best suited when**: multiple exception types need identical handling — avoids duplicating the catch body. Don't use it to paper over exceptions that actually need different handling logic.

### NIO.2 (`Path`, `Files`, `Paths`)
```java
Path path = Paths.get("/data/orders.csv");
List<String> lines = Files.readAllLines(path);
Files.copy(path, path.resolveSibling("orders-backup.csv"));
```
**Best suited when**: any file system work — it replaced the older `java.io.File` API with better error messages, symbolic link support, and a directory-watching API. Use `java.io.File` only when maintaining legacy code that already depends on it.

### Fork/Join Framework
```java
class SumTask extends RecursiveTask<Long> {
    protected Long compute() {
        if (small enough) return computeDirectly();
        SumTask left = new SumTask(firstHalf);
        SumTask right = new SumTask(secondHalf);
        left.fork();
        return right.compute() + left.join();
    }
}
```
**Best suited when**: CPU-bound work that can be recursively split into independent subtasks (large in-memory sorts, parallel array processing). Overkill for I/O-bound work — use a regular thread pool or async I/O there instead.

---

## Java 8 (2014) — the functional era

### Lambda Expressions
```java
List<String> names = List.of("Charlie", "Alice", "Bob");
names.sort((a, b) -> a.compareTo(b));
```
**Best suited when**: passing short, single-purpose behavior to a method — sorting, filtering, event handlers. If the logic spans more than a few lines or needs its own state, extract a named method/class instead — an unreadable multi-line lambda is a code smell.

### Stream API
```java
List<String> shippedOrderIds = orders.stream()
        .filter(o -> o.getStatus() == OrderStatus.SHIPPED)
        .map(Order::getId)
        .collect(Collectors.toList());
```
**Best suited when**: declarative transformations over collections — filter/map/reduce pipelines read clearer than nested loops. **Avoid when**: the pipeline needs early-exit/break-like control flow, or when a simple for-loop is genuinely more readable — streams aren't automatically superior for every iteration.

### Functional Interfaces
```java
Predicate<Order> isShipped = o -> o.getStatus() == OrderStatus.SHIPPED;
Function<Order, String> toId = Order::getId;
Consumer<Order> logIt = o -> log.info("Order: {}", o.getId());
```
**Best suited when**: you need a reusable, named behavior contract — standard library interfaces (`Predicate`, `Function`, `Consumer`, `Supplier`) cover most cases before you write a custom one.

### Default and Static interface methods
```java
interface PaymentProcessor {
    void process(Payment p);
    default void logAndProcess(Payment p) {
        log.info("Processing {}", p);
        process(p);
    }
}
```
**Best suited when**: evolving a published interface without breaking existing implementers — this is precisely why it was introduced (it enabled the Collections API to add stream methods without breaking every `List` implementation ever written).

### Optional
```java
Optional<Order> order = orderRepository.findById(id);
String status = order.map(Order::getStatus).orElse("UNKNOWN");
```
**Best suited when**: a method's *return type* may legitimately have no value — makes the absence explicit in the signature. **Avoid**: using `Optional` as a field type, a method parameter, or in collections — it wasn't designed for that and adds overhead with no benefit there.

### java.time (Date & Time API)
```java
LocalDate today = LocalDate.now();
LocalDateTime deadline = LocalDateTime.of(2026, 12, 31, 23, 59);
Duration remaining = Duration.between(LocalDateTime.now(), deadline);
```
**Best suited when**: always, for any new date/time code — immutable, thread-safe, and far less error-prone than `java.util.Date`/`Calendar`, which should be avoided entirely in new code.

---

## Java 9 (2017)

### Module System (Project Jigsaw)
```java
// module-info.java
module com.example.orders {
    requires java.sql;
    exports com.example.orders.api;
}
```
**Best suited when**: building a large multi-module platform where you need to enforce strong encapsulation between components (only `exports`-ed packages are visible). For typical application services, the added ceremony often isn't worth it — most Spring Boot apps skip modules entirely.

### JShell
```
jshell> int x = 5 + 3
x ==> 8
```
**Best suited when**: quickly testing an API call, a regex, or a language feature without spinning up a full project. Not a production tool — purely exploratory.

### Collection factory methods
```java
List<String> statuses = List.of("PENDING", "SHIPPED", "DELIVERED");
Map<String, Integer> counts = Map.of("PENDING", 3, "SHIPPED", 7);
```
**Best suited when**: creating a fixed, immutable collection — safer than `Arrays.asList()` (which is fixed-size but not truly immutable) or manually building an unmodifiable wrapper.

---

## Java 11 (2018, LTS)

### `var` (local-variable type inference)
```java
var orders = new ArrayList<Order>();
var total = orders.stream().mapToDouble(Order::getAmount).sum();
```
**Best suited when**: the type is already obvious from the right-hand side (constructor call, clearly-named method). **Avoid when**: it obscures the type and hurts readability (`var result = process(x);` tells the reader nothing) — `var` is a readability tool, not a default habit.

### HTTP Client API
```java
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder(URI.create("https://api.example.com/orders")).GET().build();
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```
**Best suited when**: making outbound HTTP calls without pulling in a third-party client — supports HTTP/2 and async natively. Many teams still prefer a dedicated client library (e.g. for built-in retry/circuit-breaker support), but this removed the need to reach for one just for basic calls.

### Run single-file source code
```
java HelloWorld.java
```
**Best suited when**: quick scripts, demos, or teaching — skips the explicit compile step for a single file. Not for anything with multiple classes/dependencies — that still needs a real build.

---

## Java 17 (2021, LTS)

### Records
```java
public record OrderSummary(String id, String status, BigDecimal amount) { }

OrderSummary summary = new OrderSummary("A1", "SHIPPED", new BigDecimal("49.99"));
```
**Best suited when**: an immutable data carrier — DTOs, value objects — where you'd otherwise hand-write constructor/getters/`equals`/`hashCode`/`toString`. **Avoid when**: the object needs mutable state or complex behavior beyond simple accessors — that's a regular class, not a record.

### Sealed classes
```java
public sealed interface PaymentMethod permits CreditCard, BankTransfer, Wallet { }
public final class CreditCard implements PaymentMethod { }
```
**Best suited when**: you want a closed, known set of implementations — combined with pattern matching, the compiler can verify a `switch` handles every case exhaustively. Good fit for domain modeling where "any future subtype" would actually be a bug, not a feature.

### Pattern Matching for `instanceof`
```java
if (obj instanceof String s && !s.isEmpty()) {
    System.out.println(s.toUpperCase());
}
```
**Best suited when**: replacing the classic instanceof-check-then-cast pattern — removes a full line and a possible cast-related bug.

---

## Java 21 (2023, LTS)

### Virtual Threads (Project Loom)
```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> callBlockingService());
    }
}
```
**Best suited when**: high-throughput I/O-bound workloads (many concurrent blocking calls — DB queries, HTTP calls) where platform-thread-per-request would exhaust OS threads. **Not a fit for**: CPU-bound work — virtual threads don't add CPU parallelism, they solve thread-exhaustion from blocking I/O.

### Pattern Matching for `switch`
```java
String describe(Object obj) {
    return switch (obj) {
        case Integer i when i > 0 -> "positive int";
        case Integer i -> "non-positive int";
        case String s -> "string: " + s;
        default -> "unknown";
    };
}
```
**Best suited when**: branching on an object's runtime type with conditions — far more concise than an if/else-if chain of `instanceof` checks.

### Record Patterns
```java
record Point(int x, int y) { }

if (obj instanceof Point(int x, int y)) {
    System.out.println(x + y);
}
```
**Best suited when**: destructuring a record directly at the point of a type check, instead of matching then calling accessors separately.

### Sequenced Collections
```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
String first = list.getFirst();
String last = list.getLast();
list.reversed(); // returns a reversed view
```
**Best suited when**: needing first/last access or reversal on an ordered collection — previously required different idioms per collection type (`get(0)` vs `peekFirst()` etc.); this unifies it.

---

## Java 25 (2025, LTS)

### Flexible Constructor Bodies
```java
public class PositiveNumber {
    private final int value;
    public PositiveNumber(int value) {
        if (value <= 0) throw new IllegalArgumentException("must be positive");
        this.value = value;
        // statements before an explicit this()/super() are now allowed for validation
    }
}
```
**Best suited when**: validating or computing constructor arguments before delegating to `super()`/`this()` — previously this validation had to happen awkwardly outside the constructor (e.g. in a static factory) because nothing could precede the explicit constructor call.

### Implicitly Declared Classes and Instance Main Methods
```java
void main() {
    System.out.println("Hello, world!");
}
```
**Best suited when**: teaching contexts, quick scripts, and demos — removes the `public class X { public static void main(String[] args) }` ceremony for beginners and throwaway code. Not intended for production application entry points.

### Scoped Values & Structured Concurrency
```java
static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

ScopedValue.where(REQUEST_ID, "req-123").run(() -> {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        var userTask = scope.fork(() -> fetchUser());
        var orderTask = scope.fork(() -> fetchOrders());
        scope.join().throwIfFailed();
        combine(userTask.get(), orderTask.get());
    }
});
```
**Best suited when**: fanning out related subtasks (e.g. parallel calls to fetch user + orders for one request) that should succeed or fail as a unit, with request-scoped context (like a request ID) safely shared across them without `ThreadLocal`'s pitfalls in a virtual-thread world.

---

## Quick Reference: Feature → Best-Fit Scenario

| Feature | Use when |
|---|---|
| Generics | Any reusable collection/container class |
| Enhanced for-each | Simple iteration, no index/removal needed |
| Enums | Fixed, known set of values |
| `java.util.concurrent` | Any multi-threaded work |
| Try-with-resources | Any `AutoCloseable` resource |
| NIO.2 (`Path`/`Files`) | Any file system work |
| Lambda expressions | Short, single-purpose behavior passed to a method |
| Stream API | Declarative filter/map/reduce over collections |
| `Optional` | Method return type that may have no value |
| `java.time` | Any new date/time code |
| Collection factory methods (`List.of`) | Fixed, immutable collections |
| `var` | Type already obvious from the right-hand side |
| Records | Immutable data carriers (DTOs, value objects) |
| Sealed classes | Closed, known set of implementations |
| Pattern matching (`instanceof`/`switch`) | Type-based branching with conditions |
| Virtual threads | High-throughput I/O-bound (blocking call-heavy) workloads |
| Structured concurrency | Fanning out related subtasks that must succeed/fail together |
