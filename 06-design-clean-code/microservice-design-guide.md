# Microservice Design Principles & Patterns - Interview Guide

## Table of Contents

### 1. [Core Principles](#core-principles)
   - [Single Responsibility](#single-responsibility)
   - [Domain-Driven Design](#domain-driven-design)
   - [Decentralization](#decentralization)
   - [Design for Failure](#design-for-failure)

### 2. [Decomposition Patterns](#decomposition-patterns)
   - [Decompose by Business Capability](#decompose-by-business-capability)
   - [Decompose by Subdomain](#decompose-by-subdomain)
   - [Strangler Fig Pattern](#strangler-fig-pattern)

### 3. [Communication Patterns](#communication-patterns)
   - [Synchronous (REST/gRPC)](#synchronous-communication)
   - [Asynchronous (Event-Driven)](#asynchronous-communication)
   - [API Gateway Pattern](#api-gateway-pattern)
   - [Service Mesh](#service-mesh)

### 4. [Data Management Patterns](#data-management-patterns)
   - [Database per Service](#database-per-service)
   - [Saga Pattern](#saga-pattern)
   - [CQRS](#cqrs)
   - [Event Sourcing](#event-sourcing)

### 5. [Resilience Patterns](#resilience-patterns)
   - [Circuit Breaker](#circuit-breaker)
   - [Retry Pattern](#retry-pattern)
   - [Bulkhead Pattern](#bulkhead-pattern)
   - [Timeout Pattern](#timeout-pattern)

### 6. [Observability Patterns](#observability-patterns)
   - [Distributed Tracing](#distributed-tracing)
   - [Health Check API](#health-check-api)
   - [Log Aggregation](#log-aggregation)

---

## Core Principles

### Single Responsibility
Each microservice should do one thing and do it well. It should have a single reason to change.

### Domain-Driven Design
- **Bounded Context**: Define clear boundaries for each service
- **Ubiquitous Language**: Shared vocabulary within a bounded context
- **Aggregates**: Cluster of entities treated as a single unit

### Decentralization
- Decentralized data management (Database per service)
- Decentralized governance
- Smart endpoints, dumb pipes

### Design for Failure
- Expect failures and design for resilience
- Circuit breakers, retries, timeouts
- Graceful degradation

---

## Decomposition Patterns

### Decompose by Business Capability

```mermaid
graph TB
    A[E-Commerce System] --> B[Order Service]
    A --> C[Inventory Service]
    A --> D[Payment Service]
    A --> E[User Service]
    A --> F[Notification Service]
```

**Spring Boot Example:**
```java
// Order Service
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @Autowired
    private OrderService orderService;
    
    @PostMapping
    public ResponseEntity<Order> createOrder(@RequestBody OrderRequest request) {
        Order order = orderService.createOrder(request);
        return ResponseEntity.ok(order);
    }
}

@Service
public class OrderService {
    @Autowired
    private InventoryClient inventoryClient;
    
    @Autowired
    private PaymentClient paymentClient;
    
    public Order createOrder(OrderRequest request) {
        // Check inventory
        boolean available = inventoryClient.checkAvailability(request.getProductId());
        
        // Process payment
        Payment payment = paymentClient.processPayment(request.getPaymentDetails());
        
        // Create order
        return orderRepository.save(new Order(request, payment));
    }
}
```

**Micronaut Example:**
```java
@Controller("/api/orders")
public class OrderController {
    @Inject
    OrderService orderService;
    
    @Post
    public HttpResponse<Order> createOrder(@Body OrderRequest request) {
        Order order = orderService.createOrder(request);
        return HttpResponse.ok(order);
    }
}
```

### Decompose by Subdomain

Based on DDD subdomains:
- **Core Domain**: Key differentiator (e.g., Recommendation Engine)
- **Supporting Domain**: Supports core (e.g., User Management)
- **Generic Domain**: General functionality (e.g., Notifications)

---

## Communication Patterns

### Synchronous Communication

**REST with Spring Boot:**
```java
@Service
public class PaymentClient {
    @Autowired
    private RestTemplate restTemplate;
    
    public Payment processPayment(PaymentDetails details) {
        String url = "http://payment-service/api/payments";
        return restTemplate.postForObject(url, details, Payment.class);
    }
}

// Spring Cloud OpenFeign
@FeignClient(name = "payment-service")
public interface PaymentClient {
    @PostMapping("/api/payments")
    Payment processPayment(@RequestBody PaymentDetails details);
}
```

**Micronaut HTTP Client:**
```java
@Client("payment-service")
public interface PaymentClient {
    @Post("/api/payments")
    Payment processPayment(@Body PaymentDetails details);
}
```

### Asynchronous Communication

```mermaid
sequenceDiagram
    participant Order Service
    participant Message Broker
    participant Inventory Service
    participant Notification Service
    
    Order Service->>Message Broker: Publish OrderCreated Event
    Message Broker->>Inventory Service: Consume Event
    Message Broker->>Notification Service: Consume Event
    Inventory Service->>Inventory Service: Update Stock
    Notification Service->>Notification Service: Send Email
```

**Spring Kafka Example:**
```java
// Producer
@Service
public class OrderEventPublisher {
    @Autowired
    private KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    public void publishOrderCreated(Order order) {
        OrderEvent event = new OrderEvent(order.getId(), order.getStatus());
        kafkaTemplate.send("order-events", event);
    }
}

// Consumer
@Service
public class InventoryEventConsumer {
    @KafkaListener(topics = "order-events", groupId = "inventory-group")
    public void handleOrderCreated(OrderEvent event) {
        // Update inventory
        inventoryService.reserveItems(event.getOrderId());
    }
}
```

**Micronaut Kafka:**
```java
@KafkaClient
public interface OrderEventProducer {
    @Topic("order-events")
    void sendOrderEvent(@KafkaKey String key, OrderEvent event);
}

@KafkaListener(groupId = "inventory-group")
public class InventoryEventConsumer {
    @Topic("order-events")
    public void onOrderCreated(OrderEvent event) {
        inventoryService.reserveItems(event.getOrderId());
    }
}
```

### API Gateway Pattern

```mermaid
graph LR
    A[Mobile App] --> G[API Gateway]
    B[Web App] --> G
    C[Third Party] --> G
    G --> D[Order Service]
    G --> E[User Service]
    G --> F[Product Service]
```

**Spring Cloud Gateway:**
```java
@Configuration
public class GatewayConfig {
    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("order-service", r -> r.path("/api/orders/**")
                .filters(f -> f.addRequestHeader("X-Gateway", "true"))
                .uri("lb://order-service"))
            .route("product-service", r -> r.path("/api/products/**")
                .uri("lb://product-service"))
            .build();
    }
}
```

---

## Data Management Patterns

### Database per Service

```mermaid
graph TB
    A[Order Service] --> B[Order DB]
    C[User Service] --> D[User DB]
    E[Inventory Service] --> F[Inventory DB]
```

### Saga Pattern

Distributed transaction management across services.

**Orchestration-based Saga (Spring):**
```java
@Service
public class OrderSagaOrchestrator {
    @Autowired
    private InventoryService inventoryService;
    @Autowired
    private PaymentService paymentService;
    
    @Transactional
    public Order executeOrderSaga(OrderRequest request) {
        Order order = null;
        try {
            // Step 1: Reserve Inventory
            inventoryService.reserveItems(request.getItems());
            
            // Step 2: Process Payment
            Payment payment = paymentService.processPayment(request.getPayment());
            
            // Step 3: Create Order
            order = orderRepository.save(new Order(request, payment));
            
        } catch (Exception e) {
            // Compensating transactions
            inventoryService.releaseItems(request.getItems());
            paymentService.refund(payment.getId());
            throw new SagaFailedException("Order saga failed", e);
        }
        return order;
    }
}
```

**Choreography-based Saga (Event-Driven):**
```java
// Order Service
@Service
public class OrderService {
    @Autowired
    private EventPublisher eventPublisher;
    
    public void createOrder(OrderRequest request) {
        Order order = orderRepository.save(new Order(request, OrderStatus.PENDING));
        eventPublisher.publish(new OrderCreatedEvent(order));
    }
    
    @EventListener
    public void onPaymentProcessed(PaymentProcessedEvent event) {
        Order order = orderRepository.findById(event.getOrderId());
        order.setStatus(OrderStatus.CONFIRMED);
        orderRepository.save(order);
    }
    
    @EventListener
    public void onPaymentFailed(PaymentFailedEvent event) {
        Order order = orderRepository.findById(event.getOrderId());
        order.setStatus(OrderStatus.CANCELLED);
        orderRepository.save(order);
        eventPublisher.publish(new OrderCancelledEvent(order));
    }
}
```

### CQRS

```mermaid
graph LR
    A[Client] --> B[Command API]
    A --> C[Query API]
    B --> D[Write DB]
    D --> E[Event Bus]
    E --> F[Read DB]
    C --> F
```

**Spring Boot CQRS:**
```java
// Command Side
@Service
public class OrderCommandService {
    @Autowired
    private OrderRepository orderRepository;
    @Autowired
    private EventPublisher eventPublisher;
    
    public void createOrder(CreateOrderCommand command) {
        Order order = new Order(command);
        orderRepository.save(order);
        eventPublisher.publish(new OrderCreatedEvent(order));
    }
}

// Query Side
@Service
public class OrderQueryService {
    @Autowired
    private OrderReadRepository readRepository;
    
    public OrderView getOrderById(String id) {
        return readRepository.findById(id);
    }
    
    @EventListener
    public void on(OrderCreatedEvent event) {
        OrderView view = new OrderView(event);
        readRepository.save(view);
    }
}
```

---

## Resilience Patterns

### Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Timeout expires
    HalfOpen --> Closed: Success
    HalfOpen --> Open: Failure
```

**Resilience4j with Spring Boot:**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentClient paymentClient;
    
    @CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
    @Retry(name = "paymentService")
    public Payment processPayment(PaymentDetails details) {
        return paymentClient.processPayment(details);
    }
    
    public Payment paymentFallback(PaymentDetails details, Exception e) {
        // Return cached payment or default response
        return new Payment("PENDING", "Payment service unavailable");
    }
}

// application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10000
        permittedNumberOfCallsInHalfOpenState: 3
```

**Micronaut with Retry:**
```java
@Service
public class PaymentService {
    @Inject
    PaymentClient paymentClient;
    
    @Retryable(attempts = "3", delay = "1s")
    public Payment processPayment(PaymentDetails details) {
        return paymentClient.processPayment(details);
    }
}
```

### Bulkhead Pattern

Isolate resources to prevent cascading failures.

```java
@Configuration
public class BulkheadConfig {
    @Bean
    public ThreadPoolTaskExecutor orderExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("order-");
        return executor;
    }
}

@Service
public class OrderService {
    @Async("orderExecutor")
    @Bulkhead(name = "orderService")
    public CompletableFuture<Order> processOrder(OrderRequest request) {
        // Process order
        return CompletableFuture.completedFuture(order);
    }
}
```

---

## Observability Patterns

### Distributed Tracing

**Spring Cloud Sleuth + Zipkin:**
```java
// application.yml
spring:
  sleuth:
    sampler:
      probability: 1.0
  zipkin:
    base-url: http://zipkin-server:9411

// Automatic trace propagation
@Service
public class OrderService {
    @Autowired
    private RestTemplate restTemplate;
    
    public Order createOrder(OrderRequest request) {
        // Trace ID automatically propagated
        Payment payment = restTemplate.postForObject(
            "http://payment-service/api/payments", 
            request.getPayment(), 
            Payment.class
        );
        return orderRepository.save(new Order(request, payment));
    }
}
```

**Micronaut Tracing:**
```java
// application.yml
tracing:
  zipkin:
    enabled: true
    http:
      url: http://zipkin-server:9411
```

### Health Check API

**Spring Boot Actuator:**
```java
@Component
public class DatabaseHealthIndicator implements HealthIndicator {
    @Autowired
    private DataSource dataSource;
    
    @Override
    public Health health() {
        try {
            dataSource.getConnection().close();
            return Health.up()
                .withDetail("database", "Available")
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("database", "Unavailable")
                .withException(e)
                .build();
        }
    }
}

// Access: GET /actuator/health
```

**Micronaut Health:**
```java
@Singleton
public class DatabaseHealthIndicator implements HealthIndicator {
    @Inject
    DataSource dataSource;
    
    @Override
    public Publisher<HealthResult> getResult() {
        return Publishers.just(
            HealthResult.builder("database")
                .status(HealthStatus.UP)
                .build()
        );
    }
}
```

---

## Key Interview Questions & Answers

### Q1: How do you handle distributed transactions?
**A:** Use Saga pattern (orchestration or choreography), avoid 2PC, implement compensating transactions, use eventual consistency.

### Q2: How to prevent cascading failures?
**A:** Implement Circuit Breaker, Bulkhead pattern, Timeouts, Rate Limiting, and proper monitoring.

### Q3: Database per service vs Shared database?
**A:** Database per service ensures loose coupling and independent scaling but requires handling distributed data consistency using Saga/Event Sourcing.

### Q4: Sync vs Async communication?
**A:** 
- **Sync (REST/gRPC)**: Simple, immediate response, tighter coupling
- **Async (Events)**: Loose coupling, better scalability, eventual consistency

### Q5: How to manage API versioning?
**A:** URI versioning (/v1/orders), Header versioning (Accept: application/vnd.api.v1+json), or use API Gateway for routing.

---

## Best Practices Checklist

✅ **Design**
- Single Responsibility per service
- Domain-Driven Design
- Bounded contexts
- API-first design

✅ **Communication**
- Use API Gateway for external access
- Async messaging for event-driven flows
- Service discovery (Eureka, Consul)
- Load balancing

✅ **Data**
- Database per service
- Event-driven data sync
- CQRS for read-heavy operations
- Distributed tracing for debugging

✅ **Resilience**
- Circuit breakers on all external calls
- Retry with exponential backoff
- Timeouts on all operations
- Health checks and monitoring

✅ **Deployment**
- Containerization (Docker)
- Container orchestration (Kubernetes)
- CI/CD pipelines
- Blue-Green/Canary deployments

✅ **Security**
- OAuth2/JWT for authentication
- API Gateway for centralized security
- Service-to-service authentication
- Secrets management (Vault)

---

## Quick Reference: Spring vs Micronaut

| Feature | Spring Boot | Micronaut |
|---------|-------------|-----------|
| **Startup** | Slower (runtime reflection) | Faster (compile-time DI) |
| **Memory** | Higher | Lower |
| **HTTP Client** | RestTemplate/WebClient | @Client annotation |
| **Messaging** | Spring Kafka/RabbitMQ | @KafkaClient/@RabbitClient |
| **Resilience** | Resilience4j | Built-in @Retry, @CircuitBreaker |
| **Cloud Native** | Spring Cloud | Built-in (no additional libs) |

---

## Summary

Microservices architecture requires careful consideration of:
1. **Decomposition**: Break monolith into manageable services
2. **Communication**: Choose appropriate sync/async patterns
3. **Data Management**: Handle distributed data consistency
4. **Resilience**: Design for failure with circuit breakers and retries
5. **Observability**: Implement tracing, logging, and monitoring

**Remember**: There's no one-size-fits-all solution. Choose patterns based on your specific requirements, team expertise, and business needs.