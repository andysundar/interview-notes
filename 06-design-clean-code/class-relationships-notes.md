# Class Relationships - Quick Revision Notes

## Overview of Relationships

| Relationship | Description | UML Symbol | Strength |
|--------------|-------------|------------|----------|
| **Association** | "uses-a" relationship | → | Weakest |
| **Aggregation** | "has-a" relationship (shared) | ◇→ | Weak |
| **Composition** | "owns-a" relationship (exclusive) | ◆→ | Strong |
| **Inheritance** | "is-a" relationship | △ (hollow) | Stronger |
| **Implementation** | "implements" relationship | △ (dashed) | Strong |
| **Dependency** | "depends-on" relationship | - - → | Weakest |

---

## 1. Association

**"Uses-a" relationship** - One class uses another class as a parameter or return type.

```java
class Driver {
    public void drive(Car car) {  // Driver uses Car
        car.start();
    }
}

class Car {
    public void start() {
        System.out.println("Car started");
    }
}
```

**Characteristics:**
- Loosest form of relationship
- Objects can exist independently
- No ownership

---

## 2. Aggregation

**"Has-a" relationship** - Container can exist without contained objects (shared lifecycle).

```java
class Department {
    private List<Student> students;  // Department has Students
    
    public Department(List<Student> students) {
        this.students = students;  // Students can exist without Department
    }
}

class Student {
    private String name;
    
    public Student(String name) {
        this.name = name;
    }
}

// Usage
Student s1 = new Student("John");
Student s2 = new Student("Alice");
Department dept = new Department(Arrays.asList(s1, s2));
// Students s1, s2 can exist even if dept is destroyed
```

**Characteristics:**
- Weak "has-a" relationship
- Child can exist independently
- Shared lifecycle
- Hollow diamond (◇) in UML

---

## 3. Composition

**"Owns-a" relationship** - Container owns the contained objects (exclusive lifecycle).

```java
class Car {
    private Engine engine;  // Car owns Engine
    
    public Car() {
        this.engine = new Engine();  // Engine created with Car
    }
}

class Engine {
    private String type;
    
    public Engine() {
        this.type = "V6";
    }
}

// When Car is destroyed, Engine is also destroyed
```

**Characteristics:**
- Strong "has-a" relationship
- Child cannot exist independently
- Exclusive lifecycle (child dies with parent)
- Filled diamond (◆) in UML

---

## 4. Inheritance (Generalization)

**"Is-a" relationship** - Child class extends parent class.

```java
class Animal {  // Parent/Base class
    protected String name;
    
    public void eat() {
        System.out.println("Animal eating");
    }
}

class Dog extends Animal {  // Child/Derived class
    public void bark() {
        System.out.println("Dog barking");
    }
    
    @Override
    public void eat() {
        System.out.println("Dog eating");
    }
}

// Dog IS-A Animal
```

**Characteristics:**
- Child inherits parent's properties and methods
- Supports polymorphism
- Hollow triangle (△) pointing to parent in UML
- Use when there's a clear "is-a" relationship

---

## 5. Implementation (Realization)

**"Implements" relationship** - Class implements an interface.

```java
interface Flyable {  // Interface
    void fly();
    void land();
}

class Airplane implements Flyable {
    @Override
    public void fly() {
        System.out.println("Airplane flying");
    }
    
    @Override
    public void land() {
        System.out.println("Airplane landing");
    }
}

class Bird implements Flyable {
    @Override
    public void fly() {
        System.out.println("Bird flying");
    }
    
    @Override
    public void land() {
        System.out.println("Bird landing");
    }
}
```

**Characteristics:**
- Class must implement all interface methods
- Supports multiple implementation
- Dashed line with hollow triangle in UML
- Defines a contract

---

## 6. Dependency

**"Depends-on" relationship** - One class depends on another temporarily.

```java
class EmailService {
    public void sendEmail(EmailMessage message) {  // Depends on EmailMessage
        // Send email logic
        System.out.println("Sending: " + message.getContent());
    }
}

class EmailMessage {
    private String content;
    
    public String getContent() {
        return content;
    }
}

// EmailService depends on EmailMessage but doesn't store it
```

**Characteristics:**
- Temporary relationship
- One class uses another as local variable or parameter
- Weakest coupling
- Dashed arrow in UML

---

## Quick Comparison Table

### Aggregation vs Composition

| Aspect | Aggregation | Composition |
|--------|-------------|-------------|
| **Lifecycle** | Independent | Dependent |
| **Ownership** | Shared | Exclusive |
| **Example** | Department-Student | Car-Engine |
| **Symbol** | ◇ (hollow) | ◆ (filled) |
| **Destruction** | Child survives | Child destroyed |

```java
// Aggregation Example
class University {
    private List<Professor> professors;  // Professors can move to other universities
}

// Composition Example
class House {
    private Room room;  // Room exists only within House
    
    public House() {
        this.room = new Room();  // Created together
    }
}
```

---

## Decision Tree

**When to use which relationship?**

1. **Does class B implement an interface?** → Use **Implementation**
2. **Is class B a type of class A?** → Use **Inheritance**
3. **Does class A own class B exclusively?** → Use **Composition**
4. **Does class A contain class B but B exists independently?** → Use **Aggregation**
5. **Does class A just use class B?** → Use **Association**
6. **Does class A temporarily need class B?** → Use **Dependency**

---

## Real-World Examples

### E-commerce System

```java
// Composition: Order owns OrderItems
class Order {
    private List<OrderItem> items = new ArrayList<>();
    private String orderId;
}

// Aggregation: Customer has Orders (can exist separately)
class Customer {
    private List<Order> orders;
}

// Association: Customer uses PaymentMethod
class Customer {
    public void checkout(PaymentMethod payment) {
        payment.processPayment();
    }
}

// Inheritance: CreditCard is-a PaymentMethod
abstract class PaymentMethod {
    abstract void processPayment();
}

class CreditCard extends PaymentMethod {
    void processPayment() { /* */ }
}
```

### University System

```java
// Composition: University owns Departments
class University {
    private List<Department> departments = new ArrayList<>();
}

// Aggregation: Department has Professors
class Department {
    private List<Professor> professors;
}

// Association: Professor teaches Course
class Professor {
    public void teach(Course course) {
        course.startClass();
    }
}

// Inheritance: Student is-a Person
class Person {
    protected String name;
}

class Student extends Person {
    private String studentId;
}
```

---

## Interview Tips

### Questions to Identify Relationships

1. **Can the child exist without parent?**
   - No → Composition
   - Yes → Aggregation

2. **Is there an "is-a" relationship?**
   - Yes → Inheritance/Implementation

3. **Is it a temporary usage?**
   - Yes → Dependency
   - No → Association

4. **Does parent own the child?**
   - Exclusively → Composition
   - Shared → Aggregation

### Common Mistakes

❌ **Wrong:**
```java
// Using inheritance when composition is better
class Employee extends ArrayList<String> {
    // Employee is NOT an ArrayList!
}
```

✅ **Correct:**
```java
// Use composition
class Employee {
    private List<String> skills = new ArrayList<>();
}
```

---

## Memory Trick: ACID

- **A**ssociation - "uses"
- **C**omposition - "owns" (dies together)
- **I**nheritance - "is-a"
- **D**ependency - "needs temporarily"

**Aggregation** - "has" (lives independently)