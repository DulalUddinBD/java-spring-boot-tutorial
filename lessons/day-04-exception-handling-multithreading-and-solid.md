# Day 4 — Java Exception Handling, Multithreading & SOLID Principles

30-Day Spring Boot Interview Preparation Beginner → Advanced

Today we'll learn three important topics that frequently appear in Java and Spring Boot interviews.

**Today's learning goals:**

- Understand and handle Java exceptions professionally.
- Understand multithreading, synchronization, and thread pools.
- Apply SOLID principles to write clean, maintainable backend code.

---

## Part 1: Java Exception Handling

## 1. What is an exception?

An exception is an unexpected event that interrupts the normal execution of a program.

Example:

```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 0;
        int result = a / b;
        System.out.println(result);
    }
}
```

Output:

```text
Exception in thread "main"
java.lang.
ArithmeticException: / by zero
```

The program stops because division by zero is not allowed for integers.

**Exception handling allows us to handle such problems without abruptly terminating the application.**

## 2. Java exception hierarchy

Understand this diagram carefully.

 **Object**

 **Throwable**

 **Error**

 Serious JVM problems

 Examples: OutOfMemoryError, StackOverflowError

 **Exception**

 Application-level problems

 **RuntimeException**

 Unchecked exceptions

 NullPointerException, ArithmeticException, IndexOutOfBoundsException

 **Other Exceptions**

 Typically checked exceptions

 IOException, SQLException, ClassNotFoundException

There are three important categories:

| Type | Meaning |
|---|---|
| Checked exception | Compiler requires handling or declaration |
| Unchecked exception | Compiler does not require handling |
| Error | Serious JVM/system-level problem |

**Interview question: What is the difference between checked and unchecked exceptions?**Example of checked exception:

```java
public void readFile() throws IOException {
    FileReader reader = new FileReader("data.txt");
}
```

Example of unchecked exception:

```java
int result = 10 / 0;
```

---

## 3. try, catch and finally

The basic structure:

```java
try {
    // Code that may cause exception
} catch (Exception e) {
    // Handle exception
} finally {
    // Cleanup code
}
```

Example:

```java
public class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        } finally {
            System.out.println("Program completed");
        }
    }
}
```

Output:

```text
Cannot divide by zero
Program completed
```

### How does it work?

 **Start try block**

 Is an exception thrown?

 No

 Continue normal execution

 Yes

 Execute matching catch

 **Execute finally (when control exits the try/catch normally)**

Note: `finally` normally executes even if an exception occurs or a `return` is used. It may not execute if the JVM terminates abruptly, such as through `System.exit()`.

## 4. Multiple catch blocks

```java
try {
    int[] numbers = {10, 20, 30};
    System.out.println(numbers[5]);
} catch (ArithmeticException e) {
    System.out.println("Arithmetic problem");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Invalid array index");
} catch (Exception e) {
    System.out.println("Something went wrong");
}
```

Important: Always put more specific exception types before more general types.

## 5. throw vs throws

This is a very common interview question.

**throw**: Actually throws an exception.

```java
public void checkAge(int age) {
    if (age
                new PatientNotFoundException(
                    "Patient not found: " + id
                )
            );
    }
}
```

Handle it globally in Spring Boot:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(PatientNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            PatientNotFoundException ex) {
        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }
}
```

Now your API can return:

```text
HTTP Status: 404 Not Found
Patient not found: 101
```

**Remember these Spring Boot annotations:**

- `@ControllerAdvice` – Centralized exception handling.
- `@RestControllerAdvice` – Centralized REST exception handling.
- `@ExceptionHandler` – Handles a specific exception type.

---

## Part 2: Java Multithreading

## 1. What is a thread?

A thread is a small unit of execution inside a program.

Imagine a hospital application:

- Thread 1: Patient registration.
- Thread 2: Billing.
- Thread 3: Laboratory report generation.
- Thread 4: Appointment processing.

These tasks can execute concurrently.**Important:** Multithreading does not always mean tasks execute simultaneously. Concurrency means tasks make progress during overlapping periods; parallelism means they actually execute at the same time on different CPU cores.

## 2. Creating a thread

There are two traditional approaches.

**Approach 1: Extend Thread**

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread is running");
    }
}
public class Main {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.start();
    }
}
```

**Approach 2: Implement Runnable**

```java
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task is running");
    }
}
public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(new MyTask());
        t1.start();
    }
}
```

Recommended Prefer `Runnable` for simple tasks because your class remains free to extend another class.

### Important interview question: start() vs run()

```java
t1.start();
```

- Creates a new thread of execution.
- JVM eventually invokes `run()` on that thread.

```java
t1.run();
```

- Just calls the method normally.
- Does not create a new thread.

## 3. Thread lifecycle

 **NEW**

 Thread object created

 **RUNNABLE**

 Ready or running

 **BLOCKED / WAITING / TIMED_WAITING**

 Temporarily not running

 **TERMINATED**

 Execution finished

 Simplified view: a thread can move between RUNNABLE and waiting states multiple times.

## 4. sleep() and join()

`sleep()` pauses the current thread for a specified time.

```java
try {
    Thread.sleep(2000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

`join()` waits for another thread to finish.

```java
Thread t1 = new Thread(() -> {
    System.out.println("Task 1");
});
t1.start();
try {
    t1.join();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
System.out.println("Main completed");
```

The main thread waits until `t1` finishes.

## 5. The biggest problem: Race condition

Consider a shared bank account.

```java
class BankAccount {
    int balance = 1000;
    public void withdraw(int amount) {
        balance = balance - amount;
    }
}
```

Suppose two threads withdraw 700 at nearly the same time.

Both may read the original balance of 1000 before either updates it. Both then calculate 300 and write 300.

The final balance becomes 300, even though 1400 was withdrawn.

This is a race condition.

## 6. Solution: synchronized

```java
class BankAccount {
    private int balance = 1000;
    public synchronized void withdraw(int amount) {
        if (balance >= amount) {
            balance = balance - amount;
            System.out.println("Remaining: " + balance);
        } else {
            System.out.println("Insufficient balance");
        }
    }
}
```

`synchronized` ensures only one thread at a time can execute this synchronized method on the same object.

**Interview question: What is synchronization?**

Synchronization controls access to shared mutable data so that concurrent threads do not interfere with each other.

## 7. ExecutorService – Professional approach

In real applications, creating a new thread for every task is often inefficient.

Use a thread pool.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
public class Main {
    public static void main(String[] args) {
        ExecutorService executor =
            Executors.newFixedThreadPool(3);
        executor.submit(() ->
            System.out.println("Task 1")
        );
        executor.submit(() ->
            System.out.println("Task 2")
        );
        executor.submit(() ->
            System.out.println("Task 3")
        );
        executor.shutdown();
    }
}
```

A thread pool reuses a limited number of worker threads.

| Approach | Purpose |
|---|---|
| Thread | Basic thread creation |
| Runnable | Represents a task |
| Callable | Task that returns a result |
| ExecutorService | Manages task execution |
| Future | Represents a pending result |
| CompletableFuture | Supports asynchronous composition |

## 8. Multithreading in Spring Boot

Spring Boot applications often process multiple HTTP requests concurrently.

For example:

```java
@Service
public class ReportService {
    @Async
    public void generateReport() {
        System.out.println(
            "Generating report in background"
        );
    }
}
```

Enable asynchronous execution:

```java
@SpringBootApplication
@EnableAsync
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

A production application should normally configure a suitable `TaskExecutor` with appropriate pool size and queue limits.

Important: `@Async` usually works through Spring proxies. Calling an `@Async` method from another method in the same class does not normally trigger asynchronous execution.

---

## Part 3: SOLID Principles

SOLID is a collection of five principles for writing maintainable object-oriented software.

 S

 **Single Responsibility Principle**

 One class, one responsibility

 O

 **Open/Closed Principle**

 Open for extension, closed for modification

 L

 **Liskov Substitution Principle**

 Subclasses should be usable in place of their base class

 I

 **Interface Segregation Principle**

 Prefer small, focused interfaces

 D

 **Dependency Inversion Principle**

 Depend on abstractions, not concrete implementations

## S – Single Responsibility Principle

A class should have one clear responsibility.

Bad example:

```java
class EmployeeService {
    public void saveEmployee() {
        // Save employee
    }
    public void generatePdf() {
        // Generate PDF
    }
    public void sendEmail() {
        // Send email
    }
}
```

This class handles database operations, PDF generation and email sending.

Better design:

```java
class EmployeeService {
    public void saveEmployee() {
        // Save employee
    }
}
class PdfService {
    public void generatePdf() {
        // Generate PDF
    }
}
class EmailService {
    public void sendEmail() {
        // Send email
    }
}
```

## O – Open/Closed Principle

You should be able to add new functionality without repeatedly changing existing code.

Bad example:

```java
class PaymentService {
    public void pay(String type) {
        if (type.equals("CARD")) {
            // Card payment
        }
        else if (type.equals("BKASH")) {
            // bKash payment
        }
    }
}
```

Every new payment type requires modifying this class.

Better example:

```java
interface Payment {
    void pay(double amount);
}
```

```java
class CardPayment implements Payment {
    public void pay(double amount) {
        System.out.println("Card: " + amount);
    }
}
```

```java
class BkashPayment implements Payment {
    public void pay(double amount) {
        System.out.println("bKash: " + amount);
    }
}
```

```java
class PaymentService {
    private final Payment payment;
    public PaymentService(Payment payment) {
        this.payment = payment;
    }
    public void process(double amount) {
        payment.pay(amount);
    }
}
```

Now you can add `NagadPayment` without modifying `PaymentService`.

## L – Liskov Substitution Principle

A child class should behave consistently with the expectations of its parent type.

Problematic example:

```java
class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}
class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException();
    }
}
```

A penguin cannot fly. Therefore, the design is incorrect.

Better design:

```java
interface Bird {
    void eat();
}
interface FlyingBird extends Bird {
    void fly();
}
class Eagle implements FlyingBird {
    public void eat() {}
    public void fly() {}
}
class Penguin implements Bird {
    public void eat() {}
}
```

## I – Interface Segregation Principle

Do not force classes to implement methods they do not need.

Bad example:

```java
interface Worker {
    void work();
    void eat();
    void sleep();
}
```

A robot worker does not need to eat or sleep.

Better:

```java
interface Workable {
    void work();
}
interface Eatable {
    void eat();
}
interface Sleepable {
    void sleep();
}
```

Now classes implement only the capabilities they need.

## D – Dependency Inversion Principle

High-level classes should depend on abstractions, not concrete classes.

Bad example:

```java
class EmailService {
    public void send() {}
}
class NotificationService {
    private EmailService emailService =
        new EmailService();
}
```

`NotificationService` is tightly coupled to `EmailService`.

Better:

```java
interface MessageService {
    void send();
}
```

```java
class EmailService implements MessageService {
    public void send() {
        System.out.println("Email sent");
    }
}
```

```java
class SmsService implements MessageService {
    public void send() {
        System.out.println("SMS sent");
    }
}
```

```java
class NotificationService {
    private final MessageService messageService;
    public NotificationService(
            MessageService messageService) {
        this.messageService = messageService;
    }
    public void notifyUser() {
        messageService.send();
    }
}
```

This is closely related to Spring Boot's Dependency Injection.

For example:

```java
@Service
public class NotificationService {
    private final MessageService messageService;
    public NotificationService(
            MessageService messageService) {
        this.messageService = messageService;
    }
}
```

Spring injects the matching implementation.

If there are multiple implementations, you can use `@Qualifier` or `@Primary`.

---

## Part 4: Interview Questions

Try answering these without looking at the lessons.

- What is the difference between checked and unchecked exceptions?
- What is the difference between `throw` and `throws`?
- Can we have multiple catch blocks?
- Does the finally block always execute?
- What is a custom exception?
- What is the difference between `start()` and `run()`?
- What is a race condition?
- What is the purpose of `synchronized`?
- What is the difference between Runnable and Callable?
- Why do we use ExecutorService?
- Explain all five SOLID principles.
- How does Dependency Injection support Dependency Inversion?
- What is the difference between concurrency and parallelism?
- What is the difference between `@Async` and a normal method call?

---

## Part 5: Quiz

Try each question before opening the answer key.

1. **Which exception is unchecked?**
   - A. IOException
   - B. SQLException
   - C. NullPointerException
   - D. ClassNotFoundException

2. **Which keyword actually throws an exception?**
   - A. throws
   - B. throw
   - C. catch
   - D. finally

3. **Which method starts a new thread?**
   - A. run()
   - B. execute()
   - C. start()
   - D. sleep()

4. **What is a race condition?**
   - A. A syntax error
   - B. Threads compete over shared data unsafely
   - C. A slow database query
   - D. A compilation problem

5. **What does synchronized help with?**
   - A. Memory allocation
   - B. Controlling concurrent access
   - C. Database indexing
   - D. Creating interfaces

6. **Which API manages a pool of threads?**
   - A. Optional
   - B. ExecutorService
   - C. Stream
   - D. HashMap

7. **Which SOLID principle means one responsibility per class?**
   - A. Open/Closed
   - B. Liskov
   - C. Single Responsibility
   - D. Dependency Inversion

8. **Which SOLID principle favors small interfaces?**
   - A. Interface Segregation
   - B. Liskov
   - C. Open/Closed
   - D. Single Responsibility

9. **Which Spring annotation handles exceptions globally for REST controllers?**
   - A. @Autowired
   - B. @RestControllerAdvice
   - C. @Entity
   - D. @Async

10. **What does @Async enable?**
   - A. Synchronous database access
   - B. Background asynchronous method execution
   - C. Automatic transactions
   - D. Exception inheritance

<details>
<summary><strong>Answer key</strong></summary>

1. **C. NullPointerException** — NullPointerException extends RuntimeException, so it is unchecked.
2. **B. throw** — throw is used to throw an exception object.
3. **C. start()** — start() starts a new thread; the JVM then invokes run().
4. **B. Threads compete over shared data unsafely** — A race condition occurs when concurrent operations interact unpredictably with shared state.
5. **B. Controlling concurrent access** — It provides mutual exclusion for synchronized regions using an object's monitor.
6. **B. ExecutorService** — ExecutorService manages asynchronous task execution using threads.
7. **C. Single Responsibility** — SRP means a class should have one reason to change.
8. **A. Interface Segregation** — ISP says clients should not depend on methods they do not use.
9. **B. @RestControllerAdvice** — @RestControllerAdvice provides centralized REST exception handling.
10. **B. Background asynchronous method execution** — @Async can execute a method through Spring's asynchronous task executor.

</details>

 **Day 4 Knowledge Test**

---

## Part 6: Practical Coding Assignment

Important for interviews

Build a small **Hospital Management Backend – Java Core Edition**.

### Task 1: Exception handling

Create:

- `PatientNotFoundException`
- `InvalidPatientAgeException`
- `PatientService`
- Handle exceptions with try/catch.

### Task 2: Multithreading

Create three tasks:

- Patient report generation.
- Billing calculation.
- Appointment notification.

Execute them using `ExecutorService` with a fixed thread pool of three workers.

### Task 3: SOLID principles

Create a payment module with:

- `Payment` interface.
- `BkashPayment`.
- `NagadPayment`.
- `CardPayment`.
- `PaymentService`.

Use constructor injection to avoid tight coupling.

### Advanced challenge

Create a Spring Boot REST endpoint:

```http
GET /api/patients/{id}
```

Requirements:

- Retrieve a patient from the database.
- Throw a custom exception if the patient is missing.
- Handle the exception globally.
- Return HTTP 404.
- Use constructor injection.
- Keep controller, service and repository responsibilities separate.

---

## Day 4 Completion Tracker

- [ ] Understand checked and unchecked exceptions
- [ ] Practice try/catch/finally and throw/throws
- [ ] Create a custom exception
- [ ] Understand thread lifecycle
- [ ] Practice Runnable and Thread
- [ ] Understand race conditions and synchronized
- [ ] Practice ExecutorService
- [ ] Understand all five SOLID principles
- [ ] Complete the quiz
- [ ] Complete the coding assignment

**Tomorrow – Day 5:** Java JDBC, SQL integration, database transactions, connection pooling, and how Spring Boot communicates with databases.

My recommendation: Focus especially on custom exceptions, `ExecutorService`, race conditions, and Dependency Injection. These concepts connect directly to real Spring Boot backend development.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 3: Java 8+, Lambda Expressions & Stream API](day-03-java-8-lambda-and-stream-api.md) · [Day 5: JDBC, SQL, Transactions & Connection Pooling →](day-05-jdbc-sql-transactions-and-connection-pooling.md) · [Back to course contents](../README.md)
