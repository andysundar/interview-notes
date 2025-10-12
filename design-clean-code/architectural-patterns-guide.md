# Architectural & Concurrency Patterns - Interview Guide

## 📑 Table of Contents

### [🏛️ Architectural Patterns](#architectural-patterns)
- [MVC (Model-View-Controller)](#mvc-model-view-controller)
- [Repository Pattern](#repository-pattern)
- [DAO (Data Access Object)](#dao-data-access-object)
- [Dependency Injection (DI)](#dependency-injection-di)
- [Circuit Breaker Pattern](#circuit-breaker-pattern)

### [⚡ Concurrency Patterns](#concurrency-patterns)
- [Producer-Consumer Pattern](#producer-consumer-pattern)
- [Thread Pool Pattern](#thread-pool-pattern)
- [Read-Write Lock Pattern](#read-write-lock-pattern)

### [📊 Quick Reference](#quick-reference-table)

---

## Architectural Patterns

---

### MVC (Model-View-Controller)

**Intent:** Separate application into three interconnected components: Model (data), View (UI), Controller (logic).

**When to Use:**
- Web applications
- Desktop applications with GUI
- Applications needing separation of concerns

**Diagram:**
```
        ┌──────────────┐
        │   Controller │
        └──────────────┘
          ↓          ↑
     manipulates   updates
          ↓          ↑
    ┌──────────┐  ┌──────────┐
    │  Model   │  │   View   │
    └──────────┘  └──────────┘
          ↓          ↑
        updates    observes
          ↓          ↑
          └──────────┘
```

**Components:**
1. **Model:** Business logic and data
2. **View:** Presentation/UI
3. **Controller:** Handles user input, updates model

**Code Example:**

```java
// Model - Represents data and business logic
class User {
    private String name;
    private String email;
    
    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }
    
    // Getters and Setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    // Business logic
    public boolean isValidEmail() {
        return email != null && email.contains("@");
    }
}

// View - Displays data
class UserView {
    public void printUserDetails(String userName, String userEmail) {
        System.out.println("User Details:");
        System.out.println("Name: " + userName);
        System.out.println("Email: " + userEmail);
    }
    
    public void displayErrorMessage(String message) {
        System.out.println("Error: " + message);
    }
}

// Controller - Handles input and updates model/view
class UserController {
    private User model;
    private UserView view;
    
    public UserController(User model, UserView view) {
        this.model = model;
        this.view = view;
    }
    
    public void setUserName(String name) {
        model.setName(name);
    }
    
    public void setUserEmail(String email) {
        if (email.contains("@")) {
            model.setEmail(email);
        } else {
            view.displayErrorMessage("Invalid email format");
        }
    }
    
    public void updateView() {
        view.printUserDetails(model.getName(), model.getEmail());
    }
}

// Usage
public class MVCDemo {
    public static void main(String[] args) {
        // Create model
        User model = new User("John Doe", "john@example.com");
        
        // Create view
        UserView view = new UserView();
        
        // Create controller
        UserController controller = new UserController(model, view);
        
        // Display initial state
        controller.updateView();
        
        // Update model via controller
        controller.setUserName("Jane Doe");
        controller.setUserEmail("jane@example.com");
        
        // Display updated state
        controller.updateView();
    }
}
```

**Real-World Example - Web MVC:**

```java
// Spring MVC Controller Example
@Controller
@RequestMapping("/users")
class UserWebController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findById(id);
        model.addAttribute("user", user);
        return "userView";  // Returns view name
    }
    
    @PostMapping("/create")
    public String createUser(@ModelAttribute User user) {
        userService.save(user);
        return "redirect:/users";
    }
}
```

**Pros:**
- Clear separation of concerns
- Easy to maintain and test
- Multiple views for same model
- Parallel development

**Cons:**
- Can be overkill for simple applications
- Learning curve for beginners
- More files to manage

---

### Repository Pattern

**Intent:** Mediate between domain and data mapping layers using collection-like interface.

**When to Use:**
- Abstract data access logic
- Switch between data sources easily
- Centralize data access logic

**Diagram:**
```
┌─────────────────┐
│  Client/Service │
└─────────────────┘
         │ uses
         ↓
┌─────────────────────────┐
│  <<interface>>          │
│  Repository<T>          │
├─────────────────────────┤
│ + save(entity: T)       │
│ + findById(id): T       │
│ + findAll(): List<T>    │
│ + delete(entity: T)     │
└─────────────────────────┘
         △
         │ implements
┌─────────────────────────┐
│ ConcreteRepository      │
├─────────────────────────┤
│ - dataSource            │
│ + save(entity: T)       │
│ + findById(id): T       │
│ + findAll(): List<T>    │
│ + delete(entity: T)     │
└─────────────────────────┘
```

**Code Example:**

```java
// Entity
class Product {
    private Long id;
    private String name;
    private double price;
    
    public Product(Long id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }
    
    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }
}

// Repository Interface
interface Repository<T, ID> {
    T save(T entity);
    T findById(ID id);
    List<T> findAll();
    void delete(T entity);
    void deleteById(ID id);
}

// Product Repository Interface
interface ProductRepository extends Repository<Product, Long> {
    List<Product> findByPriceRange(double minPrice, double maxPrice);
    List<Product> findByName(String name);
}

// Concrete Implementation - In-Memory
class InMemoryProductRepository implements ProductRepository {
    private Map<Long, Product> database = new HashMap<>();
    private AtomicLong idGenerator = new AtomicLong(1);
    
    @Override
    public Product save(Product product) {
        if (product.getId() == null) {
            product.setId(idGenerator.getAndIncrement());
        }
        database.put(product.getId(), product);
        return product;
    }
    
    @Override
    public Product findById(Long id) {
        return database.get(id);
    }
    
    @Override
    public List<Product> findAll() {
        return new ArrayList<>(database.values());
    }
    
    @Override
    public void delete(Product product) {
        database.remove(product.getId());
    }
    
    @Override
    public void deleteById(Long id) {
        database.remove(id);
    }
    
    @Override
    public List<Product> findByPriceRange(double minPrice, double maxPrice) {
        return database.values().stream()
            .filter(p -> p.getPrice() >= minPrice && p.getPrice() <= maxPrice)
            .collect(Collectors.toList());
    }
    
    @Override
    public List<Product> findByName(String name) {
        return database.values().stream()
            .filter(p -> p.getName().equalsIgnoreCase(name))
            .collect(Collectors.toList());
    }
}

// Alternative Implementation - Database
class DatabaseProductRepository implements ProductRepository {
    private Connection connection;
    
    public DatabaseProductRepository(Connection connection) {
        this.connection = connection;
    }
    
    @Override
    public Product save(Product product) {
        String sql = "INSERT INTO products (name, price) VALUES (?, ?)";
        try (PreparedStatement stmt = connection.prepareStatement(sql, 
                Statement.RETURN_GENERATED_KEYS)) {
            stmt.setString(1, product.getName());
            stmt.setDouble(2, product.getPrice());
            stmt.executeUpdate();
            
            ResultSet rs = stmt.getGeneratedKeys();
            if (rs.next()) {
                product.setId(rs.getLong(1));
            }
            return product;
        } catch (SQLException e) {
            throw new RuntimeException("Error saving product", e);
        }
    }
    
    @Override
    public Product findById(Long id) {
        String sql = "SELECT * FROM products WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setLong(1, id);
            ResultSet rs = stmt.executeQuery();
            
            if (rs.next()) {
                return new Product(
                    rs.getLong("id"),
                    rs.getString("name"),
                    rs.getDouble("price")
                );
            }
            return null;
        } catch (SQLException e) {
            throw new RuntimeException("Error finding product", e);
        }
    }
    
    @Override
    public List<Product> findAll() {
        List<Product> products = new ArrayList<>();
        String sql = "SELECT * FROM products";
        
        try (Statement stmt = connection.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            
            while (rs.next()) {
                products.add(new Product(
                    rs.getLong("id"),
                    rs.getString("name"),
                    rs.getDouble("price")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error fetching products", e);
        }
        return products;
    }
    
    @Override
    public void delete(Product product) {
        deleteById(product.getId());
    }
    
    @Override
    public void deleteById(Long id) {
        String sql = "DELETE FROM products WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setLong(1, id);
            stmt.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException("Error deleting product", e);
        }
    }
    
    @Override
    public List<Product> findByPriceRange(double minPrice, double maxPrice) {
        List<Product> products = new ArrayList<>();
        String sql = "SELECT * FROM products WHERE price BETWEEN ? AND ?";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setDouble(1, minPrice);
            stmt.setDouble(2, maxPrice);
            ResultSet rs = stmt.executeQuery();
            
            while (rs.next()) {
                products.add(new Product(
                    rs.getLong("id"),
                    rs.getString("name"),
                    rs.getDouble("price")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error finding products by price", e);
        }
        return products;
    }
    
    @Override
    public List<Product> findByName(String name) {
        List<Product> products = new ArrayList<>();
        String sql = "SELECT * FROM products WHERE name = ?";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setString(1, name);
            ResultSet rs = stmt.executeQuery();
            
            while (rs.next()) {
                products.add(new Product(
                    rs.getLong("id"),
                    rs.getString("name"),
                    rs.getDouble("price")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error finding products by name", e);
        }
        return products;
    }
}

// Service Layer using Repository
class ProductService {
    private ProductRepository repository;
    
    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }
    
    public Product createProduct(String name, double price) {
        Product product = new Product(null, name, price);
        return repository.save(product);
    }
    
    public List<Product> getAffordableProducts(double maxPrice) {
        return repository.findByPriceRange(0, maxPrice);
    }
    
    public void deleteProduct(Long id) {
        repository.deleteById(id);
    }
}

// Usage
public class RepositoryDemo {
    public static void main(String[] args) {
        // Using in-memory repository
        ProductRepository inMemoryRepo = new InMemoryProductRepository();
        ProductService service = new ProductService(inMemoryRepo);
        
        // Create products
        service.createProduct("Laptop", 999.99);
        service.createProduct("Mouse", 29.99);
        service.createProduct("Keyboard", 79.99);
        
        // Find affordable products
        List<Product> affordable = service.getAffordableProducts(100);
        affordable.forEach(p -> 
            System.out.println(p.getName() + ": $" + p.getPrice()));
        
        // Can easily switch to database repository
        // ProductRepository dbRepo = new DatabaseProductRepository(connection);
        // ProductService dbService = new ProductService(dbRepo);
    }
}
```

**Pros:**
- Centralized data access logic
- Easy to switch data sources
- Testable with mock repositories
- Reduces code duplication

**Cons:**
- Additional abstraction layer
- Can be overkill for simple CRUD

---

### DAO (Data Access Object)

**Intent:** Abstract and encapsulate all access to data source.

**When to Use:**
- Separate persistence logic from business logic
- Support multiple data sources
- Hide database implementation details

**Diagram:**
```
┌─────────────────┐
│ Business Object │
└─────────────────┘
         │ uses
         ↓
┌─────────────────────┐
│  <<interface>>      │
│  DAO                │
├─────────────────────┤
│ + create()          │
│ + read()            │
│ + update()          │
│ + delete()          │
└─────────────────────┘
         △
         │ implements
┌─────────────────────┐         ┌─────────────┐
│  ConcreteDAO        │────────→│ Data Source │
├─────────────────────┤         │ (Database)  │
│ + create()          │         └─────────────┘
│ + read()            │
│ + update()          │
│ + delete()          │
└─────────────────────┘
         │
         ↓
   ┌─────────────┐
   │Transfer Obj │
   │   (DTO)     │
   └─────────────┘
```

**Code Example:**

```java
// Transfer Object (DTO/Model)
class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;
    
    public Employee(int id, String name, String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getDepartment() { return department; }
    public void setDepartment(String department) { this.department = department; }
    public double getSalary() { return salary; }
    public void setSalary(double salary) { this.salary = salary; }
    
    @Override
    public String toString() {
        return "Employee{id=" + id + ", name='" + name + "', " +
               "department='" + department + "', salary=" + salary + "}";
    }
}

// DAO Interface
interface EmployeeDAO {
    void create(Employee employee);
    Employee read(int id);
    void update(Employee employee);
    void delete(int id);
    List<Employee> getAll();
    List<Employee> getByDepartment(String department);
}

// Concrete DAO Implementation
class EmployeeDAOImpl implements EmployeeDAO {
    private Connection connection;
    
    public EmployeeDAOImpl(Connection connection) {
        this.connection = connection;
    }
    
    @Override
    public void create(Employee employee) {
        String sql = "INSERT INTO employees (id, name, department, salary) " +
                    "VALUES (?, ?, ?, ?)";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setInt(1, employee.getId());
            stmt.setString(2, employee.getName());
            stmt.setString(3, employee.getDepartment());
            stmt.setDouble(4, employee.getSalary());
            stmt.executeUpdate();
            System.out.println("Employee created: " + employee);
        } catch (SQLException e) {
            throw new RuntimeException("Error creating employee", e);
        }
    }
    
    @Override
    public Employee read(int id) {
        String sql = "SELECT * FROM employees WHERE id = ?";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setInt(1, id);
            ResultSet rs = stmt.executeQuery();
            
            if (rs.next()) {
                return new Employee(
                    rs.getInt("id"),
                    rs.getString("name"),
                    rs.getString("department"),
                    rs.getDouble("salary")
                );
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error reading employee", e);
        }
        return null;
    }
    
    @Override
    public void update(Employee employee) {
        String sql = "UPDATE employees SET name = ?, department = ?, " +
                    "salary = ? WHERE id = ?";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setString(1, employee.getName());
            stmt.setString(2, employee.getDepartment());
            stmt.setDouble(3, employee.getSalary());
            stmt.setInt(4, employee.getId());
            stmt.executeUpdate();
            System.out.println("Employee updated: " + employee);
        } catch (SQLException e) {
            throw new RuntimeException("Error updating employee", e);
        }
    }
    
    @Override
    public void delete(int id) {
        String sql = "DELETE FROM employees WHERE id = ?";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setInt(1, id);
            stmt.executeUpdate();
            System.out.println("Employee deleted with ID: " + id);
        } catch (SQLException e) {
            throw new RuntimeException("Error deleting employee", e);
        }
    }
    
    @Override
    public List<Employee> getAll() {
        List<Employee> employees = new ArrayList<>();
        String sql = "SELECT * FROM employees";
        
        try (Statement stmt = connection.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            
            while (rs.next()) {
                employees.add(new Employee(
                    rs.getInt("id"),
                    rs.getString("name"),
                    rs.getString("department"),
                    rs.getDouble("salary")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error fetching all employees", e);
        }
        return employees;
    }
    
    @Override
    public List<Employee> getByDepartment(String department) {
        List<Employee> employees = new ArrayList<>();
        String sql = "SELECT * FROM employees WHERE department = ?";
        
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setString(1, department);
            ResultSet rs = stmt.executeQuery();
            
            while (rs.next()) {
                employees.add(new Employee(
                    rs.getInt("id"),
                    rs.getString("name"),
                    rs.getString("department"),
                    rs.getDouble("salary")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error fetching employees by department", e);
        }
        return employees;
    }
}

// In-Memory DAO Implementation (for testing)
class InMemoryEmployeeDAO implements EmployeeDAO {
    private Map<Integer, Employee> database = new HashMap<>();
    
    @Override
    public void create(Employee employee) {
        database.put(employee.getId(), employee);
    }
    
    @Override
    public Employee read(int id) {
        return database.get(id);
    }
    
    @Override
    public void update(Employee employee) {
        database.put(employee.getId(), employee);
    }
    
    @Override
    public void delete(int id) {
        database.remove(id);
    }
    
    @Override
    public List<Employee> getAll() {
        return new ArrayList<>(database.values());
    }
    
    @Override
    public List<Employee> getByDepartment(String department) {
        return database.values().stream()
            .filter(e -> e.getDepartment().equals(department))
            .collect(Collectors.toList());
    }
}

// Business Logic
class EmployeeService {
    private EmployeeDAO employeeDAO;
    
    public EmployeeService(EmployeeDAO employeeDAO) {
        this.employeeDAO = employeeDAO;
    }
    
    public void hireEmployee(int id, String name, String dept, double salary) {
        Employee emp = new Employee(id, name, dept, salary);
        employeeDAO.create(emp);
    }
    
    public void giveRaise(int id, double percentage) {
        Employee emp = employeeDAO.read(id);
        if (emp != null) {
            double newSalary = emp.getSalary() * (1 + percentage / 100);
            emp.setSalary(newSalary);
            employeeDAO.update(emp);
        }
    }
    
    public List<Employee> getDepartmentEmployees(String department) {
        return employeeDAO.getByDepartment(department);
    }
}

// Usage
public class DAODemo {
    public static void main(String[] args) {
        // Using in-memory DAO (for demo)
        EmployeeDAO dao = new InMemoryEmployeeDAO();
        EmployeeService service = new EmployeeService(dao);
        
        // Hire employees
        service.hireEmployee(1, "John Doe", "IT", 75000);
        service.hireEmployee(2, "Jane Smith", "IT", 80000);
        service.hireEmployee(3, "Bob Wilson", "HR", 65000);
        
        // Give raise
        service.giveRaise(1, 10);
        
        // Get IT department employees
        List<Employee> itEmployees = service.getDepartmentEmployees("IT");
        itEmployees.forEach(System.out::println);
    }
}
```

**DAO vs Repository:**

| Aspect | DAO | Repository |
|--------|-----|------------|
| **Focus** | Data access operations | Domain objects collection |
| **Abstraction** | Table-centric | Domain-centric |
| **Methods** | CRUD operations | Domain-specific queries |
| **Granularity** | One DAO per table | One repo per aggregate |

**Pros:**
- Separates data access from business logic
- Easy to switch data sources
- Promotes loose coupling
- Easier to test

**Cons:**
- Additional layer of abstraction
- More classes to maintain

---

### Dependency Injection (DI)

**Intent:** Remove hard-coded dependencies and make application loosely coupled and testable.

**When to Use:**
- Achieve loose coupling
- Improve testability
- Manage object lifecycle
- Support different implementations

**Diagram:**
```
┌──────────────────┐
│     Client       │
└──────────────────┘
         │ depends on
         ↓
┌──────────────────┐
│  <<interface>>   │
│    Service       │
└──────────────────┘
         △
         │ implements
┌──────────────────┐
│ ServiceImpl      │
└──────────────────┘
         ↑
         │ injected by
┌──────────────────┐
│    Injector      │
│  (Framework)     │
└──────────────────┘
```

**Types of DI:**

1. **Constructor Injection** (Recommended)
2. **Setter Injection**
3. **Field Injection**

**Code Example:**

```java
// Service Interface
interface MessageService {
    void sendMessage(String message, String recipient);
}

// Concrete Implementations
class EmailService implements MessageService {
    @Override
    public void sendMessage(String message, String recipient) {
        System.out.println("Email sent to " + recipient + ": " + message);
    }
}

class SMSService implements MessageService {
    @Override
    public void sendMessage(String message, String recipient) {
        System.out.println("SMS sent to " + recipient + ": " + message);
    }
}

class PushNotificationService implements MessageService {
    @Override
    public void sendMessage(String message, String recipient) {
        System.out.println("Push notification to " + recipient + ": " + message);
    }
}

// 1. Constructor Injection (Best Practice)
class NotificationManager {
    private final MessageService messageService;
    
    // Dependency injected via constructor
    public NotificationManager(MessageService messageService) {
        this.messageService = messageService;
    }
    
    public void notify(String message, String recipient) {
        messageService.sendMessage(message, recipient);
    }
}

// 2. Setter Injection
class UserNotifier {
    private MessageService messageService;
    
    // Dependency injected via setter
    public void setMessageService(MessageService messageService) {
        this.messageService = messageService;
    }
    
    public void notifyUser(String userId, String message) {
        if (messageService != null) {
            messageService.sendMessage(message, userId);
        } else {
            throw new IllegalStateException("MessageService not injected");
        }
    }
}

// 3. Field Injection (Not recommended - hard to test)
class AlertService {
    // Dependency injected directly to field (using framework like Spring)
    // @Autowired
    private MessageService messageService;
    
    public void sendAlert(String alert) {
        messageService.sendMessage(alert, "admin");
    }
}

// Manual Dependency Injection (without framework)
public class DIDemo {
    public static void main(String[] args) {
        // Create dependencies
        MessageService emailService = new EmailService();
        MessageService smsService = new SMSService();
        
        // Inject via constructor
        NotificationManager emailNotifier = new NotificationManager(emailService);
        emailNotifier.notify("Hello via Email", "john@example.com");
        
        NotificationManager smsNotifier = new NotificationManager(smsService);
        smsNotifier.notify("Hello via SMS", "+1234567890");
        
        // Inject via setter
        UserNotifier userNotifier = new UserNotifier();
        userNotifier.setMessageService(emailService);
        userNotifier.notifyUser("user123", "Welcome!");
        
        // Change implementation at runtime
        userNotifier.setMessageService(smsService);
        userNotifier.notifyUser("user123", "Your order is ready");
    }
}
```

**Spring Framework DI Example:**

```java
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Bean;

// Service implementations
@Component
class SpringEmailService implements MessageService {
    @Override
    public void sendMessage(String message, String recipient) {
        System.out.println("Spring Email: " + message + " to " + recipient);
    }
}

// Service using Constructor Injection (Recommended)
@Service
class OrderService {
    private final MessageService messageService;
    
    @Autowired  // Optional in Spring 4.3+
    public OrderService(MessageService messageService) {
        this.messageService = messageService;
    }
    
    public void placeOrder(String orderId) {
        // Business logic
        messageService.sendMessage("Order " + orderId + " placed", "customer");
    }
}

// Configuration class
@Configuration
class AppConfig {
    
    @Bean
    public MessageService messageService() {
        return new EmailService();  // Can switch to SMSService easily
    }
    
    @Bean
    public NotificationManager notificationManager(MessageService messageService) {
        return new NotificationManager(messageService);
    }
}

// Usage with Spring
/*
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Application.class, args);
        
        OrderService orderService = context.getBean(OrderService.class);
        orderService.placeOrder("ORD-12345");
    }
}
*/
```

**DI Container (Simple Implementation):**

```java
// Simple DI Container
class DIContainer {
    private Map<Class<?>, Object> services = new HashMap<>();
    
    public <T> void register(Class<T> serviceClass, T implementation) {
        services.put(serviceClass, implementation);
    }
    
    public <T> T resolve(Class<T> serviceClass) {
        return (T) services.get(serviceClass);
    }
}

// Usage
public class DIContainerDemo {
    public static void main(String[] args) {
        DIContainer container = new DIContainer();
        
        // Register services
        container.register(MessageService.class, new EmailService());
        
        // Resolve and use
        MessageService service = container.resolve(MessageService.class);
        NotificationManager manager = new NotificationManager(service);
        manager.notify("DI Container works!", "admin");
    }
}
```

**Pros:**
- Loose coupling
- Easy to test (mock dependencies)
- Flexible - change implementations easily
- Promotes Single Responsibility Principle

**Cons:**
- Learning curve
- Can be complex for simple applications
- Runtime errors if misconfigured

---

### Circuit Breaker Pattern

**Intent:** Prevent cascading failures in distributed systems by wrapping service calls and monitoring failures.

**When to Use:**
- Microservices architecture
- External service calls
- Prevent cascading failures
- Provide fallback mechanisms

**Diagram:**
```
                CLOSED
                  │
                  │ threshold
                  │ exceeded
                  ↓
                OPEN ←──────┐
                  │         │
                  │ timeout │ failures
                  │ elapsed │ continue
                  ↓         │
              HALF-OPEN ────┘
                  │
                  │ success
                  ↓
                CLOSED
```

**States:**
1. **CLOSED:** Normal operation, requests pass through
2. **OPEN:** Threshold exceeded, requests fail immediately
3. **HALF-OPEN:** Testing if service recovered

**Code Example:**

```java
import java.time.Duration;
import java.time.Instant;
import java.util.concurrent.atomic.AtomicInteger;

// Circuit Breaker States
enum CircuitBreakerState {
    CLOSED,      // Normal operation
    OPEN,        // Failures exceeded, blocking calls
    HALF_OPEN    // Testing if service recovered
}

// Circuit Breaker Implementation
class CircuitBreaker {
    private CircuitBreakerState state = CircuitBreakerState.CLOSED;
    private AtomicInteger failureCount = new AtomicInteger(0);
    private AtomicInteger successCount = new AtomicInteger(0);
    private Instant lastFailureTime;
    
    private final int failureThreshold;
    private final int successThreshold;
    private final Duration timeout;
    
    public CircuitBreaker(int failureThreshold, int successThreshold, 
                         Duration timeout) {
        this.failureThreshold = failureThreshold;
        this.successThreshold = successThreshold;
        this.timeout = timeout;
    }
    
    public <T> T execute(Supplier<T> operation, Supplier<T> fallback) {
        if (state == CircuitBreakerState.OPEN) {
            if (hasTimeoutExpired()) {
                state = CircuitBreakerState.HALF_OPEN;
                successCount.set(0);
                System.out.println("Circuit Breaker: OPEN -> HALF_OPEN");
            } else {
                System.out.println("Circuit Breaker: OPEN - Using fallback");
                return fallback.get();
            }
        }
        
        try {
            T result = operation.get();
            onSuccess();
            return result;
        } catch (Exception e) {
            onFailure();
            System.out.println("Circuit Breaker: Operation failed - " + e.getMessage());
            return fallback.get();
        }
    }
    
    private void onSuccess() {
        failureCount.set(0);
        
        if (state == CircuitBreakerState.HALF_OPEN) {
            successCount.incrementAndGet();
            
            if (successCount.get() >= successThreshold) {
                state = CircuitBreakerState.CLOSED;
                System.out.println("Circuit Breaker: HALF_OPEN -> CLOSED");
            }
        }
    }
    
    private void onFailure() {
        lastFailureTime = Instant.now();
        failureCount.incrementAndGet();
        
        if (state == CircuitBreakerState.HALF_OPEN) {
            state = CircuitBreakerState.OPEN;
            System.out.println("Circuit Breaker: HALF_OPEN -> OPEN");
        } else if (failureCount.get() >= failureThreshold) {
            state = CircuitBreakerState.OPEN;
            System.out.println("Circuit Breaker: CLOSED -> OPEN (threshold: " + 
                             failureThreshold + ")");
        }
    }
    
    private boolean hasTimeoutExpired() {
        return Duration.between(lastFailureTime, Instant.now())
                      .compareTo(timeout) >= 0;
    }
    
    public CircuitBreakerState getState() {
        return state;
    }
}

// External Service (simulated)
class PaymentService {
    private boolean isDown = false;
    
    public void setDown(boolean down) {
        this.isDown = down;
    }
    
    public String processPayment(double amount) {
        if (isDown) {
            throw new RuntimeException("Payment service unavailable");
        }
        return "Payment of $" + amount + " processed successfully";
    }
}

// Client using Circuit Breaker
class OrderProcessor {
    private PaymentService paymentService;
    private CircuitBreaker circuitBreaker;
    
    public OrderProcessor(PaymentService paymentService) {
        this.paymentService = paymentService;
        this.circuitBreaker = new CircuitBreaker(
            3,                          // failure threshold
            2,                          // success threshold
            Duration.ofSeconds(5)       // timeout
        );
    }
    
    public String processOrder(String orderId, double amount) {
        System.out.println("\nProcessing order: " + orderId);
        
        String result = circuitBreaker.execute(
            // Primary operation
            () -> paymentService.processPayment(amount),
            
            // Fallback operation
            () -> {
                System.out.println("Using fallback: Order queued for later processing");
                return "Order " + orderId + " queued - payment will be processed later";
            }
        );
        
        return result;
    }
}

// Demo
public class CircuitBreakerDemo {
    public static void main(String[] args) throws InterruptedException {
        PaymentService paymentService = new PaymentService();
        OrderProcessor processor = new OrderProcessor(paymentService);
        
        // Scenario 1: Normal operation
        System.out.println("=== Normal Operation ===");
        System.out.println(processor.processOrder("ORD-001", 100.0));
        System.out.println(processor.processOrder("ORD-002", 150.0));
        
        // Scenario 2: Service goes down - circuit opens
        System.out.println("\n=== Service Goes Down ===");
        paymentService.setDown(true);
        
        System.out.println(processor.processOrder("ORD-003", 200.0));  // Failure 1
        System.out.println(processor.processOrder("ORD-004", 250.0));  // Failure 2
        System.out.println(processor.processOrder("ORD-005", 300.0));  // Failure 3 - Opens circuit
        
        // Scenario 3: Circuit is open - immediate fallback
        System.out.println("\n=== Circuit Open - Using Fallback ===");
        System.out.println(processor.processOrder("ORD-006", 350.0));
        System.out.println(processor.processOrder("ORD-007", 400.0));
        
        // Scenario 4: Wait for timeout and service recovery
        System.out.println("\n=== Waiting for timeout (5 seconds)... ===");
        Thread.sleep(5000);
        
        // Scenario 5: Service recovers - circuit closes
        System.out.println("\n=== Service Recovers ===");
        paymentService.setDown(false);
        
        System.out.println(processor.processOrder("ORD-008", 450.0));  // Success 1 (Half-open)
        System.out.println(processor.processOrder("ORD-009", 500.0));  // Success 2 - Closes circuit
        System.out.println(processor.processOrder("ORD-010", 550.0));  // Normal operation
    }
}
```

**Using Resilience4j Library:**

```java
import io.github.resilience4j.circuitbreaker.CircuitBreaker;
import io.github.resilience4j.circuitbreaker.CircuitBreakerConfig;
import io.github.resilience4j.circuitbreaker.CircuitBreakerRegistry;

import java.time.Duration;
import java.util.function.Supplier;

class Resilience4jExample {
    public static void main(String[] args) {
        // Create circuit breaker configuration
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)                    // 50% failure rate
            .waitDurationInOpenState(Duration.ofSeconds(5))
            .slidingWindowSize(10)
            .build();
        
        // Create circuit breaker
        CircuitBreakerRegistry registry = CircuitBreakerRegistry.of(config);
        CircuitBreaker circuitBreaker = registry.circuitBreaker("paymentService");
        
        // Wrap operation
        Supplier<String> decoratedSupplier = CircuitBreaker
            .decorateSupplier(circuitBreaker, () -> {
                // Your service call
                return "Payment processed";
            });
        
        // Execute
        String result = decoratedSupplier.get();
        System.out.println(result);
    }
}
```

**Pros:**
- Prevents cascading failures
- Fast failure detection
- Automatic recovery
- System resilience

**Cons:**
- Added complexity
- False positives possible
- Monitoring required

---

## Concurrency Patterns

---

### Producer-Consumer Pattern

**Intent:** Decouple production and consumption of data using a shared buffer.

**When to Use:**
- Different rates of production and consumption
- Asynchronous processing
- Load balancing
- Event-driven systems

**Diagram:**
```
┌──────────┐         ┌─────────────┐         ┌──────────┐
│ Producer │────────→│Shared Buffer│────────→│ Consumer │
│          │  put()  │   (Queue)   │ take()  │          │
└──────────┘         └─────────────┘         └──────────┘
     │                     │                       │
     │                     │                       │
   Multiple            Thread-Safe              Multiple
  Producers               Queue                 Consumers
```

**Code Example:**

```java
import java.util.concurrent.*;

// Shared data
class Message {
    private final String content;
    private final int id;
    
    public Message(int id, String content) {
        this.id = id;
        this.content = content;
    }
    
    public int getId() { return id; }
    public String getContent() { return content; }
    
    @Override
    public String toString() {
        return "Message{id=" + id + ", content='" + content + "'}";
    }
}

// Producer
class Producer implements Runnable {
    private final BlockingQueue<Message> queue;
    private final String name;
    private final int messageCount;
    
    public Producer(BlockingQueue<Message> queue, String name, int messageCount) {
        this.queue = queue;
        this.name = name;
        this.messageCount = messageCount;
    }
    
    @Override
    public void run() {
        try {
            for (int i = 0; i < messageCount; i++) {
                Message message = new Message(i, name + "-Message-" + i);
                queue.put(message);  // Blocks if queue is full
                System.out.println(name + " produced: " + message);
                Thread.sleep(100);  // Simulate production time
            }
            System.out.println(name + " finished producing");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

// Consumer
class Consumer implements Runnable {
    private final BlockingQueue<Message> queue;
    private final String name;
    
    public Consumer(BlockingQueue<Message> queue, String name) {
        this.queue = queue;
        this.name = name;
    }
    
    @Override
    public void run() {
        try {
            while (!Thread.currentThread().isInterrupted()) {
                Message message = queue.take();  // Blocks if queue is empty
                processMessage(message);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
    
    private void processMessage(Message message) throws InterruptedException {
        System.out.println(name + " consuming: " + message);
        Thread.sleep(200);  // Simulate processing time
        System.out.println(name + " finished: " + message);
    }
}

// Poison Pill Pattern (for graceful shutdown)
class PoisonPill extends Message {
    public PoisonPill() {
        super(-1, "POISON_PILL");
    }
}

class ConsumerWithPoisonPill implements Runnable {
    private final BlockingQueue<Message> queue;
    private final String name;
    
    public ConsumerWithPoisonPill(BlockingQueue<Message> queue, String name) {
        this.queue = queue;
        this.name = name;
    }
    
    @Override
    public void run() {
        try {
            while (true) {
                Message message = queue.take();
                
                if (message instanceof PoisonPill) {
                    System.out.println(name + " received poison pill. Shutting down.");
                    break;
                }
                
                processMessage(message);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
    
    private void processMessage(Message message) throws InterruptedException {
        System.out.println(name + " consuming: " + message);
        Thread.sleep(200);
        System.out.println(name + " finished: " + message);
    }
}

// Demo
public class ProducerConsumerDemo {
    public static void main(String[] args) throws InterruptedException {
        // Create bounded blocking queue
        BlockingQueue<Message> queue = new ArrayBlockingQueue<>(5);
        
        // Create producers
        Thread producer1 = new Thread(new Producer(queue, "Producer-1", 3));
        Thread producer2 = new Thread(new Producer(queue, "Producer-2", 3));
        
        // Create consumers
        Thread consumer1 = new Thread(new ConsumerWithPoisonPill(queue, "Consumer-1"));
        Thread consumer2 = new Thread(new ConsumerWithPoisonPill(queue, "Consumer-2"));
        
        // Start consumers first
        consumer1.start();
        consumer2.start();
        
        // Start producers
        producer1.start();
        producer2.start();
        
        // Wait for producers to finish
        producer1.join();
        producer2.join();
        
        // Send poison pills to consumers
        queue.put(new PoisonPill());
        queue.put(new PoisonPill());
        
        // Wait for consumers to finish
        consumer1.join();
        consumer2.join();
        
        System.out.println("All done!");
    }
}
```

**Different Queue Types:**

```java
// 1. ArrayBlockingQueue - Fixed capacity
BlockingQueue<Message> arrayQueue = new ArrayBlockingQueue<>(10);

// 2. LinkedBlockingQueue - Optionally bounded
BlockingQueue<Message> linkedQueue = new LinkedBlockingQueue<>(100);

// 3. PriorityBlockingQueue - Priority-based
BlockingQueue<Message> priorityQueue = new PriorityBlockingQueue<>();

// 4. SynchronousQueue - Zero capacity (direct handoff)
BlockingQueue<Message> syncQueue = new SynchronousQueue<>();

// 5. DelayQueue - Elements available after delay
BlockingQueue<Delayed> delayQueue = new DelayQueue<>();
```

**Pros:**
- Decouples producers and consumers
- Handles different rates
- Thread-safe communication
- Load balancing

**Cons:**
- Memory overhead
- Complexity in error handling
- Potential bottleneck if not sized properly

---

### Thread Pool Pattern

**Intent:** Manage and reuse a pool of worker threads to execute tasks.

**When to Use:**
- Handle many short-lived tasks
- Limit concurrent threads
- Improve performance by reusing threads
- Control resource usage

**Diagram:**
```
┌──────────────────────────────────────┐
│         Thread Pool Executor         │
├──────────────────────────────────────┤
│  ┌────────────────────────────────┐  │
│  │      Task Queue                │  │
│  │  [Task1][Task2][Task3][Task4]  │  │
│  └────────────────────────────────┘  │
│                 ↓                     │
│  ┌──────────┐ ┌──────────┐ ┌───────┐│
│  │ Worker 1 │ │ Worker 2 │ │Worker3││
│  │ Thread   │ │ Thread   │ │Thread ││
│  └──────────┘ └──────────┘ └───────┘│
└──────────────────────────────────────┘
```

**Code Example:**

```java
import java.util.concurrent.*;
import java.util.List;
import java.util.ArrayList;

// Task to be executed
class Task implements Runnable {
    private final String taskName;
    
    public Task(String taskName) {
        this.taskName = taskName;
    }
    
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + 
                         " executing " + taskName);
        try {
            Thread.sleep(1000);  // Simulate work
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println(Thread.currentThread().getName() + 
                         " completed " + taskName);
    }
}

// Different Thread Pool Types
class ThreadPoolExamples {
    
    // 1. Fixed Thread Pool - Fixed number of threads
    public static void fixedThreadPoolExample() {
        System.out.println("\n=== Fixed Thread Pool ===");
        ExecutorService executor = Executors.newFixedThreadPool(3);
        
        for (int i = 1; i <= 6; i++) {
            executor.execute(new Task("Task-" + i));
        }
        
        shutdownExecutor(executor);
    }
    
    // 2. Cached Thread Pool - Creates threads as needed
    public static void cachedThreadPoolExample() {
        System.out.println("\n=== Cached Thread Pool ===");
        ExecutorService executor = Executors.newCachedThreadPool();
        
        for (int i = 1; i <= 6; i++) {
            executor.execute(new Task("Task-" + i));
        }
        
        shutdownExecutor(executor);
    }
    
    // 3. Single Thread Executor - One thread processes tasks sequentially
    public static void singleThreadExample() {
        System.out.println("\n=== Single Thread Executor ===");
        ExecutorService executor = Executors.newSingleThreadExecutor();
        
        for (int i = 1; i <= 4; i++) {
            executor.execute(new Task("Task-" + i));
        }
        
        shutdownExecutor(executor);
    }
    
    // 4. Scheduled Thread Pool - Execute tasks with delay/periodically
    public static void scheduledThreadPoolExample() {
        System.out.println("\n=== Scheduled Thread Pool ===");
        ScheduledExecutorService executor = Executors.newScheduledThreadPool(2);
        
        // Execute after delay
        executor.schedule(new Task("Delayed-Task"), 2, TimeUnit.SECONDS);
        
        // Execute periodically
        executor.scheduleAtFixedRate(
            () -> System.out.println("Periodic task at " + System.currentTimeMillis()),
            0, 1, TimeUnit.SECONDS
        );
        
        // Shutdown after some time
        executor.schedule(() -> executor.shutdown(), 5, TimeUnit.SECONDS);
    }
    
    // 5. Custom Thread Pool Executor
    public static void customThreadPoolExample() {
        System.out.println("\n=== Custom Thread Pool ===");
        
        ThreadPoolExecutor executor = new ThreadPoolExecutor(
            2,                                    // corePoolSize
            4,                                    // maximumPoolSize
            60L,                                  // keepAliveTime
            TimeUnit.SECONDS,                     // unit
            new LinkedBlockingQueue<>(2),         // workQueue
            new ThreadPoolExecutor.CallerRunsPolicy() // rejectionHandler
        );
        
        for (int i = 1; i <= 8; i++) {
            executor.execute(new Task("Task-" + i));
        }
        
        shutdownExecutor(executor);
    }
    
    private static void shutdownExecutor(ExecutorService executor) {
        executor.shutdown();
        try {
            if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
        }
    }
}

// Callable with Future (returns result)
class CallableExample {
    public static void main(String[] args) throws InterruptedException, ExecutionException {
        ExecutorService executor = Executors.newFixedThreadPool(3);
        
        // Submit Callable tasks
        List<Future<Integer>> futures = new ArrayList<>();
        
        for (int i = 1; i <= 5; i++) {
            int taskNum = i;
            Future<Integer> future = executor.submit(() -> {
                System.out.println("Computing task " + taskNum);
                Thread.sleep(1000);
                return taskNum * taskNum;
            });
            futures.add(future);
        }
        
        // Get results
        for (int i = 0; i < futures.size(); i++) {
            int result = futures.get(i).get();  // Blocks until result is available
            System.out.println("Task " + (i + 1) + " result: " + result);
        }
        
        executor.shutdown();
    }
}

// CompletableFuture for Async operations
class CompletableFutureExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(3);
        
        CompletableFuture<String> future = CompletableFuture
            .supplyAsync(() -> {
                System.out.println("Fetching data...");
                try { Thread.sleep(1000); } catch (InterruptedException e) {}
                return "Data";
            }, executor)
            .thenApply(data -> {
                System.out.println("Processing: " + data);
                return data.toUpperCase();
            })
            .thenApply(processed -> {
                System.out.println("Formatting: " + processed);
                return "Formatted-" + processed;
            });
        
        // Non-blocking
        future.thenAccept(result -> 
            System.out.println("Final result: " + result)
        );
        
        // Wait for completion
        future.join();
        executor.shutdown();
    }
}

// Thread Pool with Rejection Policies
class RejectionPolicyExample {
    public static void main(String[] args) {
        // Different rejection policies:
        
        // 1. AbortPolicy (default) - throws RejectedExecutionException
        ThreadPoolExecutor executor1 = new ThreadPoolExecutor(
            1, 1, 0L, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>(1),
            new ThreadPoolExecutor.AbortPolicy()
        );
        
        // 2. CallerRunsPolicy - runs task in caller's thread
        ThreadPoolExecutor executor2 = new ThreadPoolExecutor(
            1, 1, 0L, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>(1),
            new ThreadPoolExecutor.CallerRunsPolicy()
        );
        
        // 3. DiscardPolicy - silently discards task
        ThreadPoolExecutor executor3 = new ThreadPoolExecutor(
            1, 1, 0L, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>(1),
            new ThreadPoolExecutor.DiscardPolicy()
        );
        
        // 4. DiscardOldestPolicy - discards oldest task in queue
        ThreadPoolExecutor executor4 = new ThreadPoolExecutor(
            1, 1, 0L, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>(1),
            new ThreadPoolExecutor.DiscardOldestPolicy()
        );
    }
}

// Demo
public class ThreadPoolDemo {
    public static void main(String[] args) {
        ThreadPoolExamples.fixedThreadPoolExample();
        // ThreadPoolExamples.cachedThreadPoolExample();
        // ThreadPoolExamples.singleThreadExample();
        // ThreadPoolExamples.scheduledThreadPoolExample();
        // ThreadPoolExamples.customThreadPoolExample();
    }
}
```

**Thread Pool Parameters:**

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    corePoolSize,        // Minimum threads to keep alive
    maximumPoolSize,     // Maximum threads allowed
    keepAliveTime,       // Time to keep idle threads alive
    unit,                // Time unit for keepAliveTime
    workQueue,           // Queue to hold tasks before execution
    threadFactory,       // Factory to create new threads
    handler              // Rejection policy
);
```

**Pros:**
- Reuses threads (better performance)
- Controls resource usage
- Manages thread lifecycle
- Supports task queuing

**Cons:**
- Configuration complexity
- Potential deadlocks
- Memory overhead for queue
- Debugging difficulty

---

### Read-Write Lock Pattern

**Intent:** Allow concurrent reads while ensuring exclusive writes.

**When to Use:**
- Read operations are more frequent than writes
- Improve performance for read-heavy workloads
- Maintain data consistency

**Diagram:**
```
┌─────────────────────────┐
│   ReadWriteLock         │
├─────────────────────────┤
│  ┌─────────────────┐    │
│  │   Read Lock     │←───┼─── Multiple readers
│  │  (Shared)       │    │    can acquire
│  └─────────────────┘    │
│                         │
│  ┌─────────────────┐    │
│  │   Write Lock    │←───┼─── Only one writer
│  │  (Exclusive)    │    │    can acquire
│  └─────────────────┘    │
└─────────────────────────┘
```

**Code Example:**

```java
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import java.util.*;

// Shared Resource with Read-Write Lock
class SharedCache {
    private final Map<String, String> cache = new HashMap<>();
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    
    // Read operation - multiple threads can read simultaneously
    public String get(String key) {
        lock.readLock().lock();
        try {
            System.out.println(Thread.currentThread().getName() + " reading " + key);
            Thread.sleep(100);  // Simulate read time
            return cache.get(key);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return null;
        } finally {
            lock.readLock().unlock();
        }
    }
    
    // Write operation - exclusive access
    public void put(String key, String value) {
        lock.writeLock().lock();
        try {
            System.out.println(Thread.currentThread().getName() + 
                             " writing " + key + "=" + value);
            Thread.sleep(200);  // Simulate write time
            cache.put(key, value);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.writeLock().unlock();
        }
    }
    
    public int size() {
        lock.readLock().lock();
        try {
            return cache.size();
        } finally {
            lock.readLock().unlock();
        }
    }
}

// Reader Thread
class Reader implements Runnable {
    private final SharedCache cache;
    private final String key;
    
    public Reader(SharedCache cache, String key) {
        this.cache = cache;
        this.key = key;
    }
    
    @Override
    public void run() {
        String value = cache.get(key);
        System.out.println(Thread.currentThread().getName() + 
                         " read: " + key + " = " + value);
    }
}

// Writer Thread
class Writer implements Runnable {
    private final SharedCache cache;
    private final String key;
    private final String value;
    
    public Writer(SharedCache cache, String key, String value) {
        this.cache = cache;
        this.key = key;
        this.value = value;
    }
    
    @Override
    public void run() {
        cache.put(key, value);
        System.out.println(Thread.currentThread().getName() + 
                         " wrote: " + key + " = " + value);
    }
}

// Demo
public class ReadWriteLockDemo {
    public static void main(String[] args) throws InterruptedException {
        SharedCache cache = new SharedCache();
        
        // Initial data
        cache.put("user1", "Alice");
        cache.put("user2", "Bob");
        
        System.out.println("\n=== Starting Concurrent Operations ===\n");
        
        // Create multiple readers
        Thread reader1 = new Thread(new Reader(cache, "user1"), "Reader-1");
        Thread reader2 = new Thread(new Reader(cache, "user1"), "Reader-2");
        Thread reader3 = new Thread(new Reader(cache, "user2"), "Reader-3");
        
        // Create writers
        Thread writer1 = new Thread(new Writer(cache, "user3", "Charlie"), "Writer-1");
        Thread writer2 = new Thread(new Writer(cache, "user1", "Alice-Updated"), "Writer-2");
        
        // Start all threads
        reader1.start();
        reader2.start();
        reader3.start();
        writer1.start();
        reader1.start();  // Another read
        writer2.start();
        
        // Wait for completion
        reader1.join();
        reader2.join();
        reader3.join();
        writer1.join();
        writer2.join();
        
        System.out.println("\n=== Final Cache Size: " + cache.size() + " ===");
    }
}
```

**StampedLock (Java 8+) - Optimistic Reading:**

```java
import java.util.concurrent.locks.StampedLock;

class OptimisticReadExample {
    private double x, y;
    private final StampedLock lock = new StampedLock();
    
    // Write with exclusive lock
    public void move(double deltaX, double deltaY) {
        long stamp = lock.writeLock();
        try {
            x += deltaX;
            y += deltaY;
        } finally {
            lock.unlockWrite(stamp);
        }
    }
    
    // Optimistic read
    public double distanceFromOrigin() {
        long stamp = lock.tryOptimisticRead();  // Optimistic read
        double currentX = x;
        double currentY = y;
        
        if (!lock.validate(stamp)) {  // Check if write occurred
            stamp = lock.readLock();  // Upgrade to read lock
            try {
                currentX = x;
                currentY = y;
            } finally {
                lock.unlockRead(stamp);
            }
        }
        
        return Math.sqrt(currentX * currentX + currentY * currentY);
    }
}
```

**Pros:**
- Better concurrency for read-heavy workloads
- Multiple readers simultaneously
- Data consistency maintained

**Cons:**
- Overhead for locking mechanism
- Potential starvation of writers
- More complex than simple locks

---

## Quick Reference Table

### Architectural Patterns

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| **MVC** | Separate UI, logic, data | Web/Desktop apps |
| **Repository** | Abstract data access | Centralize data logic |
| **DAO** | Encapsulate data access | Hide DB details |
| **Dependency Injection** | Loose coupling | Testability, flexibility |
| **Circuit Breaker** | Prevent cascading failures | Microservices, external calls |

### Concurrency Patterns

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| **Producer-Consumer** | Decouple production/consumption | Different rates, async processing |
| **Thread Pool** | Reuse threads | Many short tasks, resource control |
| **Read-Write Lock** | Concurrent reads | Read-heavy workloads |

---

## Interview Tips

### Common Questions

**Q: MVC vs MVP vs MVVM?**
- **MVC:** View observes Model
- **MVP:** Presenter mediates between View and Model
- **MVVM:** ViewModel binds to View

**Q: Repository vs DAO?**
- **Repository:** Domain-centric, collection-like
- **DAO:** Table-centric, CRUD operations

**Q: When to use Circuit Breaker?**
- Microservices calling external services
- Prevent cascading failures
- Provide fallback mechanisms

**Q: Difference between Executors?**
- **FixedThreadPool:** Fixed size
- **CachedThreadPool:** Grows as needed
- **SingleThreadExecutor:** Sequential execution
- **ScheduledThreadPool:** Delayed/periodic tasks

### Pattern Selection Guide

1. **Need UI separation?** → MVC
2. **Abstract data access?** → Repository/DAO
3. **Manage dependencies?** → Dependency Injection
4. **Prevent service failures?** → Circuit Breaker
5. **Handle async tasks?** → Producer-Consumer
6. **Control thread usage?** → Thread Pool
7. **Read-heavy operations?** → Read-Write Lock

### Best Practices

✅ **Architectural Patterns:**
- Keep layers independent
- Use interfaces for abstraction
- Inject dependencies via constructor
- Implement circuit breakers for external calls

✅ **Concurrency Patterns:**
- Use bounded queues
- Configure thread pools properly
- Handle interruptions gracefully
- Prefer ReentrantReadWriteLock for read-heavy loads

---

## Practice Checklist

✅ **Must Know:**
- [ ] MVC Pattern
- [ ] Repository Pattern
- [ ] Dependency Injection
- [ ] Producer-Consumer
- [ ] Thread Pool

✅ **Should Know:**
- [ ] DAO Pattern
- [ ] Circuit Breaker
- [ ] Read-Write Lock

✅ **Good to Know:**
- [ ] CompletableFuture
- [ ] StampedLock
- [ ] Rejection Policies

**Remember:** Understand the problem before applying a pattern. These patterns solve specific problems and should be used appropriately!