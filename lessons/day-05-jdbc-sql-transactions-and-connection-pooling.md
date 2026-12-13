# Day 5 — JDBC, SQL Integration, Transactions & Connection Pooling

30-Day Spring Boot Interview Preparation Beginner → Professional

Today we'll learn how Java applications communicate with databases and how Spring Boot manages database operations.

We'll use a practical **Hospital Management System** throughout the lesson.

## Today's learning roadmap

- JDBC fundamentals.
- JDBC architecture and workflow.
- CRUD operations using JDBC.
- PreparedStatement vs Statement.
- Database transactions and ACID properties.
- Connection pooling and HikariCP.
- Spring Boot database integration.
- Spring Data JPA and repository patterns.
- Interview questions and coding assignment.

---

## Part 1 – How Java communicates with a database

Imagine your hospital application needs to retrieve a patient's information.

The application sends a request:

```http
GET /api/patients/101
```

The backend needs to communicate with the database.

 **Java Application**

 PatientService.java

 **JDBC**

 Java Database Connectivity

 **Database Driver**

 Oracle JDBC Driver / MySQL JDBC Driver

 **Database**

 Oracle / MySQL / PostgreSQL

**What is JDBC?**

JDBC stands for Java Database Connectivity.

It is a Java API that allows Java programs to communicate with relational databases.

For example:

- Java application ↔ Oracle database.
- Java application ↔ MySQL database.
- Java application ↔ PostgreSQL database.

JDBC provides standard interfaces. A database-specific JDBC driver implements the communication details.

## 1. JDBC architecture

Important JDBC components:

| Component | Responsibility |
|---|---|
| DriverManager | Gets database connections |
| Connection | Represents a database connection |
| Statement | Executes SQL statements |
| PreparedStatement | Executes parameterized SQL |
| ResultSet | Holds query results |
| SQLException | Represents database-related errors |

Memorize these six names for interviews.

---

## Part 2 – Your first JDBC program

Let's connect Java with an Oracle database.

## 2.1 Add Oracle JDBC driver

If you use Maven, add the appropriate Oracle JDBC dependency.

Example:

```text
com.oracle.database.jdbc
    ojdbc11
    23.6.0.24.10
```

Choose a driver version compatible with your Java and Oracle database versions.

## 2.2 Create a database connection

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
public class DatabaseConnection {
    public static void main(String[] args) {
        String url =
            "jdbc:oracle:thin:@localhost:1521/FREEPDB1";
        String username = "system";
        String password = "your_password";
        try (Connection con =
                 DriverManager.getConnection(
                     url, username, password)) {
            System.out.println("Database connected!");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

For a MySQL database, a URL might look like:

```java
String url =
    "jdbc:mysql://localhost:3306/hospital_db";
```

**Interview question: What is a JDBC URL?**

A JDBC URL identifies the database and provides connection information such as host, port, and database or service name.

For Oracle, you may encounter:

```java
jdbc:oracle:thin:@host:1521/service_name
```

For MySQL:

```text
jdbc:mysql://host:3306/database_name
```

---

## Part 3 – JDBC CRUD operations

CRUD means:

- C – Create
- R – Read
- U – Update
- D – Delete

Let's use this Oracle table:
```sql
CREATE TABLE PATIENT (
    PATIENT_ID NUMBER PRIMARY KEY,
    PATIENT_NAME VARCHAR2(100),
    AGE NUMBER,
    DEPARTMENT VARCHAR2(50)
);
```

## 3.1 INSERT – Create a patient

```java
String sql = """
    INSERT INTO PATIENT
    (PATIENT_ID, PATIENT_NAME, AGE, DEPARTMENT)
    VALUES (?, ?, ?, ?)
    """;
try (Connection con = getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setInt(1, 101);
    ps.setString(2, "Rahim");
    ps.setInt(3, 35);
    ps.setString(4, "Cardiology");
    int rows = ps.executeUpdate();
    System.out.println(rows + " patient inserted");
}
```

What are these question marks?

They are placeholders for parameter values.

The `setInt()` and `setString()` methods assign those values safely.

## 3.2 SELECT – Read patients

```java
String sql =
    "SELECT PATIENT_ID, PATIENT_NAME, AGE FROM PATIENT";
try (Connection con = getConnection();
     PreparedStatement ps = con.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    while (rs.next()) {
        int id = rs.getInt("PATIENT_ID");
        String name = rs.getString("PATIENT_NAME");
        int age = rs.getInt("AGE");
        System.out.println(
            id + " " + name + " " + age
        );
    }
}
```

Important:

`rs.next()` moves the cursor to the next result row.

Imagine this result:

| PATIENT*ID* | PATIENTNAME | AGE |
|---|---|---|
| 101 | Rahim | 35 |
| 102 | Karim | 42 |
| 103 | Salma | 28 |

The cursor initially starts before the first row.

Each `rs.next()` moves it forward.

## 3.3 UPDATE – Change patient information

```java
String sql =
    "UPDATE PATIENT SET AGE = ? WHERE PATIENT_ID = ?";
try (Connection con = getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setInt(1, 36);
    ps.setInt(2, 101);
    int rows = ps.executeUpdate();
    System.out.println(rows + " patient updated");
}
```

## 3.4 DELETE – Remove a patient

```java
String sql =
    "DELETE FROM PATIENT WHERE PATIENT_ID = ?";
try (Connection con = getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setInt(1, 101);
    int rows = ps.executeUpdate();
    System.out.println(rows + " patient deleted");
}
```

**Remember these JDBC execution methods:**

| Method | Purpose |
|---|---|
| `executeQuery()` | SELECT queries |
| `executeUpdate()` | INSERT, UPDATE, DELETE |
| `execute()` | General SQL execution |

`executeUpdate()` returns the number of affected rows for typical INSERT, UPDATE, and DELETE statements.

---

## Part 4 – Statement vs PreparedStatement

This is one of the most important JDBC interview topics.

## 4.1 Statement

```java
Statement st = con.createStatement();
String sql =
    "SELECT * FROM PATIENT WHERE PATIENT_ID = 101";
ResultSet rs = st.executeQuery(sql);
```

The SQL is constructed directly as a string.

## 4.2 PreparedStatement

```java
String sql =
    "SELECT * FROM PATIENT WHERE PATIENT_ID = ?";
PreparedStatement ps = con.prepareStatement(sql);
ps.setInt(1, 101);
ResultSet rs = ps.executeQuery();
```

The SQL contains a placeholder, and the parameter is bound separately.

## 4.3 Why is PreparedStatement better?

Consider this dangerous example:

```java
String name = "' OR '1'='1";
String sql =
    "SELECT * FROM PATIENT WHERE PATIENT_NAME = '"
    + name + "'";
```

This can allow SQL injection when untrusted input is concatenated into SQL.

Instead:

```java
String sql =
    "SELECT * FROM PATIENT WHERE PATIENT_NAME = ?";
PreparedStatement ps = con.prepareStatement(sql);
ps.setString(1, name);
```

Now the supplied value is treated as data, not executable SQL.

| Statement | PreparedStatement |
|---|---|
| SQL constructed directly | Parameterized SQL |
| Vulnerable to injection if input is concatenated | Helps prevent SQL injection |
| Useful for simple static SQL | Ideal for user-supplied values |
| No parameter setters | Supports `setInt()`, `setString()` etc. |

**Interview answer:** PreparedStatement is generally preferred because it supports parameter binding, helps prevent SQL injection, and may allow the database or driver to reuse execution plans.

Note: You cannot use `?` placeholders for table names, column names, or SQL keywords. Those need to be selected from trusted, validated alternatives.

---

## Part 5 – Database Transactions

Now let's understand a very important real-world scenario.

Imagine a patient pays a hospital bill of 5,000 taka.

Two operations must happen:

- Deduct 5,000 from the patient's account.
- Insert the payment record into the database.

What happens if the first operation succeeds but the second fails?The database may become inconsistent.

**Solution: Database Transaction.**

A transaction groups multiple database operations into one logical unit.

 **BEGIN TRANSACTION**

 **Operation 1**

 Deduct patient account balance

 **Operation 2**

 Insert payment record

 All successful

 **COMMIT**

 Save changes

 Any failure

 **ROLLBACK**

 Undo transaction changes

## 5.1 JDBC transaction example

By default, JDBC connections generally use auto-commit mode.

To manage multiple operations as one transaction, disable auto-commit.

```java
Connection con = getConnection();
try {
    con.setAutoCommit(false);
    // Operation 1
    PreparedStatement ps1 = con.prepareStatement(
        "UPDATE ACCOUNT SET BALANCE = BALANCE - ? WHERE ID = ?"
    );
    ps1.setDouble(1, 5000);
    ps1.setInt(2, 101);
    int updated = ps1.executeUpdate();
    if (updated != 1) {
        throw new SQLException("Account not found");
    }
    // Operation 2
    PreparedStatement ps2 = con.prepareStatement(
        "INSERT INTO PAYMENT (ACCOUNT_ID, AMOUNT) VALUES (?, ?)"
    );
    ps2.setInt(1, 101);
    ps2.setDouble(2, 5000);
    ps2.executeUpdate();
    // Both operations successful
    con.commit();
    System.out.println("Payment completed");
} catch (SQLException e) {
    try {
        con.rollback();
    } catch (SQLException rollbackError) {
        e.addSuppressed(rollbackError);
    }
    System.out.println("Payment failed");
} finally {
    try {
        con.setAutoCommit(true);
        con.close();
    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

In production, use try-with-resources and carefully handle transaction cleanup. This example demonstrates the transaction concept.

## 5.2 ACID properties

Interviewers frequently ask this question.

ACID describes four important properties of database transactions.

 A

 **Atomicity**

 All operations succeed or the transaction is rolled back.

 C

 **Consistency**

 The transaction preserves database rules and constraints.

 I

 **Isolation**

 Concurrent transactions are isolated according to the selected isolation level.

 D

 **Durability**

 Committed changes survive failures according to database durability guarantees.

### Example: Isolation levels

| Isolation level | General behavior |
|---|---|
| Read Uncommitted | May allow dirty reads |
| Read Committed | Prevents dirty reads |
| Repeatable Read | Prevents dirty and non-repeatable reads |
| Serializable | Strongest standard isolation; transactions behave as if serialized |

Database implementations differ in their exact behavior.**Three terms to remember:**

- Dirty read: Reading another transaction's uncommitted data.
- Non-repeatable read: Reading the same row twice and getting different committed values.
- Phantom read: Repeating a query and seeing new or missing rows because another transaction changed matching rows.

---

## Part 6 – Connection Pooling

Imagine your application receives 1,000 requests.

If every request creates a new database connection, it can become expensive.

Why?

Creating a database connection involves network communication, authentication, and resource allocation.

**Connection pooling solves this problem.**

Instead of creating a new connection every time, the application reuses existing connections.

### Without connection pooling

```java
Request 1 → Create connection → Database
Request 2 → Create connection → Database
Request 3 → Create connection → Database
Request 4 → Create connection → Database
```

### With connection pooling

```text
Request 1 ─┐
Request 2 ─┼──> Connection Pool ──> Database
Request 3 ─┤
Request 4 ─┘
```

The application borrows a connection and returns it to the pool when finished.

## 6.1 What is HikariCP?

Important Spring Boot concept

HikariCP is a high-performance JDBC connection pool.

Spring Boot commonly uses HikariCP by default when it is available on the classpath and the application is configured for a JDBC `DataSource`.

Example configuration:

```properties
spring.datasource.url=jdbc:oracle:thin:@localhost:1521/FREEPDB1
spring.datasource.username=app_user
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=oracle.jdbc.
OracleDriver
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=2
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
```

Understand these settings:

| Property | Meaning |
|---|---|
| maximum-pool-size | Maximum connections in the pool |
| minimum-idle | Target minimum idle connections |
| connection-timeout | Maximum wait for a connection |
| idle-timeout | Maximum idle time before an eligible connection is retired |

Don't blindly set the pool size to 100. Pool size should be chosen based on database capacity, workload, and application concurrency.

---

## Part 7 – Spring Boot database integration

Now we move from traditional JDBC to professional Spring Boot development.

Spring Boot provides several ways to communicate with databases.

| Technology | Purpose |
|---|---|
| JDBC | Direct SQL execution |
| JdbcTemplate | Simplifies JDBC code |
| Spring Data JPA | Repository abstraction over JPA |
| Hibernate | Popular JPA implementation |
| MyBatis | SQL mapping framework |

## 7.1 Spring Boot JDBC with JdbcTemplate

Add the JDBC starter and the database driver to your Maven project.

```text
org.springframework.boot
    spring-boot-starter-jdbc
```

For an Oracle application, include the Oracle JDBC driver too.

Configure `application.properties` as shown in the HikariCP section.

### Create a Patient model

```java
public class Patient {
    private Long patientId;
    private String patientName;
    private Integer age;
    // Getters and setters
}
```

### Create a repository

```java
@Repository
public class PatientRepository {
    private final JdbcTemplate jdbcTemplate;
    public PatientRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
    public List<Patient> findAll() {
        String sql = """
            SELECT PATIENT_ID, PATIENT_NAME, AGE
            FROM PATIENT
            """;
        return jdbcTemplate.query(sql, (rs, rowNum) -> {
            Patient patient = new Patient();
            patient.setPatientId(
                rs.getLong("PATIENT_ID")
            );
            patient.setPatientName(
                rs.getString("PATIENT_NAME")
            );
            patient.setAge(
                rs.getInt("AGE")
            );
            return patient;
        });
    }
    public int save(Patient patient) {
        String sql = """
            INSERT INTO PATIENT
            (PATIENT_ID, PATIENT_NAME, AGE)
            VALUES (?, ?, ?)
            """;
        return jdbcTemplate.update(
            sql,
            patient.getPatientId(),
            patient.getPatientName(),
            patient.getAge()
        );
    }
}
```

Notice something important:

With plain JDBC, you manage connections, statements and result sets.

With `JdbcTemplate`, Spring handles much of that resource management for you.

You still write SQL, and you still need to understand database errors and transaction behavior.

## 7.2 Spring Data JPA

Now let's see an even simpler approach.

Create an entity:

```java
@Entity
@Table(name = "PATIENT")
public class Patient {
    @Id
    @Column(name = "PATIENT_ID")
    private Long patientId;
    @Column(name = "PATIENT_NAME")
    private String patientName;
    private Integer age;
    // Getters and setters
}
```

Create a repository:

```java
@Repository
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
    List<Patient> findByAgeGreaterThan(Integer age);
}
```

Now you automatically get methods such as:

```java
patientRepository.findAll();
patientRepository.findById(101L);
patientRepository.save(patient);
patientRepository.deleteById(101L);
```

You don't need to manually write SQL for these standard operations.

**Important distinction:**

- JDBC is a database connectivity API.
- JdbcTemplate is a Spring abstraction over JDBC.
- JPA is a persistence specification.
- Hibernate is a common JPA implementation.
- Spring Data JPA simplifies repository development.

## 7.3 @Transactional in Spring Boot

Remember our bank payment example?

In Spring Boot, you can manage transactions using `@Transactional`.

```java
@Service
public class PaymentService {
    private final AccountRepository accountRepository;
    private final PaymentRepository paymentRepository;
    public PaymentService(
            AccountRepository accountRepository,
            PaymentRepository paymentRepository) {
        this.accountRepository = accountRepository;
        this.paymentRepository = paymentRepository;
    }
    @Transactional
    public void makePayment(Long accountId, double amount) {
        accountRepository.deductBalance(accountId, amount);
        paymentRepository.save(
            new Payment(accountId, amount)
        );
    }
}
```

If a qualifying unchecked exception escapes the transactional method, Spring normally rolls back the transaction.

By default, Spring's declarative transactions roll back for `RuntimeException` and `Error`, not every checked exception. You can customize this:

```java
@Transactional(rollbackFor = Exception.class)
public void makePayment() throws Exception {
    // Multiple database operations
}
```

**Interview question: Why use @Transactional?**

It groups database operations into a transaction and allows Spring to manage commit and rollback behavior.

One important detail: Spring's default transaction management uses proxies. A method calling another `@Transactional` method within the same object may bypass the proxy, so the annotation might not take effect as expected.

---

## Part 8 – JDBC vs Hibernate vs Spring Data JPA

This comparison is very important for Spring Boot interviews.

 **JDBC**

 You write SQL and manage database operations directly.

 Low-level API

 **Hibernate**

 Maps Java objects to database tables and implements JPA.

 ORM framework

 **Spring Data JPA**

 Provides repository interfaces and reduces persistence boilerplate.

 Repository abstraction

| Feature | JDBC | JdbcTemplate | Spring Data JPA |
|---|---|---|---|
| SQL writing | Manual | Manual | Often automatic |
| Connection management | Manual | Spring-managed | Spring-managed |
| Object mapping | Manual | Manual/RowMapper | ORM |
| CRUD boilerplate | More | Less | Very little |
| Complex SQL | Excellent | Excellent | Can use native queries |

**When should you use each?**- JDBC: When you need direct control over SQL and database interaction.
- JdbcTemplate: When you want SQL control with less JDBC boilerplate.
- Spring Data JPA: When working with entity-based persistence and repository patterns.
- Hibernate: When you need ORM functionality such as entity relationships and persistence context management.

---

## Part 9 – Important interview questions

Try to explain these questions in your own words.

**JDBC questions**

- What is JDBC?
- What are the main JDBC components?
- What is the difference between Statement and PreparedStatement?
- What is ResultSet?
- What is the difference between `executeQuery()` and `executeUpdate()`?
- Why should we use try-with-resources?
- What is SQL injection?

**Database transaction questions**- What is a database transaction?
- Explain ACID properties.
- What is the difference between commit and rollback?
- What is a dirty read?
- What are transaction isolation levels?
- What does `@Transactional` do?
- What is the default rollback behavior of Spring transactions?

**Spring Boot database questions**- What is JdbcTemplate?
- What is JPA?
- What is Hibernate?
- What is Spring Data JPA?
- What is HikariCP?
- Why do we need connection pooling?

---

## Part 10 – quiz

Test your understanding of today's lesson.

Try each question before opening the answer key.

1. **What does JDBC stand for?**
   - A. Java Database Connectivity
   - B. Java Data Controller
   - C. Java Database Compiler
   - D. Java Driver Connection

2. **Which JDBC object represents a database connection?**
   - A. ResultSet
   - B. Connection
   - C. Statement
   - D. Driver

3. **Which is generally safer for user-supplied SQL parameters?**
   - A. Statement
   - B. PreparedStatement
   - C. String concatenation
   - D. System.out

4. **Which method is normally used for SELECT?**
   - A. executeUpdate()
   - B. executeQuery()
   - C. commit()
   - D. rollback()

5. **What does rollback do?**
   - A. Permanently save changes
   - B. Undo uncommitted transaction changes
   - C. Close the database
   - D. Create a connection

6. **What does Atomicity mean in ACID?**
   - A. All or nothing
   - B. Fast execution
   - C. Database encryption
   - D. Multiple users

7. **What is HikariCP?**
   - A. An ORM
   - B. A JDBC connection pool
   - C. A SQL database
   - D. A Java compiler

8. **What is JdbcTemplate?**
   - A. A Spring abstraction over JDBC
   - B. An Oracle table
   - C. A Java thread pool
   - D. An ORM specification

9. **Which annotation is used for declarative Spring transactions?**
   - A. @Entity
   - B. @Transactional
   - C. @Repository
   - D. @Async

10. **Hibernate is commonly used as an implementation of which specification?**
   - A. JDBC
   - B. JPA
   - C. Servlet
   - D. JMS

<details>
<summary><strong>Answer key</strong></summary>

1. **A. Java Database Connectivity** — JDBC is Java Database Connectivity, the Java API for database communication.
2. **B. Connection** — Connection represents an active database connection.
3. **B. PreparedStatement** — PreparedStatement binds parameters separately from SQL code.
4. **B. executeQuery()** — executeQuery() returns a ResultSet for a query.
5. **B. Undo uncommitted transaction changes** — Rollback abandons the current uncommitted transaction changes.
6. **A. All or nothing** — Atomicity means a transaction succeeds as a whole or does not take effect as a whole.
7. **B. A JDBC connection pool** — HikariCP manages reusable database connections.
8. **A. A Spring abstraction over JDBC** — JdbcTemplate reduces JDBC boilerplate and manages resources.
9. **B. @Transactional** — @Transactional marks a method or class for transaction management.
10. **B. JPA** — Hibernate is a popular implementation of Jakarta Persistence (JPA).

</details>

 **Day 5 Knowledge Test**

---

## Part 11 – Practical coding assignment

Real-world backend practice

Build a small Hospital Patient Management module.

### Assignment A – JDBC

Create the following table:

```sql
CREATE TABLE PATIENT (
    PATIENT_ID NUMBER PRIMARY KEY,
    PATIENT_NAME VARCHAR2(100) NOT NULL,
    AGE NUMBER,
    DEPARTMENT VARCHAR2(50)
);
```

Write Java methods:

```java
public void savePatient(Patient patient);
public Patient findById(Long id);
public List<Patient> findAll();
public void updatePatient(Patient patient);
public void deletePatient(Long id);
```

Requirements:

- Use PreparedStatement.
- Use try-with-resources.
- Handle SQLException appropriately.
- Return meaningful results.
- Never concatenate untrusted user input into SQL.

### Assignment B – Transaction

Create a billing operation with two database updates:

- Insert a payment record.
- Update the patient's outstanding bill.

Both operations must succeed or fail together.

### Assignment C – Spring Boot

Build these endpoints:

| HTTP method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/patients` | Save patient |
| GET | `/api/patients` | Get all patients |
| GET | `/api/patients/{id}` | Get patient by ID |
| PUT | `/api/patients/{id}` | Update patient |
| DELETE | `/api/patients/{id}` | Delete patient |

Use:- `@RestController`
- `@Service`
- `@Repository`
- `JpaRepository`
- `@Transactional`
- Global exception handling

### Advanced interview challenge

Suppose 500 users send requests simultaneously, but your HikariCP pool has only 10 connections.

**Questions:**

- What happens to the remaining requests?
- Can they wait for a connection?
- What happens when the connection timeout is exceeded?
- Should you increase the pool size to 500?

Think about these before moving to the next lesson.

---

## Day 5 Completion Tracker

- [ ] Understand JDBC architecture
- [ ] Connect Java to Oracle or MySQL
- [ ] Practice INSERT, SELECT, UPDATE and DELETE
- [ ] Understand Statement vs PreparedStatement
- [ ] Understand SQL injection
- [ ] Practice commit and rollback
- [ ] Learn ACID properties
- [ ] Understand connection pooling and HikariCP
- [ ] Practice JdbcTemplate
- [ ] Understand JPA and Hibernate
- [ ] Understand @Transactional
- [ ] Complete the quiz
- [ ] Complete the coding assignment

 **Your learning progress**

## Tomorrow – Day 6

**Spring Boot fundamentals and application architecture**

We'll cover:

- What happens internally when a Spring Boot application starts?
- Spring IoC Container and Dependency Injection.
- Bean lifecycle and bean scopes.
- `@Component`, `@Service`, `@Repository`, `@Controller`.
- Constructor injection vs field injection.
- Auto-configuration and Spring Boot starters.
- `application.properties` and profiles.
- Build a professional layered REST API.

**My advice:** Don't just memorize JDBC methods. Understand the complete journey:`HTTP Request → Controller → Service → Repository → JDBC/JPA → Database`

That architecture is fundamental to becoming a strong Spring Boot developer.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 4: Exception Handling, Multithreading & SOLID](day-04-exception-handling-multithreading-and-solid.md) · [Day 6: Spring Boot Fundamentals & Internal Architecture →](day-06-spring-boot-fundamentals-and-architecture.md) · [Back to course contents](../README.md)
