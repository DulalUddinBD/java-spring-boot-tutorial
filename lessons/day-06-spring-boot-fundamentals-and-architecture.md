# Day 6 — Spring Boot Fundamentals & Internal Architecture

30-Day Spring Boot Interview Preparation Beginner → Professional

Today we'll understand how Spring Boot actually works internally, not just memorize annotations.

By the end of this lesson, you should be able to explain:

- How a Spring Boot application starts.
- What Spring IoC and Dependency Injection mean.
- How Spring creates and manages beans.
- How bean scopes and lifecycle work.
- Why constructor injection is recommended.
- How Spring Boot auto-configuration works.
- How a REST request travels through Controller, Service, Repository and Database.
- How profiles and configuration work.

We'll use a practical Hospital Management System throughout.

---

## Part 1 – What is Spring Framework?

Before Spring Boot, understand Spring Framework.

Imagine you are developing a hospital application.

You have these classes:

```java
public class PatientRepository {
    public void save() {
        System.out.println("Patient saved");
    }
}
```

```java
public class PatientService {
    private PatientRepository repository =
        new PatientRepository();
    public void registerPatient() {
        repository.save();
    }
}
```

```java
public class PatientController {
    private PatientService service =
        new PatientService();
    public void register() {
        service.registerPatient();
    }
}
```

This works.

But there is a problem.

Every class creates its own dependencies using `new`.

Imagine you want to replace `PatientRepository` with another implementation. You may need to modify several classes.

This is called **tight coupling**.

Spring helps solve this problem by managing objects and their dependencies.

## 1.1 What is Spring Framework?

Spring Framework is a Java framework that helps developers build applications using features such as:

- Dependency Injection.
- Inversion of Control.
- Aspect-Oriented Programming.
- Transaction management.
- Web application development.
- Integration with databases and other technologies.

## 1.2 What is Spring Boot?

Spring Boot makes it easier to create and run Spring applications.

Without Spring Boot, developers often need to configure many things manually.

Spring Boot provides:

- Auto-configuration.
- Starter dependencies.
- Embedded servers.
- Externalized configuration.
- Production monitoring support.

 **Spring Framework** Core container, DI, MVC, transactions  **Spring Boot**

 Auto-configuration, starters, embedded server

 **Your Application**

 Hospital Management REST API

**Interview question: What is the difference between Spring and Spring Boot?**

Spring provides the core application framework. Spring Boot builds on Spring and reduces configuration and setup work through auto-configuration, starters and embedded-server support.

---

## Part 2 – Inversion of Control (IoC)

This is one of the most important Spring concepts.

IoC means **Inversion of Control**.

In simple language:

Instead of your classes creating and controlling their dependencies, the Spring container manages those objects and supplies the dependencies.

### Without Spring

```java
public class PatientService {
    private PatientRepository repository =
        new PatientRepository();
}
```

Here, `PatientService` controls the creation of `PatientRepository`.

### With Spring

```java
@Repository
public class PatientRepository {
}
```

```java
@Service
public class PatientService {
    private final PatientRepository repository;
    public PatientService(PatientRepository repository) {
        this.repository = repository;
    }
}
```

Spring creates the repository and supplies it to the service.

 **Without IoC**

 PatientService

 Creates its own repository using new

 PatientRepository

 **With IoC**

 Spring IoC Container

 Creates and manages both objects

 PatientService

 PatientRepository

 Spring injects the repository into the service.

**Interview answer:** IoC is a design principle where control over object creation and dependency management is transferred from application code to a container or framework.

---

## Part 3 – Dependency Injection (DI)

Dependency Injection is a technique used to implement IoC.

Let's understand the three common types.

## 3.1 Constructor Injection

```java
@Service
public class PatientService {
    private final PatientRepository repository;
    public PatientService(PatientRepository repository) {
        this.repository = repository;
    }
}
```

Spring injects the dependency through the constructor.

Recommended

Advantages:

- Dependencies are explicit.
- Fields can be `final`.
- Easier unit testing.
- Supports immutable design.
- Required dependencies cannot be forgotten when constructing the object.

## 3.2 Setter Injection

```java
@Service
public class PatientService {
    private PatientRepository repository;
    @Autowired
    public void setRepository(
            PatientRepository repository) {
        this.repository = repository;
    }
}
```

Useful when a dependency is optional or needs to be changed after object construction.

## 3.3 Field Injection

```java
@Service
public class PatientService {
    @Autowired
    private PatientRepository repository;
}
```

It is concise, but generally discouraged in production application design because dependencies are less explicit and plain unit testing becomes harder.

### Comparison

| Injection type | Recommendation |
|---|---|
| Constructor | Preferred for required dependencies |
| Setter | Suitable for optional dependencies |
| Field | Generally avoid |

**Interview question: Why is constructor injection better?**Because it makes dependencies explicit, supports immutability, and makes testing easier without relying on Spring reflection.

---

## Part 4 – What is a Spring Bean?

A bean is an object managed by the Spring IoC container.

For example:

```java
@Component
public class EmailService {
    public void sendEmail() {
        System.out.println("Email sent");
    }
}
```

Spring detects this component and manages its object.

That object is called a **Spring Bean**.

## 4.1 Important Spring annotations

| Annotation | Purpose |
|---|---|
| `@Component` | General Spring-managed component |
| `@Service` | Service/business logic layer |
| `@Repository` | Persistence layer |
| `@Controller` | MVC controller |
| `@RestController` | REST API controller |
| `@Configuration` | Configuration class |
| `@Bean` | Declares a bean from a method |
| `@Autowired` | Requests dependency injection |

These annotations are not all interchangeable in purpose, even though several are component-scanning stereotypes.

## 4.2 Understanding component scanning

Suppose your application structure is:

```text
com.hospital
│
├── HospitalApplication.java
│
├── controller
│   └── PatientController.java
│
├── service
│   └── PatientService.java
│
└── repository
    └── PatientRepository.java
```

Main application class:

```java
package com.hospital;
@SpringBootApplication
public class HospitalApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            HospitalApplication.class,
            args
        );
    }
}
```

By default, Spring Boot component scanning starts from the package containing the main application class and scans its subpackages.

This is why placing the main class in the root package is a good practice.

If your controller or service is outside the scanned package hierarchy, Spring may not discover it automatically.

---

## Part 5 – Spring Bean Lifecycle

How does Spring create, initialize and destroy a bean?

This is a popular interview topic.

 **Bean definition discovered**

 Spring discovers the bean through component scanning or configuration.

 **Bean instantiated**

 Spring creates the object.

 **Dependencies injected**

 Constructor or other injection mechanisms supply dependencies.

 **Aware callbacks**

 Applicable `Aware` interfaces are called, such as `BeanNameAware`.

 **BeanPostProcessor before initialization**

 Spring invokes applicable post-processors.

 **Initialization callbacks**

 For example, `@PostConstruct` and `afterPropertiesSet()`.

 **BeanPostProcessor after initialization**

 Spring may wrap the bean in a proxy.

 **Bean ready for use**

 Application can use the bean.

 **Destruction callbacks**

 For managed beans during container shutdown, applicable `@PreDestroy` and destruction callbacks run.

Let's see a simple example.

```java
@Component
public class HospitalService {
    public HospitalService() {
        System.out.println("1. Constructor");
    }
    @PostConstruct
    public void init() {
        System.out.println("2. Initialization");
    }
    @PreDestroy
    public void destroy() {
        System.out.println("3. Destroying bean");
    }
}
```

Import these annotations from:

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
```

Expected order during normal bean creation:

```text
1. Constructor
2. Initialization
```

During application shutdown, the destruction callback runs:

```text
3. Destroying bean
```

Note: `@PreDestroy` is intended for managed bean destruction. It is not guaranteed if the JVM terminates abruptly.

**Interview question: What is the difference between `@PostConstruct` and a constructor?**

The constructor creates the Java object. `@PostConstruct` runs after Spring has constructed the object and completed dependency injection, making it useful for initialization that requires injected dependencies.

---

## Part 6 – Spring Bean Scopes

Scope determines how many bean instances Spring creates and how long they are associated with a container or request.

There are six commonly discussed Spring scopes.

| Scope | Meaning |
|---|---|
| Singleton | One instance per Spring IoC container |
| Prototype | A new instance each time Spring resolves the bean |
| Request | One instance per HTTP request |
| Session | One instance per HTTP session |
| Application | One instance per ServletContext |
| WebSocket | One instance per WebSocket session |

## 6.1 Singleton scope

This is the default scope.

```java
@Service
@Scope("singleton")
public class PatientService {
}
```

Spring normally creates one instance and shares it across injections in that container.

## 6.2 Prototype scope

```java
@Component
@Scope("prototype")
public class ReportGenerator {
}
```

Each time the container resolves this bean, it creates a new instance.

One important detail: injecting a prototype bean directly into a singleton bean does not automatically create a fresh prototype object on every method call. The singleton receives its dependency when it is created. Use `ObjectProvider`, a provider, or another lookup mechanism if you need a new instance each time.

## 6.3 Request scope

```java
@Component
@RequestScope
public class RequestData {
}
```

Each HTTP request gets its own scoped instance.

Useful for request-specific information.

**Interview question: Are singleton Spring beans thread-safe?**

No. Singleton scope only means one shared instance. If multiple HTTP requests access mutable fields in that object, race conditions can occur.

A good service design is usually stateless: keep request-specific data in local variables rather than shared mutable instance fields.

---

## Part 7 – @Component vs @Service vs @Repository vs @Bean

Interviewers frequently ask about these annotations.

## 7.1 @Component

General-purpose component.

```java
@Component
public class EmailValidator {
}
```

## 7.2 @Service

Marks the business logic layer.

```java
@Service
public class PatientService {
}
```

## 7.3 @Repository

Marks the persistence layer.

```java
@Repository
public class PatientRepository {
}
```

It also participates in persistence exception translation when used with the appropriate Spring infrastructure.

## 7.4 @Bean

Used inside a configuration class to explicitly register an object.

```java
@Configuration
public class AppConfig {
    @Bean
    public RestClient restClient() {
        return RestClient.create();
    }
}
```

Why use `@Bean`?

Sometimes you need to register a class from an external library, and you cannot add `@Component` to that library's source code.

### Quick comparison

| Annotation | Where commonly used |
|---|---|
| `@Component` | Class |
| `@Service` | Class |
| `@Repository` | Class |
| `@Bean` | Method inside configuration class |

---

## Part 8 – How Spring Boot starts internally

This is an important interview question.

Look at the main class:

```java
@SpringBootApplication
public class HospitalApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            HospitalApplication.class,
            args
        );
    }
}
```

What happens when this runs?

 **main() method**

 **SpringApplication.run()**

 **Prepare SpringApplication and Environment**

 Read configuration and determine application settings

 **Create ApplicationContext**

 The Spring IoC container

 **Register and create beans**

 Component scanning, auto-configuration, dependency injection

 **Start embedded web server**

 For a servlet-based web application

 **Application Started**

 Ready to receive HTTP requests

This is a simplified startup view. The exact internal sequence has additional steps involving environment preparation, application listeners, context refresh, bean post-processors and server initialization.

## 8.1 What does @SpringBootApplication mean?

This annotation is extremely important.

```java
@SpringBootApplication
public class HospitalApplication {
}
```

It combines three major annotations:

 **@SpringBootApplication**

 **@SpringBootConfiguration**

 Specialized @Configuration annotation.

 **@EnableAutoConfiguration**

 Enables Spring Boot's auto-configuration mechanism.

 **@ComponentScan**

 Discovers components in the configured package hierarchy.

Remember these three names.

---

## Part 9 – Spring Boot Auto-Configuration

What happens when you add a dependency?

For example, add:

```text
org.springframework.boot
    spring-boot-starter-web
```

Spring Boot detects relevant classes on the classpath and configures suitable web application infrastructure.

Depending on the dependencies and conditions, this can include:

- Embedded Tomcat.
- Spring MVC infrastructure.
- HTTP message converters.
- JSON serialization support.

This is called **Auto-Configuration**.

## 9.1 How does it work?

Spring Boot auto-configuration uses conditional configuration.

For example, a simplified example:

```java
@Configuration
@ConditionalOnClass(DataSource.class)
public class DatabaseConfiguration {
    @Bean
    @ConditionalOnMissingBean(DataSource.class)
    public DataSource dataSource() {
        // Create a default DataSource
        return createDataSource();
    }
}
```

The important annotations:

| Annotation | Meaning |
|---|---|
| `@ConditionalOnClass` | Apply configuration if a class exists |
| `@ConditionalOnMissingBean` | Apply if no matching bean exists |
| `@ConditionalOnProperty` | Apply based on a configuration property |
| `@ConditionalOnBean` | Apply if a matching bean exists |

The example above illustrates the concept; actual Boot auto-configuration is more sophisticated.**Interview question: Can we override Spring Boot auto-configuration?**

Yes. You can define your own beans or configuration, and many auto-configurations back off when a user-defined bean is present. You can also exclude specific auto-configurations.

---

## Part 10 – Spring Boot Starters

What is a starter?

A starter is a convenient dependency bundle for a particular application capability.

Some important starters:

| Starter | Purpose |
|---|---|
| `spring-boot-starter-web` | Web and REST applications |
| `spring-boot-starter-data-jpa` | JPA and repository support |
| `spring-boot-starter-jdbc` | JDBC and JdbcTemplate |
| `spring-boot-starter-security` | Authentication and authorization |
| `spring-boot-starter-validation` | Bean validation |
| `spring-boot-starter-test` | Testing tools |
| `spring-boot-starter-actuator` | Application monitoring |

Example Maven dependency:
```text
org.springframework.boot
    spring-boot-starter-data-jpa
```

You get the dependencies required for the common JPA development workflow.

---

## Part 11 – Complete Spring Boot layered architecture

Now let's connect everything.

This is the architecture you should understand very well for interviews.

 **Client**

 Browser / Mobile App / Postman

 **Controller Layer**

 Receives HTTP requests and returns responses

 **Service Layer**

 Business logic and transaction management

 **Repository Layer**

 Database access through JPA or JDBC

 **Database**

 Oracle / MySQL / PostgreSQL

Let's implement it.

## 11.1 Entity

```java
@Entity
@Table(name = "PATIENT")
public class Patient {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Integer age;
    // Getters and setters
}
```

Note: `GenerationType.IDENTITY` depends on database support. Oracle applications often use sequences or`GenerationType.SEQUENCE`, depending on the schema and Hibernate configuration.

## 11.2 Repository

```java
@Repository
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
    List<Patient> findByAgeGreaterThan(Integer age);
}
```

Spring Data JPA generates the implementation for the repository interface.

## 11.3 Service

```java
@Service
public class PatientService {
    private final PatientRepository repository;
    public PatientService(PatientRepository repository) {
        this.repository = repository;
    }
    public Patient save(Patient patient) {
        return repository.save(patient);
    }
    public List<Patient> findAll() {
        return repository.findAll();
    }
    public Patient findById(Long id) {
        return repository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("Patient not found")
            );
    }
}
```

## 11.4 Controller

```java
@RestController
@RequestMapping("/api/patients")
public class PatientController {
    private final PatientService service;
    public PatientController(PatientService service) {
        this.service = service;
    }
    @PostMapping
    public Patient save(@RequestBody Patient patient) {
        return service.save(patient);
    }
    @GetMapping
    public List<Patient> findAll() {
        return service.findAll();
    }
    @GetMapping("/{id}")
    public Patient findById(@PathVariable Long id) {
        return service.findById(id);
    }
}
```

## 11.5 Test the API

 **POST – Create patient**

 POST

 http://localhost:8080/api/patients

```json
{
    "name": "Rahim",
    "age": 35
  }
```

 **GET – Get all patients** GET
```text
http://localhost:8080/api/patients
```

 **GET – Get one patient** GET
```text
http://localhost:8080/api/patients/101
```

This is a basic learning example. In production, use DTOs, request validation, specific custom exceptions, global exception handling and appropriate HTTP response types instead of exposing entities directly.

---

## Part 12 – Profiles and application.properties

A real application usually needs different configurations for development, testing and production.

For example:

- Development: Local database.
- Testing: Test database.
- Production: Production database.

Spring Profiles help manage these configurations.

## 12.1 application.properties

```properties
spring.application.name=hospital-app
server.port=8080
spring.datasource.url=jdbc:oracle:thin:@localhost:1521/FREEPDB1
spring.datasource.username=app_user
spring.datasource.password=${DB_PASSWORD}
```

## 12.2 Development profile

Create:

`application-dev.properties`

```properties
server.port=8081
spring.datasource.url=jdbc:oracle:thin:@localhost:1521/FREEPDB1
```

## 12.3 Production profile

Create:

`application-prod.properties`

```properties
server.port=8080
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Do not commit production passwords or other secrets to Git.

## 12.4 Activate a profile

In `application.properties`:

```properties
spring.profiles.active=dev
```

Or pass it at startup:

```bash
java -jar hospital-app.jar --spring.profiles.active=prod
```

**Interview question: What is the difference between application.properties and application-dev.properties?**

The main configuration file contains common settings. A profile-specific file provides settings for a particular environment and can override the common settings.

---

## Part 13 – Interview Questions

These are frequently asked in Java Spring Boot interviews.

| No. | Interview question |
|---|---|
| 1 | What is Spring Framework? |
| 2 | What is Spring Boot? |
| 3 | What is IoC? |
| 4 | What is Dependency Injection? |
| 5 | What is a Spring Bean? |
| 6 | What is ApplicationContext? |
| 7 | What is the difference between BeanFactory and ApplicationContext? |
| 8 | What are the different bean scopes? |
| 9 | What is the Spring Bean lifecycle? |
| 10 | What is the difference between `@Component` and `@Bean`? |
| 11 | What is the difference between `@Service` and `@Repository`? |
| 12 | What does `@SpringBootApplication` do? |
| 13 | What is Spring Boot auto-configuration? |
| 14 | What is a Spring Boot starter? |
| 15 | Why is constructor injection recommended? |
| 16 | What is the purpose of `@PostConstruct`? |
| 17 | Are singleton beans thread-safe? |
| 18 | What is the purpose of Spring Profiles? |
| 19 | What happens internally when `SpringApplication.run()` executes? |
| 20 | Explain the Controller-Service-Repository architecture. |

### Three advanced questions

**Q1. What happens if two beans implement the same interface and you inject that interface?**

Spring may report `NoUniqueBeanDefinitionException` because it cannot determine which bean to inject.

Solutions:

```java
@Primary
@Service
public class EmailService implements MessageService {
}
```

Or:

```java
public NotificationService(
    @Qualifier("smsService") MessageService service) {
    this.service = service;
}
```

**Q2. What happens if you put `@Autowired` on a static field?**

Spring does not support normal dependency injection into static fields. Use instance-level injection.

**Q3. Why should singleton services generally be stateless?**

Because multiple requests can access the same singleton instance concurrently. Shared mutable state can cause race conditions and unpredictable behavior.

---

## Part 14 – Day 6 Quiz

Test yourself. Select one answer for each question.

Try each question before opening the answer key.

1. **What does IoC mean?**
   - A. Java controls Spring
   - B. Spring controls object creation and dependency management
   - C. Database controls Java
   - D. Controller creates every bean

2. **What is Dependency Injection?**
   - A. Creating objects with new everywhere
   - B. Supplying required dependencies to an object
   - C. Deleting dependencies
   - D. Creating database tables

3. **Which injection is recommended for required dependencies?**
   - A. Field injection
   - B. Constructor injection
   - C. Static injection
   - D. No injection

4. **What is a Spring Bean?**
   - A. Any Java variable
   - B. An object managed by Spring IoC container
   - C. A database table
   - D. A Maven dependency

5. **Which annotation executes after dependency injection during initialization?**
   - A. @PreDestroy
   - B. @PostConstruct
   - C. @Autowired
   - D. @Entity

6. **What is the default Spring bean scope?**
   - A. Prototype
   - B. Request
   - C. Singleton
   - D. Session

7. **Which annotation combines configuration, auto-configuration and component scanning?**
   - A. @RestController
   - B. @SpringBootApplication
   - C. @Service
   - D. @Bean

8. **Which annotation declares a bean through a configuration method?**
   - A. @Bean
   - B. @Autowired
   - C. @PathVariable
   - D. @Repository

9. **What does @ConditionalOnMissingBean mean?**
   - A. Always create the bean
   - B. Create configuration only when a matching bean is missing
   - C. Delete the bean
   - D. Create a prototype bean

10. **What is the purpose of Spring Profiles?**
   - A. Create Java threads
   - B. Manage environment-specific configuration
   - C. Generate SQL
   - D. Compile Maven projects

<details>
<summary><strong>Answer key</strong></summary>

1. **B. Spring controls object creation and dependency management** — IoC transfers object management responsibilities to the Spring container.
2. **B. Supplying required dependencies to an object** — DI supplies dependencies from outside the class.
3. **B. Constructor injection** — Constructor injection makes required dependencies explicit and supports immutable fields.
4. **B. An object managed by Spring IoC container** — Spring manages the lifecycle and dependencies of its beans.
5. **B. @PostConstruct** — @PostConstruct runs after construction and dependency injection.
6. **C. Singleton** — Singleton is the default scope, one instance per container.
7. **B. @SpringBootApplication** — @SpringBootApplication combines @SpringBootConfiguration, @EnableAutoConfiguration and @ComponentScan.
8. **A. @Bean** — A method annotated @Bean registers its returned object in the Spring container.
9. **B. Create configuration only when a matching bean is missing** — It lets auto-configuration back off when a user-defined bean already exists.
10. **B. Manage environment-specific configuration** — Profiles help separate development, testing and production settings.

</details>

 **Day 6 Knowledge Test**

---

## Part 15 – Practical Assignment

Build a real project

Build a small Spring Boot Hospital Management application.

### Task 1: Project structure

Create this structure:

```text
hospital-management
│
└── src/main/java/com/hospital
    │
    ├── HospitalApplication.java
    │
    ├── controller
    │   └── PatientController.java
    │
    ├── service
    │   └── PatientService.java
    │
    ├── repository
    │   └── PatientRepository.java
    │
    ├── entity
    │   └── Patient.java
    │
    └── config
        └── AppConfig.java
```

### Task 2: Implement CRUD

Create:

- Save patient.
- Find patient by ID.
- Find all patients.
- Update patient.
- Delete patient.

Use Spring Data JPA.

### Task 3: Dependency Injection

Use constructor injection everywhere.

Avoid unnecessary field injection.

### Task 4: Configuration

Create:

- `application.properties`
- `application-dev.properties`
- `application-prod.properties`

Use environment variables for database credentials.

### Task 5: Bean lifecycle

Create a component with:

- Constructor.
- `@PostConstruct`.
- `@PreDestroy`.

Observe the console output.

### Advanced challenge

Create two implementations:

```java
public interface NotificationService {
    void sendNotification(String message);
}
```

Implement:

- `EmailNotificationService`
- `SmsNotificationService`

Inject the required implementation using `@Qualifier`.

---

## Day 6 Completion Tracker

- [ ] Understand Spring Framework vs Spring Boot
- [ ] Understand IoC
- [ ] Understand Dependency Injection
- [ ] Practice constructor injection
- [ ] Understand Spring Beans
- [ ] Learn the bean lifecycle
- [ ] Understand all six bean scopes
- [ ] Practice @Component, @Service, @Repository and @Bean
- [ ] Understand @SpringBootApplication
- [ ] Understand auto-configuration
- [ ] Learn Spring Boot starters
- [ ] Build a layered REST API
- [ ] Configure Spring Profiles
- [ ] Complete the quiz
- [ ] Complete the assignment

## Tomorrow – Day 7: Spring Boot REST API Development

We'll go deeper into:

- REST API architecture.
- HTTP methods: GET, POST, PUT, PATCH, DELETE.
- `@RequestMapping`, `@GetMapping`, `@PostMapping`.
- `@PathVariable` vs `@RequestParam`.
- `@RequestBody` and `@ResponseBody`.
- DTOs and entity separation.
- HTTP status codes and `ResponseEntity`.
- Request validation using `@Valid`.
- Global exception handling.
- Build a complete Patient REST API.

**My advice for today:** Don't try to memorize all Spring annotations. Understand the relationship between these four concepts:- IoC = Who manages objects?
- DI = How are dependencies supplied?
- Bean = What object does Spring manage?
- ApplicationContext = Which container manages those beans?

If you can explain those four concepts clearly with examples, you're building a strong foundation for Spring Boot interviews.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 5: JDBC, SQL, Transactions & Connection Pooling](day-05-jdbc-sql-transactions-and-connection-pooling.md) · [Day 7: Spring Boot REST API Development →](day-07-spring-boot-rest-api-development.md) · [Back to course contents](../README.md)
