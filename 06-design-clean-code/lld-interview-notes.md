# Low Level Design (LLD) Interview Revision Notes

## Table of Contents
1. [Introduction to LLD](#introduction-to-lld)
2. [SOLID Principles](#solid-principles)
3. [Design Patterns](#design-patterns)
4. [UML Diagrams](#uml-diagrams)
5. [Common LLD Interview Problems](#common-lld-interview-problems)
6. [Best Practices](#best-practices)

---

## Introduction to LLD

**Low Level Design** focuses on the detailed design of individual components/modules of a system. It includes:
- Class diagrams
- Defining classes, interfaces, and their relationships
- Method signatures and attributes
- Design patterns implementation
- Data structures and algorithms at component level

### LLD vs HLD
- **HLD (High Level Design)**: System architecture, components, databases, APIs
- **LLD (Low Level Design)**: Class-level design, detailed implementation

---

## SOLID Principles

### 1. Single Responsibility Principle (SRP)
**A class should have only one reason to change.**

```java
// Bad: Multiple responsibilities
class User {
    public void saveUser() { /* DB logic */ }
    public void sendEmail() { /* Email logic */ }
}

// Good: Single responsibility
class User {
    private String name;
    private String email;
}

class UserRepository {
    public void save(User user) { /* DB logic */ }
}

class EmailService {
    public void sendEmail(User user) { /* Email logic */ }
}
```

### 2. Open/Closed Principle (OCP)
**Classes should be open for extension but closed for modification.**

```java
// Bad: Need to modify for new shapes
class AreaCalculator {
    public double calculate(Object shape) {
        if (shape instanceof Circle) {
            // calculate circle area
        } else if (shape instanceof Rectangle) {
            // calculate rectangle area
        }
    }
}

// Good: Extensible without modification
interface Shape {
    double calculateArea();
}

class Circle implements Shape {
    private double radius;
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

class Rectangle implements Shape {
    private double width, height;
    public double calculateArea() {
        return width * height;
    }
}
```

### 3. Liskov Substitution Principle (LSP)
**Derived classes must be substitutable for their base classes.**

```java
// Bad: Violates LSP
class Bird {
    public void fly() { /* flying logic */ }
}

class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException();
    }
}

// Good: Proper abstraction
interface Bird {
    void eat();
}

interface FlyingBird extends Bird {
    void fly();
}

class Sparrow implements FlyingBird {
    public void eat() { /* */ }
    public void fly() { /* */ }
}

class Penguin implements Bird {
    public void eat() { /* */ }
}
```

### 4. Interface Segregation Principle (ISP)
**Clients should not be forced to depend on interfaces they don't use.**

```java
// Bad: Fat interface
interface Worker {
    void work();
    void eat();
    void sleep();
}

// Good: Segregated interfaces
interface Workable {
    void work();
}

interface Eatable {
    void eat();
}

class Human implements Workable, Eatable {
    public void work() { /* */ }
    public void eat() { /* */ }
}

class Robot implements Workable {
    public void work() { /* */ }
}
```

### 5. Dependency Inversion Principle (DIP)
**Depend on abstractions, not concretions.**

```java
// Bad: High-level depends on low-level
class MySQLDatabase {
    public void save(String data) { /* */ }
}

class UserService {
    private MySQLDatabase db = new MySQLDatabase();
}

// Good: Both depend on abstraction
interface Database {
    void save(String data);
}

class MySQLDatabase implements Database {
    public void save(String data) { /* */ }
}

class UserService {
    private Database db;
    
    public UserService(Database db) {
        this.db = db;
    }
}
```

---

## Design Patterns

### Creational Patterns

#### 1. Singleton Pattern
**Ensures only one instance of a class exists.**

```java
class Singleton {
    private static Singleton instance;
    
    private Singleton() {}
    
    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}

// Thread-safe: Bill Pugh Singleton
class Singleton {
    private Singleton() {}
    
    private static class SingletonHelper {
        private static final Singleton INSTANCE = new Singleton();
    }
    
    public static Singleton getInstance() {
        return SingletonHelper.INSTANCE;
    }
}
```

#### 2. Factory Pattern
**Creates objects without specifying exact class.**

```java
interface Vehicle {
    void drive();
}

class Car implements Vehicle {
    public void drive() { System.out.println("Driving car"); }
}

class Bike implements Vehicle {
    public void drive() { System.out.println("Riding bike"); }
}

class VehicleFactory {
    public static Vehicle getVehicle(String type) {
        if (type.equals("car")) {
            return new Car();
        } else if (type.equals("bike")) {
            return new Bike();
        }
        return null;
    }
}
```

#### 3. Builder Pattern
**Constructs complex objects step by step.**

```java
class User {
    private String name;
    private String email;
    private int age;
    
    private User(UserBuilder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
    }
    
    public static class UserBuilder {
        private String name;
        private String email;
        private int age;
        
        public UserBuilder setName(String name) {
            this.name = name;
            return this;
        }
        
        public UserBuilder setEmail(String email) {
            this.email = email;
            return this;
        }
        
        public UserBuilder setAge(int age) {
            this.age = age;
            return this;
        }
        
        public User build() {
            return new User(this);
        }
    }
}

// Usage
User user = new User.UserBuilder()
    .setName("John")
    .setEmail("john@example.com")
    .setAge(30)
    .build();
```

### Structural Patterns

#### 4. Adapter Pattern
**Converts interface of a class into another interface.**

```java
interface MediaPlayer {
    void play(String audioType, String fileName);
}

interface AdvancedMediaPlayer {
    void playVlc(String fileName);
    void playMp4(String fileName);
}

class VlcPlayer implements AdvancedMediaPlayer {
    public void playVlc(String fileName) {
        System.out.println("Playing vlc: " + fileName);
    }
    public void playMp4(String fileName) {}
}

class MediaAdapter implements MediaPlayer {
    AdvancedMediaPlayer advancedPlayer;
    
    public MediaAdapter(String audioType) {
        if (audioType.equalsIgnoreCase("vlc")) {
            advancedPlayer = new VlcPlayer();
        }
    }
    
    public void play(String audioType, String fileName) {
        if (audioType.equalsIgnoreCase("vlc")) {
            advancedPlayer.playVlc(fileName);
        }
    }
}
```

#### 5. Decorator Pattern
**Adds new functionality to objects dynamically.**

```java
interface Coffee {
    double getCost();
    String getDescription();
}

class SimpleCoffee implements Coffee {
    public double getCost() { return 5.0; }
    public String getDescription() { return "Simple Coffee"; }
}

abstract class CoffeeDecorator implements Coffee {
    protected Coffee coffee;
    
    public CoffeeDecorator(Coffee coffee) {
        this.coffee = coffee;
    }
}

class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }
    
    public double getCost() {
        return coffee.getCost() + 1.5;
    }
    
    public String getDescription() {
        return coffee.getDescription() + ", Milk";
    }
}

// Usage
Coffee coffee = new MilkDecorator(new SimpleCoffee());
```

### Behavioral Patterns

#### 6. Observer Pattern
**Defines one-to-many dependency between objects.**

```java
import java.util.*;

interface Observer {
    void update(String message);
}

interface Subject {
    void attach(Observer observer);
    void detach(Observer observer);
    void notifyObservers();
}

class NewsAgency implements Subject {
    private List<Observer> observers = new ArrayList<>();
    private String news;
    
    public void attach(Observer observer) {
        observers.add(observer);
    }
    
    public void detach(Observer observer) {
        observers.remove(observer);
    }
    
    public void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(news);
        }
    }
    
    public void setNews(String news) {
        this.news = news;
        notifyObservers();
    }
}

class NewsChannel implements Observer {
    private String news;
    
    public void update(String news) {
        this.news = news;
        System.out.println("News updated: " + news);
    }
}
```

#### 7. Strategy Pattern
**Defines family of algorithms and makes them interchangeable.**

```java
interface PaymentStrategy {
    void pay(int amount);
}

class CreditCardPayment implements PaymentStrategy {
    public void pay(int amount) {
        System.out.println("Paid " + amount + " using Credit Card");
    }
}

class PayPalPayment implements PaymentStrategy {
    public void pay(int amount) {
        System.out.println("Paid " + amount + " using PayPal");
    }
}

class ShoppingCart {
    private PaymentStrategy paymentStrategy;
    
    public void setPaymentStrategy(PaymentStrategy strategy) {
        this.paymentStrategy = strategy;
    }
    
    public void checkout(int amount) {
        paymentStrategy.pay(amount);
    }
}
```

#### 8. State Pattern
**Allows object to alter behavior when internal state changes.**

```java
interface State {
    void doAction(Context context);
}

class StartState implements State {
    public void doAction(Context context) {
        System.out.println("In start state");
        context.setState(this);
    }
    public String toString() { return "Start State"; }
}

class StopState implements State {
    public void doAction(Context context) {
        System.out.println("In stop state");
        context.setState(this);
    }
    public String toString() { return "Stop State"; }
}

class Context {
    private State state;
    
    public void setState(State state) {
        this.state = state;
    }
    
    public State getState() {
        return state;
    }
}
```

---

## UML Diagrams

### Class Diagram Components

**Relationships:**
- **Association**: A uses B (simple arrow)
- **Aggregation**: A has B (hollow diamond)
- **Composition**: A owns B (filled diamond)
- **Inheritance**: A extends B (hollow triangle)
- **Implementation**: A implements B (dashed line with hollow triangle)

```java
// Composition: Car owns Engine
class Car {
    private Engine engine = new Engine();
}

// Aggregation: Department has Students
class Department {
    private List<Student> students;
}

// Association: Driver uses Car
class Driver {
    public void drive(Car car) { }
}
```

---

## Common LLD Interview Problems

### 1. Parking Lot System

```java
enum VehicleType {
    CAR, BIKE, TRUCK
}

class Vehicle {
    private String licensePlate;
    private VehicleType type;
}

class ParkingSpot {
    private int spotNumber;
    private VehicleType type;
    private boolean isOccupied;
    private Vehicle vehicle;
    
    public boolean isAvailable() {
        return !isOccupied;
    }
    
    public void parkVehicle(Vehicle vehicle) {
        this.vehicle = vehicle;
        this.isOccupied = true;
    }
    
    public void removeVehicle() {
        this.vehicle = null;
        this.isOccupied = false;
    }
}

class ParkingLot {
    private List<ParkingSpot> spots;
    
    public ParkingSpot findAvailableSpot(VehicleType type) {
        for (ParkingSpot spot : spots) {
            if (spot.isAvailable() && spot.getType() == type) {
                return spot;
            }
        }
        return null;
    }
    
    public boolean parkVehicle(Vehicle vehicle) {
        ParkingSpot spot = findAvailableSpot(vehicle.getType());
        if (spot != null) {
            spot.parkVehicle(vehicle);
            return true;
        }
        return false;
    }
}
```

### 2. Library Management System

```java
class Book {
    private String isbn;
    private String title;
    private String author;
    private boolean isAvailable;
}

class Member {
    private String memberId;
    private String name;
    private List<Book> borrowedBooks;
    
    public boolean canBorrow() {
        return borrowedBooks.size() < 5;
    }
}

class Library {
    private Map<String, Book> books;
    private Map<String, Member> members;
    
    public boolean issueBook(String memberId, String isbn) {
        Member member = members.get(memberId);
        Book book = books.get(isbn);
        
        if (member != null && book != null && 
            book.isAvailable() && member.canBorrow()) {
            book.setAvailable(false);
            member.getBorrowedBooks().add(book);
            return true;
        }
        return false;
    }
    
    public boolean returnBook(String memberId, String isbn) {
        Member member = members.get(memberId);
        Book book = books.get(isbn);
        
        if (member != null && book != null) {
            member.getBorrowedBooks().remove(book);
            book.setAvailable(true);
            return true;
        }
        return false;
    }
}
```

### 3. Elevator System

```java
enum Direction {
    UP, DOWN, IDLE
}

class Request {
    private int floor;
    private Direction direction;
}

class Elevator {
    private int currentFloor;
    private Direction direction;
    private Queue<Request> requests;
    
    public void addRequest(Request request) {
        requests.offer(request);
    }
    
    public void processRequests() {
        while (!requests.isEmpty()) {
            Request request = requests.poll();
            moveToFloor(request.getFloor());
        }
    }
    
    private void moveToFloor(int floor) {
        if (floor > currentFloor) {
            direction = Direction.UP;
        } else if (floor < currentFloor) {
            direction = Direction.DOWN;
        }
        currentFloor = floor;
        direction = Direction.IDLE;
    }
}

class ElevatorController {
    private List<Elevator> elevators;
    
    public Elevator findBestElevator(int requestFloor) {
        Elevator best = null;
        int minDistance = Integer.MAX_VALUE;
        
        for (Elevator elevator : elevators) {
            int distance = Math.abs(elevator.getCurrentFloor() - requestFloor);
            if (distance < minDistance) {
                minDistance = distance;
                best = elevator;
            }
        }
        return best;
    }
}
```

---

## Best Practices

### 1. Design Principles
- **Keep It Simple (KISS)**: Avoid over-engineering
- **Don't Repeat Yourself (DRY)**: Reuse code
- **YAGNI (You Aren't Gonna Need It)**: Don't add unnecessary features
- **Composition over Inheritance**: Prefer composition

### 2. Code Organization
- Use meaningful names for classes and methods
- Keep methods small and focused
- Use interfaces for abstraction
- Maintain proper access modifiers

### 3. Error Handling
```java
class ValidationException extends Exception {
    public ValidationException(String message) {
        super(message);
    }
}

class UserService {
    public void createUser(String email) throws ValidationException {
        if (email == null || !email.contains("@")) {
            throw new ValidationException("Invalid email");
        }
        // create user
    }
}
```

### 4. Thread Safety
```java
class Counter {
    private int count = 0;
    
    public synchronized void increment() {
        count++;
    }
    
    // Or use atomic
    private AtomicInteger atomicCount = new AtomicInteger(0);
    
    public void incrementAtomic() {
        atomicCount.incrementAndGet();
    }
}
```

---

## Interview Tips

1. **Clarify Requirements**: Ask questions before starting
2. **Identify Entities**: Find nouns in problem statement
3. **Identify Relationships**: How entities interact
4. **Apply SOLID**: Ensure design follows principles
5. **Consider Extensibility**: Design for future changes
6. **Handle Edge Cases**: Think about error scenarios
7. **Discuss Trade-offs**: Explain design decisions

### Common Questions to Ask
- What are the functional requirements?
- What are the non-functional requirements (scalability, performance)?
- What are the constraints?
- How many users/transactions are expected?
- What are the priority features?

---

## Summary Checklist

- [ ] Understand the problem thoroughly
- [ ] Identify classes and interfaces
- [ ] Define relationships between classes
- [ ] Apply appropriate design patterns
- [ ] Follow SOLID principles
- [ ] Consider extensibility and maintainability
- [ ] Handle edge cases and exceptions
- [ ] Write clean, readable code
- [ ] Be ready to discuss trade-offs