# Day 3 — Java 8+ Features, Lambda Expressions & Stream API

 Day 3 of 30

 Beginner → Advanced

 High interview priority

Today's lesson is extremely important for professional Java and Spring Boot development.

Why?

Modern Spring Boot applications frequently use Java 8+ features to:

- Filter database records.
- Transform API responses.
- Process employee and patient lists.
- Avoid unnecessary loops.
- Write clean and readable code.
- Handle nullable values safely.

**Today's main goal:** Learn to write professional Java code using Lambda Expressions, Functional Interfaces, Stream API and Optional.

## 1. Today's study plan

| Time | Topic |
|---|---|
| 30 min | Java 8 features overview |
| 40 min | Functional interfaces |
| 40 min | Lambda expressions |
| 60 min | Stream API |
| 30 min | map(), filter(), flatMap() |
| 30 min | reduce(), sorted(), groupingBy() |
| 20 min | Optional |
| 30 min | Interview questions and coding |

---

## Lesson 1 — What changed in Java 8?

Before Java 8, we commonly wrote anonymous inner classes and traditional loops.

For example, suppose you want to sort employees by salary.

**Before Java 8:**

```java
Collections.sort(employees, new Comparator() {
    @Override
    public int compare(Employee e1, Employee e2) {
        return Double.compare(
            e1.getSalary(),
            e2.getSalary()
        );
    }
});
```

This code is correct, but unnecessarily lengthy for a simple operation.

**Java 8:**

```java
employees.sort(
    (e1, e2) -> Double.compare(
        e1.getSalary(),
        e2.getSalary()
    )
);
```

Much cleaner!

Java 8 introduced several important features:

- Lambda expressions.
- Functional interfaces.
- Stream API.
- Optional class.
- Method references.
- Default and static methods in interfaces.
- New Date and Time API.

Let's understand each one.

## Lesson 2 — Functional Interfaces

Very important interview topic

A Functional Interface is an interface that has exactly one abstract method.

It can also contain:

- Default methods.
- Static methods.
- Methods inherited from Object.

Example:
```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}
```

Here, `add()` is the only abstract method.

Why do we use Functional Interfaces?

Because Lambda Expressions can provide the implementation of their single abstract method.

### Without Lambda

```java
Calculator calculator = new Calculator() {
    @Override
    public int add(int a, int b) {
        return a + b;
    }
};
System.out.println(calculator.add(10, 20));
```

### With Lambda

```java
Calculator calculator = (a, b) -> a + b;
System.out.println(calculator.add(10, 20));
```

Output:

```text
30
```

Understand the Lambda:

```java
(a, b) -> a + b
```

- `(a, b)` → Method parameters.
- `->` → Lambda operator.
- `a + b` → Method implementation.

 **Visual understanding** **Functional Interface**

 `int add(int a, int b);`

 **Lambda implementation**

 `(a, b) -> a + b`

 **Result**

 `30`

## Four built-in Functional Interfaces

These four are extremely important for interviews.

 **1. Predicate**

 Input → boolean

 Used to check a condition.

```java
Predicate isAdult =
      age -> age >= 18;
  System.out.println(isAdult.test(25));
```

 Output: `true`

 **2. Function**

 Input → Output

 Used to transform one value into another.

```java
Function length =
      name -> name.length();
  System.out.println(length.apply("Rahim"));
```

 Output: `5`

 **3. Consumer**

 Input → No return value

 Used to consume or process a value.

```java
Consumer printer =
      name -> System.out.println(name);
  printer.accept("Rahim");
```

 **4. Supplier**

 No input → Output

 Used to supply or generate a value.

```java
Supplier message =
      () -> "Welcome to Java";
  System.out.println(message.get());
```

### Interview comparison

| Interface | Method | Purpose |
|---|---|---|
| Predicate | test() | Check condition |
| Function | apply() | Transform data |
| Consumer | accept() | Process data |
| Supplier | get() | Supply data |

**Interview question:** What is the difference between Predicate and Function?Answer: Predicate takes an input and returns a boolean. Function takes an input and returns a result, which can be of a different type.

---

## Lesson 3 — Lambda Expressions

A Lambda Expression is a concise way to implement a functional interface.

### Example 1: No parameters

```java
Runnable task = () -> {
    System.out.println("Task running");
};
task.run();
```

### Example 2: One parameter

```java
Consumer greeting =
    name -> System.out.println("Hello " + name);
greeting.accept("Rahim");
```

### Example 3: Multiple parameters

```java
BiFunction add =
    (a, b) -> a + b;
System.out.println(add.apply(10, 20));
```

Output:

```text
30
```

### Example 4: Multiple statements

```java
Function checkSalary = salary -> {
    if (salary >= 50000) {
        return "High Salary";
    } else {
        return "Normal Salary";
    }
};
System.out.println(checkSalary.apply(60000));
```

### Lambda interview questions

- What is a Lambda Expression?
- Why was Lambda introduced in Java 8?
- What is the Lambda operator?
- Can a Lambda Expression work without a Functional Interface?
- Can Lambda Expressions access local variables?
- What is effectively final?

**Important:** A Lambda can access local variables that are final or effectively final. It cannot reassign those captured local variables.

---

## Lesson 4 — Stream API

Most important topic of Day 3

The Stream API is one of the most useful Java features for professional development.

First, understand the problem.

Suppose you have 100 employees and you want to find employees whose salary is greater than 40,000.

### Traditional Java approach

```java
List<Integer> salaries = Arrays.asList(
    20000, 30000, 50000, 60000, 35000
);
List<Integer> result = new ArrayList<>();
for (Integer salary : salaries) {
    if (salary > 40000) {
        result.add(salary);
    }
}
System.out.println(result);
```

Output:

```text
[50000, 60000]
```

### Java Stream API approach

```java
List<Integer> salaries = Arrays.asList(
    20000, 30000, 50000, 60000, 35000
);
List<Integer> result = salaries.stream()
    .filter(salary -> salary > 40000)
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[50000, 60000]
```

Much cleaner!

## What is a Stream?

A Stream is a sequence of elements that supports operations to process data.

Important: A Stream does not store data. It processes data from a source such as a List, Set or array.

There are three main parts:

 **1. Source**

 `employees.stream()`

 **2. Intermediate operations**

 `filter()`, `map()`, `sorted()`, `distinct()`

 **3. Terminal operation**

 `collect()`, `forEach()`, `count()`, `reduce()`

Let's understand the operations one by one.

## 4.1 filter()

`filter()` selects elements that satisfy a condition.

Example:

```java
List<Integer> numbers = Arrays.asList(
    10, 20, 30, 40, 50
);
List<Integer> result = numbers.stream()
    .filter(n -> n > 25)
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[30, 40, 50]
```

Think of filter as a gate.

 **Filter: n greater than 25**

Input `10, 20, 30, 40, 50` → values greater than 25 pass the filter: `30, 40, 50`.

 Result: 30, 40, 50

## 4.2 map()

`map()` transforms each element into another value.

Example: Convert employee names into uppercase.

```java
List<String> names = Arrays.asList(
    "rahim", "karim", "jamal"
);
List<String> result = names.stream()
    .map(name -> name.toUpperCase())
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[RAHIM, KARIM, JAMAL]
```

Another example:

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4);
List<Integer> result = numbers.stream()
    .map(n -> n * n)
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[1, 4, 9, 16]
```

**Remember:**

- `filter()` decides which elements to keep.
- `map()` transforms elements.

## 4.3 sorted()

Sort elements.

```java
List<Integer> numbers = Arrays.asList(
    50, 10, 40, 20, 30
);
List<Integer> result = numbers.stream()
    .sorted()
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[10, 20, 30, 40, 50]
```

Descending order:

```java
List<Integer> result = numbers.stream()
    .sorted(Comparator.reverseOrder())
    .collect(Collectors.toList());
```

## 4.4 distinct()

Removes duplicate elements.

```java
List<Integer> numbers = Arrays.asList(
    10, 20, 10, 30, 20, 40
);
List<Integer> result = numbers.stream()
    .distinct()
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[10, 20, 30, 40]
```

For custom objects, distinct() relies on correctly implemented `equals()` and `hashCode()`.

## 4.5 limit() and skip()

`limit()` takes a maximum number of elements.

`skip()` ignores the first specified number of elements.

```java
List<Integer> numbers = Arrays.asList(
    10, 20, 30, 40, 50
);
List<Integer> result = numbers.stream()
    .skip(2)
    .limit(2)
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[30, 40]
```

This concept is useful for understanding pagination, although database pagination should generally be done at the database level using Spring Data JPA rather than loading everything into memory.

## 4.6 forEach()

Performs an action on every element.

```java
List<String> names = Arrays.asList(
    "Rahim", "Karim", "Jamal"
);
names.stream()
    .forEach(name -> System.out.println(name));
```

You can also use a method reference:

```java
names.forEach(System.out::println);
```

## 4.7 count()

Counts matching elements.

```java
long count = numbers.stream()
    .filter(n -> n > 20)
    .count();
System.out.println(count);
```

## 4.8 anyMatch(), allMatch(), noneMatch()

These operations return boolean values.

```java
List<Integer> numbers = Arrays.asList(10, 20, 30, 40);
boolean result = numbers.stream()
    .anyMatch(n -> n > 35);
System.out.println(result);
```

Output:

```text
true
```

| Method | Meaning |
|---|---|
| anyMatch() | At least one element matches |
| allMatch() | Every element matches |
| noneMatch() | No element matches |

## 4.9 reduce()

Important advanced topic

`reduce()` combines multiple elements into a single result.

Example: Calculate the sum.

```java
List<Integer> numbers = Arrays.asList(
    10, 20, 30, 40
);
int total = numbers.stream()
    .reduce(0, (a, b) -> a + b);
System.out.println(total);
```

Output:

```text
100
```

Understand the calculation:

 **How reduce works**

 Initial value = 0

 0 + 10 = 10

 10 + 20 = 30

 30 + 30 = 60

 60 + 40 = 100

 100

Another example: Find maximum salary.

```java
int max = Arrays.asList(20000, 50000, 30000)
    .stream()
    .reduce(0, Integer::max);
```

You can also use:

```java
int max = Arrays.asList(20000, 50000, 30000)
    .stream()
    .mapToInt(Integer::intValue)
    .max()
    .orElse(0);
```

## 4.10 flatMap()

Frequently asked in interviews

First understand the difference between map and flatMap.

Suppose you have a list containing multiple lists.

```java
List<List<Integer>> numbers = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4),
    Arrays.asList(5, 6)
);
```

Using map:

```java
List<java.util.stream.Stream<Integer>> result = numbers.stream()
    .map(list -> list.stream())
    .collect(Collectors.toList());
```

This creates a collection of streams.

Using flatMap:

```java
List<Integer> result = numbers.stream()
    .flatMap(list -> list.stream())
    .collect(Collectors.toList());
System.out.println(result);
```

Output:

```text
[1, 2, 3, 4, 5, 6]
```

 **Visual difference**

 **Before flatMap**

`[1, 2]`, `[3, 4]`, `[5, 6]`

 **After flatMap**

 **1, 2, 3, 4, 5, 6**

**Interview answer:**

`map()` transforms each element into another element, whereas `flatMap()` transforms each element into a stream and flattens the resulting streams into one stream.

---

## Lesson 5 — Collectors and groupingBy()

In real applications, you often need to group records.

For example, group employees by department.

```java
Map<String, List<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment
        ));
```

This produces a Map where:

- Key = Department name.
- Value = Employees belonging to that department.

Other useful collectors:
```java
// Convert to a Set
Set<String> names = employees.stream()
    .map(Employee::getName)
    .collect(Collectors.toSet());
// Join names
String result = employees.stream()
    .map(Employee::getName)
    .collect(Collectors.joining(", "));
// Count employees
long count = employees.stream()
    .collect(Collectors.counting());
// Calculate average salary
double average = employees.stream()
    .collect(Collectors.averagingDouble(Employee::getSalary));
```

### Advanced: Group employees and count them

```java
Map<String, Long> result =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.counting()
        ));
```

Possible output:

```text
IT = 5
HR = 3
Finance = 4
```

This is a very practical interview problem.

---

## Lesson 6 — Optional Class

Important Spring Boot topic

What is NullPointerException?

Consider:

```java
String name = null;
System.out.println(name.length());
```

This causes:

```text
NullPointerException
```

Java 8 introduced Optional to represent a value that may or may not be present.

### Creating Optional

```java
Optional<String> name =
    Optional.of("Rahim");
```

For a possibly null value:

```java
Optional<String> name =
    Optional.ofNullable(null);
```

### Checking value

```java
if (name.isPresent()) {
    System.out.println(name.get());
}
```

### Using orElse()

```java
String result = name.orElse("Unknown");
System.out.println(result);
```

Output:

```text
Unknown
```

### Using orElseGet()

```java
String result = name.orElseGet(
    () -> "Default Name"
);
```

### Using orElseThrow()

```java
String result = name.orElseThrow(
    () -> new RuntimeException("Name not found")
);
```

### orElse() vs orElseGet()

This is a common interview question.

- `orElse()` evaluates its fallback argument eagerly.
- `orElseGet()` evaluates its Supplier lazily, only when the Optional is empty.

### Optional in Spring Data JPA

You will frequently see:

```java
Optional<Employee> employee =
    employeeRepository.findById(101L);
```

Professional service implementation:

```java
public Employee getEmployee(Long id) {
    return employeeRepository.findById(id)
        .orElseThrow(
            () -> new RuntimeException("Employee not found")
        );
}
```

Later, we will replace the generic RuntimeException with a custom `EmployeeNotFoundException` and handle it globally using `@ControllerAdvice`.

**Important:** Optional is mainly intended as a return type for methods that may not produce a result. Avoid using it indiscriminately for entity fields, method parameters and every nullable variable.

---

## Lesson 7 — Method References

Method references are a shorter way to write certain Lambda Expressions.

Example:

**Lambda:**

```java
names.forEach(name -> System.out.println(name));
```

**Method reference:**

```java
names.forEach(System.out::println);
```

Both do the same thing.

The `::` operator is called the method reference operator.

### Four types of method references

| Type | Example |
|---|---|
| Static method | `Integer::parseInt` |
| Instance method of a particular object | `System.out::println` |
| Instance method of an arbitrary object | `String::toUpperCase` |
| Constructor reference | `ArrayList::new` |

Examples:
```java
// Static method
Function converter =
    Integer::parseInt;
// Instance method
Consumer printer =
    System.out::println;
// Arbitrary object method
Function upper =
    String::toUpperCase;
// Constructor reference
Supplier> listSupplier =
    ArrayList::new;
```

**Interview question:** What is the difference between Lambda and Method Reference?

Answer: A method reference is a shorthand for a Lambda Expression when the Lambda simply invokes an existing method with compatible arguments.

---

## Lesson 8 — Stream API: Internal Working

Now let's move from beginner to professional-level understanding.

### 1. Streams are lazy

Consider:

```java
List<Integer> numbers = Arrays.asList(10, 20, 30);
Stream stream = numbers.stream()
    .filter(n -> {
        System.out.println("Filtering: " + n);
        return n > 15;
    });
System.out.println("Stream created");
```

Output:

```text
Stream created
```

Why didn't filtering happen?

Because intermediate operations such as `filter()` are lazy. They do not process elements until a terminal operation is invoked.

Now add:

```java
stream.forEach(System.out::println);
```

Output:

```text
Filtering: 10
Filtering: 20
20
Filtering: 30
30
```

### 2. Intermediate vs Terminal operations

| Intermediate | Terminal |
|---|---|
| filter() | collect() |
| map() | forEach() |
| flatMap() | count() |
| sorted() | reduce() |
| distinct() | min()/max() |
| limit() | anyMatch() |

A Stream can have only one terminal operation. After a terminal operation, the stream is consumed and cannot be reused.

### 3. Sequential vs Parallel Stream

Sequential:

```java
employees.stream()
    .filter(e -> e.getSalary() > 40000)
    .toList();
```

Parallel:

```java
employees.parallelStream()
    .filter(e -> e.getSalary() > 40000)
    .toList();
```

A parallel stream can process elements concurrently using the ForkJoin framework.

But be careful:

- Parallel streams are not always faster.
- They introduce concurrency considerations.
- Shared mutable state can create bugs.
- Small datasets often do not benefit from parallel execution.

**Interview question:** Should we always use parallelStream() for large data?Answer: No. We should measure performance and consider CPU cost, data size, ordering requirements, thread contention and the work being performed.

---

## Lesson 9 — Professional Employee Management Example

Now combine what you learned into one realistic example.

Imagine a hospital application where you need to process doctors' employee records.

```java
import java.util.*;
import java.util.stream.*;
class Employee {
 private int id;
 private String name;
 private double salary;
 private String department;
 public Employee(
 int id,
 String name,
 double salary,
 String department
 ) {
 this.id = id;
 this.name = name;
 this.salary = salary;
 this.department = department;
 }
 public int getId() {
 return id;
 }
 public String getName() {
 return name;
 }
 public double getSalary() {
 return salary;
 }
 public String getDepartment() {
 return department;
 }
}
public class Main {
 public static void main(String[] args) {
 List<Employee> employees = Arrays.asList(
 new Employee(101, "Rahim", 50000, "IT"),
 new Employee(102, "Karim", 30000, "HR"),
 new Employee(103, "Jamal", 60000, "IT"),
 new Employee(104, "Hasan", 45000, "Finance"),
 new Employee(105, "Sakib", 35000, "HR")
 );
 // 1. Find employees with salary > 40000
 List<Employee> highSalary =
 employees.stream()
 .filter(e -> e.getSalary() > 40000)
 .collect(Collectors.toList());
 // 2. Extract employee names
 List<String> names =
 employees.stream()
 .map(Employee::getName)
 .collect(Collectors.toList());
 // 3. Sort by salary descending
 List<Employee> sorted =
 employees.stream()
 .sorted(
 Comparator.comparingDouble(
 Employee::getSalary
 ).reversed()
 )
 .collect(Collectors.toList());
 // 4. Group by department
 Map<String, List<Employee>> departments =
 employees.stream()
 .collect(Collectors.groupingBy(
 Employee::getDepartment
 ));
 // 5. Calculate average salary
 double average =
 employees.stream()
 .mapToDouble(Employee::getSalary)
 .average()
 .orElse(0);
 // 6. Find highest salary
 Optional<Employee> highest =
 employees.stream()
 .max(Comparator.comparingDouble(
 Employee::getSalary
 ));
 System.out.println("High salary employees:");
 highSalary.forEach(e ->
 System.out.println(e.getName())
 );
 System.out.println("\\nEmployee names:");
 System.out.println(names);
 System.out.println("\\nAverage salary:");
 System.out.println(average);
 System.out.println("\\nDepartments:");
 departments.forEach((department, list) ->
 System.out.println(
 department + " = " + list.size()
 )
 );
 System.out.println("\\nHighest salary employee:");
 highest.ifPresent(e ->
 System.out.println(e.getName())
 );
 }
}
```

Expected important results:

```text
High salary employees:
Rahim
Jamal
Hasan
Employee names:
[Rahim, Karim, Jamal, Hasan, Sakib]
Average salary:
44000.0
Departments:
IT = 2
HR = 2
Finance = 1
Highest salary employee:
Jamal
```

This is the kind of Java code you should become comfortable writing without assistance.

---

## Lesson 10 — How Java 8 features are used in Spring Boot

Consider a real Spring Boot service:

```java
@Service
public class EmployeeService {
    private final EmployeeRepository repository;
    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
    public List<EmployeeDTO> getHighSalaryEmployees() {
        return repository.findAll()
            .stream()
            .filter(e -> e.getSalary() > 40000)
            .map(e -> new EmployeeDTO(
                e.getId(),
                e.getName(),
                e.getSalary()
            ))
            .collect(Collectors.toList());
    }
}
```

Let's understand the business flow:

 **MySQL Database**

 Employee records

 **EmployeeRepository**

 `findAll()`

 **Stream API**

 `filter()` → `map()` → `collect()`

 **EmployeeDTO List**

 Return to REST Controller

One professional improvement: For a large database, don't call `findAll()` and filter every employee in Java. Instead, push filtering into the database using a repository method:

```java
List<Employee> findBySalaryGreaterThan(double salary);
```

Then transform only the returned records using Streams.

This distinction is important in professional interviews: Stream API is for processing data in Java, not a replacement for efficient database queries.

---

## Day 3 — Interview Assessment

Now let's check your understanding. These are common Java developer interview questions.

Try each question before opening the answer key.

1. **What is a Functional Interface?**
   - A. An interface with no methods
   - B. An interface with exactly one abstract method
   - C. An interface with only static methods
   - D. An interface with multiple abstract methods

2. **Which functional interface returns boolean?**
   - A. Function
   - B. Consumer
   - C. Predicate
   - D. Supplier

3. **Which operation transforms elements in a Stream?**
   - A. filter()
   - B. map()
   - C. count()
   - D. forEach()

4. **What does flatMap() do?**
   - A. Sorts elements
   - B. Removes duplicates
   - C. Flattens nested streams
   - D. Counts elements

5. **Which operation triggers Stream processing?**
   - A. filter()
   - B. map()
   - C. sorted()
   - D. collect()

6. **What does Optional.ofNullable(null) return?**
   - A. NullPointerException
   - B. Empty Optional
   - C. String null
   - D. Null

7. **Which method combines stream elements into one result?**
   - A. filter()
   - B. map()
   - C. reduce()
   - D. distinct()

8. **Which functional interface takes no input and returns a value?**
   - A. Consumer
   - B. Predicate
   - C. Supplier
   - D. Function

9. **Can a Java Stream be reused after a terminal operation?**
   - A. Yes
   - B. No

10. **Which Java feature provides a concise reference to an existing method?**
   - A. Inheritance
   - B. Method Reference
   - C. Encapsulation
   - D. Serialization

<details>
<summary><strong>Answer key</strong></summary>

1. **B. An interface with exactly one abstract method** — A functional interface has exactly one abstract method. It can also have default and static methods.
2. **C. Predicate** — Predicate uses test() and returns boolean.
3. **B. map()** — map() transforms each element into another value.
4. **C. Flattens nested streams** — flatMap transforms and flattens nested streams into one stream.
5. **D. collect()** — collect() is a terminal operation. Intermediate operations are lazy.
6. **B. Empty Optional** — It returns Optional.empty(). Optional.of(null), by contrast, throws NullPointerException.
7. **C. reduce()** — reduce() combines elements into a single result.
8. **C. Supplier** — Supplier provides a value through get() without taking an argument.
9. **B. No** — A stream is consumed by a terminal operation and cannot be reused.
10. **B. Method Reference** — Method references use the :: operator.

</details>

 **Day 3 technical test**

## Day 3 — Practical Coding Assignment

Required assignment

Build an **Employee Data Processing Application**.

Create at least 10 employee records with these fields:

```text
id
name
salary
department
age
```

### Requirements

- Find employees whose salary is greater than 40,000 using `filter()`.
- Extract employee names using `map()`.
- Convert all employee names into uppercase.
- Sort employees by salary descending.
- Find the highest-paid employee using `max()`.
- Calculate average salary using `average()`.
- Group employees by department using `groupingBy()`.
- Count employees in each department.
- Find employees whose age is greater than 30.
- Find unique department names using `distinct()`.

### Advanced challenges

- Find the second-highest salary.
- Find the highest-paid employee in each department.
- Convert a list of employee department lists into one flat list using `flatMap()`.
- Use Optional to handle an employee that does not exist.
- Sort employees by department and then salary.

**Bonus interview question:** What is the difference between `map()` and `flatMap()`? Explain with your own example.

---

## Day 3 completion tracker

- [ ] Understand Java 8 features
- [ ] Understand Functional Interfaces
- [ ] Practice Predicate, Function, Consumer and Supplier
- [ ] Understand Lambda Expressions
- [ ] Understand filter() and map()
- [ ] Understand flatMap() and reduce()
- [ ] Understand Collectors and groupingBy()
- [ ] Understand Optional
- [ ] Understand Method References
- [ ] Understand Stream internal working
- [ ] Complete 10 interview questions
- [ ] Complete Employee Data Processing assignment

## Tomorrow — Day 4: Java Exception Handling, Multithreading & SOLID Principles

 Day 4 of 30

 Professional Java Programming

 1. Checked vs unchecked exceptions.

 2. try, catch, finally, throw and throws.

 3. Custom exception classes.

 4. Exception propagation.

 5. Thread and Runnable.

 6. ExecutorService and thread pools.

 7. Synchronization and race conditions.

 8. SOLID principles.

 9. Practical coding and advanced interview questions.

**My advice:** Don't rush through Day 3. Spend extra time on `filter()`, `map()`, `flatMap()`, `reduce()` and `groupingBy()`. These are especially valuable when working with Spring Boot services and DTO transformations.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 2: Java Collections Framework](day-02-java-collections-framework.md) · [Day 4: Exception Handling, Multithreading & SOLID →](day-04-exception-handling-multithreading-and-solid.md) · [Back to course contents](../README.md)
