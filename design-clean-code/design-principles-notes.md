# Design Principles - Quick Revision Notes

## Table of Contents
1. [DRY - Don't Repeat Yourself](#1-dry---dont-repeat-yourself)
2. [KISS - Keep It Simple, Stupid](#2-kiss---keep-it-simple-stupid)
3. [YAGNI - You Aren't Gonna Need It](#3-yagni---you-arent-gonna-need-it)
4. [Law of Demeter](#4-law-of-demeter)
5. [Separation of Concerns](#5-separation-of-concerns)
6. [Coupling and Cohesion](#6-coupling-and-cohesion)
7. [Composition Over Inheritance](#7-composition-over-inheritance)

---

## 1. DRY - Don't Repeat Yourself

**Principle:** Every piece of knowledge should have a single, unambiguous representation in the system.

### ❌ Bad: Code Duplication

```java
class UserService {
    public void createUser(String email) {
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
        // create user
    }
    
    public void updateUser(String email) {
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
        // update user
    }
}
```

**Class Diagram:**
```
┌─────────────────┐
│  UserService    │
├─────────────────┤
│ + createUser()  │  ← Duplicate validation
│ + updateUser()  │  ← Duplicate validation
└─────────────────┘
```

### ✅ Good: Extract Common Logic

```java
class EmailValidator {
    public static void validate(String email) {
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
    }
}

class UserService {
    public void createUser(String email) {
        EmailValidator.validate(email);
        // create user
    }
    
    public void updateUser(String email) {
        EmailValidator.validate(email);
        // update user
    }
}
```

**Class Diagram:**
```
┌──────────────────┐
│ EmailValidator   │
├──────────────────┤
│ + validate()     │ ← Single source of truth
└──────────────────┘
         ↑
         │ uses
         │
┌──────────────────┐
│  UserService     │
├──────────────────┤
│ + createUser()   │
│ + updateUser()   │
└──────────────────┘
```

**Key Points:**
- Avoid duplicate code
- Extract reusable logic into methods/classes
- Single source of truth for each piece of logic

---

## 2. KISS - Keep It Simple, Stupid

**Principle:** Systems work best when they are kept simple rather than made complicated.

### ❌ Bad: Over-Engineered

```java
interface UserFactory {
    User createUser();
}

class StandardUserFactory implements UserFactory {
    public User createUser() {
        return new User();
    }
}

class UserFactoryProvider {
    public static UserFactory getFactory() {
        return new StandardUserFactory();
    }
}

// Usage
User user = UserFactoryProvider.getFactory().createUser();
```

**Class Diagram:**
```
┌──────────────────────┐
│ UserFactoryProvider  │
├──────────────────────┤
│ + getFactory()       │
└──────────────────────┘
            │
            ↓ creates
┌──────────────────────┐
│ <<interface>>        │
│ UserFactory          │
├──────────────────────┤
│ + createUser()       │
└──────────────────────┘
            △
            │
┌──────────────────────┐
│ StandardUserFactory  │
├──────────────────────┤
│ + createUser()       │
└──────────────────────┘
```

### ✅ Good: Simple Solution

```java
class UserService {
    public User createUser() {
        return new User();
    }
}

// Usage
User user = new UserService().createUser();
```

**Class Diagram:**
```
┌──────────────────┐
│  UserService     │
├──────────────────┤
│ + createUser()   │  ← Simple and direct
└──────────────────┘
```

**Key Points:**
- Don't over-engineer
- Choose the simplest solution that works
- Add complexity only when needed

---

## 3. YAGNI - You Aren't Gonna Need It

**Principle:** Don't implement something until it's actually needed.

### ❌ Bad: Premature Features

```java
class User {
    private String name;
    private String email;
    private String phone;           // Not needed yet
    private String address;         // Not needed yet
    private String facebookId;      // Not needed yet
    private String linkedinId;      // Not needed yet
    private List<String> tags;      // Not needed yet
    
    // Constructor with all fields
    public User(String name, String email, String phone, 
                String address, String facebookId, String linkedinId) {
        // ...
    }
}
```

**Class Diagram:**
```
┌─────────────────────────┐
│        User             │
├─────────────────────────┤
│ - name: String          │
│ - email: String         │
│ - phone: String         │ ← Unused
│ - address: String       │ ← Unused
│ - facebookId: String    │ ← Unused
│ - linkedinId: String    │ ← Unused
│ - tags: List<String>    │ ← Unused
└─────────────────────────┘
```

### ✅ Good: Implement Only What's Needed

```java
class User {
    private String name;
    private String email;
    
    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }
}

// Add other fields only when requirements demand
```

**Class Diagram:**
```
┌─────────────────────────┐
│        User             │
├─────────────────────────┤
│ - name: String          │ ← Required now
│ - email: String         │ ← Required now
└─────────────────────────┘
```

**Key Points:**
- Implement features when needed, not "just in case"
- Reduces complexity and maintenance
- Easier to test and debug

---

## 4. Law of Demeter (Principle of Least Knowledge)

**Principle:** An object should only talk to its immediate friends, not to strangers.

**Rule:** Only call methods on:
1. The object itself
2. Objects passed as parameters
3. Objects created locally
4. Instance variables

### ❌ Bad: Violates Law of Demeter

```java
class Customer {
    private Wallet wallet;
    
    public Wallet getWallet() {
        return wallet;
    }
}

class Wallet {
    private Money money;
    
    public Money getMoney() {
        return money;
    }
}

class Money {
    private double amount;
    
    public double getAmount() {
        return amount;
    }
}

// Violation: Too many dots (train wreck)
class ShoppingCart {
    public void checkout(Customer customer) {
        double amount = customer.getWallet().getMoney().getAmount();
        // Process payment
    }
}
```

**Class Diagram:**
```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│ ShoppingCart │──────→│  Customer    │──────→│   Wallet     │
└──────────────┘  uses └──────────────┘  has  └──────────────┘
                        │ + getWallet()│       │ + getMoney() │
                        └──────────────┘       └──────────────┘
                                                        │ has
                                                        ↓
                                                ┌──────────────┐
                                                │    Money     │
                                                ├──────────────┤
                                                │ + getAmount()│
                                                └──────────────┘
        ❌ ShoppingCart knows about Wallet and Money
```

### ✅ Good: Follows Law of Demeter

```java
class Customer {
    private Wallet wallet;
    
    public double getPaymentAmount() {
        return wallet.getTotalMoney();  // Delegate to wallet
    }
}

class Wallet {
    private Money money;
    
    public double getTotalMoney() {
        return money.getAmount();  // Delegate to money
    }
}

class Money {
    private double amount;
    
    public double getAmount() {
        return amount;
    }
}

class ShoppingCart {
    public void checkout(Customer customer) {
        double amount = customer.getPaymentAmount();  // Single dot!
        // Process payment
    }
}
```

**Class Diagram:**
```
┌──────────────┐       ┌────────────────────┐
│ ShoppingCart │──────→│    Customer        │
└──────────────┘  uses └────────────────────┘
                        │ + getPaymentAmount()│
                        └────────────────────┘
                                  │ delegates
                                  ↓
                        ┌────────────────────┐
                        │     Wallet         │
                        ├────────────────────┤
                        │ + getTotalMoney()  │
                        └────────────────────┘
                                  │ delegates
                                  ↓
                        ┌────────────────────┐
                        │     Money          │
                        ├────────────────────┤
                        │ + getAmount()      │
                        └────────────────────┘
        ✅ ShoppingCart only talks to Customer
```

**Key Points:**
- Avoid method chaining (train wrecks)
- Reduce coupling between classes
- Use delegation instead of exposing internals

---

## 5. Separation of Concerns (SoC)

**Principle:** Separate a program into distinct sections, each addressing a separate concern.

### ❌ Bad: Mixed Concerns

```java
class UserController {
    public void createUser(String name, String email) {
        // Validation logic
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
        
        // Business logic
        User user = new User(name, email);
        
        // Database logic
        Connection conn = DriverManager.getConnection("jdbc:mysql://localhost/db");
        PreparedStatement stmt = conn.prepareStatement("INSERT INTO users...");
        stmt.setString(1, name);
        stmt.setString(2, email);
        stmt.executeUpdate();
        
        // Email logic
        Email emailObj = new Email();
        emailObj.send(email, "Welcome!");
    }
}
```

**Class Diagram:**
```
┌─────────────────────────────────────┐
│        UserController               │
├─────────────────────────────────────┤
│ + createUser()                      │
│   - Validation  ← Mixed concerns    │
│   - Business Logic                  │
│   - Database                        │
│   - Email Service                   │
└─────────────────────────────────────┘
```

### ✅ Good: Separated Concerns

```java
// Validation Layer
class UserValidator {
    public void validate(User user) {
        if (user.getEmail() == null || !user.getEmail().contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
    }
}

// Business Layer
class UserService {
    private UserRepository repository;
    private EmailService emailService;
    private UserValidator validator;
    
    public void createUser(User user) {
        validator.validate(user);
        repository.save(user);
        emailService.sendWelcomeEmail(user.getEmail());
    }
}

// Data Access Layer
class UserRepository {
    public void save(User user) {
        // Database logic only
    }
}

// Email Layer
class EmailService {
    public void sendWelcomeEmail(String email) {
        // Email logic only
    }
}

// Controller Layer
class UserController {
    private UserService userService;
    
    public void createUser(String name, String email) {
        User user = new User(name, email);
        userService.createUser(user);
    }
}
```

**Class Diagram:**
```
┌──────────────────┐
│ UserController   │  ← Presentation Layer
├──────────────────┤
│ + createUser()   │
└──────────────────┘
         │
         ↓ uses
┌──────────────────┐
│  UserService     │  ← Business Layer
├──────────────────┤
│ + createUser()   │
└──────────────────┘
    │       │       │
    ↓       ↓       ↓
┌─────────┐ ┌─────────────┐ ┌──────────────┐
│Validator│ │ Repository  │ │EmailService  │
└─────────┘ └─────────────┘ └──────────────┘
    ↑             ↑               ↑
Validation    Data Access    Email Layer
```

**Key Points:**
- Each class has a single, well-defined responsibility
- Easy to modify one concern without affecting others
- Better testability and maintainability

---

## 6. Coupling and Cohesion

### Coupling (How classes depend on each other)

**Goal:** LOW coupling (loose coupling)

#### ❌ Bad: Tight Coupling

```java
class EmailService {
    public void sendEmail(String message) {
        System.out.println("Email sent: " + message);
    }
}

class NotificationService {
    private EmailService emailService = new EmailService();  // Tight coupling
    
    public void notify(String message) {
        emailService.sendEmail(message);
    }
}
```

**Class Diagram:**
```
┌─────────────────────┐
│ NotificationService │
├─────────────────────┤
│ - emailService      │ ════════╗ Tight coupling
│ + notify()          │         ║ (concrete dependency)
└─────────────────────┘         ║
                                ↓
                        ┌──────────────┐
                        │ EmailService │
                        ├──────────────┤
                        │ + sendEmail()│
                        └──────────────┘
```

#### ✅ Good: Loose Coupling

```java
interface MessageSender {
    void send(String message);
}

class EmailService implements MessageSender {
    public void send(String message) {
        System.out.println("Email sent: " + message);
    }
}

class SMSService implements MessageSender {
    public void send(String message) {
        System.out.println("SMS sent: " + message);
    }
}

class NotificationService {
    private MessageSender messageSender;  // Loose coupling
    
    public NotificationService(MessageSender sender) {
        this.messageSender = sender;
    }
    
    public void notify(String message) {
        messageSender.send(message);
    }
}
```

**Class Diagram:**
```
┌─────────────────────┐
│ NotificationService │
├─────────────────────┤
│ - messageSender     │ ─────→ ┌──────────────────┐
│ + notify()          │        │ <<interface>>    │
└─────────────────────┘        │ MessageSender    │
                               ├──────────────────┤
                               │ + send()         │
                               └──────────────────┘
                                        △
                    ┌───────────────────┴────────────────┐
                    │                                    │
            ┌──────────────┐                    ┌──────────────┐
            │ EmailService │                    │  SMSService  │
            ├──────────────┤                    ├──────────────┤
            │ + send()     │                    │ + send()     │
            └──────────────┘                    └──────────────┘
            ✅ Loose coupling via interface
```

### Cohesion (How related are class members)

**Goal:** HIGH cohesion

#### ❌ Bad: Low Cohesion

```java
class Utils {
    public void saveUser(User user) { }
    public void sendEmail(String email) { }
    public double calculateTax(double amount) { }
    public String formatDate(Date date) { }
}
```

**Class Diagram:**
```
┌──────────────────────────┐
│        Utils             │
├──────────────────────────┤
│ + saveUser()             │ ← Database
│ + sendEmail()            │ ← Email
│ + calculateTax()         │ ← Business logic
│ + formatDate()           │ ← Formatting
└──────────────────────────┘
    ❌ Low cohesion - unrelated methods
```

#### ✅ Good: High Cohesion

```java
class UserRepository {
    public void save(User user) { }
    public User findById(Long id) { }
    public void delete(User user) { }
}

class EmailService {
    public void send(String to, String message) { }
    public void sendBulk(List<String> recipients) { }
}

class TaxCalculator {
    public double calculate(double amount) { }
    public double withDiscount(double amount, double discount) { }
}

class DateFormatter {
    public String format(Date date) { }
    public String formatWithTime(Date date) { }
}
```

**Class Diagram:**
```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ UserRepository  │  │  EmailService   │  │ TaxCalculator   │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ + save()        │  │ + send()        │  │ + calculate()   │
│ + findById()    │  │ + sendBulk()    │  │ + withDiscount()│
│ + delete()      │  └─────────────────┘  └─────────────────┘
└─────────────────┘
✅ High cohesion - related methods grouped together
```

**Summary:**
- **Low Coupling:** Classes should depend on abstractions, not concrete implementations
- **High Cohesion:** Class methods should be strongly related to the class purpose

---

## 7. Composition Over Inheritance

**Principle:** Favor object composition over class inheritance.

### ❌ Bad: Inheritance Abuse

```java
class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}

class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Penguins can't fly");
    }
}

class Ostrich extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Ostriches can't fly");
    }
}
```

**Class Diagram:**
```
        ┌──────────────┐
        │     Bird     │
        ├──────────────┤
        │ + fly()      │
        └──────────────┘
                △
        ┌───────┴────────┐
        │                │
┌───────────┐      ┌───────────┐
│  Penguin  │      │  Ostrich  │
├───────────┤      ├───────────┤
│ + fly()   │      │ + fly()   │
│  throws!  │      │  throws!  │
└───────────┘      └───────────┘
    ❌ Fragile inheritance hierarchy
```

### ✅ Good: Composition

```java
interface Bird {
    void eat();
    void move();
}

interface Flyable {
    void fly();
}

class FlyingBehavior implements Flyable {
    public void fly() {
        System.out.println("Flying in the sky");
    }
}

class Sparrow implements Bird, Flyable {
    private FlyingBehavior flyingBehavior = new FlyingBehavior();
    
    public void eat() { }
    public void move() { }
    
    public void fly() {
        flyingBehavior.fly();
    }
}

class Penguin implements Bird {
    public void eat() { }
    public void move() {
        System.out.println("Swimming");
    }
    // No fly method - doesn't implement Flyable
}
```

**Class Diagram:**
```
┌──────────────────┐              ┌──────────────────┐
│ <<interface>>    │              │ <<interface>>    │
│     Bird         │              │    Flyable       │
├──────────────────┤              ├──────────────────┤
│ + eat()          │              │ + fly()          │
│ + move()         │              └──────────────────┘
└──────────────────┘                       △
         △                                 │
         │                      ┌──────────┴──────────┐
         │                      │  FlyingBehavior     │
    ┌────┴─────┐               ├─────────────────────┤
    │          │               │ + fly()             │
┌───────┐  ┌───────┐           └─────────────────────┘
│Sparrow│  │Penguin│                     ↑
├───────┤  ├───────┤                     │ has
│       │  │       │           ┌─────────┴──────┐
└───────┘  └───────┘           │    Sparrow     │
    │                          │ - flyingBehavior│
    │ implements               └────────────────┘
    ↓
┌──────────────────┐
│    Flyable       │
└──────────────────┘
    ✅ Flexible composition
```

### Real Example: Payment System

#### ❌ Bad: Inheritance

```java
abstract class Payment {
    abstract void processPayment();
    abstract void refund();
}

class CreditCardPayment extends Payment {
    void processPayment() { /* */ }
    void refund() { /* */ }
}

// Problem: What if we want CreditCard + Loyalty points?
// Need multiple inheritance (not possible in Java)
```

**Class Diagram:**
```
        ┌────────────────┐
        │ <<abstract>>   │
        │    Payment     │
        ├────────────────┤
        │ + process()    │
        │ + refund()     │
        └────────────────┘
                △
        ┌───────┴────────────┐
        │                    │
┌───────────────┐    ┌──────────────┐
│ CreditCard    │    │ LoyaltyPoint │
├───────────────┤    ├──────────────┤
│ + process()   │    │ + process()  │
│ + refund()    │    │ + refund()   │
└───────────────┘    └──────────────┘

❌ How to combine both?
```

#### ✅ Good: Composition

```java
interface PaymentMethod {
    void process(double amount);
}

class CreditCardProcessor implements PaymentMethod {
    public void process(double amount) {
        System.out.println("Processing credit card: " + amount);
    }
}

class LoyaltyPointsProcessor implements PaymentMethod {
    public void process(double amount) {
        System.out.println("Processing loyalty points: " + amount);
    }
}

class PaymentService {
    private List<PaymentMethod> paymentMethods = new ArrayList<>();
    
    public void addPaymentMethod(PaymentMethod method) {
        paymentMethods.add(method);
    }
    
    public void processPayment(double amount) {
        for (PaymentMethod method : paymentMethods) {
            method.process(amount);
        }
    }
}

// Usage: Can combine multiple payment methods
PaymentService service = new PaymentService();
service.addPaymentMethod(new CreditCardProcessor());
service.addPaymentMethod(new LoyaltyPointsProcessor());
```

**Class Diagram:**
```
┌─────────────────────────┐
│   PaymentService        │
├─────────────────────────┤
│ - paymentMethods: List  │◆──────┐
│ + addPaymentMethod()    │       │
│ + processPayment()      │       │ has many
└─────────────────────────┘       │
                                   ↓
                        ┌─────────────────────┐
                        │ <<interface>>       │
                        │  PaymentMethod      │
                        ├─────────────────────┤
                        │ + process()         │
                        └─────────────────────┘
                                   △
                    ┌──────────────┴────────────────┐
                    │                               │
        ┌───────────────────────┐      ┌──────────────────────┐
        │ CreditCardProcessor   │      │LoyaltyPointProcessor │
        ├───────────────────────┤      ├──────────────────────┤
        │ + process()           │      │ + process()          │
        └───────────────────────┘      └──────────────────────┘
        
        ✅ Flexible - can mix and match at runtime!
```

**Key Advantages of Composition:**
- More flexible than inheritance
- Avoids fragile base class problem
- Easier to test (can mock dependencies)
- Can change behavior at runtime
- No tight coupling to parent class

---

## Quick Reference Summary

| Principle | Key Point | Remember |
|-----------|-----------|----------|
| **DRY** | No duplication | "Write once, use everywhere" |
| **KISS** | Keep it simple | "Simplest solution wins" |
| **YAGNI** | Build only what's needed | "Don't predict the future" |
| **Law of Demeter** | Talk to friends only | "One dot rule" |
| **Separation of Concerns** | One concern per module | "Divide and conquer" |
| **Coupling** | Depend on abstractions | "Loose is better" |
| **Cohesion** | Related things together | "Things that change together, stay together" |
| **Composition > Inheritance** | HAS-A over IS-A | "Favor flexibility" |

---

## Interview Checklist

✅ **Before designing:**
- [ ] Will this code be duplicated? → Apply DRY
- [ ] Am I over-engineering? → Apply KISS
- [ ] Do I really need this now? → Apply YAGNI
- [ ] Is this class talking to strangers? → Check Law of Demeter
- [ ] Are concerns mixed? → Apply SoC
- [ ] Is coupling tight? → Use interfaces/abstractions
- [ ] Is cohesion low? → Split into focused classes
- [ ] Should I use inheritance? → Consider composition first

**Remember:** These principles work together to create maintainable, flexible, and testable code!