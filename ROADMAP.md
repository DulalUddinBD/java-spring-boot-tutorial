# 30-Day Spring Boot Interview Roadmap

The goal is not to finish a course. The goal is to walk into a **Java Backend Developer / Spring Boot Developer interview** able to explain concepts, write code independently, solve practical problems, and defend your design decisions.

One strategy matters more than the rest: **do not try to master every topic equally.** Core Java, Spring Core, Spring Boot, REST APIs, JPA, SQL, exception handling, security, and testing carry the most weight in interviews. Microservices come after that foundation is solid.

## Published so far

| Days | Focus | Status |
|------|-------|--------|
| 1–4 | Java foundations: OOP, Collections, Java 8 & Streams, exceptions, multithreading, SOLID | ✅ Published |
| 5–6 | JDBC & SQL, connection pooling, Spring Boot internals (IoC, DI, beans, auto-configuration) | ✅ Published |
| 7–9 | REST API development, Spring Data JPA & Hibernate, transactions & database performance | ✅ Published |
| 10 | Spring Security: filter chain, BCrypt, role-based access, JWT | 🔜 Next |

## Where the remaining days go

The exact day-by-day order adapts as lessons are written, but the remaining roadmap covers:

### Security and production readiness

- Spring Security architecture and the filter chain
- Authentication vs authorization, `UserDetailsService`, BCrypt password hashing
- JWT access tokens, refresh tokens, and role-based authorization
- JUnit 5 and Mockito unit testing
- Integration testing with Spring Boot Test and MockMvc
- Actuator endpoints, custom health indicators, and structured logging
- Scheduling (`@Scheduled`, cron expressions), Spring Batch basics, and caching (`@Cacheable`)
- Database migrations with Flyway or Liquibase

### Microservices

- Monolith vs microservices, and when *not* to split
- Service discovery with Eureka
- API Gateway routing and filters
- Centralized configuration with Spring Cloud Config
- Synchronous communication: RestTemplate, RestClient, and OpenFeign
- Resilience4j circuit breakers and retries
- Event-driven architecture with Kafka / RabbitMQ and Spring Cloud Stream
- Distributed tracing with Micrometer Tracing and Zipkin
  (Spring Cloud Sleuth is no longer actively maintained and does not support Spring Boot 3 onward — learn Micrometer Tracing instead.)

### Final interview preparation (Days 27–30)

- Complete the capstone project and fix what is broken
- Java + Spring Boot technical question drills
- SQL, coding, and scenario-based questions
- A full mock interview, including explaining your project architecture end to end

## One project throughout: Hospital Management System

Do not build ten small applications. Build one meaningful backend and grow it lesson by lesson:

- **Modules:** Patient, Doctor, Appointment, Department, Authentication, Role-based Authorization, Billing, Reporting
- **Stack:** Java, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, MySQL, Spring Security, JWT, JUnit 5, Mockito, Maven, REST API

| Timeline | Project work |
|----------|--------------|
| Days 6–8 | Patient and Doctor CRUD, DTOs, validation, exception handling, JPA relationships |
| Days 9–10 | Transactions, locking, security, and JWT |
| Testing days | Unit and integration tests |
| Microservices days | Split services, gateway, and service discovery concepts |
| Days 27–30 | Final polish and interview explanation |

The architecture you should be able to draw and defend:

```text
Client (Postman / Frontend)
        |
        v
REST Controller
        |
        v
Service Layer
        |
        v
Repository Layer
        |
        v
Hibernate / JPA
        |
        v
MySQL
```

## Daily study system

About 4 hours a day works well:

- **1 hour** — theory and concepts
- **2 hours** — hands-on coding (never skip this)
- **1 hour** — interview questions and answers
- **30–60 minutes** — revision and problem-solving

Prepare every important topic at three levels. Take Dependency Injection:

- **Beginner:** *What is it?* An object receives its dependencies from an external container instead of creating them itself.
- **Intermediate:** *How do you use it?* Constructor, setter, and field injection — constructor injection is preferred because dependencies are explicit and fields can be `final`.
- **Advanced:** *How does it work internally?* Spring's IoC container (`ApplicationContext`) creates and manages beans, resolves their dependencies, and injects them during bean creation.

Daily checklist:

- [ ] Learn the topic and understand the theory
- [ ] Write code without copying a tutorial
- [ ] Explain the concept aloud in your own words
- [ ] Answer 10–15 interview questions
- [ ] Revise yesterday's topics
- [ ] Write down mistakes and confusing concepts

## Topics interviewers love that roadmaps often skip

| Topic | What to know |
|-------|--------------|
| SOLID principles | All five, with examples |
| Design patterns | Singleton, Factory, Builder, Strategy |
| JVM | Heap, stack, garbage collection |
| Hibernate | First-level cache, dirty checking, the N+1 problem |
| Transactions | ACID, propagation, isolation |
| REST API | Idempotency, pagination, HTTP methods and status codes |
| SQL | Joins, indexes, subqueries, `GROUP BY` |
| Performance | Caching, connection pooling, query optimization |
| Docker | Dockerfile, image, container, Compose |
| Production | Logging, monitoring, health checks |

**Version advice:** do not mix incompatible Spring Boot and Spring Cloud versions. Let Spring Initializr and the Spring Cloud compatibility documentation guide your dependencies.
