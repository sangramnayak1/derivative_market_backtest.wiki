# Concurrency, Resilience & Performance Patterns — Java Wiki

Ten patterns that show up constantly in production Java services, each with a working example and when to reach for it.

---

## 1. Optimistic Locking vs Pessimistic Locking

Both solve the same problem — preventing lost updates when multiple transactions touch the same row — with opposite strategies: detect-and-retry vs prevent-and-wait.

**Optimistic locking (JPA `@Version`)**
```java
@Entity
public class Account {
    @Id
    private Long id;
    private BigDecimal balance;

    @Version
    private Long version; // JPA increments this on every update, and checks it in the WHERE clause
}

@Transactional
public void withdraw(Long accountId, BigDecimal amount) {
    Account account = accountRepository.findById(accountId).orElseThrow();
    account.setBalance(account.getBalance().subtract(amount));
    accountRepository.save(account);
    // If another transaction changed the row's version in between,
    // JPA throws OptimisticLockException here — the caller must retry.
}
```

**Pessimistic locking (`SELECT ... FOR UPDATE`)**
```java
@Transactional
public void withdraw(Long accountId, BigDecimal amount) {
    Account account = entityManager.find(Account.class, accountId, LockModeType.PESSIMISTIC_WRITE);
    // Row is locked at the DB level until this transaction commits or rolls back —
    // any other transaction trying to lock the same row blocks until then.
    account.setBalance(account.getBalance().subtract(amount));
}
```

| | Optimistic | Pessimistic |
|---|---|---|
| Mechanism | Version column checked at write time | DB row lock held for the transaction's duration |
| On conflict | Throws an exception; caller retries | Second transaction blocks and waits |
| Throughput | High — no locks held during normal operation | Lower under contention — locks reduce concurrency |
| Risk | Wasted work on retry under high contention | Deadlocks if lock ordering isn't consistent |
| Best suited when | Low-to-moderate contention (product catalog edits, most CRUD) | High contention where correctness must be guaranteed up front (seat booking, funds transfer) |

---

## 2. Retry with Exponential Backoff for Downstream Failures

Retrying immediately after a failure often hits the same transient problem again — and a burst of immediate retries from many clients can overwhelm a recovering service (the "thundering herd"). Exponential backoff spaces retries out, and jitter prevents clients from retrying in lockstep.

**Manual implementation**
```java
int maxRetries = 5;
long baseDelayMs = 200;

for (int attempt = 1; attempt <= maxRetries; attempt++) {
    try {
        return downstreamClient.call();
    } catch (IOException e) {
        if (attempt == maxRetries) throw e;
        long backoff = baseDelayMs * (long) Math.pow(2, attempt - 1); // 200, 400, 800, 1600...
        long jitter = ThreadLocalRandom.current().nextLong(backoff / 2);
        Thread.sleep(backoff + jitter);
    }
}
```

**Resilience4j (production-grade)**
```java
RetryConfig config = RetryConfig.custom()
    .maxAttempts(5)
    .intervalFunction(IntervalFunction.ofExponentialBackoff(Duration.ofMillis(200), 2.0))
    .retryExceptions(IOException.class)
    .build();

Retry retry = Retry.of("downstreamService", config);
Supplier<String> resilientCall = Retry.decorateSupplier(retry, () -> downstreamClient.call());
```
**Best suited when**: calls to a downstream system that fails transiently (network blip, brief overload) and the call is idempotent. Never retry non-idempotent operations (like a plain POST that creates a resource) without an idempotency key — see rate limiting/idempotency notes in the microservices wiki.

---

## 3. Throttling vs Debouncing

Both limit *how often* something runs, but for different intents: throttling caps the rate of an ongoing stream of events; debouncing waits for a quiet period and then acts once.

**Throttling — allow at most one execution per interval**
```java
public class Throttler {
    private final long intervalMs;
    private volatile long lastExecuted = 0;

    public Throttler(long intervalMs) { this.intervalMs = intervalMs; }

    public boolean tryExecute(Runnable action) {
        long now = System.currentTimeMillis();
        if (now - lastExecuted >= intervalMs) {
            lastExecuted = now;
            action.run();
            return true;
        }
        return false; // call skipped — too soon since the last one
    }
}
```

**Debouncing — collapse a burst into one delayed execution**
```java
public class Debouncer {
    private final ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
    private ScheduledFuture<?> scheduledTask;
    private final long delayMs;

    public Debouncer(long delayMs) { this.delayMs = delayMs; }

    public synchronized void debounce(Runnable action) {
        if (scheduledTask != null) scheduledTask.cancel(false);
        scheduledTask = scheduler.schedule(action, delayMs, TimeUnit.MILLISECONDS);
    }
}
```
**Best suited when**: throttling fits a continuous stream you want to sample at a bounded rate (metrics emission, UI scroll events); debouncing fits "wait until things settle" scenarios (reload config after the last of several rapid file edits, search-as-you-type).

---

## 4. JVM Shutdown Hook

Registers cleanup logic that runs when the JVM begins an orderly shutdown (SIGTERM, `System.exit()`) — critical in containerized environments where the orchestrator sends SIGTERM before killing the pod.

```java
Runtime.getRuntime().addShutdownHook(new Thread(() -> {
    log.info("JVM shutting down — releasing resources");
    executorService.shutdown();
    try {
        if (!executorService.awaitTermination(10, TimeUnit.SECONDS)) {
            executorService.shutdownNow();
        }
    } catch (InterruptedException e) {
        executorService.shutdownNow();
        Thread.currentThread().interrupt();
    }
    dbConnectionPool.close();
}, "shutdown-hook-thread"));
```
**Best suited when**: any long-running service needs to close connections, flush buffers, or finish bounded in-flight work before exiting. **Caveat**: shutdown hooks do *not* run on `kill -9`/SIGKILL — design for that case too (idempotent operations, short in-flight windows) rather than relying on the hook as the only safety net.

---

## 5. API Rate Limiting

Protects a service from being overwhelmed by capping how many requests a client (or the system as a whole) can make in a window.

**Token bucket (Bucket4j)**
```java
Bucket bucket = Bucket.builder()
    .addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1))))
    .build();

@GetMapping("/api/orders")
public ResponseEntity<?> getOrders() {
    if (bucket.tryConsume(1)) {
        return ResponseEntity.ok(orderService.list());
    }
    return ResponseEntity.status(429).body("Rate limit exceeded");
}
```

| Algorithm | How it works | Best fit |
|---|---|---|
| Fixed window | Count resets every N seconds | Simple, but allows a burst at window boundaries |
| Sliding window | Rolling count over the last N seconds | Smoother than fixed window, more bookkeeping |
| Token bucket | Tokens refill at a steady rate, requests consume tokens | Allows brief bursts while enforcing an average rate — the common default |
| Leaky bucket | Requests processed at a strictly constant rate | Smooths bursts completely, adds queuing latency |

**Best suited when**: any public or internal API that must protect itself from a single client (or a traffic spike) consuming disproportionate capacity — usually enforced at the API Gateway, and again per-service as defense in depth.

---

## 6. Sidecar Pattern

A helper process deployed alongside the main service in the same pod, sharing its network namespace, handling a cross-cutting concern outside the application's own code.

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: order-service
      image: order-service:1.0
      ports:
        - containerPort: 8080
    - name: envoy-sidecar
      image: envoyproxy/envoy:v1.28
      ports:
        - containerPort: 15001
```
Common sidecar responsibilities: service mesh proxy (mTLS, retries, traffic shaping — Istio/Envoy), log shipping (Fluentd), metrics scraping (Prometheus exporter), config/secret syncing.

**Best suited when**: a concern (networking policy, logging, tracing) should be upgraded or reconfigured independently of the application code, and applied uniformly across many services without each one reimplementing it. **Not worth it** for a single small service where the operational overhead of an extra container per pod outweighs the benefit.

---

## 7. Continuous Monitoring Thread + Debounced Execution Worker + JVM Shutdown Hook (Combined Pattern)

A realistic composition: a background thread watches something continuously (config changes, health signals), collapses bursts of triggers into a single debounced action, and shuts down cleanly.

```java
public class ConfigMonitorService {
    private final ScheduledExecutorService monitor = Executors.newSingleThreadScheduledExecutor();
    private final Debouncer reloadDebouncer = new Debouncer(500);
    private volatile boolean running = true;

    public void start() {
        monitor.scheduleWithFixedDelay(this::checkForChanges, 0, 2, TimeUnit.SECONDS);
        Runtime.getRuntime().addShutdownHook(new Thread(this::stop, "config-monitor-shutdown"));
    }

    private void checkForChanges() {
        if (!running) return;
        if (configFileChanged()) {
            reloadDebouncer.debounce(this::reloadConfig); // rapid successive changes collapse into one reload
        }
    }

    private void reloadConfig() {
        log.info("Reloading configuration...");
        // actual reload logic
    }

    public void stop() {
        running = false;
        monitor.shutdown();
        try {
            if (!monitor.awaitTermination(5, TimeUnit.SECONDS)) monitor.shutdownNow();
        } catch (InterruptedException e) {
            monitor.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}
```
**Best suited when**: you're watching something that changes in bursts (file edits, a flapping health signal) and naive "act on every detected change" would cause redundant, wasteful work — debouncing collapses the burst, and the shutdown hook guarantees the monitor thread doesn't leak or leave work mid-flight when the JVM exits.

---

## 8. `ExecutorService` and `Future` for Continuous Monitoring + Shutdown Hook

Where Section 7 used a `ScheduledExecutorService` for periodic checks, this pattern is for a single long-running monitoring task you need a handle to — to cancel it, check its status, or retrieve a result.

```java
ExecutorService executor = Executors.newSingleThreadExecutor();

Future<?> monitoringTask = executor.submit(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        checkSystemHealth();
        Thread.sleep(5000);
    }
});

Runtime.getRuntime().addShutdownHook(new Thread(() -> {
    monitoringTask.cancel(true);   // interrupts the running loop
    executor.shutdown();
    try {
        if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
    } catch (InterruptedException e) {
        executor.shutdownNow();
    }
}));
```
**Best suited when**: you need the `Future` handle itself — to cancel the task on demand, inspect `isDone()`/`isCancelled()`, or capture an exception thrown mid-monitoring — rather than firing a background thread you have no further control over.

---

## 9. `Runnable`/Raw `Thread` vs `ExecutorService`/`Future`

| | `Runnable` + raw `Thread` | `Callable` + `ExecutorService`/`Future` |
|---|---|---|
| Return value | None (`void run()`) | Yes (`V call()`) |
| Checked exceptions | Can't be thrown from `run()` | `call()` can throw them — captured and re-thrown via `future.get()` |
| Thread lifecycle | Manually created and torn down | Pool-managed — threads are reused, resource usage is bounded |
| Cancellation | No built-in mechanism — must implement your own flag/interrupt check | `future.cancel(true)` built in |
| Result retrieval | Requires manual shared-state or callback wiring | `future.get()` — blocks and returns cleanly, with optional timeout |

```java
// Runnable + Thread — manual, no return value, no built-in cancellation
Runnable task = () -> System.out.println("running");
Thread t = new Thread(task);
t.start();

// Callable + ExecutorService/Future — managed, returns a value, cancellable
ExecutorService executor = Executors.newFixedThreadPool(2);
Callable<Integer> callable = () -> computeExpensiveValue();
Future<Integer> future = executor.submit(callable);
Integer result = future.get(5, TimeUnit.SECONDS); // blocks with a timeout
executor.shutdown();
```
**Best suited when**: raw `Thread`+`Runnable` is rarely the right choice in application code today — use `ExecutorService` (or, for high-throughput I/O-bound work, virtual threads via `Executors.newVirtualThreadPerTaskExecutor()`) for pooling, cancellation, and clean result/exception handling by default.

---

## 10. DB Connection Pooling for Concurrent Load

Opening a new DB connection per request (TCP handshake + auth) is expensive; a pool keeps a set of ready connections and bounds how many the application can open against the database at once — protecting the database as much as speeding up the app.

```java
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:postgresql://localhost:5432/orders");
config.setUsername("app");
config.setPassword("secret");
config.setMaximumPoolSize(20);          // see sizing note below — bigger is not automatically better
config.setMinimumIdle(5);
config.setConnectionTimeout(30000);     // fail fast rather than queue indefinitely under load
config.setIdleTimeout(600000);
config.setLeakDetectionThreshold(60000); // logs a warning if a connection is held longer than this — likely a leak

HikariDataSource dataSource = new HikariDataSource(config);
```

**Sizing note**: pool size should reflect what the *database* can handle concurrently, not the application's thread count. HikariCP's own guidance is roughly `connections ≈ (core_count × 2) + effective_spindle_count` as a starting point, then tune from observed wait times — an oversized pool can overwhelm the database with context-switching and lock contention rather than helping throughput.

**Best suited when**: essentially always, for any production service talking to a relational database — the only question is tuning pool size and timeouts to the actual database capacity and expected concurrency, not whether to pool at all.

---

## Quick Decision Matrix

| If you need... | Use |
|---|---|
| Prevent lost updates, low contention | Optimistic locking (`@Version`) |
| Prevent lost updates, high contention / must-not-conflict | Pessimistic locking (`SELECT ... FOR UPDATE`) |
| Survive transient downstream failures without hammering it | Retry with exponential backoff + jitter |
| Cap the rate of a continuous event stream | Throttling |
| Collapse a burst of triggers into one delayed action | Debouncing |
| Clean shutdown on SIGTERM | JVM shutdown hook |
| Protect an API from excess client traffic | Rate limiting (token bucket, typically) |
| A cross-cutting concern managed outside app code | Sidecar |
| A cancellable, result-bearing background task | `ExecutorService` + `Future` (not raw `Thread`) |
| Bounded, reusable DB connections under concurrent load | Connection pool (HikariCP), sized to the DB's capacity |
