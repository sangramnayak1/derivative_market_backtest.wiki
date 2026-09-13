# Java Listener, Filter, Session, Interceptor & Producer-Consumer Patterns

---

## 1. Listener Pattern (Event Listener / Observer)

A listener is an interface with callback method(s) that get invoked when a specific event occurs — the classic Observer pattern, built into the language and every major Java framework.

**Custom listener (plain Java)**
```java
public interface OrderEventListener {
    void onOrderCreated(Order order);
}

public class OrderPublisher {
    private final List<OrderEventListener> listeners = new ArrayList<>();

    public void register(OrderEventListener listener) {
        listeners.add(listener);
    }

    public void createOrder(Order order) {
        // ... persist the order ...
        listeners.forEach(l -> l.onOrderCreated(order)); // notify every registered listener
    }
}

// Usage
publisher.register(order -> emailService.sendConfirmation(order));
publisher.register(order -> inventoryService.reserveStock(order));
```

**Servlet context/session lifecycle listener**
```java
@WebListener
public class AppLifecycleListener implements ServletContextListener {
    @Override
    public void contextInitialized(ServletContextEvent sce) {
        log.info("Application starting — initializing shared resources");
    }
    @Override
    public void contextDestroyed(ServletContextEvent sce) {
        log.info("Application shutting down — releasing shared resources");
    }
}
```

**Spring application event listener**
```java
public class OrderCreatedEvent extends ApplicationEvent {
    private final Order order;
    public OrderCreatedEvent(Object source, Order order) { super(source); this.order = order; }
    public Order getOrder() { return order; }
}

@Component
public class InventoryEventListener {
    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {
        inventoryService.reserveStock(event.getOrder());
    }
}

// Publishing it
applicationEventPublisher.publishEvent(new OrderCreatedEvent(this, order));
```
**Best suited when**: decoupling something that happens (an order is created, the app starts up) from the things that need to react to it, within the same JVM — the publisher never needs to know who's listening or how many listeners exist.

---

## 2. Filter Pattern (Servlet Filter)

A `Filter` intercepts a request *before* it reaches the servlet/controller and the response *after*, forming a chain — each filter decides whether to pass control to the next one via `FilterChain`.

**Logging filter**
```java
@WebFilter("/api/*")
public class RequestLoggingFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        long start = System.currentTimeMillis();
        HttpServletRequest httpReq = (HttpServletRequest) request;
        log.info("Incoming {} {}", httpReq.getMethod(), httpReq.getRequestURI());

        chain.doFilter(request, response); // pass control to the next filter / servlet

        log.info("Completed in {}ms", System.currentTimeMillis() - start);
    }
}
```

**Authentication filter (short-circuits the chain on failure)**
```java
@WebFilter("/api/*")
public class AuthFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest httpReq = (HttpServletRequest) request;
        String token = httpReq.getHeader("Authorization");
        if (token == null || !tokenValidator.isValid(token)) {
            ((HttpServletResponse) response).sendError(HttpServletResponse.SC_UNAUTHORIZED);
            return; // chain.doFilter() is NOT called — request stops here
        }
        chain.doFilter(request, response);
    }
}
```

**Filter vs Interceptor** — worth distinguishing since they're often confused:

| | Servlet `Filter` | Spring `HandlerInterceptor` | JAX-RS `ContainerRequestFilter` |
|---|---|---|---|
| Layer | Servlet container level | Spring MVC level (after `DispatcherServlet`) | JAX-RS resource level |
| Knows about | Raw request/response only | The handler method about to be invoked | The matched JAX-RS resource method |
| Use when | Concern applies to *all* requests regardless of framework (CORS, gzip, raw logging) | Concern needs Spring MVC context (e.g. handler annotations) | Concern is specific to REST resources in a JAX-RS app |

**Best suited when**: a cross-cutting concern (auth check, CORS headers, compression, request logging, correlation ID injection) needs to apply uniformly across many endpoints without touching each controller individually.

---

## 3. Producer and Consumer

### 3.1 Classic in-JVM producer-consumer (`BlockingQueue`)

A bounded queue decouples a producer thread from a consumer thread — the producer blocks if the queue is full (natural backpressure), the consumer blocks if it's empty.

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);

// Producer thread
Runnable producer = () -> {
    while (true) {
        Order order = generateOrder();
        queue.put(order); // blocks if the queue is full — backpressure, not an unbounded buffer
    }
};

// Consumer thread
Runnable consumer = () -> {
    while (true) {
        Order order = queue.take(); // blocks if the queue is empty
        processOrder(order);
    }
};

ExecutorService executor = Executors.newFixedThreadPool(2);
executor.submit(producer);
executor.submit(consumer);
```
The same problem can be built with raw `wait()`/`notify()` on a shared buffer, but `BlockingQueue` implementations (`ArrayBlockingQueue`, `LinkedBlockingQueue`) handle the locking correctly already — there's rarely a reason to hand-roll it in application code.

**Best suited when**: one part of your JVM produces work faster or slower than another part can consume it, and you want a bounded buffer between them rather than either side blocking directly on the other or an unbounded queue risking memory exhaustion.

### 3.2 Cross-process producer-consumer (Kafka)

The same producer/consumer decoupling, but across services rather than threads in one JVM.

```java
// Producer
@Service
public class OrderEventProducer {
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void publish(OrderEvent event) {
        kafkaTemplate.send("order-events", event.getOrderId(), event);
    }
}

// Consumer
@Component
public class OrderEventConsumer {
    @KafkaListener(topics = "order-events", groupId = "inventory-service")
    public void onMessage(OrderEvent event) {
        inventoryService.reserveStock(event.getOrderId(), event.getItems());
    }
}
```

| | In-JVM (`BlockingQueue`) | Cross-process (Kafka) |
|---|---|---|
| Scope | Threads within one process | Independent services/processes |
| Durability | Lost if the JVM crashes | Persisted on disk, replayable |
| Backpressure | Blocking `put`/`take` | Consumer lag, partition-based flow control |
| Best suited when | Decoupling work within a single application | Decoupling services in a distributed system (see the microservices wiki's event-driven section) |

---

## 4. Session (`HttpSession`)

A session is server-side state tied to one client across multiple requests, correlated via a cookie (`JSESSIONID`) the container manages for you.

**Basic servlet session usage**
```java
@WebServlet("/cart")
public class CartServlet extends HttpServlet {
    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) {
        HttpSession session = request.getSession(); // creates one if it doesn't exist yet
        Cart cart = (Cart) session.getAttribute("cart");
        if (cart == null) {
            cart = new Cart();
            session.setAttribute("cart", cart);
        }
        cart.add(request.getParameter("itemId"));
    }
}

// Logout
request.getSession().invalidate();
```

**Reacting to session lifecycle (ties back to the Listener pattern)**
```java
@WebListener
public class SessionTracker implements HttpSessionListener {
    @Override
    public void sessionCreated(HttpSessionEvent se) {
        log.info("Session started: {}", se.getSession().getId());
    }
    @Override
    public void sessionDestroyed(HttpSessionEvent se) {
        log.info("Session ended: {}", se.getSession().getId());
    }
}
```

**Spring session-scoped bean**
```java
@Component
@Scope(value = WebApplicationContext.SCOPE_SESSION, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ShoppingCart {
    private final List<String> items = new ArrayList<>();
    public void add(String itemId) { items.add(itemId); }
}
```

**The trade-off that matters most in modern architecture**: `HttpSession` is stored in server memory by default, which means it doesn't survive a restart and doesn't work cleanly across multiple instances unless you add sticky sessions (routing a client back to the same instance — fragile) or an externalized session store (Redis via Spring Session — adds infra). This is exactly why stateless REST APIs favor token-based auth (JWT) instead: the client holds its own state, and any instance can handle any request.

**Best suited when**: traditional server-rendered web apps with per-user state (shopping cart, wizard flow) where the app is monolithic or sessions are externalized. **Avoid** for stateless microservice APIs — token-based auth (see the microservices wiki's security section) is the better fit for horizontal scalability.

---

## 5. Interceptor

"Interceptor" covers two distinct things in Java, worth telling apart: HTTP-layer interceptors (Spring's `HandlerInterceptor`, already introduced next to Filter) and method-layer interceptors (CDI/EJB `@AroundInvoke`, Spring AOP), which wrap *any* method call, not just HTTP requests.

**Spring `HandlerInterceptor` — HTTP layer, handler-aware**
```java
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        if (token == null || !tokenValidator.isValid(token)) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false; // controller method is never invoked
        }
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        log.info("{} completed with status {}", request.getRequestURI(), response.getStatus());
    }
}

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new AuthInterceptor()).addPathPatterns("/api/**");
    }
}
```
Unlike a `Filter`, `preHandle` receives the actual `handler` (the controller method about to run), so it can inspect annotations on it — e.g. skip the auth check for methods annotated `@PublicEndpoint`.

**CDI/EJB method interceptor (`@AroundInvoke`) — wraps any business method, HTTP or not**
```java
@InterceptorBinding
@Retention(RUNTIME)
@Target({TYPE, METHOD})
public @interface Loggable { }

@Interceptor
@Loggable
public class LoggingInterceptor {
    @AroundInvoke
    public Object logInvocation(InvocationContext ctx) throws Exception {
        log.info("Entering {}", ctx.getMethod().getName());
        Object result = ctx.proceed(); // actually invokes the intercepted method
        log.info("Exiting {}", ctx.getMethod().getName());
        return result;
    }
}

@Loggable
@ApplicationScoped
public class OrderService {
    public Order placeOrder(OrderRequest request) { /* ... */ }
}
```
This runs identically whether `placeOrder` is called from a REST endpoint, a scheduled job, or another service class — it's not tied to HTTP at all, which is the key difference from `Filter`/`HandlerInterceptor`.

| | `Filter` / `HandlerInterceptor` | CDI/AOP method interceptor |
|---|---|---|
| Intercepts | HTTP requests specifically | Any annotated method call |
| Needs a web context? | Yes | No |
| Typical use | Auth, CORS, request logging | Transaction management, auditing, method-level logging/metrics |

**Best suited when**: use `HandlerInterceptor` for HTTP-specific, handler-aware logic; use a CDI/Spring AOP method interceptor when the cross-cutting concern (logging, auditing, retry, transaction demarcation) should apply to a method regardless of how or why it's called.

---

## Quick Decision Matrix

| If you need... | Use |
|---|---|
| React to an event without the source knowing who's listening | Listener / Observer pattern |
| Apply a cross-cutting concern to every request uniformly | Servlet `Filter` |
| Apply a concern that needs Spring MVC handler context | `HandlerInterceptor` |
| Per-user server-side state across requests in a traditional web app | `HttpSession` |
| Stateless auth/state that scales horizontally without sticky sessions | Token-based auth (JWT), not `HttpSession` |
| Wrap any business method call regardless of caller (HTTP, job, internal) | CDI/AOP method interceptor (`@AroundInvoke`) |
| Decouple a fast/slow producer and consumer within one JVM | `BlockingQueue` |
| Decouple producer and consumer across services | Kafka (or another message broker) |
