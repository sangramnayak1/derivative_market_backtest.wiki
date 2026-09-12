<html><head></head><body><h1>Java Core Language Features (J2SE) — Examples &amp; Best-Use Guide</h1>
<p>For each feature: a minimal working example, when it's the right tool, and — where it matters — when to be careful with it. Organized by the release that introduced it, matching the version history.</p>
<hr>
<h2>Java 5 (2004) — the generics/concurrency turning point</h2>
<h3>Generics</h3>
<pre><code class="language-java">List&lt;String&gt; names = new ArrayList&lt;&gt;();
names.add("Alice");
String first = names.get(0); // no cast needed
</code></pre>
<p><strong>Best suited when</strong>: any collection or reusable container class — compile-time type safety should be the default, not an afterthought.</p>
<h3>Enhanced for-each loop</h3>
<pre><code class="language-java">for (String name : names) {
    System.out.println(name);
}
</code></pre>
<p><strong>Best suited when</strong>: iterating without needing the index or an <code>Iterator</code> directly. Fall back to an indexed loop only when you need the position or must remove elements mid-iteration.</p>
<h3>Autoboxing / Unboxing</h3>
<pre><code class="language-java">List&lt;Integer&gt; scores = new ArrayList&lt;&gt;();
scores.add(95); // int auto-boxed to Integer
int total = scores.get(0); // unboxed back to int
</code></pre>
<p><strong>Best suited when</strong>: storing primitives in generic collections. <strong>Be careful</strong>: unboxing a <code>null</code> <code>Integer</code> throws <code>NullPointerException</code> — don't rely on autoboxing in tight loops where primitive <code>int[]</code> would avoid boxing overhead entirely.</p>
<h3>Annotations</h3>
<pre><code class="language-java">@Override
public String toString() { return "Order"; }

@Deprecated
public void oldMethod() { }
</code></pre>
<p><strong>Best suited when</strong>: expressing metadata that tooling/frameworks act on (compile-time checks, DI wiring, ORM mapping) instead of encoding the same intent in comments or naming conventions.</p>
<h3>Enums</h3>
<pre><code class="language-java">public enum OrderStatus { PENDING, SHIPPED, DELIVERED, CANCELLED }

OrderStatus status = OrderStatus.SHIPPED;
</code></pre>
<p><strong>Best suited when</strong>: a fixed, known set of values (status codes, days of week) — always prefer this over <code>String</code> or <code>int</code> constants for type safety and exhaustive <code>switch</code> checking.</p>
<h3>Varargs</h3>
<pre><code class="language-java">public int sum(int... numbers) {
    int total = 0;
    for (int n : numbers) total += n;
    return total;
}
sum(1, 2, 3); // or sum() with zero args
</code></pre>
<p><strong>Best suited when</strong>: a method genuinely takes an arbitrary number of same-typed arguments (<code>String.format</code>, logging methods). Avoid overloading varargs with similarly-typed fixed-arity methods — it creates ambiguous call resolution.</p>
<h3>Concurrency Utilities (<code>java.util.concurrent</code>)</h3>
<pre><code class="language-java">ExecutorService executor = Executors.newFixedThreadPool(4);
Future&lt;Integer&gt; result = executor.submit(() -&gt; computeValue());
int value = result.get();
executor.shutdown();
</code></pre>
<p><strong>Best suited when</strong>: any multi-threaded work — this replaced manual <code>Thread</code>/<code>synchronized</code> management. Use thread pools sized to the workload (CPU-bound vs I/O-bound) rather than spawning raw threads per task.</p>
<hr>
<h2>Java 6 (2006)</h2>
<h3>Scripting Language Support (<code>javax.script</code>)</h3>
<pre><code class="language-java">ScriptEngine engine = new ScriptEngineManager().getEngineByName("JavaScript");
engine.eval("print('hello from script')");
</code></pre>
<p><strong>Best suited when</strong>: embedding user-configurable rules/scripts inside a Java app without recompiling (rules engines, plugin logic). Rare in modern services — largely superseded by dedicated rule engines or externalized config.</p>
<h3>Pluggable Annotation Processors</h3>
<pre><code class="language-java">@SupportedAnnotationTypes("com.example.GenerateBuilder")
public class BuilderProcessor extends AbstractProcessor {
    // generates code at compile time
}
</code></pre>
<p><strong>Best suited when</strong>: generating boilerplate at compile time (Lombok, MapStruct, Dagger all build on this). Use when you're building a library/tool, not typical application code.</p>
<h3>JDBC 4.0</h3>
<pre><code class="language-java">// driver auto-discovered via META-INF/services — no Class.forName() needed
try (Connection conn = DriverManager.getConnection(url, user, pass)) {
    // use connection
}
</code></pre>
<p><strong>Best suited when</strong>: direct database access without an ORM. In modern code this is usually wrapped by JPA/Spring Data rather than used raw, except for performance-critical native queries.</p>
<hr>
<h2>Java 7 (2011)</h2>
<h3>String in switch</h3>
<pre><code class="language-java">switch (status) {
    case "PENDING" -&gt; processPending();
    case "SHIPPED" -&gt; processShipped();
    default -&gt; throw new IllegalStateException("Unknown: " + status);
}
</code></pre>
<p><strong>Best suited when</strong>: dispatching on a fixed set of string codes. Prefer an <code>enum</code> instead if you control the values — it gives compiler-checked exhaustiveness that a <code>String</code> switch can't.</p>
<h3>Try-with-resources</h3>
<pre><code class="language-java">try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    return reader.readLine();
} // reader.close() called automatically, even on exception
</code></pre>
<p><strong>Best suited when</strong>: any <code>AutoCloseable</code> resource — files, streams, DB connections, locks. Should be the default over manual <code>finally</code> blocks; manual close-in-finally is a common source of resource leaks.</p>
<h3>Diamond operator</h3>
<pre><code class="language-java">Map&lt;String, List&lt;Order&gt;&gt; ordersByCustomer = new HashMap&lt;&gt;();
</code></pre>
<p><strong>Best suited when</strong>: always, on the right-hand side of a generic instantiation — purely reduces verbosity with zero downside.</p>
<h3>Multi-catch</h3>
<pre><code class="language-java">try {
    riskyOperation();
} catch (IOException | SQLException e) {
    log.error("Operation failed", e);
}
</code></pre>
<p><strong>Best suited when</strong>: multiple exception types need identical handling — avoids duplicating the catch body. Don't use it to paper over exceptions that actually need different handling logic.</p>
<h3>NIO.2 (<code>Path</code>, <code>Files</code>, <code>Paths</code>)</h3>
<pre><code class="language-java">Path path = Paths.get("/data/orders.csv");
List&lt;String&gt; lines = Files.readAllLines(path);
Files.copy(path, path.resolveSibling("orders-backup.csv"));
</code></pre>
<p><strong>Best suited when</strong>: any file system work — it replaced the older <code>java.io.File</code> API with better error messages, symbolic link support, and a directory-watching API. Use <code>java.io.File</code> only when maintaining legacy code that already depends on it.</p>
<h3>Fork/Join Framework</h3>
<pre><code class="language-java">class SumTask extends RecursiveTask&lt;Long&gt; {
    protected Long compute() {
        if (small enough) return computeDirectly();
        SumTask left = new SumTask(firstHalf);
        SumTask right = new SumTask(secondHalf);
        left.fork();
        return right.compute() + left.join();
    }
}
</code></pre>
<p><strong>Best suited when</strong>: CPU-bound work that can be recursively split into independent subtasks (large in-memory sorts, parallel array processing). Overkill for I/O-bound work — use a regular thread pool or async I/O there instead.</p>
<hr>
<h2>Java 8 (2014) — the functional era</h2>
<h3>Lambda Expressions</h3>
<pre><code class="language-java">List&lt;String&gt; names = List.of("Charlie", "Alice", "Bob");
names.sort((a, b) -&gt; a.compareTo(b));
</code></pre>
<p><strong>Best suited when</strong>: passing short, single-purpose behavior to a method — sorting, filtering, event handlers. If the logic spans more than a few lines or needs its own state, extract a named method/class instead — an unreadable multi-line lambda is a code smell.</p>
<h3>Stream API</h3>
<pre><code class="language-java">List&lt;String&gt; shippedOrderIds = orders.stream()
        .filter(o -&gt; o.getStatus() == OrderStatus.SHIPPED)
        .map(Order::getId)
        .collect(Collectors.toList());
</code></pre>
<p><strong>Best suited when</strong>: declarative transformations over collections — filter/map/reduce pipelines read clearer than nested loops. <strong>Avoid when</strong>: the pipeline needs early-exit/break-like control flow, or when a simple for-loop is genuinely more readable — streams aren't automatically superior for every iteration.</p>
<h3>Functional Interfaces</h3>
<pre><code class="language-java">Predicate&lt;Order&gt; isShipped = o -&gt; o.getStatus() == OrderStatus.SHIPPED;
Function&lt;Order, String&gt; toId = Order::getId;
Consumer&lt;Order&gt; logIt = o -&gt; log.info("Order: {}", o.getId());
</code></pre>
<p><strong>Best suited when</strong>: you need a reusable, named behavior contract — standard library interfaces (<code>Predicate</code>, <code>Function</code>, <code>Consumer</code>, <code>Supplier</code>) cover most cases before you write a custom one.</p>
<h3>Default and Static interface methods</h3>
<pre><code class="language-java">interface PaymentProcessor {
    void process(Payment p);
    default void logAndProcess(Payment p) {
        log.info("Processing {}", p);
        process(p);
    }
}
</code></pre>
<p><strong>Best suited when</strong>: evolving a published interface without breaking existing implementers — this is precisely why it was introduced (it enabled the Collections API to add stream methods without breaking every <code>List</code> implementation ever written).</p>
<h3>Optional</h3>
<pre><code class="language-java">Optional&lt;Order&gt; order = orderRepository.findById(id);
String status = order.map(Order::getStatus).orElse("UNKNOWN");
</code></pre>
<p><strong>Best suited when</strong>: a method's <em>return type</em> may legitimately have no value — makes the absence explicit in the signature. <strong>Avoid</strong>: using <code>Optional</code> as a field type, a method parameter, or in collections — it wasn't designed for that and adds overhead with no benefit there.</p>
<h3>java.time (Date &amp; Time API)</h3>
<pre><code class="language-java">LocalDate today = LocalDate.now();
LocalDateTime deadline = LocalDateTime.of(2026, 12, 31, 23, 59);
Duration remaining = Duration.between(LocalDateTime.now(), deadline);
</code></pre>
<p><strong>Best suited when</strong>: always, for any new date/time code — immutable, thread-safe, and far less error-prone than <code>java.util.Date</code>/<code>Calendar</code>, which should be avoided entirely in new code.</p>
<hr>
<h2>Java 9 (2017)</h2>
<h3>Module System (Project Jigsaw)</h3>
<pre><code class="language-java">// module-info.java
module com.example.orders {
    requires java.sql;
    exports com.example.orders.api;
}
</code></pre>
<p><strong>Best suited when</strong>: building a large multi-module platform where you need to enforce strong encapsulation between components (only <code>exports</code>-ed packages are visible). For typical application services, the added ceremony often isn't worth it — most Spring Boot apps skip modules entirely.</p>
<h3>JShell</h3>
<pre><code>jshell&gt; int x = 5 + 3
x ==&gt; 8
</code></pre>
<p><strong>Best suited when</strong>: quickly testing an API call, a regex, or a language feature without spinning up a full project. Not a production tool — purely exploratory.</p>
<h3>Collection factory methods</h3>
<pre><code class="language-java">List&lt;String&gt; statuses = List.of("PENDING", "SHIPPED", "DELIVERED");
Map&lt;String, Integer&gt; counts = Map.of("PENDING", 3, "SHIPPED", 7);
</code></pre>
<p><strong>Best suited when</strong>: creating a fixed, immutable collection — safer than <code>Arrays.asList()</code> (which is fixed-size but not truly immutable) or manually building an unmodifiable wrapper.</p>
<hr>
<h2>Java 11 (2018, LTS)</h2>
<h3><code>var</code> (local-variable type inference)</h3>
<pre><code class="language-java">var orders = new ArrayList&lt;Order&gt;();
var total = orders.stream().mapToDouble(Order::getAmount).sum();
</code></pre>
<p><strong>Best suited when</strong>: the type is already obvious from the right-hand side (constructor call, clearly-named method). <strong>Avoid when</strong>: it obscures the type and hurts readability (<code>var result = process(x);</code> tells the reader nothing) — <code>var</code> is a readability tool, not a default habit.</p>
<h3>HTTP Client API</h3>
<pre><code class="language-java">HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder(URI.create("https://api.example.com/orders")).GET().build();
HttpResponse&lt;String&gt; response = client.send(request, HttpResponse.BodyHandlers.ofString());
</code></pre>
<p><strong>Best suited when</strong>: making outbound HTTP calls without pulling in a third-party client — supports HTTP/2 and async natively. Many teams still prefer a dedicated client library (e.g. for built-in retry/circuit-breaker support), but this removed the need to reach for one just for basic calls.</p>
<h3>Run single-file source code</h3>
<pre><code>java HelloWorld.java
</code></pre>
<p><strong>Best suited when</strong>: quick scripts, demos, or teaching — skips the explicit compile step for a single file. Not for anything with multiple classes/dependencies — that still needs a real build.</p>
<hr>
<h2>Java 17 (2021, LTS)</h2>
<h3>Records</h3>
<pre><code class="language-java">public record OrderSummary(String id, String status, BigDecimal amount) { }

OrderSummary summary = new OrderSummary("A1", "SHIPPED", new BigDecimal("49.99"));
</code></pre>
<p><strong>Best suited when</strong>: an immutable data carrier — DTOs, value objects — where you'd otherwise hand-write constructor/getters/<code>equals</code>/<code>hashCode</code>/<code>toString</code>. <strong>Avoid when</strong>: the object needs mutable state or complex behavior beyond simple accessors — that's a regular class, not a record.</p>
<h3>Sealed classes</h3>
<pre><code class="language-java">public sealed interface PaymentMethod permits CreditCard, BankTransfer, Wallet { }
public final class CreditCard implements PaymentMethod { }
</code></pre>
<p><strong>Best suited when</strong>: you want a closed, known set of implementations — combined with pattern matching, the compiler can verify a <code>switch</code> handles every case exhaustively. Good fit for domain modeling where "any future subtype" would actually be a bug, not a feature.</p>
<h3>Pattern Matching for <code>instanceof</code></h3>
<pre><code class="language-java">if (obj instanceof String s &amp;&amp; !s.isEmpty()) {
    System.out.println(s.toUpperCase());
}
</code></pre>
<p><strong>Best suited when</strong>: replacing the classic instanceof-check-then-cast pattern — removes a full line and a possible cast-related bug.</p>
<hr>
<h2>Java 21 (2023, LTS)</h2>
<h3>Virtual Threads (Project Loom)</h3>
<pre><code class="language-java">try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i &lt; 10_000; i++) {
        executor.submit(() -&gt; callBlockingService());
    }
}
</code></pre>
<p><strong>Best suited when</strong>: high-throughput I/O-bound workloads (many concurrent blocking calls — DB queries, HTTP calls) where platform-thread-per-request would exhaust OS threads. <strong>Not a fit for</strong>: CPU-bound work — virtual threads don't add CPU parallelism, they solve thread-exhaustion from blocking I/O.</p>
<h3>Pattern Matching for <code>switch</code></h3>
<pre><code class="language-java">String describe(Object obj) {
    return switch (obj) {
        case Integer i when i &gt; 0 -&gt; "positive int";
        case Integer i -&gt; "non-positive int";
        case String s -&gt; "string: " + s;
        default -&gt; "unknown";
    };
}
</code></pre>
<p><strong>Best suited when</strong>: branching on an object's runtime type with conditions — far more concise than an if/else-if chain of <code>instanceof</code> checks.</p>
<h3>Record Patterns</h3>
<pre><code class="language-java">record Point(int x, int y) { }

if (obj instanceof Point(int x, int y)) {
    System.out.println(x + y);
}
</code></pre>
<p><strong>Best suited when</strong>: destructuring a record directly at the point of a type check, instead of matching then calling accessors separately.</p>
<h3>Sequenced Collections</h3>
<pre><code class="language-java">List&lt;String&gt; list = new ArrayList&lt;&gt;(List.of("a", "b", "c"));
String first = list.getFirst();
String last = list.getLast();
list.reversed(); // returns a reversed view
</code></pre>
<p><strong>Best suited when</strong>: needing first/last access or reversal on an ordered collection — previously required different idioms per collection type (<code>get(0)</code> vs <code>peekFirst()</code> etc.); this unifies it.</p>
<hr>
<h2>Java 25 (2025, LTS)</h2>
<h3>Flexible Constructor Bodies</h3>
<pre><code class="language-java">public class PositiveNumber {
    private final int value;
    public PositiveNumber(int value) {
        if (value &lt;= 0) throw new IllegalArgumentException("must be positive");
        this.value = value;
        // statements before an explicit this()/super() are now allowed for validation
    }
}
</code></pre>
<p><strong>Best suited when</strong>: validating or computing constructor arguments before delegating to <code>super()</code>/<code>this()</code> — previously this validation had to happen awkwardly outside the constructor (e.g. in a static factory) because nothing could precede the explicit constructor call.</p>
<h3>Implicitly Declared Classes and Instance Main Methods</h3>
<pre><code class="language-java">void main() {
    System.out.println("Hello, world!");
}
</code></pre>
<p><strong>Best suited when</strong>: teaching contexts, quick scripts, and demos — removes the <code>public class X { public static void main(String[] args) }</code> ceremony for beginners and throwaway code. Not intended for production application entry points.</p>
<h3>Scoped Values &amp; Structured Concurrency</h3>
<pre><code class="language-java">static final ScopedValue&lt;String&gt; REQUEST_ID = ScopedValue.newInstance();

ScopedValue.where(REQUEST_ID, "req-123").run(() -&gt; {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        var userTask = scope.fork(() -&gt; fetchUser());
        var orderTask = scope.fork(() -&gt; fetchOrders());
        scope.join().throwIfFailed();
        combine(userTask.get(), orderTask.get());
    }
});
</code></pre>
<p><strong>Best suited when</strong>: fanning out related subtasks (e.g. parallel calls to fetch user + orders for one request) that should succeed or fail as a unit, with request-scoped context (like a request ID) safely shared across them without <code>ThreadLocal</code>'s pitfalls in a virtual-thread world.</p>
<hr>
<h2>Quick Reference: Feature → Best-Fit Scenario</h2>

Feature | Use when
-- | --
Generics | Any reusable collection/container class
Enhanced for-each | Simple iteration, no index/removal needed
Enums | Fixed, known set of values
java.util.concurrent | Any multi-threaded work
Try-with-resources | Any AutoCloseable resource
NIO.2 (Path/Files) | Any file system work
Lambda expressions | Short, single-purpose behavior passed to a method
Stream API | Declarative filter/map/reduce over collections
Optional | Method return type that may have no value
java.time | Any new date/time code
Collection factory methods (List.of) | Fixed, immutable collections
var | Type already obvious from the right-hand side
Records | Immutable data carriers (DTOs, value objects)
Sealed classes | Closed, known set of implementations
Pattern matching (instanceof/switch) | Type-based branching with conditions
Virtual threads | High-throughput I/O-bound (blocking call-heavy) workloads
Structured concurrency | Fanning out related subtasks that must succeed/fail together

</body></html>