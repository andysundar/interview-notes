# OOP Principles - Java Interview Revision Notes

## Core OOP Principles

### 1. Encapsulation
**Definition**: Bundling data (attributes) and methods that operate on that data within a single unit (class), while hiding internal implementation details.

**Key Points**:
- Data hiding through access modifiers (private, protected, public)
- Provides controlled access via getters and setters
- Protects object integrity by preventing unauthorized access
- Reduces complexity and increases reusability

**Java Example**:
```java
public class BankAccount {
    private double balance;  // private data
    
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
    
    public void withdraw(double amount) {
        if (amount > 0 && balance >= amount) {
            balance -= amount;
        }
    }
    
    public double getBalance() {
        return balance;
    }
}
```

**Benefits**:
- Security and data protection
- Flexibility to change implementation
- Better maintainability

---

### 2. Abstraction
**Definition**: Hiding complex implementation details and showing only essential features to the user.

**Key Points**:
- Focuses on WHAT an object does, not HOW it does it
- Achieved through abstract classes and interfaces
- Reduces complexity by hiding unnecessary details
- Different from encapsulation (encapsulation = data hiding, abstraction = implementation hiding)

**Java Example - Abstract Class**:
```java
abstract class Animal {
    abstract void sound();  // abstract method
    
    void sleep() {  // concrete method
        System.out.println("Sleeping...");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Bark");
    }
}
```

**Java Example - Interface**:
```java
interface Vehicle {
    void start();
    void stop();
}

class Car implements Vehicle {
    public void start() {
        System.out.println("Car started");
    }
    
    public void stop() {
        System.out.println("Car stopped");
    }
}
```

---

### 3. Inheritance
**Definition**: Mechanism where a new class (child/derived) inherits properties and behaviors from an existing class (parent/base).

**Key Points**:
- Promotes code reusability
- Establishes "IS-A" relationship
- Uses `extends` keyword
- Java supports single inheritance (one parent class)
- Can implement multiple interfaces

**Java Example**:
```java
// Parent class
class Animal {
    String name;
    
    void eat() {
        System.out.println(name + " is eating");
    }
}

// Child class
class Dog extends Animal {
    void bark() {
        System.out.println(name + " is barking");
    }
}

// Usage
Dog dog = new Dog();
dog.name = "Buddy";
dog.eat();   // inherited method
dog.bark();  // own method
```

**Types in Java**:
- **Single**: Class B extends Class A
- **Multilevel**: Class C extends B, B extends A
- **Hierarchical**: Classes B and C extend A
- **Multiple (via interfaces)**: Class implements Interface1, Interface2

---

### 4. Polymorphism
**Definition**: Ability of objects to take multiple forms - same interface, different implementations.

**Types**:

#### Compile-time (Static) Polymorphism - Method Overloading
```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }
    
    int add(int a, int b, int c) {
        return a + b + c;
    }
    
    double add(double a, double b) {
        return a + b;
    }
}
```

#### Runtime (Dynamic) Polymorphism - Method Overriding
```java
class Shape {
    void draw() {
        System.out.println("Drawing shape");
    }
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing circle");
    }
}

class Square extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing square");
    }
}

// Usage
Shape shape1 = new Circle();
Shape shape2 = new Square();
shape1.draw();  // Output: Drawing circle
shape2.draw();  // Output: Drawing square
```

---

## Additional Important Concepts

### Class vs Object
```java
// Class - Blueprint
class Car {
    String model;
    int year;
}

// Objects - Instances
Car car1 = new Car();
car1.model = "Tesla";
car1.year = 2024;

Car car2 = new Car();
car2.model = "BMW";
car2.year = 2023;
```

### Constructors
```java
class Student {
    String name;
    int age;
    
    // Default constructor
    Student() {
        name = "Unknown";
        age = 0;
    }
    
    // Parameterized constructor
    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Copy constructor
    Student(Student s) {
        this.name = s.name;
        this.age = s.age;
    }
}
```

### Method Overloading vs Overriding

| Overloading | Overriding |
|-------------|------------|
| Same class | Different classes (inheritance) |
| Same method name, different parameters | Same method signature |
| Compile-time polymorphism | Runtime polymorphism |
| Can have different return types | Must have covariant return type |
| No @Override annotation | Uses @Override annotation |

### Access Modifiers in Java

```java
class Example {
    private int a;      // Only within class
    int b;              // Default - within package
    protected int c;    // Within package + subclasses
    public int d;       // Everywhere
}
```

### Abstract Class vs Interface

| Abstract Class | Interface |
|----------------|-----------|
| `abstract class Animal { }` | `interface Flyable { }` |
| Can have constructors | Cannot have constructors |
| Can have instance variables | Only static final variables |
| Can have concrete methods | All methods abstract (before Java 8) |
| `extends` keyword | `implements` keyword |
| Single inheritance | Multiple inheritance supported |
| Can have any access modifier | Methods are public by default |

**Java 8+ Interface Features**:
```java
interface MyInterface {
    void abstractMethod();
    
    default void defaultMethod() {
        System.out.println("Default method");
    }
    
    static void staticMethod() {
        System.out.println("Static method");
    }
}
```

---

## Important Java OOP Features

### super Keyword
```java
class Parent {
    int x = 10;
}

class Child extends Parent {
    int x = 20;
    
    void display() {
        System.out.println(x);        // 20 (child's x)
        System.out.println(super.x);  // 10 (parent's x)
    }
}
```

### this Keyword
```java
class Person {
    String name;
    
    Person(String name) {
        this.name = name;  // Distinguish instance variable
    }
    
    void display() {
        this.print();  // Call another method
    }
    
    void print() {
        System.out.println(name);
    }
}
```

### final Keyword
```java
final class CannotExtend { }  // Cannot be inherited

class Example {
    final int MAX = 100;  // Cannot be changed
    
    final void cannotOverride() { }  // Cannot be overridden
}
```

### static Keyword
```java
class Counter {
    static int count = 0;  // Shared by all instances
    
    static void increment() {  // Static method
        count++;
    }
}

// Usage
Counter.increment();  // No object needed
```

---

## SOLID Principles

### S - Single Responsibility Principle
```java
// Bad
class User {
    void saveUser() { }
    void sendEmail() { }
}

// Good
class User {
    void saveUser() { }
}

class EmailService {
    void sendEmail() { }
}
```

### O - Open/Closed Principle
```java
// Open for extension, closed for modification
abstract class Shape {
    abstract double area();
}

class Circle extends Shape {
    double radius;
    double area() { return Math.PI * radius * radius; }
}
```

### L - Liskov Substitution Principle
```java
// Child class objects should be substitutable for parent
Shape shape = new Circle();  // Should work correctly
```

### I - Interface Segregation Principle
```java
// Many specific interfaces > one general interface
interface Readable {
    void read();
}

interface Writable {
    void write();
}
```

### D - Dependency Inversion Principle
```java
// Depend on abstractions, not concrete classes
interface Database {
    void save();
}

class MySQLDatabase implements Database {
    public void save() { }
}

class UserService {
    private Database db;  // Depends on interface
    
    UserService(Database db) {
        this.db = db;
    }
}
```

---

## Common Interview Questions

**1. What is the difference between abstraction and encapsulation?**
- Encapsulation = hiding data (using private fields, getters/setters)
- Abstraction = hiding implementation (using abstract classes/interfaces)

**2. Can we override static methods in Java?**
- No, static methods are hidden, not overridden (method hiding occurs)

**3. Can we overload main method?**
- Yes, but JVM calls only `public static void main(String[] args)`

**4. What is constructor chaining?**
- Calling one constructor from another using `this()` or `super()`

**5. Can abstract class have constructor?**
- Yes, called when child class object is created

**6. Difference between abstract class and interface?**
- Abstract class: Can have state, constructors, any access modifier
- Interface: No state (only constants), no constructors, methods public

**7. Can we have private method in interface?**
- Yes, from Java 9+ (for internal use in default methods)

**8. What is covariant return type?**
- Overriding method can return subtype of parent's return type

**9. Can we override private/static/final methods?**
- No, none of them can be overridden

**10. What is upcasting and downcasting?**
```java
// Upcasting (automatic)
Animal a = new Dog();

// Downcasting (manual)
Dog d = (Dog) a;
```

---

## Key Java-Specific Points

✓ **extends** - for class inheritance  
✓ **implements** - for interface implementation  
✓ **@Override** - annotation for method overriding  
✓ **super** - access parent class members  
✓ **this** - refer to current object  
✓ **final** - prevent inheritance/overriding  
✓ **static** - class-level members  
✓ **instanceof** - check object type  

**Remember**: Java supports single inheritance but multiple interface implementation!