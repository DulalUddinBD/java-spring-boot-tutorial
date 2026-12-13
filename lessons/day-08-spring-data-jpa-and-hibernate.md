# Day 8 — Spring Data JPA and Hibernate

30-Day Interview Preparation Day 8 of 30

Today we'll study one of the most important areas of Spring Boot interviews: **JPA, Hibernate, Entity Relationships, JPQL, Fetching Strategies, and the N+1 Problem.**

We'll use a Hospital Management System as our running example.

By the end of Day 8, you should understand how Java objects are connected to database tables and how to write efficient database queries.

## 1. JPA vs Hibernate vs Spring Data JPA

This is a very common interview question.

Think of them like this:

 **JPA**

 Specification — defines rules and interfaces

 **Hibernate**

 JPA implementation — performs ORM operations

 **Spring Data JPA**

 Repository abstraction — reduces boilerplate code

### JPA

JPA stands for Java Persistence API. In modern Jakarta EE versions, the API package is `jakarta.persistence`.

JPA defines how Java objects should map to relational database tables.

For example:

```java
@Entity
@Table(name = "PATIENT")
public class Patient {
    @Id
    private Long id;
    private String name;
}
```

### Hibernate

 is a popular implementation of the JPA specification.

It performs operations such as:

- Converting Java objects into SQL operations.
- Executing SQL queries.
- Mapping database rows into Java objects.
- Managing entity states.
- Handling relationships between entities.

### Spring Data JPA

Spring Data JPA provides repository interfaces.

Without Spring Data JPA, you may need to write repetitive DAO code.

With Spring Data JPA:

```java
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
}
```

You automatically get methods like:

```java
save()
findById()
findAll()
deleteById()
count()
existsById()
```

**Interview answer:** JPA is a specification, Hibernate is an implementation of JPA, and Spring Data JPA provides a convenient repository abstraction on top of JPA.

## 2. What is ORM?

ORM means Object Relational Mapping.

It connects Java classes and objects to relational database tables and rows.

 **Java side**

```java
Patient patient = new Patient();
  patient.setId(101L);
  patient.setName("Rahim");
```

 Hibernate ORM mapping  **Database side**

 | ID | NAME |

 |---:|---|

 | 101 | Rahim |

Instead of manually mapping every row to a Java object, Hibernate handles much of that work.

## 3. Entity lifecycle — important concept

Hibernate/JPA entities have four commonly discussed states.

 **Transient**

 New object, not managed by persistence context

 persist() / save()

 **Managed / Persistent**

 Entity is tracked by the persistence context

 detach() / clear()

 **Detached**

 No longer tracked

 remove()

 **Removed**

 Scheduled for deletion

Example:

```java
Patient patient = new Patient(); // Transient
patient.setName("Rahim");
entityManager.persist(patient);  // Managed
entityManager.detach(patient);   // Detached
```

A removed entity is scheduled for deletion when the transaction commits. A detached entity can be reattached through operations such as `merge()`.

### What is Persistence Context?

The persistence context is an EntityManager-managed environment that tracks managed entities.

It provides:

- First-level cache.
- Dirty checking.
- Entity identity management.
- Synchronization of changes with the database.

Example:
```java
@Transactional
public void updatePatient(Long id) {
    Patient patient = entityManager.find(Patient.class, id);
    patient.setName("Rahim Updated");
    // No explicit save() required for this managed entity.
    // Dirty checking detects the change.
}
```

When the transaction commits, Hibernate synchronizes the change with the database.

## 4. Entity Relationships

This is especially important in Hospital Management Systems.

Imagine these tables:

- Patient
- Doctor
- Appointment
- Department

We need to connect them.

### A. One-to-One relationship

One patient has one patient profile.

Example:

```java
@Entity
public class Patient {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "PROFILE_ID")
    private PatientProfile profile;
}
```

```java
@Entity
public class PatientProfile {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String address;
    private String bloodGroup;
}
```

`@JoinColumn` identifies the foreign key column in the owning table.

### B. One-to-Many relationship

One doctor can have many appointments.

Doctor entity:

```java
@Entity
public class Doctor {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    @OneToMany(mappedBy = "doctor")
    private List appointments;
}
```

Appointment entity:

```java
@Entity
public class Appointment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @ManyToOne
    @JoinColumn(name = "DOCTOR_ID")
    private Doctor doctor;
}
```

Understand these two points:

- `@ManyToOne` is the owning side here because it contains the foreign key.
- `mappedBy = "doctor"` refers to the Java field name in `Appointment`, not the database column name.

### C. Many-to-One relationship

Many appointments can belong to one doctor.

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "DOCTOR_ID")
private Doctor doctor;
```

This is the reverse perspective of the One-to-Many relationship above.

### D. Many-to-Many relationship

A doctor may work in multiple departments, and a department may have multiple doctors.

Doctor:

```java
@ManyToMany
@JoinTable(
    name = "DOCTOR_DEPARTMENT",
    joinColumns = @JoinColumn(name = "DOCTOR_ID"),
    inverseJoinColumns = @JoinColumn(name = "DEPARTMENT_ID")
)
private Set departments;
```

Department:

```java
@ManyToMany(mappedBy = "departments")
private Set doctors;
```

A join table connects both tables.

**Professional tip:** If the relationship needs extra information, such as assigned date, role, or status, use a separate entity for the join table instead of a direct `@ManyToMany`.

## 5. Cascade types — what happens to related entities?

Cascade means an operation performed on one entity can also be applied to its related entities.

Example: when saving a patient, we may also want to save the patient's profile.

```java
@OneToOne(cascade = CascadeType.PERSIST)
@JoinColumn(name = "PROFILE_ID")
private PatientProfile profile;
```

Common cascade types:

| Cascade type | Meaning |
|---|---|
| `PERSIST` | Save related entity |
| `MERGE` | Merge related entity |
| `REMOVE` | Delete related entity |
| `REFRESH` | Refresh related entity |
| `DETACH` | Detach related entity |
| `ALL` | Apply all cascade operations |

Example:
```java
@OneToOne(cascade = CascadeType.ALL)
private PatientProfile profile;
```

If you save the patient, Hibernate can also save the profile.

**Important interview point:** Do not use `CascadeType.REMOVE` or`CascadeType.ALL` blindly. For example, deleting a doctor should not automatically delete appointments that must be retained for hospital records.

`orphanRemoval = true` is another feature. It removes a child entity when it is removed from the parent's relationship collection (when the relationship is managed and the change is flushed).

```java
@OneToMany(
    mappedBy = "doctor",
    cascade = CascadeType.PERSIST,
    orphanRemoval = true
)
private List<Appointment> appointments = new ArrayList<>();
```

## 6. Lazy vs Eager fetching

Very important interview topic

Suppose you load a doctor. Should Hibernate immediately load all appointments belonging to that doctor?

There are two fetching strategies.

### Lazy fetching

Load related data only when it is accessed.

```java
@OneToMany(
    mappedBy = "doctor",
    fetch = FetchType.LAZY
)
private List appointments;
```

When you load a doctor, Hibernate may initially load only the doctor row. It loads appointments later when you access the collection.

### Eager fetching

Load related data immediately as part of fetching the entity.

```java
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "DOCTOR_ID")
private Doctor doctor;
```

### Default fetch types

| Relationship | Default fetch type |
|---|---|
| `@OneToOne` | EAGER |
| `@ManyToOne` | EAGER |
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |

My recommendation: understand the defaults, but choose fetching intentionally based on your use case. In many applications, LAZY relationships with explicit fetch queries are easier to control.

### What is LazyInitializationException?

Consider this code:

```java
public Doctor getDoctor(Long id) {
    Doctor doctor = repository.findById(id)
            .orElseThrow();
    return doctor;
}
```

If the transaction/session closes before the lazy appointments collection is accessed, trying to read it may throw:

```text
LazyInitializationException
```

Why?

Because Hibernate needs an active persistence context to load the lazy relationship, but that context is no longer available.

Possible solutions:

- Fetch the required data inside a transaction.
- Use `JOIN FETCH` or `@EntityGraph`.
- Map entities to DTOs while the persistence context is available.
- Use a projection to retrieve only the required fields.

Avoid changing every relationship to EAGER just to hide this exception.

## 7. JPQL vs Native SQL

Spring Data JPA supports both JPQL and native SQL.

### JPQL

JPQL means Java Persistence Query Language.

It works with **entity classes and Java property names**, not directly with database table and column names.

Example:

```java
@Query("SELECT p FROM Patient p WHERE p.age > :age")
List<Patient> findPatientsOlderThan(
        @Param("age") Integer age);
```

Here:

- `Patient` is the entity class.
- `age` is the Java entity field.
- `p` is an alias.

### Native SQL

Native SQL uses actual database table and column names.

```java
@Query(
    value = "SELECT * FROM PATIENT WHERE AGE > :age",
    nativeQuery = true
)
List<Patient> findPatientsNative(
        @Param("age") Integer age);
```

| JPQL | Native SQL |
|---|---|
| Uses entity names | Uses table names |
| Uses Java properties | Uses database columns |
| More database-independent | Database-specific features available |
| Works with entity model | Works directly with SQL |

**Interview question:** When would you use native SQL?Answer: When a query needs database-specific functionality, complex SQL, or a feature that is difficult to express efficiently using JPQL.

## 8. Derived query methods

Spring Data JPA can generate queries from repository method names.

```java
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
    List<Patient> findByName(String name);
    List<Patient> findByAgeGreaterThan(Integer age);
    List<Patient> findByAgeBetween(Integer min, Integer max);
    List<Patient> findByNameContaining(String name);
    List<Patient> findByNameAndAge(
            String name, Integer age);
    List<Patient> findByNameOrderByAgeDesc(String name);
    boolean existsByPhone(String phone);
    long countByAgeGreaterThan(Integer age);
}
```

Some useful keywords:

| Keyword | Meaning |
|---|---|
| `And` | Both conditions |
| `Or` | Either condition |
| `GreaterThan` | Greater than |
| `LessThan` | Less than |
| `Between` | Between two values |
| `Containing` | Contains text |
| `StartingWith` | Starts with text |
| `EndingWith` | Ends with text |
| `OrderBy` | Sort results |
| `IgnoreCase` | Case-insensitive comparison |
| `IsNull` | Value is null |
| `In` | Value belongs to a collection |

Example:
```java
List<Patient> findByNameContainingIgnoreCase(String name);
```

This can find patients whose names contain the given text without case sensitivity, subject to database and query behavior.

## 9. Pagination and sorting

Imagine your hospital database contains 500,000 patient records.

Should you load all 500,000 records at once?

No. Use pagination.

Spring Data JPA provides `Pageable`, `Page`, and `Sort`.

Repository:

```java
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
}
```

Service:

```java
public Page<Patient> getPatients(int page, int size) {
    Pageable pageable = PageRequest.of(
        page,
        size,
        Sort.by("name").ascending()
    );
    return repository.findAll(pageable);
}
```

Controller:

```java
@GetMapping("/page")
public ResponseEntity<Page<Patient>> getPatients(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size) {
    return ResponseEntity.ok(
        service.getPatients(page, size)
    );
}
```

Request:

```http
GET /api/patients/page?page=0&size=10
```

- `page=0` means first page.
- `size=10` means ten records per page.

A `Page` includes total elements and total pages, which usually requires an additional count query. Use `Slice` when you only need to know whether another page exists.**Production tip:** Validate page size and impose a reasonable maximum. Also consider returning a DTO page rather than exposing entities directly.

## 10. The N+1 query problem

Common performance problem

This is one of the most important Hibernate interview topics.

Suppose you have:

- 1 query to load 10 doctors.
- 1 additional query for the appointments of each doctor.

Total queries:

$$
1 + 10 = 11
$$

This is called the **N+1 query problem**.

Example:

```java
List<Doctor> doctors = doctorRepository.findAll();
for (Doctor doctor : doctors) {
    System.out.println(
        doctor.getAppointments().size()
    );
}
```

If the collection is lazy, accessing it inside the loop can trigger one query per doctor.

 **Without optimization**

 Query 1

 SELECT * FROM DOCTOR

```text
Query 2: load appointments for doctor 1
Query 3: load appointments for doctor 2
Query 4: load appointments for doctor 3
Query 5: load appointments for doctor 4
```

 1 + N queries

### Solution 1 — JOIN FETCH

Use JPQL to fetch doctors and appointments together.

```java
@Query("""
    SELECT DISTINCT d
    FROM Doctor d
    LEFT JOIN FETCH d.appointments
    """)
List<Doctor> findAllWithAppointments();
```

Then:

```java
List<Doctor> doctors =
        doctorRepository.findAllWithAppointments();
for (Doctor doctor : doctors) {
    System.out.println(doctor.getAppointments().size());
}
```

The join fetch retrieves the related appointments in the same SQL query.

`DISTINCT` helps avoid duplicate root Doctor entities in the JPQL result.

### Solution 2 — @EntityGraph

Another useful approach:

```java
@EntityGraph(attributePaths = {"appointments"})
@Query("SELECT d FROM Doctor d")
List<Doctor> findAllWithAppointments();
```

This tells Spring Data JPA to fetch the specified relationship for this query.

### Solution 3 — DTO projection

If the API only needs a few fields, don't load entire entities and all relationships.

```java
public record DoctorSummary(
        Long id,
        String name,
        String departmentName) {
}
```

```java
@Query("""
    SELECT new com.hospital.dto.
DoctorSummary(
        d.id, d.name, d.department.name
    )
    FROM Doctor d
    """)
List<DoctorSummary> findDoctorSummaries();
```

This is often a better choice for read-only API screens.

**Important:** `JOIN FETCH` on collection relationships needs care with pagination because joining a collection can multiply SQL rows. For paginated data, consider DTO projections, two-step fetching, or batch fetching.

## 11. What is the N+1 problem in a real hospital application?

Imagine a screen showing 100 doctors and their appointment counts.

If the application executes:

- 1 query to load doctors.
- 100 queries to load appointment collections.

Then it executes 101 queries.

That can slow down your application significantly, especially when the database is on another server.

How to identify it?

- Enable Hibernate SQL logging in development.
- Inspect the SQL generated when loading relationships.
- Use database monitoring or an APM tool in production.
- Count queries in integration tests when performance matters.

For Spring Boot development, you can temporarily configure:
```properties
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Don't leave verbose SQL logging enabled indiscriminately in production. It can expose sensitive values and generate excessive logs.

## 12. Important Hibernate concepts for interviews

### First-level cache

- Exists inside the persistence context.
- Enabled by default.
- Associated with an EntityManager/session.
- Repeatedly loading the same entity by ID in the same persistence context can avoid another database query.

Example:
```java
Patient p1 = entityManager.find(Patient.class, 101L);
Patient p2 = entityManager.find(Patient.class, 101L);
```

Within the same persistence context, `p1` and `p2` normally refer to the same managed entity instance.

### Second-level cache

- Optional.
- Shared across sessions within a SessionFactory.
- Requires configuration and a cache provider.
- Useful for selected data that is frequently read and changes infrequently.

### Dirty checking

Hibernate detects changes to managed entities and synchronizes them with the database when the persistence context flushes.

```java
@Transactional
public void changePatientName(Long id) {
    Patient patient = repository.findById(id)
            .orElseThrow();
    patient.setName("New Name");
    // No explicit save() required for this managed entity.
}
```

### Flush vs Commit

- `flush()` synchronizes pending changes in the persistence context with the database.
- `commit()` completes the database transaction.

Flushing does not mean the transaction has committed. A later rollback can still undo those changes.

### Optimistic locking

What happens if two hospital staff members update the same patient record at nearly the same time?

You can use `@Version` to detect conflicting updates.

```java
@Entity
public class Patient {
    @Id
    private Long id;
    @Version
    private Long version;
    private String name;
}
```

Hibernate uses the version field when updating. If another transaction has already changed the version, a conflict can occur instead of silently overwriting the newer data.

This is called optimistic locking.

## 13. Day 8 quiz

Test your understanding. Try answering before checking the results.

Try each question before opening the answer key.

1. **What is JPA?**
   - A. A database
   - B. A specification
   - C. A Java IDE
   - D. A JDBC driver

2. **Which is a JPA implementation?**
   - A. Hibernate
   - B. Maven
   - C. Tomcat
   - D. JUnit

3. **Which annotation defines a primary key?**
   - A. @Column
   - B. @Table
   - C. @Id
   - D. @JoinColumn

4. **What is the default fetch type of @OneToMany?**
   - A. EAGER
   - B. LAZY
   - C. NONE
   - D. ALL

5. **Which relationship owns the foreign key in our Doctor-Appointment example?**
   - A. Doctor @OneToMany
   - B. Appointment @ManyToOne
   - C. Both
   - D. Neither

6. **What does mappedBy refer to?**
   - A. Database table name
   - B. Java field on the owning side
   - C. Primary key value
   - D. SQL query

7. **JPQL queries use which names?**
   - A. Only database column names
   - B. Entity names and Java properties
   - C. Only stored procedure names
   - D. Only indexes

8. **What is the N+1 problem?**
   - A. One insert and one delete
   - B. One initial query plus N additional queries
   - C. A database backup problem
   - D. A Java compiler error

9. **Which annotation can fetch a relationship for a specific repository query?**
   - A. @EntityGraph
   - B. @Autowired
   - C. @Controller
   - D. @GeneratedValue

10. **What does @Version support?**
   - A. Pagination
   - B. Optimistic locking
   - C. Sorting
   - D. SQL logging

<details>
<summary><strong>Answer key</strong></summary>

1. **B. A specification** — JPA defines the ORM persistence specification.
2. **A. Hibernate** — Hibernate is a popular JPA implementation.
3. **C. @Id** — @Id marks the entity's primary key.
4. **B. LAZY** — One-to-many relationships are LAZY by default.
5. **B. Appointment @ManyToOne** — The Appointment side has the DOCTOR_ID foreign key.
6. **B. Java field on the owning side** — mappedBy uses the associated Java property name.
7. **B. Entity names and Java properties** — JPQL operates on the entity model.
8. **B. One initial query plus N additional queries** — It often happens when lazy relationships are accessed in a loop.
9. **A. @EntityGraph** — EntityGraph specifies relationships to fetch.
10. **B. Optimistic locking** — A version field detects conflicting concurrent updates.

</details>

 **10 questions**

## 14. Day 8 coding assignment

Practical hospital project

Build these relationships in your Spring Boot Hospital Management System.

**Task A — Entity relationships**

- [ ] Create `Doctor` entity.
- [ ] Create `Patient` entity.
- [ ] Create `Appointment` entity.
- [ ] Create `Department` entity.
- [ ] Implement Doctor → Appointment as One-to-Many.
- [ ] Implement Appointment → Patient as Many-to-One.
- [ ] Implement Doctor → Department as Many-to-Many.
- [ ] Use appropriate foreign key columns.

**Task B — Repository queries**Write these methods:

```java
List<Patient> findByNameContainingIgnoreCase(String name);
List<Patient> findByAgeGreaterThan(Integer age);
List<Patient> findByDoctorId(Long doctorId);
List<Patient> findByPatientId(Long patientId);
```

**Task C — Advanced queries**

- Write a JPQL query to find all appointments for a particular doctor.
- Write a native SQL query to find patients older than 50.
- Write a query using `JOIN FETCH` to load doctors with appointments.
- Implement pagination for patient records.
- Add `@Version` to the Patient entity.

**Task D — Explain in your own words**- What is the N+1 problem?
- Why is LAZY fetching useful?
- What is the difference between `flush()` and `commit()`?
- Why should you avoid exposing entities directly from REST controllers?

## 15. Day 8 completion checklist

- [ ] I understand JPA, Hibernate and Spring Data JPA.
- [ ] I understand ORM and entity lifecycle.
- [ ] I understand persistence context and dirty checking.
- [ ] I can implement One-to-One relationships.
- [ ] I can implement One-to-Many and Many-to-One.
- [ ] I can implement Many-to-Many relationships.
- [ ] I understand cascade types.
- [ ] I understand Lazy vs Eager fetching.
- [ ] I can write JPQL and native SQL.
- [ ] I can write derived query methods.
- [ ] I understand pagination and sorting.
- [ ] I can identify and solve the N+1 problem.
- [ ] I understand first-level cache and optimistic locking.

## Day 9 preview — Spring Boot Transactions and Database Performance

Tomorrow we'll cover:

- `@Transactional` in depth.
- Transaction propagation: REQUIRED, REQUIRES_NEW, SUPPORTS.
- Transaction isolation levels.
- Rollback rules.
- ACID properties.
- Optimistic vs pessimistic locking.
- Deadlocks and transaction problems.
- Real-world hospital billing and payment transaction examples.

**My recommendation:** Give special attention to entity relationships, LAZY vs EAGER, and the N+1 problem. These are frequent questions in experienced Java Developer interviews.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 7: Spring Boot REST API Development](day-07-spring-boot-rest-api-development.md) · [Day 9: Transactions and Database Performance →](day-09-transactions-and-database-performance.md) · [Back to course contents](../README.md)
