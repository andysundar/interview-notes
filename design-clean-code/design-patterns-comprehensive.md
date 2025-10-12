# Design Patterns - Interview Revision Guide

## 📑 Table of Contents

### [🏗️ Creational Patterns](#creational-patterns)
- [Singleton Pattern](#singleton-pattern)
- [Factory Pattern](#factory-pattern)
- [Abstract Factory Pattern](#abstract-factory-pattern)
- [Builder Pattern](#builder-pattern)
- [Prototype Pattern](#prototype-pattern)

### [🔧 Structural Patterns](#structural-patterns)
- [Adapter Pattern](#adapter-pattern)
- [Decorator Pattern](#decorator-pattern)
- [Facade Pattern](#facade-pattern)
- [Proxy Pattern](#proxy-pattern)
- [Composite Pattern](#composite-pattern)
- [Bridge Pattern](#bridge-pattern)
- [Flyweight Pattern](#flyweight-pattern)

### [⚡ Behavioral Patterns](#behavioral-patterns)
- [Strategy Pattern](#strategy-pattern)
- [Observer Pattern](#observer-pattern)
- [Command Pattern](#command-pattern)
- [Template Method Pattern](#template-method-pattern)
- [State Pattern](#state-pattern)
- [Chain of Responsibility Pattern](#chain-of-responsibility-pattern)
- [Iterator Pattern](#iterator-pattern)
- [Mediator Pattern](#mediator-pattern)

### [📊 Quick Reference](#quick-reference-table)

---

## Creational Patterns

**Purpose:** Deal with object creation mechanisms.

---

### Singleton Pattern

**Intent:** Ensure a class has only one instance and provide global access to it.

**When to Use:**
- Need exactly one instance (Logger, Configuration, Database Connection)
- Shared resource access

**Diagram:**
```
┌─────────────────────────┐
│      Singleton          │
├─────────────────────────┤
│ - instance: Singleton   │ ← Static
│                         │
├─────────────────────────┤
│ - Singleton()           │ ← Private constructor
│ + getInstance(): Self   │ ← Static method
└─────────────────────────┘
```

**Code:**

```java
// Thread-safe Singleton - Bill Pugh Method (Best)
class DatabaseConnection {
    
    private DatabaseConnection() {
        System.out.println("Database connection created");
    }
    
    // Static inner class - loaded only when getInstance() is called
    private static class SingletonHelper {
        private static final DatabaseConnection INSTANCE = new DatabaseConnection();
    }
    
    public static DatabaseConnection getInstance() {
        return SingletonHelper.INSTANCE;
    }
    
    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }
}

// Usage
DatabaseConnection db1 = DatabaseConnection.getInstance();
DatabaseConnection db2 = DatabaseConnection.getInstance();
// db1 == db2 (same instance)
```

**Other Implementations:**

```java
// 1. Eager Initialization
class EagerSingleton {
    private static final EagerSingleton instance = new EagerSingleton();
    private EagerSingleton() {}
    public static EagerSingleton getInstance() {
        return instance;
    }
}

// 2. Lazy with Double-Checked Locking
class LazyThreadSafeSingleton {
    private static volatile LazyThreadSafeSingleton instance;
    
    private LazyThreadSafeSingleton() {}
    
    public static LazyThreadSafeSingleton getInstance() {
        if (instance == null) {
            synchronized (LazyThreadSafeSingleton.class) {
                if (instance == null) {
                    instance = new LazyThreadSafeSingleton();
                }
            }
        }
        return instance;
    }
}

// 3. Enum Singleton (Thread-safe, Serialization-safe)
enum EnumSingleton {
    INSTANCE;
    
    public void doSomething() {
        System.out.println("Doing something");
    }
}
```

**Pros:** Single instance, global access, lazy initialization
**Cons:** Difficult to test, violates SRP, can be broken by reflection

---

### Factory Pattern

**Intent:** Create objects without specifying exact class.

**When to Use:**
- Class doesn't know which subclass to instantiate
- Want to localize object creation logic

**Diagram:**
```
┌─────────────────────┐
│  VehicleFactory     │
├─────────────────────┤
│ + getVehicle(type)  │────┐
└─────────────────────┘    │ creates
                           │
                           ↓
                    ┌──────────────┐
                    │  <<interface>>│
                    │   Vehicle    │
                    ├──────────────┤
                    │ + drive()    │
                    └──────────────┘
                           △
              ┌────────────┴────────────┐
              │                         │
        ┌──────────┐              ┌──────────┐
        │   Car    │              │   Bike   │
        ├──────────┤              ├──────────┤
        │+ drive() │              │+ drive() │
        └──────────┘              └──────────┘
```

**Code:**

```java
// Product interface
interface Vehicle {
    void drive();
}

// Concrete products
class Car implements Vehicle {
    @Override
    public void drive() {
        System.out.println("Driving a car");
    }
}

class Bike implements Vehicle {
    @Override
    public void drive() {
        System.out.println("Riding a bike");
    }
}

class Truck implements Vehicle {
    @Override
    public void drive() {
        System.out.println("Driving a truck");
    }
}

// Factory
class VehicleFactory {
    public static Vehicle getVehicle(String type) {
        if (type == null) {
            return null;
        }
        
        switch (type.toLowerCase()) {
            case "car":
                return new Car();
            case "bike":
                return new Bike();
            case "truck":
                return new Truck();
            default:
                throw new IllegalArgumentException("Unknown vehicle type: " + type);
        }
    }
}

// Usage
Vehicle vehicle = VehicleFactory.getVehicle("car");
vehicle.drive(); // Output: Driving a car
```

**Pros:** Loose coupling, single place for object creation
**Cons:** Can become complex with many products

---

### Abstract Factory Pattern

**Intent:** Create families of related objects without specifying concrete classes.

**When to Use:**
- System needs to be independent of how objects are created
- Family of related products

**Diagram:**
```
┌──────────────────────┐
│ <<interface>>        │
│  GUIFactory          │
├──────────────────────┤
│ + createButton()     │
│ + createCheckbox()   │
└──────────────────────┘
           △
    ┌──────┴──────┐
    │             │
┌─────────────┐ ┌─────────────┐
│WindowsFactory│ │  MacFactory │
├─────────────┤ ├─────────────┤
│+createButton│ │+createButton│
└─────────────┘ └─────────────┘
     │               │
     ↓               ↓
  Creates        Creates
WindowsButton   MacButton
```

**Code:**

```java
// Abstract Products
interface Button {
    void paint();
}

interface Checkbox {
    void paint();
}

// Concrete Products - Windows
class WindowsButton implements Button {
    @Override
    public void paint() {
        System.out.println("Rendering Windows button");
    }
}

class WindowsCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Rendering Windows checkbox");
    }
}

// Concrete Products - Mac
class MacButton implements Button {
    @Override
    public void paint() {
        System.out.println("Rendering Mac button");
    }
}

class MacCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Rendering Mac checkbox");
    }
}

// Abstract Factory
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Concrete Factories
class WindowsFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }
    
    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

class MacFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }
    
    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}

// Client
class Application {
    private Button button;
    private Checkbox checkbox;
    
    public Application(GUIFactory factory) {
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }
    
    public void render() {
        button.paint();
        checkbox.paint();
    }
}

// Usage
GUIFactory factory = new WindowsFactory();
Application app = new Application(factory);
app.render();
```

**Pros:** Ensures product compatibility, easy to exchange product families
**Cons:** Difficult to add new products

---

### Builder Pattern

**Intent:** Construct complex objects step by step.

**When to Use:**
- Object has many optional parameters
- Step-by-step construction needed
- Different representations of same construction

**Diagram:**
```
┌─────────────────────┐
│       Director      │
├─────────────────────┤
│ + construct()       │
└─────────────────────┘
           │ uses
           ↓
┌─────────────────────┐
│   <<interface>>     │
│     Builder         │
├─────────────────────┤
│ + setName()         │
│ + setAge()          │
│ + build(): Product  │
└─────────────────────┘
           △
           │ implements
┌─────────────────────┐
│  ConcreteBuilder    │
├─────────────────────┤
│ - product: Product  │
│ + setName()         │
│ + setAge()          │
│ + build()           │
└─────────────────────┘
```

**Code:**

```java
// Product
class User {
    private final String firstName;     // Required
    private final String lastName;      // Required
    private final int age;              // Optional
    private final String phone;         // Optional
    private final String address;       // Optional
    
    private User(UserBuilder builder) {
        this.firstName = builder.firstName;
        this.lastName = builder.lastName;
        this.age = builder.age;
        this.phone = builder.phone;
        this.address = builder.address;
    }
    
    @Override
    public String toString() {
        return "User: " + firstName + " " + lastName + 
               ", Age: " + age + ", Phone: " + phone + 
               ", Address: " + address;
    }
    
    // Builder Class
    public static class UserBuilder {
        private final String firstName;
        private final String lastName;
        private int age;
        private String phone;
        private String address;
        
        public UserBuilder(String firstName, String lastName) {
            this.firstName = firstName;
            this.lastName = lastName;
        }
        
        public UserBuilder age(int age) {
            this.age = age;
            return this;
        }
        
        public UserBuilder phone(String phone) {
            this.phone = phone;
            return this;
        }
        
        public UserBuilder address(String address) {
            this.address = address;
            return this;
        }
        
        public User build() {
            return new User(this);
        }
    }
}

// Usage
User user = new User.UserBuilder("John", "Doe")
                .age(30)
                .phone("1234567890")
                .address("123 Main St")
                .build();
                
System.out.println(user);

// Can skip optional parameters
User user2 = new User.UserBuilder("Jane", "Smith")
                .age(25)
                .build();
```

**Pros:** Flexible object construction, readable code, immutable objects
**Cons:** More code, must create builder class

---

### Prototype Pattern

**Intent:** Create new objects by copying existing objects.

**When to Use:**
- Object creation is costly
- Similar objects needed with slight variations

**Diagram:**
```
┌─────────────────────────┐
│  <<interface>>          │
│    Prototype            │
├─────────────────────────┤
│ + clone(): Prototype    │
└─────────────────────────┘
           △
           │ implements
┌─────────────────────────┐
│  ConcretePrototype      │
├─────────────────────────┤
│ - field1                │
│ - field2                │
├─────────────────────────┤
│ + clone(): Prototype    │
└─────────────────────────┘
```

**Code:**

```java
// Prototype interface
interface Shape extends Cloneable {
    Shape clone();
    void draw();
}

// Concrete Prototype
class Circle implements Shape {
    private int radius;
    private String color;
    
    public Circle(int radius, String color) {
        this.radius = radius;
        this.color = color;
    }
    
    @Override
    public Shape clone() {
        return new Circle(this.radius, this.color);
    }
    
    @Override
    public void draw() {
        System.out.println("Circle: radius=" + radius + ", color=" + color);
    }
    
    public void setRadius(int radius) {
        this.radius = radius;
    }
}

class Rectangle implements Shape {
    private int width;
    private int height;
    
    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public Shape clone() {
        return new Rectangle(this.width, this.height);
    }
    
    @Override
    public void draw() {
        System.out.println("Rectangle: " + width + "x" + height);
    }
}

// Usage
Shape circle1 = new Circle(10, "Red");
Shape circle2 = circle1.clone();  // Clone instead of new

circle1.draw();  // Circle: radius=10, color=Red
circle2.draw();  // Circle: radius=10, color=Red
```

**Pros:** Reduces object creation cost, runtime flexibility
**Cons:** Complex cloning for objects with circular references

---

## Structural Patterns

**Purpose:** Deal with object composition and relationships.

---

### Adapter Pattern

**Intent:** Convert interface of a class into another interface clients expect.

**When to Use:**
- Integrate incompatible interfaces
- Reuse existing class with incompatible interface

**Diagram:**
```
┌──────────────┐         ┌──────────────┐
│    Client    │────────→│    Target    │
└──────────────┘  uses   │ <<interface>>│
                         ├──────────────┤
                         │ + request()  │
                         └──────────────┘
                                △
                                │ implements
                         ┌──────────────┐
                         │   Adapter    │
                         ├──────────────┤
                         │ - adaptee    │
                         │ + request()  │
                         └──────────────┘
                                │ has
                                ↓
                         ┌──────────────┐
                         │   Adaptee    │
                         ├──────────────┤
                         │+ specificReq │
                         └──────────────┘
```

**Code:**

```java
// Target interface (what client expects)
interface MediaPlayer {
    void play(String audioType, String fileName);
}

// Adaptee (incompatible interface)
interface AdvancedMediaPlayer {
    void playVlc(String fileName);
    void playMp4(String fileName);
}

class VlcPlayer implements AdvancedMediaPlayer {
    @Override
    public void playVlc(String fileName) {
        System.out.println("Playing VLC file: " + fileName);
    }
    
    @Override
    public void playMp4(String fileName) {
        // Do nothing
    }
}

class Mp4Player implements AdvancedMediaPlayer {
    @Override
    public void playVlc(String fileName) {
        // Do nothing
    }
    
    @Override
    public void playMp4(String fileName) {
        System.out.println("Playing MP4 file: " + fileName);
    }
}

// Adapter
class MediaAdapter implements MediaPlayer {
    private AdvancedMediaPlayer advancedPlayer;
    
    public MediaAdapter(String audioType) {
        if (audioType.equalsIgnoreCase("vlc")) {
            advancedPlayer = new VlcPlayer();
        } else if (audioType.equalsIgnoreCase("mp4")) {
            advancedPlayer = new Mp4Player();
        }
    }
    
    @Override
    public void play(String audioType, String fileName) {
        if (audioType.equalsIgnoreCase("vlc")) {
            advancedPlayer.playVlc(fileName);
        } else if (audioType.equalsIgnoreCase("mp4")) {
            advancedPlayer.playMp4(fileName);
        }
    }
}

// Client
class AudioPlayer implements MediaPlayer {
    @Override
    public void play(String audioType, String fileName) {
        if (audioType.equalsIgnoreCase("mp3")) {
            System.out.println("Playing MP3 file: " + fileName);
        } else if (audioType.equalsIgnoreCase("vlc") || 
                   audioType.equalsIgnoreCase("mp4")) {
            MediaAdapter adapter = new MediaAdapter(audioType);
            adapter.play(audioType, fileName);
        } else {
            System.out.println("Invalid media type: " + audioType);
        }
    }
}

// Usage
MediaPlayer player = new AudioPlayer();
player.play("mp3", "song.mp3");
player.play("vlc", "movie.vlc");
player.play("mp4", "video.mp4");
```

**Pros:** Reuses existing code, single responsibility
**Cons:** Increases complexity

---

### Decorator Pattern

**Intent:** Add responsibilities to objects dynamically.

**When to Use:**
- Add functionality without altering structure
- Responsibilities can be withdrawn

**Diagram:**
```
┌──────────────────┐
│  <<interface>>   │
│    Component     │
├──────────────────┤
│ + operation()    │
└──────────────────┘
         △
    ┌────┴────┐
    │         │
┌───────┐ ┌──────────────┐
│Concrete│ │  Decorator   │
│Component│ │(abstract)    │
└───────┘ ├──────────────┤
          │- component   │
          │+ operation() │
          └──────────────┘
                 △
         ┌───────┴───────┐
    ┌────────┐      ┌────────┐
    │DecoratorA│    │DecoratorB│
    └────────┘      └────────┘
```

**Code:**

```java
// Component interface
interface Coffee {
    double getCost();
    String getDescription();
}

// Concrete Component
class SimpleCoffee implements Coffee {
    @Override
    public double getCost() {
        return 5.0;
    }
    
    @Override
    public String getDescription() {
        return "Simple Coffee";
    }
}

// Decorator base class
abstract class CoffeeDecorator implements Coffee {
    protected Coffee coffee;
    
    public CoffeeDecorator(Coffee coffee) {
        this.coffee = coffee;
    }
    
    @Override
    public double getCost() {
        return coffee.getCost();
    }
    
    @Override
    public String getDescription() {
        return coffee.getDescription();
    }
}

// Concrete Decorators
class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }
    
    @Override
    public double getCost() {
        return coffee.getCost() + 1.5;
    }
    
    @Override
    public String getDescription() {
        return coffee.getDescription() + ", Milk";
    }
}

class SugarDecorator extends CoffeeDecorator {
    public SugarDecorator(Coffee coffee) {
        super(coffee);
    }
    
    @Override
    public double getCost() {
        return coffee.getCost() + 0.5;
    }
    
    @Override
    public String getDescription() {
        return coffee.getDescription() + ", Sugar";
    }
}

class WhipDecorator extends CoffeeDecorator {
    public WhipDecorator(Coffee coffee) {
        super(coffee);
    }
    
    @Override
    public double getCost() {
        return coffee.getCost() + 2.0;
    }
    
    @Override
    public String getDescription() {
        return coffee.getDescription() + ", Whip";
    }
}

// Usage
Coffee coffee = new SimpleCoffee();
System.out.println(coffee.getDescription() + " $" + coffee.getCost());

coffee = new MilkDecorator(coffee);
System.out.println(coffee.getDescription() + " $" + coffee.getCost());

coffee = new SugarDecorator(coffee);
System.out.println(coffee.getDescription() + " $" + coffee.getCost());

coffee = new WhipDecorator(coffee);
System.out.println(coffee.getDescription() + " $" + coffee.getCost());

// Output:
// Simple Coffee $5.0
// Simple Coffee, Milk $6.5
// Simple Coffee, Milk, Sugar $7.0
// Simple Coffee, Milk, Sugar, Whip $9.0
```

**Pros:** Flexible alternative to subclassing, responsibilities can be added/removed at runtime
**Cons:** Many small objects, can be complex

---

### Facade Pattern

**Intent:** Provide unified interface to a set of interfaces in a subsystem.

**When to Use:**
- Simplify complex subsystems
- Layer subsystems
- Reduce dependencies

**Diagram:**
```
┌────────────┐
│   Client   │
└────────────┘
      │ uses
      ↓
┌────────────────────┐
│      Facade        │
├────────────────────┤
│ + operation()      │
└────────────────────┘
      │ coordinates
      ↓
┌─────────┬─────────┬─────────┐
│SubsystemA│SubsystemB│SubsystemC│
└─────────┴─────────┴─────────┘
```

**Code:**

```java
// Complex subsystems
class CPU {
    public void freeze() {
        System.out.println("CPU: Freezing...");
    }
    
    public void jump(long position) {
        System.out.println("CPU: Jumping to " + position);
    }
    
    public void execute() {
        System.out.println("CPU: Executing...");
    }
}

class Memory {
    public void load(long position, byte[] data) {
        System.out.println("Memory: Loading data at " + position);
    }
}

class HardDrive {
    public byte[] read(long lba, int size) {
        System.out.println("HardDrive: Reading " + size + " bytes from " + lba);
        return new byte[size];
    }
}

// Facade
class ComputerFacade {
    private CPU cpu;
    private Memory memory;
    private HardDrive hardDrive;
    
    public ComputerFacade() {
        this.cpu = new CPU();
        this.memory = new Memory();
        this.hardDrive = new HardDrive();
    }
    
    public void start() {
        System.out.println("Starting computer...");
        cpu.freeze();
        memory.load(0, hardDrive.read(0, 1024));
        cpu.jump(0);
        cpu.execute();
        System.out.println("Computer started successfully!");
    }
}

// Usage
ComputerFacade computer = new ComputerFacade();
computer.start();  // Simple interface to complex subsystem
```

**Pros:** Simplifies interface, decouples client from subsystem
**Cons:** Can become god object

---

### Proxy Pattern

**Intent:** Provide placeholder/surrogate for another object to control access.

**When to Use:**
- Lazy initialization (Virtual Proxy)
- Access control (Protection Proxy)
- Remote object (Remote Proxy)
- Logging/caching (Smart Proxy)

**Diagram:**
```
┌──────────────┐       ┌──────────────┐
│    Client    │──────→│ <<interface>>│
└──────────────┘ uses  │   Subject    │
                       ├──────────────┤
                       │ + request()  │
                       └──────────────┘
                              △
                     ┌────────┴────────┐
                     │                 │
              ┌──────────────┐  ┌──────────────┐
              │     Proxy    │  │  RealSubject │
              ├──────────────┤  ├──────────────┤
              │- realSubject │  │ + request()  │
              │+ request()   │  └──────────────┘
              └──────────────┘
```

**Code:**

```java
// Subject interface
interface Image {
    void display();
}

// Real Subject
class RealImage implements Image {
    private String fileName;
    
    public RealImage(String fileName) {
        this.fileName = fileName;
        loadFromDisk();
    }
    
    private void loadFromDisk() {
        System.out.println("Loading " + fileName + " from disk...");
        // Expensive operation
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
    
    @Override
    public void display() {
        System.out.println("Displaying " + fileName);
    }
}

// Proxy (Virtual Proxy - Lazy Loading)
class ProxyImage implements Image {
    private String fileName;
    private RealImage realImage;
    
    public ProxyImage(String fileName) {
        this.fileName = fileName;
    }
    
    @Override
    public void display() {
        if (realImage == null) {
            realImage = new RealImage(fileName);  // Lazy initialization
        }
        realImage.display();
    }
}

// Usage
Image image1 = new ProxyImage("photo1.jpg");
Image image2 = new ProxyImage("photo2.jpg");

// Image loaded only when displayed
image1.display();  // Loading... then Displaying
image1.display();  // Just Displaying (cached)

image2.display();  // Loading... then Displaying
```

**Protection Proxy Example:**

```java
interface Internet {
    void connectTo(String serverHost);
}

class RealInternet implements Internet {
    @Override
    public void connectTo(String serverHost) {
        System.out.println("Connecting to " + serverHost);
    }
}

class ProxyInternet implements Internet {
    private RealInternet internet = new RealInternet();
    private static List<String> bannedSites = Arrays.asList(
        "blocked.com", "spam.com"
    );
    
    @Override
    public void connectTo(String serverHost) {
        if (bannedSites.contains(serverHost)) {
            System.out.println("Access Denied: " + serverHost);
            return;
        }
        internet.connectTo(serverHost);
    }
}

// Usage
Internet internet = new ProxyInternet();
internet.connectTo("google.com");    // Connecting to google.com
internet.connectTo("blocked.com");   // Access Denied
```

**Pros:** Controls access, lazy initialization, logging
**Cons:** Additional layer, response delay

---

### Composite Pattern

**Intent:** Compose objects into tree structures to represent part-whole hierarchies.

**When to Use:**
- Represent object hierarchies
- Treat individual objects and compositions uniformly

**Diagram:**
```
┌─────────────────┐
│  <<interface>>  │
│   Component     │
├─────────────────┤
│ + operation()   │
└─────────────────┘
         △
    ┌────┴────┐
    │         │
┌───────┐ ┌──────────────┐
│ Leaf  │ │  Composite   │
├───────┤ ├──────────────┤
│operation│ │- children    │
└───────┘ │+ operation() │
          │+ add()       │
          │+ remove()    │
          └──────────────┘
```

**Code:**

```java
// Component
interface FileSystem {
    void ls();
    int getSize();
}

// Leaf
class File implements FileSystem {
    private String name;
    private int size;
    
    public File(String name, int size) {
        this.name = name;
        this.size = size;
    }
    
    @Override
    public void ls() {
        System.out.println("File: " + name + " (" + size + " KB)");
    }
    
    @Override
    public int getSize() {
        return size;
    }
}

// Composite
class Directory implements FileSystem {
    private String name;
    private List<FileSystem> components = new ArrayList<>();
    
    public Directory(String name) {
        this.name = name;
    }
    
    public void add(FileSystem component) {
        components.add(component);
    }
    
    public void remove(FileSystem component) {
        components.remove(component);
    }
    
    @Override
    public void ls() {
        System.out.println("Directory: " + name);
        for (FileSystem component : components) {
            component.ls();
        }
    }
    
    @Override
    public int getSize() {
        int total = 0;
        for (FileSystem component : components) {
            total += component.getSize();
        }
        return total;
    }
}

// Usage
Directory root = new Directory("root");
Directory home = new Directory("home");
Directory user = new Directory("user");

File file1 = new File("file1.txt", 100);
File file2 = new File("file2.txt", 200);
File file3 = new File("file3.txt", 150);

user.add(file1);
user.add(file2);
home.add(user);
home.add(file3);
root.add(home);

root.ls();
System.out.println("Total size: " + root.getSize() + " KB");
```

**Pros:** Simplifies client code, easy to add new components
**Cons:** Can make design overly general

---

### Bridge Pattern

**Intent:** Decouple abstraction from implementation so both can vary independently.

**When to Use:**
- Avoid permanent binding between abstraction and implementation
- Both abstraction and implementation should be extensible

**Diagram:**
```
┌─────────────────┐
│   Abstraction   │
├─────────────────┤
│- implementor    │◇───────→┌──────────────────┐
│+ operation()    │         │  <<interface>>   │
└─────────────────┘         │  Implementor     │
         △                  ├──────────────────┤
         │                  │ + operationImpl()│
┌─────────────────┐         └──────────────────┘
│RefinedAbstraction│                △
└─────────────────┘         ┌──────┴──────┐
                            │             │
                     ┌──────────┐  ┌──────────┐
                     │ConcreteA │  │ConcreteB │
                     └──────────┘  └──────────┘
```

**Code:**

```java
// Implementor interface
interface DrawAPI {
    void drawCircle(int radius, int x, int y);
}

// Concrete Implementors
class RedCircle implements DrawAPI {
    @Override
    public void drawCircle(int radius, int x, int y) {
        System.out.println("Drawing RED circle: radius=" + radius + 
                          ", x=" + x + ", y=" + y);
    }
}

class GreenCircle implements DrawAPI {
    @Override
    public void drawCircle(int radius, int x, int y) {
        System.out.println("Drawing GREEN circle: radius=" + radius + 
                          ", x=" + x + ", y=" + y);
    }
}

// Abstraction
abstract class Shape {
    protected DrawAPI drawAPI;
    
    protected Shape(DrawAPI drawAPI) {
        this.drawAPI = drawAPI;
    }
    
    public abstract void draw();
}

// Refined Abstraction
class Circle extends Shape {
    private int x, y, radius;
    
    public Circle(int x, int y, int radius, DrawAPI drawAPI) {
        super(drawAPI);
        this.x = x;
        this.y = y;
        this.radius = radius;
    }
    
    @Override
    public void draw() {
        drawAPI.drawCircle(radius, x, y);
    }
}

// Usage
Shape redCircle = new Circle(100, 100, 10, new RedCircle());
Shape greenCircle = new Circle(100, 100, 10, new GreenCircle());

redCircle.draw();    // Drawing RED circle
greenCircle.draw();  // Drawing GREEN circle
```

**Pros:** Decouples interface from implementation, improved extensibility
**Cons:** Increases complexity

---

### Flyweight Pattern

**Intent:** Share objects to support large numbers efficiently.

**When to Use:**
- Many similar objects needed
- Storage cost is high
- Most object state can be extrinsic

**Diagram:**
```
┌──────────────┐
│FlyweightFactory│
├──────────────┤
│- flyweights  │
│+ getFlyweight│────→Creates───→┌──────────────┐
└──────────────┘                │  Flyweight   │
                                │  (shared)    │
                                ├──────────────┤
                                │+ operation() │
                                └──────────────┘
```

**Code:**

```java
// Flyweight interface
interface Shape {
    void draw(int x, int y);  // x, y are extrinsic state
}

// Concrete Flyweight (intrinsic state: color)
class Circle implements Shape {
    private String color;  // Shared/intrinsic state
    
    public Circle(String color) {
        this.color = color;
        System.out.println("Creating circle of color: " + color);
    }
    
    @Override
    public void draw(int x, int y) {  // Extrinsic state
        System.out.println("Drawing " + color + " circle at (" + x + "," + y + ")");
    }
}

// Flyweight Factory
class ShapeFactory {
    private static final Map<String, Shape> circleMap = new HashMap<>();
    
    public static Shape getCircle(String color) {
        Circle circle = (Circle) circleMap.get(color);
        
        if (circle == null) {
            circle = new Circle(color);
            circleMap.put(color, circle);
        }
        return circle;
    }
    
    public static int getCircleCount() {
        return circleMap.size();
    }
}

// Usage
String[] colors = {"Red", "Green", "Blue", "Red", "Green"};

for (int i = 0; i < 10; i++) {
    String color = colors[(int) (Math.random() * colors.length)];
    Shape circle = ShapeFactory.getCircle(color);
    circle.draw((int) (Math.random() * 100), (int) (Math.random() * 100));
}

System.out.println("Total circles created: " + ShapeFactory.getCircleCount());
// Only 3 objects created, reused 7 times!
```

**Pros:** Reduces memory usage, performance improvement
**Cons:** Complexity in separating intrinsic/extrinsic state

---

## Behavioral Patterns

**Purpose:** Deal with object collaboration and responsibility distribution.

---

### Strategy Pattern

**Intent:** Define family of algorithms, encapsulate each one, make them interchangeable.

**When to Use:**
- Multiple algorithms for a task
- Avoid conditional statements
- Different variants of an algorithm

**Diagram:**
```
┌──────────────┐
│   Context    │
├──────────────┤
│- strategy    │◇────→┌──────────────────┐
│+ execute()   │      │  <<interface>>   │
└──────────────┘      │    Strategy      │
                      ├──────────────────┤
                      │ + execute()      │
                      └──────────────────┘
                               △
                    ┌──────────┴──────────┐
              ┌──────────┐          ┌──────────┐
              │StrategyA │          │StrategyB │
              └──────────┘          └──────────┘
```

**Code:**

```java
// Strategy interface
interface PaymentStrategy {
    void pay(int amount);
}

// Concrete Strategies
class CreditCardPayment implements PaymentStrategy {
    private String cardNumber;
    private String cvv;
    
    public CreditCardPayment(String cardNumber, String cvv) {
        this.cardNumber = cardNumber;
        this.cvv = cvv;
    }
    
    @Override
    public void pay(int amount) {
        System.out.println("Paid $" + amount + " using Credit Card: " + cardNumber);
    }
}

class PayPalPayment implements PaymentStrategy {
    private String email;
    
    public PayPalPayment(String email) {
        this.email = email;
    }
    
    @Override
    public void pay(int amount) {
        System.out.println("Paid $" + amount + " using PayPal: " + email);
    }
}

class BitcoinPayment implements PaymentStrategy {
    private String walletAddress;
    
    public BitcoinPayment(String walletAddress) {
        this.walletAddress = walletAddress;
    }
    
    @Override
    public void pay(int amount) {
        System.out.println("Paid $" + amount + " using Bitcoin: " + walletAddress);
    }
}

// Context
class ShoppingCart {
    private List<Integer> items = new ArrayList<>();
    private PaymentStrategy paymentStrategy;
    
    public void addItem(int price) {
        items.add(price);
    }
    
    public void setPaymentStrategy(PaymentStrategy strategy) {
        this.paymentStrategy = strategy;
    }
    
    public void checkout() {
        int total = items.stream().mapToInt(Integer::intValue).sum();
        paymentStrategy.pay(total);
    }
}

// Usage
ShoppingCart cart = new ShoppingCart();
cart.addItem(100);
cart.addItem(50);

cart.setPaymentStrategy(new CreditCardPayment("1234-5678", "123"));
cart.checkout();  // Paid using Credit Card

cart.setPaymentStrategy(new PayPalPayment("user@example.com"));
cart.checkout();  // Paid using PayPal
```

**Pros:** Eliminates conditional statements, easy to add new strategies
**Cons:** Clients must be aware of different strategies

---

### Observer Pattern

**Intent:** Define one-to-many dependency so when one object changes state, dependents are notified.

**When to Use:**
- Change in one object requires changing others
- Number of dependents is unknown
- Event handling systems

**Diagram:**
```
┌──────────────────┐
│  <<interface>>   │
│    Subject       │
├──────────────────┤
│ + attach()       │
│ + detach()       │
│ + notify()       │
└──────────────────┘
         △
         │
┌──────────────────┐         ┌──────────────────┐
│ ConcreteSubject  │────────→│  <<interface>>   │
├──────────────────┤ notifies│    Observer      │
│ - state          │         ├──────────────────┤
│ + getState()     │         │ + update()       │
│ + setState()     │         └──────────────────┘
└──────────────────┘                  △
                                      │
                           ┌──────────┴──────────┐
                      ┌─────────┐          ┌─────────┐
                      │ObserverA│          │ObserverB│
                      └─────────┘          └─────────┘
```

**Code:**

```java
import java.util.*;

// Observer interface
interface Observer {
    void update(String message);
}

// Subject interface
interface Subject {
    void attach(Observer observer);
    void detach(Observer observer);
    void notifyObservers();
}

// Concrete Subject
class NewsAgency implements Subject {
    private List<Observer> observers = new ArrayList<>();
    private String news;
    
    @Override
    public void attach(Observer observer) {
        observers.add(observer);
    }
    
    @Override
    public void detach(Observer observer) {
        observers.remove(observer);
    }
    
    @Override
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

// Concrete Observers
class NewsChannel implements Observer {
    private String name;
    private String news;
    
    public NewsChannel(String name) {
        this.name = name;
    }
    
    @Override
    public void update(String news) {
        this.news = news;
        System.out.println(name + " received news: " + news);
    }
}

class MobileApp implements Observer {
    private String appName;
    
    public MobileApp(String appName) {
        this.appName = appName;
    }
    
    @Override
    public void update(String news) {
        System.out.println(appName + " push notification: " + news);
    }
}

// Usage
NewsAgency agency = new NewsAgency();

Observer channel1 = new NewsChannel("CNN");
Observer channel2 = new NewsChannel("BBC");
Observer app = new MobileApp("NewsApp");

agency.attach(channel1);
agency.attach(channel2);
agency.attach(app);

agency.setNews("Breaking: New design pattern discovered!");
// All observers get notified

agency.detach(channel2);
agency.setNews("Update: Pattern is awesome!");
// Only channel1 and app get notified
```

**Pros:** Loose coupling, dynamic relationships
**Cons:** Unexpected updates, memory leaks if not detached

---

### Command Pattern

**Intent:** Encapsulate request as an object, allowing parameterization and queuing.

**When to Use:**
- Parameterize objects with operations
- Queue operations
- Support undo/redo
- Log changes

**Diagram:**
```
┌──────────┐         ┌────────────────┐
│ Invoker  │────────→│ <<interface>>  │
└──────────┘  uses   │    Command     │
                     ├────────────────┤
                     │ + execute()    │
                     │ + undo()       │
                     └────────────────┘
                             △
                             │
                     ┌───────────────┐
                     │ConcreteCommand│
                     ├───────────────┤
                     │ - receiver    │
                     │ + execute()   │
                     └───────────────┘
                             │
                             ↓
                     ┌───────────────┐
                     │   Receiver    │
                     ├───────────────┤
                     │ + action()    │
                     └───────────────┘
```

**Code:**

```java
// Command interface
interface Command {
    void execute();
    void undo();
}

// Receiver
class Light {
    private boolean isOn = false;
    
    public void turnOn() {
        isOn = true;
        System.out.println("Light is ON");
    }
    
    public void turnOff() {
        isOn = false;
        System.out.println("Light is OFF");
    }
}

// Concrete Commands
class LightOnCommand implements Command {
    private Light light;
    
    public LightOnCommand(Light light) {
        this.light = light;
    }
    
    @Override
    public void execute() {
        light.turnOn();
    }
    
    @Override
    public void undo() {
        light.turnOff();
    }
}

class LightOffCommand implements Command {
    private Light light;
    
    public LightOffCommand(Light light) {
        this.light = light;
    }
    
    @Override
    public void execute() {
        light.turnOff();
    }
    
    @Override
    public void undo() {
        light.turnOn();
    }
}

// Invoker
class RemoteControl {
    private Command command;
    private Stack<Command> history = new Stack<>();
    
    public void setCommand(Command command) {
        this.command = command;
    }
    
    public void pressButton() {
        command.execute();
        history.push(command);
    }
    
    public void pressUndo() {
        if (!history.isEmpty()) {
            Command lastCommand = history.pop();
            lastCommand.undo();
        }
    }
}

// Usage
Light light = new Light();
Command lightOn = new LightOnCommand(light);
Command lightOff = new LightOffCommand(light);

RemoteControl remote = new RemoteControl();

remote.setCommand(lightOn);
remote.pressButton();  // Light is ON

remote.setCommand(lightOff);
remote.pressButton();  // Light is OFF

remote.pressUndo();    // Light is ON (undo last command)
```

**Pros:** Decouples invoker from receiver, supports undo/redo, composable commands
**Cons:** Increases number of classes

---

### Template Method Pattern

**Intent:** Define skeleton of algorithm, let subclasses override specific steps.

**When to Use:**
- Implement invariant parts once
- Let subclasses implement variable behavior
- Control subclass extensions

**Diagram:**
```
┌──────────────────────┐
│  AbstractClass       │
├──────────────────────┤
│ + templateMethod()   │ ← Final method
│ # step1()            │ ← Abstract
│ # step2()            │ ← Abstract
│ + hookMethod()       │ ← Hook (optional)
└──────────────────────┘
           △
      ┌────┴────┐
      │         │
┌──────────┐ ┌──────────┐
│ConcreteA │ │ConcreteB │
├──────────┤ ├──────────┤
│+ step1() │ │+ step1() │
│+ step2() │ │+ step2() │
└──────────┘ └──────────┘
```

**Code:**

```java
// Abstract Class
abstract class DataProcessor {
    
    // Template method - defines the skeleton
    public final void process() {
        readData();
        processData();
        if (customerWantsValidation()) {  // Hook
            validateData();
        }
        writeData();
    }
    
    // Abstract methods - must be implemented by subclasses
    protected abstract void readData();
    protected abstract void processData();
    protected abstract void writeData();
    
    // Hook method - subclass can override if needed
    protected boolean customerWantsValidation() {
        return true;
    }
    
    // Common method
    protected void validateData() {
        System.out.println("Validating data...");
    }
}

// Concrete Class 1
class CSVDataProcessor extends DataProcessor {
    @Override
    protected void readData() {
        System.out.println("Reading data from CSV");
    }
    
    @Override
    protected void processData() {
        System.out.println("Processing CSV data");
    }
    
    @Override
    protected void writeData() {
        System.out.println("Writing data to CSV");
    }
}

// Concrete Class 2
class ExcelDataProcessor extends DataProcessor {
    @Override
    protected void readData() {
        System.out.println("Reading data from Excel");
    }
    
    @Override
    protected void processData() {
        System.out.println("Processing Excel data");
    }
    
    @Override
    protected void writeData() {
        System.out.println("Writing data to Excel");
    }
    
    @Override
    protected boolean customerWantsValidation() {
        return false;  // Skip validation for Excel
    }
}

// Usage
DataProcessor csvProcessor = new CSVDataProcessor();
csvProcessor.process();

System.out.println();

DataProcessor excelProcessor = new ExcelDataProcessor();
excelProcessor.process();
```

**Pros:** Code reuse, controls extension points
**Cons:** Difficult to maintain with many steps

---

### State Pattern

**Intent:** Allow object to alter behavior when internal state changes.

**When to Use:**
- Object behavior depends on state
- Operations have large conditional statements based on state

**Diagram:**
```
┌──────────────┐         ┌────────────────┐
│   Context    │◇───────→│ <<interface>>  │
├──────────────┤  has    │     State      │
│ - state      │         ├────────────────┤
│ + request()  │         │ + handle()     │
└──────────────┘         └────────────────┘
                                 △
                      ┌──────────┴──────────┐
                ┌──────────┐          ┌──────────┐
                │  StateA  │          │  StateB  │
                ├──────────┤          ├──────────┤
                │+ handle()│          │+ handle()│
                └──────────┘          └──────────┘
```

**Code:**

```java
// State interface
interface VendingMachineState {
    void insertCoin();
    void selectProduct();
    void dispense();
}

// Context
class VendingMachine {
    private VendingMachineState state;
    private VendingMachineState noCoinState;
    private VendingMachineState hasCoinState;
    private VendingMachineState dispensingState;
    
    public VendingMachine() {
        noCoinState = new NoCoinState(this);
        hasCoinState = new HasCoinState(this);
        dispensingState = new DispensingState(this);
        
        state = noCoinState;  // Initial state
    }
    
    public void setState(VendingMachineState state) {
        this.state = state;
    }
    
    public void insertCoin() {
        state.insertCoin();
    }
    
    public void selectProduct() {
        state.selectProduct();
    }
    
    public void dispense() {
        state.dispense();
    }
    
    // Getters for states
    public VendingMachineState getNoCoinState() { return noCoinState; }
    public VendingMachineState getHasCoinState() { return hasCoinState; }
    public VendingMachineState getDispensingState() { return dispensingState; }
}

// Concrete States
class NoCoinState implements VendingMachineState {
    private VendingMachine machine;
    
    public NoCoinState(VendingMachine machine) {
        this.machine = machine;
    }
    
    @Override
    public void insertCoin() {
        System.out.println("Coin inserted");
        machine.setState(machine.getHasCoinState());
    }
    
    @Override
    public void selectProduct() {
        System.out.println("Insert coin first");
    }
    
    @Override
    public void dispense() {
        System.out.println("Insert coin first");
    }
}

class HasCoinState implements VendingMachineState {
    private VendingMachine machine;
    
    public HasCoinState(VendingMachine machine) {
        this.machine = machine;
    }
    
    @Override
    public void insertCoin() {
        System.out.println("Coin already inserted");
    }
    
    @Override
    public void selectProduct() {
        System.out.println("Product selected");
        machine.setState(machine.getDispensingState());
    }
    
    @Override
    public void dispense() {
        System.out.println("Select product first");
    }
}

class DispensingState implements VendingMachineState {
    private VendingMachine machine;
    
    public DispensingState(VendingMachine machine) {
        this.machine = machine;
    }
    
    @Override
    public void insertCoin() {
        System.out.println("Wait, dispensing product");
    }
    
    @Override
    public void selectProduct() {
        System.out.println("Wait, dispensing product");
    }
    
    @Override
    public void dispense() {
        System.out.println("Product dispensed");
        machine.setState(machine.getNoCoinState());
    }
}

// Usage
VendingMachine machine = new VendingMachine();

machine.selectProduct();   // Insert coin first
machine.insertCoin();      // Coin inserted
machine.selectProduct();   // Product selected
machine.dispense();        // Product dispensed
```

**Pros:** Eliminates large conditionals, easy to add new states
**Cons:** Increases number of classes

---

### Chain of Responsibility Pattern

**Intent:** Pass request along chain of handlers until one handles it.

**When to Use:**
- More than one object can handle request
- Handler not known beforehand
- Handlers should be assigned dynamically

**Diagram:**
```
┌──────────┐         ┌────────────────┐
│  Client  │────────→│   Handler      │
└──────────┘ request │  (abstract)    │
                     ├────────────────┤
                     │ - next         │←─┐
                     │ + handle()     │  │
                     └────────────────┘  │
                             △           │
              ┌──────────────┴────┐      │
        ┌──────────┐         ┌──────────┐│
        │HandlerA  │         │HandlerB  ││
        ├──────────┤         ├──────────┤│
        │+ handle()│         │+ handle()│┘
        └──────────┘         └──────────┘
```

**Code:**

```java
// Handler interface
abstract class SupportHandler {
    protected SupportHandler nextHandler;
    
    public void setNext(SupportHandler handler) {
        this.nextHandler = handler;
    }
    
    public abstract void handleRequest(String issue, int priority);
}

// Concrete Handlers
class Level1Support extends SupportHandler {
    @Override
    public void handleRequest(String issue, int priority) {
        if (priority <= 1) {
            System.out.println("Level 1 Support: Handling - " + issue);
        } else if (nextHandler != null) {
            nextHandler.handleRequest(issue, priority);
        }
    }
}

class Level2Support extends SupportHandler {
    @Override
    public void handleRequest(String issue, int priority) {
        if (priority <= 2) {
            System.out.println("Level 2 Support: Handling - " + issue);
        } else if (nextHandler != null) {
            nextHandler.handleRequest(issue, priority);
        }
    }
}

class Level3Support extends SupportHandler {
    @Override
    public void handleRequest(String issue, int priority) {
        if (priority <= 3) {
            System.out.println("Level 3 Support: Handling - " + issue);
        } else {
            System.out.println("Issue escalated beyond support: " + issue);
        }
    }
}

// Usage
SupportHandler level1 = new Level1Support();
SupportHandler level2 = new Level2Support();
SupportHandler level3 = new Level3Support();

// Build chain
level1.setNext(level2);
level2.setNext(level3);

// Test
level1.handleRequest("Password reset", 1);     // Level 1 handles
level1.handleRequest("Software bug", 2);       // Level 2 handles
level1.handleRequest("Server crash", 3);       // Level 3 handles
level1.handleRequest("Critical security", 4);  // Escalated
```

**Pros:** Decouples sender and receiver, flexible assignment
**Cons:** No guarantee of handling, can be hard to debug

---

### Iterator Pattern

**Intent:** Access elements of aggregate object sequentially without exposing representation.

**When to Use:**
- Access collection without exposing internals
- Support multiple traversals
- Uniform interface for different collections

**Diagram:**
```
┌──────────────────┐
│  <<interface>>   │
│    Iterator      │
├──────────────────┤
│ + hasNext()      │
│ + next()         │
└──────────────────┘
         △
         │ implements
┌──────────────────┐         ┌──────────────────┐
│ConcreteIterator  │────────→│   Aggregate      │
├──────────────────┤ iterates│                  │
│ - currentIndex   │         │                  │
└──────────────────┘         └──────────────────┘
```

**Code:**

```java
// Iterator interface
interface Iterator<T> {
    boolean hasNext();
    T next();
}

// Aggregate interface
interface Collection<T> {
    Iterator<T> createIterator();
}

// Concrete Iterator
class BookIterator implements Iterator<String> {
    private String[] books;
    private int position = 0;
    
    public BookIterator(String[] books) {
        this.books = books;
    }
    
    @Override
    public boolean hasNext() {
        return position < books.length && books[position] != null;
    }
    
    @Override
    public String next() {
        if (hasNext()) {
            return books[position++];
        }
        return null;
    }
}

// Concrete Collection
class BookCollection implements Collection<String> {
    private String[] books;
    private int index = 0;
    
    public BookCollection(int size) {
        books = new String[size];
    }
    
    public void addBook(String book) {
        if (index < books.length) {
            books[index++] = book;
        }
    }
    
    @Override
    public Iterator<String> createIterator() {
        return new BookIterator(books);
    }
}

// Usage
BookCollection collection = new BookCollection(5);
collection.addBook("Design Patterns");
collection.addBook("Clean Code");
collection.addBook("Effective Java");

Iterator<String> iterator = collection.createIterator();

while (iterator.hasNext()) {
    String book = iterator.next();
    System.out.println("Book: " + book);
}
```

**Pros:** Single responsibility, simplifies collection interface
**Cons:** Overhead for simple collections

---

### Mediator Pattern

**Intent:** Define object that encapsulates how objects interact.

**When to Use:**
- Set of objects communicate in complex ways
- Reuse objects difficult due to dependencies
- Behavior distributed between classes

**Diagram:**
```
                  ┌──────────────┐
          ┌──────→│   Mediator   │←──────┐
          │       │ <<interface>>│       │
          │       └──────────────┘       │
          │              △                │
          │              │                │
          │      ┌───────────────┐        │
          │      │ConcreteMediator│       │
          │      └───────────────┘        │
          │                               │
    ┌──────────┐                    ┌──────────┐
    │ColleagueA│                    │ColleagueB│
    └──────────┘                    └──────────┘
```

**Code:**

```java
// Mediator interface
interface ChatMediator {
    void sendMessage(String message, User user);
    void addUser(User user);
}

// Concrete Mediator
class ChatRoom implements ChatMediator {
    private List<User> users = new ArrayList<>();
    
    @Override
    public void addUser(User user) {
        users.add(user);
    }
    
    @Override
    public void sendMessage(String message, User sender) {
        for (User user : users) {
            // Don't send to sender
            if (user != sender) {
                user.receive(message);
            }
        }
    }
}

// Colleague
abstract class User {
    protected ChatMediator mediator;
    protected String name;
    
    public User(ChatMediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }
    
    public abstract void send(String message);
    public abstract void receive(String message);
}

// Concrete Colleague
class ChatUser extends User {
    public ChatUser(ChatMediator mediator, String name) {
        super(mediator, name);
    }
    
    @Override
    public void send(String message) {
        System.out.println(name + " sending: " + message);
        mediator.sendMessage(message, this);
    }
    
    @Override
    public void receive(String message) {
        System.out.println(name + " received: " + message);
    }
}

// Usage
ChatMediator chatRoom = new ChatRoom();

User user1 = new ChatUser(chatRoom, "Alice");
User user2 = new ChatUser(chatRoom, "Bob");
User user3 = new ChatUser(chatRoom, "Charlie");

chatRoom.addUser(user1);
chatRoom.addUser(user2);
chatRoom.addUser(user3);

user1.send("Hello everyone!");
// Bob and Charlie receive the message
```

**Pros:** Decouples colleagues, centralizes control
**Cons:** Mediator can become complex

---

## Quick Reference Table

### Creational Patterns

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| **Singleton** | One instance | Logger, Config, DB Connection |
| **Factory** | Create objects | Don't know exact class type |
| **Abstract Factory** | Family of objects | Related product families |
| **Builder** | Complex construction | Many optional parameters |
| **Prototype** | Clone objects | Costly object creation |

### Structural Patterns

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| **Adapter** | Interface conversion | Incompatible interfaces |
| **Decorator** | Add responsibilities | Dynamic behavior addition |
| **Facade** | Unified interface | Simplify complex subsystem |
| **Proxy** | Surrogate/placeholder | Control access, lazy loading |
| **Composite** | Tree structure | Part-whole hierarchy |
| **Bridge** | Decouple abstraction | Independent variation |
| **Flyweight** | Share objects | Many similar objects |

### Behavioral Patterns

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| **Strategy** | Algorithm family | Multiple algorithms |
| **Observer** | One-to-many notify | Event handling |
| **Command** | Encapsulate request | Undo/redo, queue |
| **Template Method** | Algorithm skeleton | Invariant algorithm steps |
| **State** | State-based behavior | Behavior depends on state |
| **Chain of Responsibility** | Pass request | Multiple handlers |
| **Iterator** | Sequential access | Traverse collection |
| **Mediator** | Encapsulate interaction | Complex communications |

---

## Interview Tips

### Common Questions

**Q: Difference between Factory and Abstract Factory?**
- **Factory:** Creates one product
- **Abstract Factory:** Creates families of related products

**Q: Adapter vs Decorator vs Proxy?**
- **Adapter:** Changes interface
- **Decorator:** Adds functionality
- **Proxy:** Controls access

**Q: Strategy vs State?**
- **Strategy:** Client chooses algorithm
- **State:** Object changes behavior based on state

**Q: When to use Singleton?**
- Logger, Configuration, Thread Pool, Cache, Database Connection

### Pattern Selection Guide

1. **Object Creation?** → Creational Patterns
2. **Class Relationship?** → Structural Patterns
3. **Object Communication?** → Behavioral Patterns

### Red Flags

❌ **Anti-patterns to avoid:**
- God Object (knows/does too much)
- Spaghetti Code (no structure)
- Golden Hammer (use one pattern for everything)
- Premature Optimization

---

## Practice Checklist

✅ **Must Know (Top 10):**
- [ ] Singleton
- [ ] Factory
- [ ] Builder
- [ ] Adapter
- [ ] Decorator
- [ ] Facade
- [ ] Strategy
- [ ] Observer
- [ ] Command
- [ ] Template Method

✅ **Good to Know:**
- [ ] Abstract Factory
- [ ] Prototype
- [ ] Proxy
- [ ] Composite
- [ ] State
- [ ] Chain of Responsibility

✅ **Advanced:**
- [ ] Bridge
- [ ] Flyweight
- [ ] Iterator
- [ ] Mediator

**Remember:** Understand the problem before applying a pattern. Patterns are solutions to common problems, not goals in themselves!