# Domain-Driven Design (DDD) with Java & Spring Boot

Domain-Driven Design patterns for complex business domains using Java and Spring Boot.

## When to Use DDD

**Use DDD When:**
- Complex business rules and logic
- Long-lived project (5+ years expected lifetime)
- Domain experts available for collaboration
- Business logic changes frequently
- Multiple bounded contexts/subdomains
- Enterprise Java applications

**Skip DDD When:**
- Simple CRUD operations only
- Straightforward business rules
- Tight deadline (DDD has learning curve)
- Small project (<6 months)
- Technical/infrastructure-focused (not business logic heavy)

## Core Concept

**DDD Philosophy:** Model software based on the business domain, not technical concerns. Code should speak the language of business experts.

## Strategic Design

### Bounded Context

**Definition:** Explicit boundary within which a domain model is valid and consistent.

```
┌─────────────────────┐     ┌─────────────────────┐
│   Sales Context     │     │  Shipping Context   │
│                     │     │                     │
│  Customer           │     │  Customer           │
│  - email            │     │  - address          │
│  - creditRating     │     │  - phone            │
│  - loyaltyPoints    │     │  - deliveryWindow   │
│                     │     │                     │
│  Order              │     │  Shipment           │
│  - items            │     │  - trackingId       │
│  - total            │     │  - carrier          │
│  - discounts        │     │  - deliveryDate     │
└─────────────────────┘     └─────────────────────┘
        ▲                           ▲
        │                           │
   Same "Customer"              Same "Customer"
   Different meaning            Different meaning
   Different properties         Different properties
```

**Benefits:**
- **Clear boundaries** - Prevents model pollution and confusion
- **Independent evolution** - Contexts can change without affecting others
- **Team autonomy** - One team owns one context
- **Defines microservice boundaries** - Each bounded context = potential microservice

**Example in Spring Boot:**
```java
// Sales Context
package com.example.sales.domain;

public class Customer {
    private CustomerId id;
    private Email email;
    private CreditRating creditRating;  // Relevant in Sales
    private LoyaltyPoints points;
}

// Shipping Context  
package com.example.shipping.domain;

public class Customer {
    private CustomerId id;
    private Address shippingAddress;     // Relevant in Shipping
    private PhoneNumber phone;
    private DeliveryPreferences preferences;
}
```

### Ubiquitous Language

**Principle:** Use the same business terminology in code, documentation, and conversations with domain experts.

```java
// ❌ Bad: Technical/generic terms
public class DataRecord {
    private String field1;
    private String field2;
    private int status;  // What does status mean?
}

public void process(DataRecord record) {
    // What does "process" mean?
}

// ✅ Good: Business domain terms
public class Order {
    private OrderId orderId;
    private Money totalAmount;
    private OrderStatus status;  // enum: DRAFT, SUBMITTED, CONFIRMED, SHIPPED
}

public void submitOrder(Order order) {
    // "Submit" is business term everyone understands
}
```

**Implementation:**
- Use business terms for class names, methods, variables
- Avoid technical jargon in domain layer (no "manager", "handler", "processor")
- Maintain a domain glossary
- Involve domain experts in naming discussions
- Domain terms in tests too

### Context Mapping

**Defines relationships between bounded contexts.**

#### Partnership Pattern
Two contexts collaborate closely, coordinate changes together.

```
Sales Context ←→ Inventory Context
(Must coordinate: when order placed, inventory reserved)
```

```java
// Both teams coordinate on this integration
@Service
public class OrderService {
    private final InventoryService inventoryService;
    
    public void submitOrder(Order order) {
        // Synchronous call - tight coupling by design
        inventoryService.reserveStock(order.getItems());
        order.submit();
    }
}
```

#### Customer-Supplier Pattern
Downstream context depends on upstream. Upstream defines the contract.

```
Order Service (Upstream) → Payment Service (Downstream)
```

```java
// Order Service defines the API
@RestController
public class OrderController {
    @GetMapping("/orders/{id}")
    public OrderDTO getOrder(@PathVariable String id) {
        // Payment Service must adapt to this API
    }
}

// Payment Service consumes it
@Service
public class PaymentService {
    private final OrderServiceClient orderClient;
    
    public void processPayment(PaymentRequest request) {
        Order order = orderClient.getOrder(request.getOrderId());
        // Payment adapts to Order's structure
    }
}
```

#### Anticorruption Layer (ACL)
Protect your domain model from external systems or legacy code.

```
Your Clean Model → [ACL] → Legacy/External System
```

```java
// Your domain model
public class Order {
    private OrderId id;
    private Money amount;
    private OrderStatus status;
}

// Anticorruption Layer - translates between models
@Component
public class LegacyOrderAdapter {
    
    public Order fromLegacyOrder(LegacyOrderDTO legacy) {
        // Translate messy legacy format to clean domain model
        return new Order(
            OrderId.of(legacy.getOrderNumber()),
            Money.of(legacy.getTotalPrice(), Currency.USD),
            mapStatus(legacy.getStatusCode())
        );
    }
    
    private OrderStatus mapStatus(int code) {
        return switch (code) {
            case 1 -> OrderStatus.DRAFT;
            case 2 -> OrderStatus.SUBMITTED;
            case 3 -> OrderStatus.CONFIRMED;
            default -> throw new IllegalArgumentException("Unknown status: " + code);
        };
    }
}
```

## Tactical Design

### Entities

**Characteristic:** Object with unique identity that persists over time.

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    private OrderId id;  // Identity - what makes this unique
    
    private Money totalAmount;
    private OrderStatus status;
    private LocalDateTime createdAt;
    
    // Business behavior lives in the entity
    public void submit() {
        if (status != OrderStatus.DRAFT) {
            throw new OrderSubmissionException("Can only submit draft orders");
        }
        this.status = OrderStatus.SUBMITTED;
        this.submittedAt = LocalDateTime.now();
        
        // Raise domain event
        registerEvent(new OrderSubmitted(this.id, this.totalAmount));
    }
    
    public void cancel(String reason) {
        if (status == OrderStatus.SHIPPED) {
            throw new OrderCancellationException("Cannot cancel shipped orders");
        }
        this.status = OrderStatus.CANCELLED;
        this.cancellationReason = reason;
        
        registerEvent(new OrderCancelled(this.id, reason));
    }
}
```

**Key Point:** Identity matters more than attributes. Two orders with same amount are different orders.

### Value Objects

**Characteristics:** 
- Defined by attributes (no identity)
- Immutable
- Comparable by value

```java
// Money value object
public record Money(BigDecimal amount, Currency currency) {
    
    // Validation in constructor
    public Money {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
        Objects.requireNonNull(currency, "Currency is required");
    }
    
    // Business operations
    public Money add(Money other) {
        if (!currency.equals(other.currency())) {
            throw new CurrencyMismatchException(currency, other.currency());
        }
        return new Money(amount.add(other.amount()), currency);
    }
    
    public Money multiply(int multiplier) {
        return new Money(amount.multiply(BigDecimal.valueOf(multiplier)), currency);
    }
    
    // Immutable - no setters
    // Equality by value (Record handles this)
}

// Address value object
public record Address(
    String street,
    String city,
    String zipCode,
    String country
) {
    // Validation
    public Address {
        Objects.requireNonNull(street, "Street is required");
        Objects.requireNonNull(city, "City is required");
        if (zipCode == null || !zipCode.matches("\\d{5}")) {
            throw new IllegalArgumentException("Invalid zip code");
        }
    }
    
    // Business logic
    public boolean isInternational(String localCountry) {
        return !country.equals(localCountry);
    }
    
    public boolean isSameCity(Address other) {
        return city.equals(other.city()) && country.equals(other.country());
    }
}
```

**Benefits:** Thread-safe, shareable, reduces bugs through immutability.

### Aggregates

**Definition:** Cluster of entities and value objects with a consistency boundary. Transaction boundary.

```java
// Order is Aggregate Root
@Entity
@Table(name = "orders")
public class Order {
    @Id
    private OrderId id;
    
    // OrderLine is part of the aggregate, not a separate aggregate
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "order_id")
    private List<OrderLine> lines = new ArrayList<>();
    
    private Money totalAmount;
    private OrderStatus status;
    
    // External reference by ID only (not object)
    private CustomerId customerId;
    
    // Public API - only way to modify aggregate
    public void addLine(ProductId productId, int quantity, Money unitPrice) {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Cannot modify submitted orders");
        }
        
        var line = new OrderLine(productId, quantity, unitPrice);
        lines.add(line);
        recalculateTotal();  // Maintain invariant
    }
    
    public void removeLine(int lineIndex) {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Cannot modify submitted orders");
        }
        
        lines.remove(lineIndex);
        recalculateTotal();
    }
    
    // Invariant: total must always equal sum of lines
    private void recalculateTotal() {
        this.totalAmount = lines.stream()
            .map(OrderLine::getSubtotal)
            .reduce(Money.ZERO, Money::add);
    }
    
    public void submit() {
        if (lines.isEmpty()) {
            throw new EmptyOrderException("Cannot submit empty order");
        }
        this.status = OrderStatus.SUBMITTED;
    }
}

// OrderLine is NOT an aggregate root - only accessed through Order
@Embeddable
class OrderLine {
    private ProductId productId;
    private int quantity;
    private Money unitPrice;
    
    OrderLine(ProductId productId, int quantity, Money unitPrice) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        this.productId = productId;
        this.quantity = quantity;
        this.unitPrice = unitPrice;
    }
    
    Money getSubtotal() {
        return unitPrice.multiply(quantity);
    }
}
```

**Aggregate Rules:**
1. **One repository per aggregate** - Only persist/load the root
2. **External references by ID only** - No direct object references across aggregates
3. **Transactions don't span aggregates** - Use eventual consistency and domain events
4. **Keep aggregates small** - 1-3 entities is typical

### Repositories

**Purpose:** Abstraction for aggregate persistence. Hides database details from domain.

```java
// Domain layer - interface
package com.example.order.domain;

public interface OrderRepository {
    // Only aggregate root operations
    Optional<Order> findById(OrderId id);
    List<Order> findByCustomer(CustomerId customerId);
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);
    
    void save(Order order);
    void delete(Order order);
    
    // Domain queries
    boolean existsByIdAndCustomerId(OrderId orderId, CustomerId customerId);
    
    // NO methods for OrderLine - access through Order
}

// Infrastructure layer - implementation
package com.example.order.infrastructure;

@Repository
class JpaOrderRepository implements OrderRepository {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Override
    public Optional<Order> findById(OrderId id) {
        return Optional.ofNullable(entityManager.find(Order.class, id));
    }
    
    @Override
    public List<Order> findByCustomer(CustomerId customerId) {
        return entityManager.createQuery(
            "SELECT o FROM Order o WHERE o.customerId = :customerId",
            Order.class
        )
        .setParameter("customerId", customerId)
        .getResultList();
    }
    
    @Override
    public void save(Order order) {
        if (entityManager.contains(order)) {
            entityManager.merge(order);
        } else {
            entityManager.persist(order);
        }
    }
}
```

### Domain Services

**When to Use:** Business logic that doesn't naturally belong to any one entity.

```java
@Service
public class PricingService {  // Domain service
    
    // Pricing logic involves multiple aggregates
    public Money calculateOrderTotal(
        Order order, 
        Customer customer, 
        List<Promotion> activePromotions
    ) {
        Money subtotal = order.getSubtotal();
        
        // Apply customer-level discount
        Money customerDiscount = calculateCustomerDiscount(customer, subtotal);
        
        // Apply promotional discounts
        Money promoDiscount = calculatePromotionalDiscount(
            activePromotions, 
            order.getItems()
        );
        
        // Calculate tax
        Money afterDiscount = subtotal.subtract(customerDiscount).subtract(promoDiscount);
        Money tax = calculateTax(afterDiscount, customer.getBillingAddress());
        
        return afterDiscount.add(tax);
    }
    
    private Money calculateCustomerDiscount(Customer customer, Money amount) {
        // VIP customers get 10% off
        if (customer.getStatus() == CustomerStatus.VIP) {
            return amount.multiply(0.10);
        }
        return Money.ZERO;
    }
    
    private Money calculatePromotionalDiscount(List<Promotion> promotions, List<OrderItem> items) {
        // Complex promotional logic
        // ...
    }
}
```

### Domain Events

**Purpose:** Capture and communicate that something important happened in the domain.

```java
// Domain event
public record OrderSubmitted(
    OrderId orderId,
    CustomerId customerId,
    Money totalAmount,
    Instant occurredAt
) implements DomainEvent {}

// Aggregate publishes events
@Entity
public class Order {
    
    @Transient
    private final List<DomainEvent> domainEvents = new ArrayList<>();
    
    public void submit() {
        this.status = OrderStatus.SUBMITTED;
        this.submittedAt = Instant.now();
        
        // Record event (not published yet)
        domainEvents.add(new OrderSubmitted(
            this.id,
            this.customerId,
            this.totalAmount,
            Instant.now()
        ));
    }
    
    public List<DomainEvent> getDomainEvents() {
        return List.copyOf(domainEvents);
    }
    
    public void clearEvents() {
        domainEvents.clear();
    }
}

// Application service publishes events after successful transaction
@Service
@Transactional
public class OrderApplicationService {
    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher eventPublisher;
    
    public void submitOrder(OrderId orderId) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
        
        order.submit();
        orderRepository.save(order);
        
        // Publish events after persistence succeeds
        order.getDomainEvents().forEach(eventPublisher::publishEvent);
        order.clearEvents();
    }
}

// Event handlers (separate bounded contexts can listen)
@Component
public class OrderEventHandlers {
    
    @Async
    @EventListener
    public void onOrderSubmitted(OrderSubmitted event) {
        // Send confirmation email
        emailService.sendOrderConfirmation(event.customerId(), event.orderId());
    }
    
    @Async
    @EventListener
    public void onOrderSubmitted(OrderSubmitted event) {
        // Reserve inventory
        inventoryService.reserveStock(event.orderId());
    }
}
```

## Layered Architecture (DDD)

```
┌──────────────────────────────────────┐
│     Presentation Layer               │
│  (REST Controllers, DTOs)            │
│  - OrderController                   │
│  - CreateOrderRequest                │
└───────────────┬──────────────────────┘
                ▼
┌──────────────────────────────────────┐
│     Application Layer                │
│  (Use Cases, Orchestration)          │
│  - OrderApplicationService           │
│  - Transactions                      │
│  - Event Publishing                  │
└───────────────┬──────────────────────┘
                ▼
┌──────────────────────────────────────┐
│     Domain Layer                     │
│  (Business Logic, Pure)              │
│  - Order (Aggregate)                 │
│  - Customer (Aggregate)              │
│  - PricingService (Domain Service)   │
│  - OrderRepository (Interface)       │
└───────────────┬──────────────────────┘
                ▼
┌──────────────────────────────────────┐
│     Infrastructure Layer             │
│  (Technical Details)                 │
│  - JpaOrderRepository (Impl)         │
│  - EmailServiceImpl                  │
│  - KafkaEventPublisher               │
└──────────────────────────────────────┘
```

**Dependency Rule:** Dependencies point inward. Domain layer has NO dependencies on outer layers.

## Spring Boot DDD Project Structure

```
src/main/java/com/example/sales/
├── application/                    # Application Layer
│   ├── OrderApplicationService.java
│   ├── command/
│   │   ├── PlaceOrderCommand.java
│   │   └── CancelOrderCommand.java
│   └── dto/
│       └── OrderDTO.java
│
├── domain/                         # Domain Layer (Core)
│   ├── model/                      # Aggregates, Entities, Value Objects
│   │   ├── Order.java              # Aggregate Root
│   │   ├── OrderLine.java          # Entity (part of Order aggregate)
│   │   ├── OrderId.java            # Value Object
│   │   ├── Money.java              # Value Object
│   │   └── OrderStatus.java        # Enum
│   ├── repository/                 # Repository Interfaces
│   │   └── OrderRepository.java
│   ├── service/                    # Domain Services
│   │   └── PricingService.java
│   └── event/                      # Domain Events
│       ├── OrderSubmitted.java
│       └── OrderCancelled.java
│
├── infrastructure/                 # Infrastructure Layer
│   ├── persistence/
│   │   ├── JpaOrderRepository.java # Repository Implementation
│   │   └── OrderJpaEntity.java     # JPA-specific entity (if needed)
│   ├── messaging/
│   │   └── KafkaEventPublisher.java
│   └── external/
│       └── PaymentGatewayClient.java
│
└── presentation/                   # Presentation Layer
    ├── rest/
    │   └── OrderController.java
    └── dto/
        ├── CreateOrderRequest.java
        └── OrderResponse.java
```

## Complete Example: Order Aggregate

```java
// Domain Layer - Order Aggregate
package com.example.sales.domain.model;

@Entity
@Table(name = "orders")
public class Order {
    
    @EmbeddedId
    private OrderId id;
    
    @Embedded
    private CustomerId customerId;
    
    @ElementCollection
    @CollectionTable(name = "order_lines", joinColumns = @JoinColumn(name = "order_id"))
    private List<OrderLine> lines = new ArrayList<>();
    
    @Embedded
    private Money totalAmount;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status;
    
    @Column(name = "created_at")
    private Instant createdAt;
    
    @Column(name = "submitted_at")
    private Instant submittedAt;
    
    @Transient
    private final List<DomainEvent> domainEvents = new ArrayList<>();
    
    // Factory method
    public static Order create(CustomerId customerId) {
        var order = new Order();
        order.id = OrderId.generate();
        order.customerId = customerId;
        order.status = OrderStatus.DRAFT;
        order.totalAmount = Money.ZERO;
        order.createdAt = Instant.now();
        
        order.registerEvent(new OrderCreated(order.id, customerId));
        return order;
    }
    
    // Business methods
    public void addLine(ProductId productId, int quantity, Money unitPrice) {
        validateMutable();
        
        var line = new OrderLine(productId, quantity, unitPrice);
        lines.add(line);
        recalculateTotal();
        
        registerEvent(new OrderLineAdded(id, productId, quantity));
    }
    
    public void submit() {
        validateMutable();
        
        if (lines.isEmpty()) {
            throw new EmptyOrderException("Cannot submit empty order");
        }
        
        if (totalAmount.isZero()) {
            throw new InvalidOrderException("Order total must be greater than zero");
        }
        
        this.status = OrderStatus.SUBMITTED;
        this.submittedAt = Instant.now();
        
        registerEvent(new OrderSubmitted(id, customerId, totalAmount, submittedAt));
    }
    
    public void cancel(String reason) {
        if (status == OrderStatus.SHIPPED || status == OrderStatus.DELIVERED) {
            throw new OrderCancellationException(
                "Cannot cancel order in " + status + " status"
            );
        }
        
        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelled(id, reason, Instant.now()));
    }
    
    // Invariant protection
    private void validateMutable() {
        if (status != OrderStatus.DRAFT) {
            throw new ImmutableOrderException(
                "Cannot modify order in " + status + " status"
            );
        }
    }
    
    private void recalculateTotal() {
        this.totalAmount = lines.stream()
            .map(OrderLine::getSubtotal)
            .reduce(Money.ZERO, Money::add);
    }
    
    // Event management
    protected void registerEvent(DomainEvent event) {
        domainEvents.add(event);
    }
    
    public List<DomainEvent> getDomainEvents() {
        return List.copyOf(domainEvents);
    }
    
    public void clearEvents() {
        domainEvents.clear();
    }
    
    // Getters (no setters - modify through business methods only)
    public OrderId getId() { return id; }
    public CustomerId getCustomerId() { return customerId; }
    public Money getTotalAmount() { return totalAmount; }
    public OrderStatus getStatus() { return status; }
    public List<OrderLine> getLines() { return List.copyOf(lines); }
    
    // JPA requires protected constructor
    protected Order() {}
}
```

## DDD Best Practices

1. **Start with Event Storming** - Workshop with domain experts to discover events and aggregates
2. **Define Bounded Contexts First** - Identify contexts before writing code
3. **Ubiquitous Language Everywhere** - Code, docs, conversations use same terms
4. **Keep Aggregates Small** - 1-3 entities typical, root + 2 children max
5. **Eventual Consistency Between Aggregates** - Use domain events, not transactions
6. **Rich Domain Models** - Put business logic in entities, not services
7. **Repository Per Aggregate** - Not per entity
8. **Protect Invariants** - Aggregates maintain their own consistency
9. **Value Objects Over Primitives** - Money, Email, Address instead of String/BigDecimal
10. **Test Domain Logic** - Unit test aggregates without Spring/database

## Common Pitfalls

❌ **Anemic Domain Model** - Entities with only getters/setters, all logic in services
```java
// Bad
public class Order {
    private Money total;
    public void setTotal(Money total) { this.total = total; }
}

@Service
public class OrderService {
    public void submitOrder(Order order) {
        order.setStatus(OrderStatus.SUBMITTED);  // Business logic in service
    }
}
```

✅ **Rich Domain Model** - Business logic in entities
```java
// Good
public class Order {
    public void submit() {  // Business logic in entity
        if (lines.isEmpty()) throw new EmptyOrderException();
        this.status = OrderStatus.SUBMITTED;
    }
}
```

❌ **Aggregates Too Large** - Including too many entities in one aggregate
❌ **Transactions Across Aggregates** - Violates aggregate boundaries
❌ **Direct Object References Between Aggregates** - Use IDs instead
❌ **Exposing Internal State** - Public setters on aggregates

## Resources

- **Domain-Driven Design (Book):** Eric Evans
- **Implementing Domain-Driven Design:** Vaughn Vernon  
- **Domain-Driven Design Distilled:** Vaughn Vernon (shorter introduction)
- **Spring Data JPA:** https://spring.io/projects/spring-data-jpa
- **Event Storming:** https://www.eventstorming.com/
