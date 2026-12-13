# Day 1 — Java OOP Fundamentals for Spring Boot Interviews

 Day 1 of 30

 Beginner → Advanced

Today's mission is to build a strong understanding of **Object-Oriented Programming (OOP)** because Spring Boot is heavily based on OOP principles.

Today we will learn how professional Java developers design classes, objects and relationships.

 **Today's study schedule — 4 hours**

 | Time | Activity |

 |---|---|

 | 45 min | Class, Object and Constructor |

 | 45 min | Encapsulation |

 | 45 min | Inheritance |

 | 45 min | Polymorphism |

 | 30 min | Abstraction |

 | 30 min | Coding challenge and interview |

## Lesson 1: What is OOP?

OOP stands for Object-Oriented Programming.

It is a programming approach where we organize software around objects rather than only functions.

Let's understand with a real-world example.

Think about a car.

A car has:

- Properties: brand, color, speed.
- Behaviors: start(), stop(), accelerate().

In Java, we represent these properties and behaviors using a class.

### 1. Class and Object

**Class:** A blueprint or template for creating objects.

**Object:** An actual instance created from a class.

Example:

```java
class Car {
 String brand;
 String color;
 int speed;
 void start() {
 System.out.println("Car started");
 }
 void accelerate() {
 speed += 10;
 System.out.println("Speed: " + speed);
 }
}
public class Main {
 public static void main(String[] args) {
 Car car1 = new Car();
 car1.brand = "Toyota";
 car1.color = "Black";
 car1.start();
 car1.accelerate();
    }
}
```

Output:

```text
Car started
Speed: 10
```

Understand this statement carefully:

```java
Car car1 = new Car();
```

- `Car` → Class name.
- `car1` → Reference variable.
- `new` → Creates an object.
- `Car()` → Constructor invocation.

You can create multiple objects from one class:
```java
Car car1 = new Car();
Car car2 = new Car();
Car car3 = new Car();
```

Each object has its own instance fields.

 **Visual understanding**

 **Car class**

 Blueprint

 `brand`, `color`, `speed`, `start()`

 **car1**

 Toyota

 Black

 **car2**

 Honda

 White

 **car3**

 BMW

 Blue

### 2. Constructor

A constructor is a special member of a class used to initialize an object.

Example:

```java
class Employee {
 int id;
 String name;
 Employee(int id, String name) {
 this.id = id;
 this.name = name;
 }
}
public class Main {
 public static void main(String[] args) {
 Employee emp = new Employee(101, "Rahim");
 System.out.println(emp.id);
 System.out.println(emp.name);
    }
}
```

Output:

```text
101
Rahim
```

**What is `this`?**

`this` refers to the current object.

```java
this.id = id;
```

- `this.id` → Instance variable.
- `id` → Constructor parameter.

Interview question: What is the difference between a default constructor and a parameterized constructor?- Default constructor: Compiler provides a no-argument constructor only when you have not declared any constructor.
- Parameterized constructor: A constructor that accepts arguments.

---

## Lesson 2: Encapsulation

Very important for interviews

Encapsulation means **hiding internal data and providing controlled access to that data**.

Imagine a bank account.

Can anyone directly change your bank balance?

No. They must deposit or withdraw money through authorized operations.

We implement the same concept in Java.

### Without encapsulation

```java
class BankAccount {
    public double balance;
}
public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount();
        account.balance = -50000;
    }
}
```

Problem: Anyone can assign an invalid balance.

### With encapsulation

```java
class BankAccount {
    private double balance;
    public double getBalance() {
        return balance;
    }
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
        }
    }
}
```

Usage:

```java
public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount();
        account.deposit(10000);
        account.withdraw(2500);
        System.out.println(account.getBalance());
    }
}
```

Output:

```text
7500.0
```

Now the balance can only change through `deposit()` and `withdraw()`, so invalid values such as a negative deposit are rejected. That is the point of encapsulation:

- Internal state stays private.
- The class controls how that state changes.
- Validation rules live in one place.
- The internal representation can change later without breaking callers.

**Interview question:** Is encapsulation only about private fields with getters and setters?

No. Making every field private and then adding unrestricted setters gives very little protection. Real encapsulation means the object protects its own valid state — for example, a `BankAccount` that refuses to withdraw more than its balance, or a `Patient` whose age cannot be set to a negative value.

---

## Lesson 3: Inheritance

Inheritance lets a class reuse and extend the behavior of another class. The existing class is the **parent** (superclass); the new class is the **child** (subclass).

In Java, class inheritance uses the `extends` keyword:

```java
class Employee {
    protected int id;
    protected String name;
    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
    void displayInformation() {
        System.out.println("Employee ID: " + id);
        System.out.println("Employee Name: " + name);
    }
}
class Manager extends Employee {
    private String position;
    Manager(int id, String name, String position) {
        super(id, name);
        this.position = position;
    }
    @Override
    void displayInformation() {
        super.displayInformation();
        System.out.println("Position: " + position);
    }
}
```

Key points:

- `Manager` inherits the fields and methods of `Employee`.
- `super(id, name)` calls the parent constructor. If the parent has no no-argument constructor, the child constructor must call a parent constructor explicitly.
- `super.displayInformation()` calls the parent version of an overridden method.
- A class can extend only **one** class in Java (single inheritance), but it can implement multiple interfaces.
- Inheritance models an **IS-A** relationship: a `Manager` IS-A `Employee`. If that sentence does not make sense, prefer composition (HAS-A) instead — for example, a `PaymentController` HAS-A `PaymentService`.
- A `final` class cannot be extended, and a `final` method cannot be overridden.

**Interview question:** What is the difference between `this` and `super`?

`this` refers to the current object; `super` refers to the parent-class part of the current object. `this(...)` calls another constructor of the same class, while `super(...)` calls a parent constructor. Either one, if used, must be the first statement in the constructor.

---

## Lesson 4: Polymorphism

Extremely important for interviews.

### A. Compile-time polymorphism (Method Overloading)

Same method name, but different parameter lists.
```java
class Calculator { int add(int a, int b) {
 return a + b;
 }
 int add(int a, int b, int c) {
 return a + b + c;
 }
 double add(double a, double b) {
 return a + b;
 }
}
public class Main {
 public static void main(String[] args) {
 Calculator calc = new Calculator();
 System.out.println(calc.add(10, 20));
 System.out.println(calc.add(10, 20, 30));
 System.out.println(calc.add(10.5, 20.5));
 }
}
```
Output:
```text
30 60 31.0
```
The compiler decides which method to call based on the arguments.

### B. Runtime polymorphism (Method Overriding)

A child class provides its own implementation of a parent class method.
```java
class Animal { void makeSound() {
 System.out.println("Animal makes sound");
 }
}
class Dog extends Animal {
 @Override
 void makeSound() {
 System.out.println("Dog barks");
 }
}
class Cat extends Animal {
 @Override
 void makeSound() {
 System.out.println("Cat meows");
 }
}
public class Main {
 public static void main(String[] args) {
 Animal animal;
 animal = new Dog();
 animal.makeSound();
 animal = new Cat();
 animal.makeSound();
 }
}
```
Output:
```text
Dog barks Cat meows
```
The important part:
```java
Animal animal = new Dog();
```
Reference type is `Animal`, but the actual object is `Dog`.

At runtime, Java selects the overridden method based on the actual object's class.

  **Understand this distinction**

    **Method overloading**

    Compile time
    Same method name, different parameters.

    **Method overriding**

    Runtime
    Child class changes inherited method behavior.

### Overloading vs overriding

| Feature | Overloading | Overriding |
|---|---|---|
| Method name | Same | Same |
| Parameters | Must differ | Same signature |
| Inheritance required | No | Yes |
| Binding | Compile time | Runtime |
| Return type | Can differ if parameters differ | Same or covariant |
| Static methods | Can be overloaded | Hidden, not overridden |

**Important interview question:** Can we overload the main method?

Yes. But the JVM uses the standard `public static void main(String[] args)` entry point to launch a conventional Java application.

---

## Lesson 5: Abstraction

Abstraction means **showing essential functionality while hiding implementation details**.

Think about driving a car.

You use:
- Steering wheel.
- Accelerator.
- Brake.

You don't need to understand every internal engine operation.

Java provides two main mechanisms for abstraction:

1. Abstract classes.
2. Interfaces.

### A. Abstract class
```java
abstract class Payment { abstract void pay(double amount);
 void printReceipt() {
 System.out.println("Receipt generated");
 }
}
class BkashPayment extends Payment {
 @Override
 void pay(double amount) {
 System.out.println("Paid using Bkash: " + amount);
 }
}
public class Main {
 public static void main(String[] args) {
 Payment payment = new BkashPayment();
 payment.pay(1000);
 payment.printReceipt();
 }
}
```
Output:
```text
Paid using Bkash: 1000.0 Receipt generated
```
An abstract class:
- Cannot be instantiated directly.
- Can have abstract and concrete methods.
- Can have constructors and instance variables.
- Can have different access modifiers.

### B. Interface

An interface defines a contract that implementing classes agree to follow.
```java
interface PaymentService { void pay(double amount);
}
class CardPayment implements PaymentService {
 @Override
 public void pay(double amount) {
 System.out.println("Card payment: " + amount);
 }
}
class CashPayment implements PaymentService {
 @Override
 public void pay(double amount) {
 System.out.println("Cash payment: " + amount);
 }
}
```
Usage:
```java
PaymentService payment = new CardPayment(); payment.pay(500);
```
An interface can also contain default methods, static methods and private methods. It can define constants.

### Abstract class vs Interface

| Abstract class | Interface |
|---|---|
| Uses `extends` | Uses `implements` |
| A class extends one class | A class can implement multiple interfaces |
| Can have instance fields | Fields are implicitly public static final |
| Can have constructors | Cannot have constructors |
| Can have concrete methods | Can have default and static methods |
| Useful for shared base behavior and state | Useful for contracts and capabilities |

**Professional interview tip:** Prefer interfaces when you want loosely coupled components. This is especially important in Spring Boot.

## Lesson 6: How OOP is used in Spring Boot

This is where today's learning becomes directly useful for your interview.

Consider a Spring Boot payment application.

A professional structure might look like this:

com.example.payment
    |
    |-- controller | PaymentController.java |
    |-- service | PaymentService.java | PaymentServiceImpl.java |
    |-- repository | PaymentRepository.java |
    |-- entity
           Payment.java

Let's implement a simplified example.

**PaymentService.java**
```java
public interface PaymentService { void pay(double amount);
}
```
**PaymentServiceImpl.java**
```java
import org.springframework.stereotype.Service;
@Service
public class PaymentServiceImpl implements PaymentService {
 @Override
 public void pay(double amount) {
 System.out.println("Payment successful: " + amount);
 }
}
```
**PaymentController.java**
```java
import org.springframework.web.bind.annotation.*;@RestController
@RequestMapping("/payments")
public class PaymentController {
 private final PaymentService paymentService;
 public PaymentController(PaymentService paymentService) {
 this.paymentService = paymentService;
 }
 @PostMapping
 public String makePayment() {
 paymentService.pay(1000);
 return "Success";
 }
}
```
What OOP concepts are being used?

| Concept | Spring Boot example |
|---|---|
| Encapsulation | Private fields and controlled access |
| Inheritance | Extending base classes |
| Polymorphism | PaymentService implementations |
| Abstraction | PaymentService interface |
| Dependency Injection | Constructor injection |

**Very important:** Spring Boot uses these Java concepts to create loosely coupled, maintainable applications.

One more professional concept: Composition.

Instead of making classes inherit from one another unnecessarily, we often build classes by injecting other objects. This is called composition.

For example, `PaymentController` HAS-A `PaymentService`.

---

## Day 1 — Interview assessment

Now let's test whether you understood today's lessons.

Don't search for answers. Try answering from your own understanding.

Try each question before opening the answer key.

1. **What is the difference between a class and an object?**
   - A. Class is an instance; object is a blueprint
   - B. Class is a blueprint; object is an instance
   - C. Both are exactly the same

2. **Which OOP principle protects data using private fields and controlled methods?**
   - A. Inheritance
   - B. Polymorphism
   - C. Encapsulation
   - D. Abstraction

3. **Which keyword is used for class inheritance in Java?**
   - A. implements
   - B. extends
   - C. inherits
   - D. super

4. **Method overriding is an example of which polymorphism?**
   - A. Compile-time
   - B. Runtime
   - C. Static
   - D. Constructor

5. **Can Java classes implement multiple interfaces?**
   - A. Yes
   - B. No

6. **Which is generally preferred for Spring dependency injection?**
   - A. Constructor injection
   - B. Field injection
   - C. Creating dependencies manually

<details>
<summary><strong>Answer key</strong></summary>

1. **B. Class is a blueprint; object is an instance** — A class defines the structure; an object is created from that class.
2. **C. Encapsulation** — Encapsulation protects object state and controls access.
3. **B. extends** — A Java class uses extends to inherit another class.
4. **B. Runtime** — The overridden method is selected at runtime based on the actual object.
5. **A. Yes** — A Java class can implement multiple interfaces.
6. **A. Constructor injection** — Constructor injection makes dependencies explicit and supports immutable fields.

</details>

    **Day 1 knowledge test**

## Day 1 — Practical coding assignment

Required before Day 2

Create a Java console application called `Employee Management`.

**Requirements:**

1. Create an `Employee` class.
2. Add private fields: `id`, `name`, `salary`.
3. Create a constructor.
4. Create getters for the fields.
5. Create a method called `displayInformation()`.
6. Create a `Manager` class that inherits from `Employee`.
7. Override `displayInformation()` inside `Manager`.
8. Create two employee objects and one manager object.
9. Demonstrate runtime polymorphism.

Expected output (example):
```text
Employee ID: 101 Employee Name: Rahim Salary: 30000Manager ID: 102
Manager Name: Karim
Salary: 60000
Position: IT Manager
```

**Bonus challenge:** Create an interface called `Workable` with a `work()` method and implement it in both Employee and Manager.

---

## Your Day 1 completion checklist

- [ ] Understand class and object
- [ ] Understand constructors and this
- [ ] Understand encapsulation
- [ ] Understand inheritance and super
- [ ] Understand polymorphism
- [ ] Understand abstraction and interfaces
- [ ] Understand how OOP is used in Spring Boot
- [ ] Complete Employee Management assignment
- [ ] Complete the interview assessment

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

Tomorrow's lesson:

 Day 2 — Coming next

 Java Collections Framework

- ArrayList vs LinkedList
- HashMap internal working
- HashSet vs TreeSet
- equals() and hashCode()
- Comparable vs Comparator
- ConcurrentHashMap
- Practical coding and advanced interview questions

**Remember:** Our target is not just to finish 30 days of lessons. Our target is to become interview-ready Java Spring Boot developers.

---

[Day 2: Java Collections Framework →](day-02-java-collections-framework.md) · [Back to course contents](../README.md)
