# Java Spring Boot Tutorial — 30-Day Interview Preparation, Day by Day

A day-by-day tutorial for Java developers preparing for **Java Backend Developer / Spring Boot Developer interviews** — concepts first, then code, then the interview questions that test whether you really understood it.

Each lesson follows the same pattern:

> **Concept → Real-world example → Code → Interview questions → Quiz → Coding assignment**

Examples are drawn from a running **Hospital Management System** (patients, doctors, appointments, billing), so abstract Spring concepts stay concrete.

**Status:** Days 1–9 are published. Day 10 (Spring Security) is next. See the [30-day roadmap](ROADMAP.md) for where the series is heading.

---

## Who Is This For?

- Java developers who know Core Java and want to learn Spring Boot properly
- Developers preparing for Spring Boot interviews who want depth, not just annotations
- Anyone who wants to understand *how Spring Boot works internally* — IoC, dependency injection, auto-configuration, proxies, and transactions

## Prerequisites

- A JDK (17 or newer recommended)
- Maven (the lessons use Maven; Gradle equivalents are mentioned where relevant)
- Any Java editor or IDE (IntelliJ IDEA, Eclipse, VS Code)
- A database for the later lessons — examples use MySQL and Oracle; either works
- Basic Java syntax. Days 1–4 revise the Core Java that Spring Boot interviews start with

## How to Use This Course

1. Read one lesson per day, in order — each day builds on the previous one.
2. Type the code examples yourself instead of copy-pasting.
3. Answer the **quiz** before opening the answer key.
4. Do the **coding assignment** at the end of each lesson before moving on.
5. Use the **completion checklist** to confirm you can explain each topic out loud, in your own words. If you cannot explain it, you do not know it yet.

A good daily rhythm is about 4 hours: 1 hour of concepts, 2 hours of hands-on coding, 1 hour of interview questions, and 30–60 minutes of revision.

---

## Course Contents

### Part 1 — Java Foundations for Spring Boot

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 1 | [Java OOP Fundamentals](lessons/day-01-java-oop-fundamentals.md) | Class & object, encapsulation, inheritance, polymorphism, abstraction, OOP in Spring Boot |
| 2 | [Java Collections Framework](lessons/day-02-java-collections-framework.md) | ArrayList vs LinkedList, HashSet vs TreeSet, HashMap internals, equals/hashCode, Comparable vs Comparator, ConcurrentHashMap |
| 3 | [Java 8+, Lambda Expressions & Stream API](lessons/day-03-java-8-lambda-and-stream-api.md) | Functional interfaces, lambda, filter/map/flatMap/reduce, Collectors, Optional, method references |
| 4 | [Exception Handling, Multithreading & SOLID](lessons/day-04-exception-handling-multithreading-and-solid.md) | Checked vs unchecked exceptions, threads, ExecutorService, race conditions, the five SOLID principles |

### Part 2 — Databases and Spring Boot Core

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 5 | [JDBC, SQL, Transactions & Connection Pooling](lessons/day-05-jdbc-sql-transactions-and-connection-pooling.md) | JDBC CRUD, PreparedStatement, ACID, HikariCP, JdbcTemplate, first Spring Data JPA |
| 6 | [Spring Boot Fundamentals & Internal Architecture](lessons/day-06-spring-boot-fundamentals-and-architecture.md) | IoC & dependency injection, bean lifecycle and scopes, `@SpringBootApplication`, auto-configuration, starters, profiles |

### Part 3 — Building Professional REST APIs

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 7 | [Spring Boot REST API Development](lessons/day-07-spring-boot-rest-api-development.md) | HTTP methods, mapping annotations, DTOs, ResponseEntity, Bean Validation, global exception handling, complete Patient CRUD |
| 8 | [Spring Data JPA and Hibernate](lessons/day-08-spring-data-jpa-and-hibernate.md) | JPA vs Hibernate, entity lifecycle, relationships, cascade, LAZY vs EAGER, JPQL, pagination, the N+1 problem |
| 9 | [Transactions and Database Performance](lessons/day-09-transactions-and-database-performance.md) | `@Transactional` internals, rollback rules, propagation, isolation levels, optimistic vs pessimistic locking, deadlocks |

### Coming Next

- **Day 10: Spring Security** — authentication vs authorization, the security filter chain, BCrypt password hashing, role-based access control, and JWT
- Testing with JUnit 5, Mockito, and MockMvc
- Actuator, logging, and production readiness
- Microservices: Eureka, API Gateway, OpenFeign, Resilience4j, Config Server, distributed tracing
- Final project completion, revision, and mock interviews (Days 27–30)

The full plan is in [ROADMAP.md](ROADMAP.md).

---

## Running the Code Examples

Some examples are complete programs and some are short snippets that illustrate one idea inside a larger application. For a complete program, save it in a file named after the public class — for example, `public class Main` goes in `Main.java` — then compile and run it with `javac Main.java` and `java Main`. Spring Boot snippets belong in a project generated with [Spring Initializr](https://start.spring.io/), in the package and layer (controller, service, repository, entity) named in the lesson.

Database passwords in the examples are placeholders such as `${DB_PASSWORD}`. Never commit real credentials to Git.

## Author

**Dulal Uddin** — Senior Java Software Engineer based in Dhaka, Bangladesh, specialising in enterprise and healthcare IT systems (LIS/HIS, HL7 & ASTM laboratory integration) with Java, Spring Boot, and microservices.

- LinkedIn: https://linkedin.com/in/dulal-uddin-66637442/
- Companion series: [Java DSA Tutorial](https://github.com/DulalUddinBD/java-dsa-tutorial)

## Contributing

Found a mistake or a clearer way to explain something? Issues and pull requests are welcome.

## License

This tutorial is shared for learning purposes. Feel free to use it for your own study and to share it with attribution.
