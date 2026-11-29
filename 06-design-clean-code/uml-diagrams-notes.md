# UML Diagrams - Quick Revision Notes

## Table of Contents
1. [Introduction to UML](#introduction-to-uml)
2. [Class Diagrams](#1-class-diagrams)
3. [Use Case Diagrams](#2-use-case-diagrams)
4. [Sequence Diagrams](#3-sequence-diagrams)
5. [Quick Reference](#quick-reference)

---

## Introduction to UML

**UML (Unified Modeling Language)** - Standard way to visualize system design.

### Types of UML Diagrams

**Structural Diagrams** (Static view):
- Class Diagram ✓
- Object Diagram
- Component Diagram
- Deployment Diagram

**Behavioral Diagrams** (Dynamic view):
- Use Case Diagram ✓
- Sequence Diagram ✓
- Activity Diagram
- State Diagram

---

## 1. Class Diagrams

**Purpose:** Show static structure - classes, attributes, methods, and relationships.

### Class Notation

```
┌─────────────────────────────┐
│       ClassName             │  ← Class Name (Bold)
├─────────────────────────────┤
│ - privateField: type        │  ← Attributes
│ # protectedField: type      │
│ + publicField: type         │
├─────────────────────────────┤
│ + publicMethod(): returnType│  ← Methods
│ - privateMethod(): void     │
│ # protectedMethod(): type   │
└─────────────────────────────┘
```

**Visibility Modifiers:**
- `+` Public
- `-` Private
- `#` Protected
- `~` Package/Default

### Example: Bank Account System

```java
abstract class Account {
    protected String accountNumber;
    protected double balance;
    
    public abstract void withdraw(double amount);
    public void deposit(double amount) {
        balance += amount;
    }
}

class SavingsAccount extends Account {
    private double interestRate;
    
    @Override
    public void withdraw(double amount) {
        if (balance >= amount) {
            balance -= amount;
        }
    }
    
    public void calculateInterest() {
        balance += balance * interestRate;
    }
}

class Customer {
    private String name;
    private String customerId;
    private List<Account> accounts;
    
    public void openAccount(Account account) {
        accounts.add(account);
    }
}
```

**Class Diagram:**

```
┌─────────────────────────────────┐
│      <<abstract>>               │
│         Account                 │
├─────────────────────────────────┤
│ # accountNumber: String         │
│ # balance: double               │
├─────────────────────────────────┤
│ + deposit(amount: double): void │
│ + withdraw(amount: double): void│ {abstract}
└─────────────────────────────────┘
                △
                │ inherits
                │
┌───────────────┴──────────────────┐
│       SavingsAccount             │
├──────────────────────────────────┤
│ - interestRate: double           │
├──────────────────────────────────┤
│ + withdraw(amount: double): void │
│ + calculateInterest(): void      │
└──────────────────────────────────┘


┌─────────────────────────────────┐
│          Customer               │
├─────────────────────────────────┤
│ - name: String                  │
│ - customerId: String            │
│ - accounts: List<Account>       │
├─────────────────────────────────┤
│ + openAccount(account): void    │
└─────────────────────────────────┘
         │
         │ has
         ↓
┌─────────────────────────────────┐
│         Account                 │
└─────────────────────────────────┘
```

### Relationship Types

#### 1. Association (Uses)

**Simple relationship between classes**

```
┌──────────┐              ┌──────────┐
│  Driver  │────────────→ │   Car    │
└──────────┘   drives     └──────────┘
```

```java
class Driver {
    public void drive(Car car) {
        car.start();
    }
}
```

#### 2. Aggregation (Has-A, Shared)

**Hollow diamond - child can exist independently**

```
┌────────────┐              ┌──────────┐
│ Department │◇────────────→│ Student  │
└────────────┘   has        └──────────┘
     1           0..*
```

```java
class Department {
    private List<Student> students;
    // Students can exist without department
}
```

#### 3. Composition (Owns, Exclusive)

**Filled diamond - child cannot exist independently**

```
┌──────────┐              ┌──────────┐
│   Car    │◆────────────→│  Engine  │
└──────────┘   owns       └──────────┘
     1            1
```

```java
class Car {
    private Engine engine;
    
    public Car() {
        this.engine = new Engine(); // Engine dies with Car
    }
}
```

#### 4. Inheritance (Is-A)

**Hollow triangle pointing to parent**

```
            ┌──────────┐
            │  Animal  │
            └──────────┘
                 △
                 │
        ┌────────┴────────┐
        │                 │
   ┌────────┐        ┌────────┐
   │   Dog  │        │   Cat  │
   └────────┘        └────────┘
```

```java
class Animal { }
class Dog extends Animal { }
class Cat extends Animal { }
```

#### 5. Implementation (Realizes)

**Dashed line with hollow triangle**

```
            ┌─────────────┐
            │<<interface>>│
            │   Flyable   │
            └─────────────┘
                  △
                  ┆
        ┌─────────┴──────────┐
        ┆                    ┆
   ┌─────────┐          ┌─────────┐
   │Airplane │          │  Bird   │
   └─────────┘          └─────────┘
```

```java
interface Flyable {
    void fly();
}

class Airplane implements Flyable {
    public void fly() { }
}
```

#### 6. Dependency (Uses Temporarily)

**Dashed arrow**

```
┌──────────────┐              ┌──────────┐
│EmailService  │- - - - - - →│  Message │
└──────────────┘   depends    └──────────┘
```

```java
class EmailService {
    public void send(Message msg) {  // Temporary dependency
        // Send message
    }
}
```

### Multiplicity (Cardinality)

```
┌──────────┐              ┌──────────┐
│ Customer │────────────→ │  Order   │
└──────────┘              └──────────┘
    1                      0..*
```

**Common Multiplicities:**
- `1` - Exactly one
- `0..1` - Zero or one
- `0..*` or `*` - Zero or more
- `1..*` - One or more
- `m..n` - Between m and n

---

## 2. Use Case Diagrams

**Purpose:** Show interactions between users (actors) and system functionality.

### Components

1. **Actor** - User/External system (stick figure)
2. **Use Case** - System functionality (oval)
3. **System Boundary** - Rectangle enclosing use cases
4. **Relationships:**
   - Association (line)
   - Include (mandatory, dashed arrow `<<include>>`)
   - Extend (optional, dashed arrow `<<extend>>`)
   - Generalization (inheritance, solid arrow)

### Example: Online Shopping System

```java
// Use cases
interface ShoppingSystem {
    void browseProducts();
    void searchProducts(String query);
    void addToCart(Product product);
    void checkout();
    void makePayment();
    void processOrder();
    void manageInventory();
}
```

**Use Case Diagram:**

```
                     Online Shopping System
    ┌─────────────────────────────────────────────────────────┐
    │                                                           │
    │        ( Browse Products )                               │
    │                 │                                        │
    │                 │ <<include>>                            │
    │                 ↓                                        │
    │        ( Search Products )                               │
    │                                                           │
    │                                                           │
    │        ( Add to Cart )                                   │
    │                 │                                        │
    │                 │                                        │
Customer ──────────( Checkout )                                │
    │                 │                                        │
    │                 │ <<include>>                            │
    │                 ↓                                        │
    │          ( Make Payment )────────────────────────────────┼─── Payment Gateway
    │                                                           │      (Actor)
    │                                                           │
    │          ( View Order History )                          │
    │                 │                                        │
    │                 │ <<extend>>                             │
    │                 ↓                                        │
    │          ( Download Invoice )                            │
    │                                                           │
    └───────────────────────────────────────────────────────────┘
                                │
                                │
                                │
                              Admin ───────( Manage Inventory )
                                │
                                │
                                └──────────( Process Orders )
```

**Relationship Types:**

#### Include (<<include>>)

**Use case ALWAYS needs another use case**

```
    ( Login )
        │
        │ <<include>>
        ↓
    ( Validate Credentials )
```

```java
class LoginService {
    public void login(String username, String password) {
        // MUST validate credentials
        validateCredentials(username, password);
        // Then login
    }
    
    private void validateCredentials(String username, String password) {
        // Validation logic
    }
}
```

#### Extend (<<extend>>)

**Use case OPTIONALLY extends another**

```
    ( Purchase )
        ↑
        │ <<extend>>
    ( Apply Discount )
```

```java
class PurchaseService {
    public void purchase(Order order) {
        // Normal purchase
        processPayment(order);
        
        // Optional: apply discount
        if (order.hasDiscountCode()) {
            applyDiscount(order);
        }
    }
}
```

#### Generalization

**Specialized use case inherits from general one**

```
         ( Make Payment )
                △
                │
        ┌───────┴────────┐
        │                │
 ( Credit Card )   ( PayPal )
```

---

## 3. Sequence Diagrams

**Purpose:** Show how objects interact over time (message flow).

### Components

1. **Actor/Object** - Rectangle at top
2. **Lifeline** - Dashed vertical line
3. **Activation Bar** - Rectangle on lifeline (object is active)
4. **Messages:**
   - Synchronous: Solid arrow →
   - Asynchronous: Open arrow ⇢
   - Return: Dashed arrow ⤶
   - Self call: Loop back arrow

### Example: User Login Process

```java
class LoginController {
    private AuthService authService;
    private UserRepository userRepo;
    private SessionManager sessionManager;
    
    public boolean login(String username, String password) {
        User user = userRepo.findByUsername(username);
        if (user != null && authService.validatePassword(user, password)) {
            Session session = sessionManager.createSession(user);
            return true;
        }
        return false;
    }
}

class AuthService {
    public boolean validatePassword(User user, String password) {
        return user.getPassword().equals(hash(password));
    }
}

class UserRepository {
    public User findByUsername(String username) {
        // DB query
        return new User();
    }
}

class SessionManager {
    public Session createSession(User user) {
        return new Session(user);
    }
}
```

**Sequence Diagram:**

```
   User      LoginController   UserRepository   AuthService   SessionManager
    │              │                  │              │              │
    │─login(u,p)──→│                  │              │              │
    │              │                  │              │              │
    │              │─findByUsername──→│              │              │
    │              │                  │              │              │
    │              │←─────user────────│              │              │
    │              │                  │              │              │
    │              │─validatePassword(user,p)───────→│              │
    │              │                  │              │              │
    │              │                  │              │──hash(p)─┐   │
    │              │                  │              │          │   │
    │              │                  │              │←─────────┘   │
    │              │                  │              │              │
    │              │←────────true─────────────────────│              │
    │              │                  │              │              │
    │              │─createSession(user)─────────────────────────→  │
    │              │                  │              │              │
    │              │←──────────session────────────────────────────── │
    │              │                  │              │              │
    │←───success───│                  │              │              │
    │              │                  │              │              │
```

**With Lifelines and Activation:**

```
User    LoginController  UserRepository  AuthService  SessionManager
 │            │                │              │            │
 │            ┃                │              │            │
 │──login────→┃                │              │            │
 │            ┃                │              │            │
 │            ┃─findByUsername→┃              │            │
 │            ┃                ┃              │            │
 │            ┃←─return user───┃              │            │
 │            ┃                │              │            │
 │            ┃─validatePassword──────────────→┃            │
 │            ┃                │              ┃            │
 │            ┃←────return true───────────────┃            │
 │            ┃                │              │            │
 │            ┃─createSession─────────────────────────────→┃
 │            ┃                │              │            ┃
 │            ┃←──return session──────────────────────────┃
 │            ┃                │              │            │
 │←─success───┃                │              │            │
 │            │                │              │            │

┃ = Activation (object is active)
│ = Lifeline (object exists)
```

### Example: Online Order Processing

```java
class OrderController {
    private OrderService orderService;
    
    public void placeOrder(Order order) {
        orderService.processOrder(order);
    }
}

class OrderService {
    private InventoryService inventory;
    private PaymentService payment;
    private NotificationService notification;
    
    public void processOrder(Order order) {
        if (inventory.checkStock(order.getItems())) {
            if (payment.processPayment(order.getAmount())) {
                inventory.reduceStock(order.getItems());
                notification.sendConfirmation(order.getCustomer());
            }
        }
    }
}
```

**Sequence Diagram:**

```
Customer  OrderController  OrderService  InventoryService  PaymentService  NotificationService
   │            │              │                │                │                │
   │─placeOrder→│              │                │                │                │
   │            │              │                │                │                │
   │            │─processOrder→│                │                │                │
   │            │              │                │                │                │
   │            │              │─checkStock────→│                │                │
   │            │              │                │                │                │
   │            │              │←──true─────────│                │                │
   │            │              │                │                │                │
   │            │              │─processPayment─────────────────→│                │
   │            │              │                │                │                │
   │            │              │←────success────────────────────│                │
   │            │              │                │                │                │
   │            │              │─reduceStock───→│                │                │
   │            │              │                │                │                │
   │            │              │←──done─────────│                │                │
   │            │              │                │                │                │
   │            │              │─sendConfirmation──────────────────────────────→│
   │            │              │                │                │                │
   │            │              │←──sent──────────────────────────────────────────│
   │            │              │                │                │                │
   │            │←─completed───│                │                │                │
   │            │              │                │                │                │
   │←─success───│              │                │                │                │
   │            │              │                │                │                │
```

### Alternative Flows (alt)

**Shows conditional logic**

```
Customer    OrderService    PaymentService    NotificationService
   │              │                │                  │
   │─placeOrder──→│                │                  │
   │              │                │                  │
   │       ┌──────┴──────────────────────────────┐    │
   │       │ alt [payment successful]            │    │
   │       │      │─processPayment→│             │    │
   │       │      │←────success────│             │    │
   │       │      │─sendConfirmation─────────────────→│
   │       │      │                │             │    │
   │       ├─────────────────────────────────────┤    │
   │       │ [payment failed]                    │    │
   │       │      │─processPayment→│             │    │
   │       │      │←─────error─────│             │    │
   │       │      │─sendError─────────────────────────→│
   │       └─────────────────────────────────────┘    │
   │              │                │                  │
```

### Loop

**Shows repetitive behavior**

```
Customer    ShoppingCart    ProductService
   │              │                │
   │              │                │
   │    ┌─────────┴──────────────────────┐
   │    │ loop [for each item]           │
   │    │         │                      │
   │    │         │─getPrice────────────→│
   │    │         │                      │
   │    │         │←────price────────────│
   │    │         │                      │
   │    │         │─addToTotal()─┐       │
   │    │         │              │       │
   │    │         │←─────────────┘       │
   │    └────────────────────────────────┘
   │              │                │
```

---

## Quick Reference

### Class Diagram Symbols

| Symbol | Meaning | Example |
|--------|---------|---------|
| `───→` | Association | A uses B |
| `◇───→` | Aggregation | A has B (shared) |
| `◆───→` | Composition | A owns B (exclusive) |
| `───▷` | Inheritance | B extends A |
| `┄┄▷` | Implementation | B implements A |
| `- - →` | Dependency | A depends on B |

### Use Case Symbols

| Symbol | Meaning |
|--------|---------|
| Stick figure | Actor |
| `( Use Case )` | Functionality |
| `<<include>>` | Mandatory inclusion |
| `<<extend>>` | Optional extension |
| Rectangle | System boundary |

### Sequence Diagram Symbols

| Symbol | Meaning |
|--------|---------|
| `───→` | Synchronous call |
| `⇢` | Asynchronous call |
| `┄┄→` | Return message |
| `│` | Lifeline |
| `┃` | Activation |
| `alt[]` | Alternative flow |
| `loop[]` | Repetition |

---

## Complete Example: Library Management

### Class Diagram

```
┌──────────────────────────┐
│        Library           │
├──────────────────────────┤
│ - name: String           │
│ - books: List<Book>      │
│ - members: List<Member>  │
├──────────────────────────┤
│ + addBook(Book): void    │
│ + issueBook(isbn): void  │
└──────────────────────────┘
         │◆                    ◇│
         │                       │
         │1                     *│
         ↓                       ↓
┌──────────────────┐    ┌──────────────────┐
│      Book        │    │     Member       │
├──────────────────┤    ├──────────────────┤
│ - isbn: String   │    │ - memberId: String│
│ - title: String  │    │ - name: String   │
│ - isAvailable    │    │ - borrowed: List │
├──────────────────┤    ├──────────────────┤
│ + borrow(): void │    │ + borrowBook()   │
│ + return(): void │    │ + returnBook()   │
└──────────────────┘    └──────────────────┘
```

### Use Case Diagram

```
                Library Management System
    ┌─────────────────────────────────────────────────┐
    │                                                 │
    │        ( Search Book )                          │
    │              │                                  │
    │              │                                  │
    │        ( Borrow Book )                          │
Member ─────────    │                                  │
    │              │ <<include>>                      │
    │              ↓                                  │
    │        ( Check Availability )                   │
    │                                                 │
    │        ( Return Book )                          │
    │              │                                  │
    │              │ <<include>>                      │
    │              ↓                                  │
    │        ( Calculate Fine )                       │
    │                                                 │
    └─────────────────────────────────────────────────┘
                         │
                         │
                    Librarian ─────( Add Book )
                         │
                         │
                         └─────────( Remove Book )
                         │
                         │
                         └─────────( Manage Members )
```

### Sequence Diagram

```
Member    LibraryController    BookRepository    Book    NotificationService
  │              │                    │           │              │
  │─borrowBook──→│                    │           │              │
  │              │                    │           │              │
  │              │─findByISBN────────→│           │              │
  │              │                    │           │              │
  │              │←───return book─────│           │              │
  │              │                    │           │              │
  │              │─checkAvailability──────────────→│              │
  │              │                    │           │              │
  │              │←──────true─────────────────────│              │
  │              │                    │           │              │
  │              │─markAsBorrowed─────────────────→│              │
  │              │                    │           │              │
  │              │←──────done─────────────────────│              │
  │              │                    │           │              │
  │              │─sendNotification──────────────────────────────→│
  │              │                    │           │              │
  │              │←────confirmed──────────────────────────────────│
  │              │                    │           │              │
  │←──success────│                    │           │              │
  │              │                    │           │              │
```

---

## Interview Tips

### When to Use Which Diagram?

1. **Class Diagram:**
   - Define system structure
   - Show relationships between entities
   - Design database schema

2. **Use Case Diagram:**
   - Identify user requirements
   - Show system functionality
   - Communicate with stakeholders

3. **Sequence Diagram:**
   - Show message flow
   - Design API interactions
   - Debug complex workflows

### Common Interview Questions

**Q: What's the difference between aggregation and composition?**
- **Aggregation:** Child can exist independently (Department-Student)
- **Composition:** Child cannot exist independently (Car-Engine)

**Q: When to use <<include>> vs <<extend>>?**
- **Include:** Base use case ALWAYS needs included use case
- **Extend:** Optional additional behavior

**Q: What does activation bar show in sequence diagram?**
- Shows when an object is active/processing

---

## Practice Checklist

✅ **Class Diagrams:**
- [ ] Can draw all relationship types
- [ ] Know visibility symbols (+, -, #)
- [ ] Understand multiplicity
- [ ] Can identify when to use aggregation vs composition

✅ **Use Case Diagrams:**
- [ ] Can identify actors
- [ ] Know when to use <<include>>
- [ ] Know when to use <<extend>>
- [ ] Can draw system boundaries

✅ **Sequence Diagrams:**
- [ ] Can show synchronous calls
- [ ] Can show return messages
- [ ] Can represent loops and conditions
- [ ] Understand activation bars

**Remember:** UML is a communication tool - clarity is more important than perfection!