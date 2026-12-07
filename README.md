https://github.com/mahi-555/OpenBookLongCT

# Spring Boot Cognitive Skills Assessment

**Name:** Monira Akter Mahin  
**ID:** IT-24017  
**Department:** ICT, Mawlana Bhashani Science and Technology University

---

## Q1. Framework Basics (Main Class)

**Errors**
1. The class is missing `@SpringBootApplication`. Without it there is no component scanning, no auto-configuration and no `@Configuration` support, so Spring Boot does not treat this as a Boot app and no beans are created.
2. The import `org.springframework.boot.SpringApplication` is missing, so the code does not compile.
3. (Good practice) `args` is not passed to `run(...)`, so command-line arguments are ignored.

**Fix**
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

**Errors**
1. `OrderService` is annotated with `@Repository`. It holds business logic, so it should be `@Service`. (`@Repository` is for the data-access layer.)
2. `OrderRepository` has no stereotype annotation (`@Repository`/`@Component`), so Spring does not register it as a bean. `@Autowired` in `OrderService` therefore fails with `NoSuchBeanDefinitionException` / `UnsatisfiedDependencyException`.

**Fix**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Error:** `NullPointerException` when the bean is created. Spring first calls the constructor and only afterwards injects `@Autowired` fields. When `gateway.init()` runs inside the constructor, `gateway` is still `null`.

**Fix 1: constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

**Fix 2: lifecycle callback**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct   // runs after dependencies are injected
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`) at startup.

**Cause:** Two beans (`EmailNotifier` and `SmsNotifier`) implement `Notifier`, so Spring cannot decide which one to inject into `AlertService`.

**Fix 1: `@Primary`**
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
(Another option: inject `List<Notifier>` to use all of them.)

---

## Q5. IoC: Bean Configuration

**Violation:** `ReportService` creates the configuration itself with `new AppConfig().dataSource()`. This takes control of object creation away from the Spring container, which is the opposite of Inversion of Control.

**Why it is a problem**
- The call bypasses the container, so it returns a brand-new `HikariDataSource` instead of the singleton bean. Each call creates another connection pool.
- That object is not managed by Spring: no lifecycle callbacks (init/destroy), no proxying, no shared configuration.
- It tightly couples `ReportService` to `AppConfig` and makes testing harder.

**Fix:** let the container inject the bean.
```java
@Service
public class ReportService {
    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

---

## Q6. JPA: Entity Mapping

**Errors**
1. Missing semicolon after `private String email` (syntax error).
2. No `@Id` on the `id` field. Every JPA entity needs a primary key, otherwise Hibernate throws `No identifier specified for entity`.
3. No `@GeneratedValue`, so the id is not auto-generated (should be added for a numeric surrogate key).
4. No getters and setters, so the fields cannot be accessed or populated by the application (Hibernate can use field access, but the class is not usable as a normal bean).
5. (Optional) Missing imports `jakarta.persistence.*` (or `javax.persistence.*` on older Spring Boot).

**Fix**
```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

**Errors**
1. `StudentRepository` is declared as a `class` and uses `extends`. A Spring Data repository must be an **interface** that extends `JpaRepository`.
2. `JpaRepository<Student>` has the wrong generics. It needs two type arguments: the entity type and the id type, `JpaRepository<Student, Long>`.
3. `@Repository` is not needed on a Spring Data interface (Spring Data registers it automatically).
4. `findByNameAndAge(String name)` has two properties in the method name (`Name`, `Age`) but only one parameter. It needs `(String name, int age)`, and `Student` must also have an `age` field.

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Problems**
1. **Security: SQL injection.** The `city` value is concatenated into the SQL string. An input such as `' OR '1'='1` changes the query.
2. **Resource management.** `Connection`, `Statement` and `ResultSet` are never closed, which leaks connections.

**Fix 1: PreparedStatement with try-with-resources**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix 2: Spring `JdbcTemplate`** (handles parameters and closing automatically)
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` is used instead of `@RestController`. Return values are treated as view names, not written to the response body as JSON. Fix: use `@RestController` (or add `@ResponseBody`).
2. `getUser(Long id)` has no `@PathVariable`, so `{id}` in `GET /api/users/5` is not bound to the parameter (it would be `null`).
3. `create(User user)` has no `@RequestBody`, so the JSON body of `POST /api/users` is not deserialized into `User`. Spring tries form-data binding instead and the fields stay empty.
4. (Improvement) Use constructor injection, and return `201 Created` for POST.

**Fix**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. **Optional handling.** `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist, which becomes a `500 Internal Server Error`. It should return `404 Not Found`.
2. **HTTP method / URI convention.** Deleting with `@PostMapping("/delete/{id}")` puts the verb in the URI and uses the wrong method. Use `@DeleteMapping("/{id}")`.
3. **Response status codes.** The delete method returns the plain string `"deleted"` with `200 OK`. It should return `204 No Content` (and `404` if the product does not exist).

**Fix**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)
                   .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
