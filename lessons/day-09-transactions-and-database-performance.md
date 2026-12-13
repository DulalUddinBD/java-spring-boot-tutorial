# Day 9 — Spring Boot Transactions and Database Performance

30-Day Interview Preparation Day 9 of 30

Today's topic is extremely important for professional Java Developer interviews.

We'll learn how Spring manages database transactions, how to prevent incorrect financial operations, and how to handle concurrent database updates.

Our practical example: **Hospital Billing and Patient Payment Management System**.

By the end of this lesson, you should be able to explain and use `@Transactional`, propagation, isolation, rollback, locking, and deadlock prevention.

## 1. What is a database transaction?

A transaction is a group of database operations treated as one logical unit of work.

Imagine a hospital patient pays a bill of ৳5,000.

Your application must perform two operations:

- Deduct ৳5,000 from the patient's outstanding balance.
- Insert a payment record into the PAYMENT table.

What happens if the first operation succeeds but the second fails?The database could contain incorrect financial information.

We want both operations to succeed, or neither operation to take effect.

This is a transaction.

 **Successful transaction**

 **BEGIN TRANSACTION**

 1. Deduct ৳5,000 from outstanding balance

 2. Insert payment record

 COMMIT

 Both changes are saved

 **Failed transaction**

 ROLLBACK

 Changes in the transaction are undone

## 2. ACID properties

ACID is one of the most common transaction interview questions.

| Property | Meaning | Hospital example |
|---|---|---|
| Atomicity | All or nothing | Balance update and payment insert both succeed or fail |
| Consistency | Rules remain valid | Balance cannot become invalid |
| Isolation | Concurrent transactions don't interfere incorrectly | Two cashiers process payments |
| Durability | Committed data survives failures | Saved payment remains after restart |

Remember:- A = Atomicity
- C = Consistency
- I = Isolation
- D = Durability

**Interview question:** What happens if a database crashes after a transaction commits?The database's recovery mechanisms are designed to preserve committed changes, providing durability.

## 3. How does @Transactional work?

Spring provides the `@Transactional` annotation.

It manages transaction boundaries around method execution.

Example:

```java
@Service
public class PaymentService {
    private final PatientRepository patientRepository;
    private final PaymentRepository paymentRepository;
    public PaymentService(
            PatientRepository patientRepository,
            PaymentRepository paymentRepository) {
        this.patientRepository = patientRepository;
        this.paymentRepository = paymentRepository;
    }
    @Transactional
    public void makePayment(Long patientId, BigDecimal amount) {
        Patient patient = patientRepository.findById(patientId)
                .orElseThrow();
        patient.setDueAmount(
            patient.getDueAmount().subtract(amount)
        );
        patientRepository.save(patient);
        Payment payment = new Payment();
        payment.setPatient(patient);
        payment.setAmount(amount);
        paymentRepository.save(payment);
    }
}
```

What happens?

- Spring starts a transaction when the method is invoked through its transactional proxy.
- The patient is loaded.
- The outstanding balance is updated.
- A payment record is inserted.
- If everything succeeds, Spring commits.
- If an applicable exception escapes the method, Spring rolls back.

This example is simplified. A production payment service should validate the amount, prevent overpayment, and use appropriate concurrency protection.

### Important: Is save() required?

For a managed JPA entity, you normally don't need to call `save()` after changing its fields.

```java
@Transactional
public void updatePatient(Long id) {
    Patient patient = patientRepository.findById(id)
            .orElseThrow();
    patient.setName("Rahim Updated");
    // Hibernate dirty checking detects the change.
}
```

When the transaction commits, Hibernate flushes the change to the database.

## 4. Rollback rules — very important

By default, Spring's declarative transaction management rolls back for:

- `RuntimeException`
- `Error`

It does not automatically roll back for every checked exception.

Example:

```java
@Transactional
public void processPayment() throws Exception {
    // Database operation
    throw new Exception("Payment processing failed");
}
```

A checked `Exception` alone does not trigger rollback by default.

To roll back for checked exceptions:

```java
@Transactional(rollbackFor = Exception.class)
public void processPayment() throws Exception {
    // Database operations
    throw new Exception("Payment processing failed");
}
```

You can also specify exceptions that should not cause rollback:

```java
@Transactional(
    rollbackFor = Exception.class,
    noRollbackFor = PatientNotFoundException.class
)
public void process() throws Exception {
    // ...
}
```

Use rollback rules deliberately. Avoid broad rules without understanding the business consequences.

### Does a caught exception cause rollback?

Consider:

```java
@Transactional
public void processPayment() {
    try {
        // Database operation
        throw new RuntimeException("Failed");
    } catch (RuntimeException ex) {
        System.out.println(ex.getMessage());
    }
}
```

Here, the exception is caught and does not escape the method. In the normal case, Spring sees successful method completion and commits.

If you want rollback after catching the exception:

```java
TransactionAspectSupport
    .currentTransactionStatus()
    .setRollbackOnly();
```

A better design is often to let the exception propagate to the transaction boundary.

## 5. Transaction propagation

Interview favorite

Propagation defines what happens when a transactional method calls another transactional method.

Imagine:

```java
@Transactional
public void createBill() {
    saveBill();
    savePayment();
}
```

Both methods participate in the same transaction by default, provided the calls go through the appropriate Spring transactional proxy.

Spring supports several propagation types.

### Important propagation types

| Propagation | Meaning |
|---|---|
| `REQUIRED` | Join existing transaction; create one if none exists |
| `REQUIRES_NEW` | Always use a new transaction; suspend existing one |
| `SUPPORTS` | Join existing transaction if present; otherwise run without one |
| `MANDATORY` | Must have an existing transaction |
| `NOT_SUPPORTED` | Run without a transaction; suspend existing one |
| `NEVER` | Must not run inside a transaction |
| `NESTED` | Use a nested transaction if supported by the transaction manager |

### A. REQUIRED — default propagation

```java
@Transactional(propagation = Propagation.REQUIRED)
public void createBill() {
    // Business logic
}
```

If a transaction already exists, join it.

Otherwise, create a new one.

Example:

```java
@Service
public class BillingService {
    @Transactional
    public void createBill() {
        saveBill();
        savePayment();
    }
    @Transactional
    public void saveBill() {
        // Insert bill
    }
    @Transactional
    public void savePayment() {
        // Insert payment
    }
}
```

The methods participate in the same transaction when invoked through the transactional proxy. In this particular example, the internal calls are self-invocations, so their individual annotations are not intercepted; however, the outer `createBill()` transaction still covers the database work.

### B. REQUIRES_NEW — independent transaction

Imagine:

- Save the hospital bill.
- Write an audit record.

You may want the audit record to commit independently, even if the outer business transaction rolls back.
```java
@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveAudit(String message) {
        // Save audit record
    }
}
```

Outer service:

```java
@Service
public class BillingService {
    private final AuditService auditService;
    public BillingService(AuditService auditService) {
        this.auditService = auditService;
    }
    @Transactional
    public void createBill() {
        // Save bill
        auditService.saveAudit("Bill creation attempted");
        // More business logic
    }
}
```

Here `AuditService` is a separate Spring bean, so the call can pass through its transactional proxy.

If the outer transaction rolls back, the independently committed audit transaction can remain committed.

**Important:** `REQUIRES_NEW` needs another database connection while the outer transaction is suspended. Excessive use can exhaust the connection pool.

### C. SUPPORTS

```java
@Transactional(propagation = Propagation.SUPPORTS)
public List<Patient> getPatients() {
    return patientRepository.findAll();
}
```

- Existing transaction? Participate in it.
- No existing transaction? Execute without creating one.

### D. MANDATORY

```java
@Transactional(propagation = Propagation.MANDATORY)
public void updatePayment() {
    // Must be called within a transaction
}
```

If no transaction exists, Spring throws an exception.

### E. NOT_SUPPORTED

```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public void generateReport() {
    // Run without a transaction
}
```

An existing transaction is suspended for the method's execution.

### F. NEVER

```java
@Transactional(propagation = Propagation.NEVER)
public void executeTask() {
    // Must not run inside a transaction
}
```

If a transaction already exists, Spring throws an exception.

### G. NESTED

```java
@Transactional(propagation = Propagation.NESTED)
public void saveOptionalDetails() {
    // Nested transactional work
}
```

Where supported, this uses a savepoint within the existing transaction.

A nested transaction is not the same as `REQUIRES_NEW`: it generally shares the same physical transaction and can roll back to a savepoint.

### Propagation memory trick

 **Remember these three first**

 **REQUIRED** — Join or create.

 **REQUIRES_NEW** — Suspend old, start independent new transaction.

 **NESTED** — Use a savepoint inside the existing transaction, when supported.

## 6. Transaction isolation levels

Suppose two cashiers are processing payments for the same patient at the same time.

How can one transaction see changes made by another transaction?

This is controlled by transaction isolation.

There are four standard SQL isolation levels.

### A. Read Uncommitted

A transaction can read another transaction's uncommitted changes.

This can cause a dirty read.

### B. Read Committed

A transaction reads only committed data.

It prevents dirty reads, but the same query may return different results later if another transaction commits changes.

### C. Repeatable Read

If a transaction reads the same row twice, the row's values remain consistent within the transaction under the database's isolation semantics.

The exact behavior around phantom rows varies by database.

### D. Serializable

The strongest standard isolation level.

Concurrent transactions behave as though they were executed serially, although the database may need to block or abort transactions to achieve this.

### Comparison

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Standard permits |
| Serializable | Prevented | Prevented | Prevented |

Actual database implementations can provide stronger guarantees than the minimum standard. Oracle, for example, does not support `READ UNCOMMITTED`.

### Understand the three problems

**1. Dirty read**

Transaction A changes a patient's balance but hasn't committed.

Transaction B reads that uncommitted value.

Then transaction A rolls back.

Transaction B has read data that never became committed.

**2. Non-repeatable read**

Transaction A reads a patient's balance: ৳10,000.

Transaction B updates it to ৳7,000 and commits.

Transaction A reads again and gets ৳7,000.

Same row, different value within one transaction.

**3. Phantom read**

Transaction A queries all patients whose age is above 60 and gets 10 records.

Transaction B inserts another patient aged 65 and commits.

Transaction A runs the same query again and gets 11 records.

A new row has appeared in the query result.

### How to set isolation in Spring Boot

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void processPayment() {
    // Transaction logic
}
```

Other options:

```text
Isolation.READ_UNCOMMITTED
Isolation.READ_COMMITTED
Isolation.REPEATABLE_READ
Isolation.SERIALIZABLE
```

**Interview tip:** Do not use SERIALIZABLE for every operation. Stronger isolation can reduce concurrency and increase locking or transaction retries.

## 7. Optimistic locking vs pessimistic locking

This is an important topic for applications where multiple users update the same data.

Imagine two receptionists open the same patient record.

Both see an outstanding balance of ৳10,000.

Both try to update it.

How can we avoid one user's update overwriting the other?

### A. Optimistic locking

Optimistic locking assumes conflicts are relatively uncommon.

Use the `@Version` annotation.

```java
@Entity
public class Patient {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private BigDecimal dueAmount;
    @Version
    private Long version;
}
```

Suppose the database contains:

| ID | Due amount | Version |
|---|---|---|
| 101 | 10000 | 1 |

Two users load the same row.

Both receive version `1`.

User A updates the balance and commits.

Database becomes:

| ID | Due amount | Version |
|---|---|---|
| 101 | 8000 | 2 |

User B now tries to update using the old version `1`.Hibernate detects the conflict and throws an optimistic locking exception (often surfaced as `OptimisticLockException` or Spring's translated `ObjectOptimisticLockingFailureException`).

Optimistic locking Detects conflicts when updating.

### B. Pessimistic locking

Pessimistic locking locks the selected database row so competing transactions cannot freely update it until the lock is released.

Spring Data JPA example:

```java
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM Patient p WHERE p.id = :id")
    Optional<Patient> findByIdForUpdate(
            @Param("id") Long id);
}
```

Service:

```java
@Transactional
public void updateDue(Long id, BigDecimal amount) {
    Patient patient = patientRepository
            .findByIdForUpdate(id)
            .orElseThrow();
    patient.setDueAmount(amount);
}
```

The database applies a write lock to the selected row, subject to its locking implementation.

### Comparison

| Optimistic locking | Pessimistic locking |
|---|---|
| Uses version checking | Uses database locks |
| Detects conflicting updates | Blocks competing operations |
| Good when conflicts are uncommon | Useful for high-contention rows |
| Can require retry logic | Can cause waiting and deadlocks |

**Practical recommendation:** For ordinary patient profile editing, optimistic locking is often a good starting point. For sensitive operations involving shared balances, carefully designed pessimistic locking may be appropriate.

Remember: a lock does not automatically solve every business race condition. Always validate the current balance inside the transaction.

## 8. Deadlock — what is it?

A deadlock happens when two or more transactions wait indefinitely for locks held by each other.

Example:

- Transaction A locks Patient 1.
- Transaction B locks Patient 2.
- Transaction A requests Patient 2.
- Transaction B requests Patient 1.

Both are waiting. **Deadlock example**

 **Transaction A**

 Locks Patient 1

 Waiting for Patient 2

 **Transaction B**

 Locks Patient 2

 Waiting for Patient 1

 Deadlock

 Neither transaction can proceed until the database detects the deadlock and aborts one.

### How to prevent or reduce deadlocks

- Always access multiple records in a consistent order.
- Keep transactions short.
- Avoid unnecessary locks.
- Add appropriate indexes so queries find rows efficiently.
- Avoid calling slow external APIs while holding database locks.
- Implement safe retries for transactions aborted due to deadlocks.

A deadlock is normally detected by the database, which aborts one transaction to break the cycle. Your application should handle the resulting exception appropriately.

## 9. Spring @Transactional — advanced interview concepts

Understanding the annotation is not enough. Interviewers often ask how it works internally.

### A. Spring transaction proxy

Spring commonly uses AOP proxies to manage declarative transactions.

When a method annotated with `@Transactional` is called through the Spring proxy:

- Spring intercepts the method call.
- It starts or joins a transaction.
- The actual method executes.
- Spring commits or rolls back according to the outcome.

Simplified flow: **Controller**

 **Spring Transaction Proxy**

 Begin / Join transaction

 **Service Method**

 Business operations

 **Commit or Rollback**

### B. Self-invocation problem

Look at this code:

```java
@Service
public class BillingService {
    public void createBill() {
        savePayment();
    }
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void savePayment() {
        // Save payment
    }
}
```

Why might `REQUIRES_NEW` not work?

Because `createBill()` calls `savePayment()` directly inside the same object.

This is called self-invocation. The call bypasses the Spring proxy, so the annotation on `savePayment()` is not intercepted.

**Solutions:**

- Move `savePayment()` into another Spring-managed service bean.
- Structure the transaction boundary at the outer service method.
- Avoid relying on self-invocation for different propagation behavior.

### C. @Transactional on private methods

In the usual proxy-based Spring transaction model, private methods cannot be intercepted as transactional entry points.

Prefer public service methods called through the Spring proxy.

### D. Read-only transactions

For read-only service methods:

```java
@Transactional(readOnly = true)
public List<Patient> getPatients() {
    return patientRepository.findAll();
}
```

This communicates that the operation is read-only.

Depending on the transaction manager and Hibernate configuration, it may enable optimizations. It is not a universal guarantee that database writes are impossible.

### E. Transaction timeout

```java
@Transactional(timeout = 30)
public void generateHospitalBill() {
    // Transaction should have a 30-second timeout.
}
```

The transaction manager and database must support the timeout behavior.

### F. Does @Transactional work with @Async?

Be careful when combining asynchronous execution and transactions.

```java
@Async
@Transactional
public CompletableFuture processReport() {
    // Runs asynchronously with its own transactional context
    return CompletableFuture.completedFuture(null);
}
```

The asynchronous method runs on another thread. The calling thread's transaction is not automatically propagated to that thread.

The async method can establish its own transaction through Spring's proxy, provided it is configured and invoked correctly.

## 10. Real-world hospital payment example

Let's improve our earlier payment service.

Suppose a patient has an outstanding balance of ৳10,000 and pays ৳3,000.

Expected result:

- New outstanding balance: ৳7,000.
- New payment record: ৳3,000.
- Both changes must commit together.

### Payment entity

```java
@Entity
@Table(name = "PAYMENT")
public class Payment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "PATIENT_ID")
    private Patient patient;
    private BigDecimal amount;
    private LocalDateTime paymentDate;
    // Getters and setters
}
```

### Safer payment service using pessimistic locking

```java
@Service
public class PaymentService {
    private final PatientRepository patientRepository;
    private final PaymentRepository paymentRepository;
    public PaymentService(
            PatientRepository patientRepository,
            PaymentRepository paymentRepository) {
        this.patientRepository = patientRepository;
        this.paymentRepository = paymentRepository;
    }
    @Transactional
    public void makePayment(Long patientId, BigDecimal amount) {
        if (amount == null ||
                amount.compareTo(BigDecimal.ZERO)
                    new RuntimeException("Patient not found"));
        BigDecimal due = patient.getDueAmount();
        if (amount.compareTo(due) > 0) {
            throw new IllegalArgumentException(
                "Payment exceeds outstanding balance");
        }
        patient.setDueAmount(due.subtract(amount));
        Payment payment = new Payment();
        payment.setPatient(patient);
        payment.setAmount(amount);
        payment.setPaymentDate(LocalDateTime.now());
        paymentRepository.save(payment);
    }
}
```

The `findByIdForUpdate()` method is the pessimistic locking query from the previous section.

The patient row is locked while the balance is checked and updated. If payment insertion fails, the transaction rolls back the balance update too.

For a production payment system, also consider:

- An idempotency key to prevent duplicate payment submissions.
- A unique transaction/reference number.
- Payment gateway reconciliation.
- Audit history.
- Database constraints.
- A separate immutable financial ledger rather than relying only on a mutable balance.

**Important:** A database transaction cannot automatically roll back a payment already completed by an external bank or payment gateway. That requires a separate distributed workflow, such as compensation or reconciliation.

## 11. Day 9 interview questions

Practice these questions aloud. Try to explain the answer with a real example.

- What is a database transaction?
- Explain ACID properties.
- How does `@Transactional` work internally?
- What is the default rollback behavior of Spring?
- How do you roll back for checked exceptions?
- What is transaction propagation?
- Difference between REQUIRED and REQUIRES_NEW?
- Difference between NESTED and REQUIRES_NEW?
- Explain all four isolation levels.
- What is a dirty read?
- What is a non-repeatable read?
- What is a phantom read?
- Difference between optimistic and pessimistic locking?
- What is `@Version`?
- What is a deadlock?
- Why does self-invocation cause `@Transactional` problems?
- What is `@Transactional(readOnly = true)`?
- Does a transaction automatically propagate to an `@Async` method?
- What happens if an exception is caught inside a transactional method?
- Can `@Transactional` roll back an external payment gateway transaction?

## 12. Day 9 quiz

Try each question before opening the answer key.

1. **What does Atomicity mean?**
   - A. All operations succeed or fail together
   - B. Transactions always run quickly
   - C. Data is encrypted
   - D. Only one user can access the database

2. **Which exceptions trigger rollback by default in Spring?**
   - A. All checked exceptions
   - B. RuntimeException and Error
   - C. Only IOException
   - D. No exceptions

3. **What is the default propagation?**
   - A. REQUIRES_NEW
   - B. NESTED
   - C. REQUIRED
   - D. NEVER

4. **Which propagation always starts an independent transaction?**
   - A. SUPPORTS
   - B. REQUIRES_NEW
   - C. MANDATORY
   - D. NEVER

5. **Which isolation level prevents dirty reads?**
   - A. READ UNCOMMITTED
   - B. READ COMMITTED
   - C. None
   - D. All database settings allow them

6. **What is a dirty read?**
   - A. Reading uncommitted data
   - B. Reading deleted Java classes
   - C. Reading an indexed row
   - D. Reading duplicate records

7. **Which annotation supports optimistic locking?**
   - A. @Lock
   - B. @Version
   - C. @Transactional
   - D. @EntityGraph

8. **Which lock mode is commonly used for a write lock?**
   - A. PESSIMISTIC_READ
   - B. PESSIMISTIC_WRITE
   - C. OPTIMISTIC
   - D. NONE

9. **Why can self-invocation bypass @Transactional?**
   - A. It skips the Spring proxy
   - B. It disables Hibernate
   - C. It closes the database
   - D. It changes the HTTP method

10. **Does a database transaction automatically roll back a completed external gateway payment?**
   - A. Yes, always
   - B. No
   - C. Only with @Rollback
   - D. Only with REQUIRED

<details>
<summary><strong>Answer key</strong></summary>

1. **A. All operations succeed or fail together** — Atomicity means all-or-nothing execution.
2. **B. RuntimeException and Error** — Spring's default rollback rules include RuntimeException and Error.
3. **C. REQUIRED** — REQUIRED joins an existing transaction or creates one.
4. **B. REQUIRES_NEW** — REQUIRES_NEW suspends the existing transaction and starts another.
5. **B. READ COMMITTED** — READ COMMITTED prevents dirty reads.
6. **A. Reading uncommitted data** — Dirty reads expose changes that may later be rolled back.
7. **B. @Version** — @Version enables version-based conflict detection.
8. **B. PESSIMISTIC_WRITE** — PESSIMISTIC_WRITE requests a database write lock.
9. **A. It skips the Spring proxy** — An internal method call on the same object does not pass through the proxy.
10. **B. No** — External systems need a separate compensation or reconciliation strategy.

</details>

 **Test your knowledge**

## 13. Day 9 coding assignment

Real-world coding practice

Build a hospital billing transaction module.

**Task A — Basic transaction**

- [ ] Create `Payment` entity.
- [ ] Create `PaymentRepository`.
- [ ] Create `PatientRepository`.
- [ ] Implement `makePayment(patientId, amount)`.
- [ ] Update the patient's outstanding balance.
- [ ] Insert the payment record.
- [ ] Add `@Transactional`.

**Task B — Rollback testing**- [ ] Insert the payment record.
- [ ] Deliberately throw a `RuntimeException` after saving it.
- [ ] Verify that both the payment insert and patient balance update roll back.
- [ ] Repeat with a checked exception.
- [ ] Add `rollbackFor = Exception.class` and test again.

**Task C — Advanced**- [ ] Implement REQUIRED propagation.
- [ ] Implement REQUIRES_NEW using a separate Spring service.
- [ ] Add `@Version` to Patient.
- [ ] Implement a pessimistic write lock.
- [ ] Explain how you would handle a deadlock.
- [ ] Explain how you would prevent duplicate payment submissions.

## 14. Day 9 completion checklist

- [ ] I understand database transactions.
- [ ] I understand ACID properties.
- [ ] I can use @Transactional.
- [ ] I understand rollback rules.
- [ ] I understand all seven propagation types.
- [ ] I understand four isolation levels.
- [ ] I understand dirty, non-repeatable and phantom reads.
- [ ] I can implement optimistic locking.
- [ ] I can implement pessimistic locking.
- [ ] I understand deadlocks.
- [ ] I understand Spring transaction proxies and self-invocation.
- [ ] I can design a safe hospital payment transaction.

## Day 10 preview — Spring Security

Tomorrow we'll study:

- Authentication vs Authorization.
- Spring Security architecture and filter chain.
- `SecurityFilterChain` configuration.
- Password hashing using BCrypt.
- UserDetailsService and UserDetails.
- Role-based access control.
- JWT authentication.
- Securing Hospital Management System REST APIs.

**Today's most important interview topics:** `@Transactional`, REQUIRED vs REQUIRES_NEW, rollback rules, isolation levels, optimistic vs pessimistic locking, and self-invocation.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 8: Spring Data JPA and Hibernate](day-08-spring-data-jpa-and-hibernate.md) · **Coming next — Day 10: Spring Security** (authentication, filter chain, BCrypt, JWT) · [Back to course contents](../README.md)
