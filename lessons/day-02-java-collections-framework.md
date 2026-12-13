# Day 2 — Java Collections Framework

 Day 2 of 30

 Beginner → Advanced

 High interview priority

Today's topic is extremely important for Java Spring Boot interviews.

Why?

Because Spring Boot applications frequently use collections to:

- Store employee and patient records.
- Process API responses.
- Remove duplicate records.
- Search and filter data.
- Manage cached data.
- Handle concurrent requests.

**Today's target:** Understand Java Collections deeply, write code independently, and explain how collections work internally.

## 1. Today's study plan

| Time | Topic |
|---|---|
| 30 min | Collection Framework overview |
| 40 min | List: ArrayList vs LinkedList |
| 40 min | Set: HashSet vs TreeSet |
| 60 min | Map: HashMap internal working |
| 30 min | equals() and hashCode() |
| 30 min | Comparable vs Comparator |
| 30 min | ConcurrentHashMap |
| 40 min | Coding and interview assessment |

## 2. What is the Java Collections Framework?

Imagine you are developing a hospital management application.

You need to store:

- 1000 patient records.
- 500 doctor records.
- 300 appointment records.

Would you create 1800 separate variables?Of course not!

You need a data structure that can store and manage multiple objects.

This is where Java Collections come in.

The Java Collections Framework provides interfaces and classes to store, retrieve, manipulate and process groups of objects.

### Main collection interfaces

| Interface | Purpose | Example |
|---|---|---|
| List | Ordered collection, duplicates allowed | ArrayList |
| Set | Unique elements | HashSet |
| Queue | Processing elements in a sequence | PriorityQueue |
| Deque | Insertion and removal at both ends | ArrayDeque |
| Map | Key-value pairs, unique keys | HashMap |

**Important interview point:** Map is part of the Collections Framework, but it does not extend the `Collection` interface.

---

## 3. List — ArrayList vs LinkedList

A List:

- Maintains element order.
- Allows duplicate values.
- Supports index-based access.

Example:
```java
List<String> names = new ArrayList<>();
names.add("Rahim");
names.add("Karim");
names.add("Rahim");
System.out.println(names);
```

Output:

```text
[Rahim, Karim, Rahim]
```

### A. ArrayList

ArrayList uses a dynamically resizable array internally.

Example:

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add("Rahim");
        employees.add("Karim");
        employees.add("Jamal");
        System.out.println(employees.get(1));
        employees.remove("Karim");
        System.out.println(employees);
    }
}
```

Output:

```text
Karim
[Rahim, Jamal]
```

**How does ArrayList work internally?**

Suppose we add:

```java
list.add("A");
list.add("B");
list.add("C");
```

Conceptually, the internal array looks like:

 **ArrayList internal structure**

```text
Index:   0     1     2     3
Value:   A     B     C     (empty)
```

 Simplified illustration: actual capacity and growth depend on implementation and construction.

When the internal array becomes full:

- A larger array is allocated.
- Existing elements are copied.
- The new element is inserted.

In modern Java implementations, ArrayList typically grows by approximately 50% when it needs to expand its capacity, though this is an implementation detail.

### ArrayList time complexity

| Operation | Time complexity |
|---|---|
| get(index) | O(1) |
| add(element) at end | O(1) amortized |
| add(index, element) | O(n) |
| remove(index) | O(n) |
| Search by value | O(n) |

### B. LinkedList

LinkedList uses nodes connected through references.

Each node stores:

- Data.
- Reference to the previous node.
- Reference to the next node.

Example:

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        LinkedList employees = new LinkedList<>();
        employees.add("Rahim");
        employees.add("Karim");
        employees.add("Jamal");
        employees.addFirst("Manager");
        employees.addLast("Director");
        System.out.println(employees);
    }
}
```

Output:

```text
[Manager, Rahim, Karim, Jamal, Director]
```

LinkedList is doubly linked.

That means:

```text
Node A  Node B  Node C
```

### ArrayList vs LinkedList

| Feature | ArrayList | LinkedList |
|---|---|---|
| Internal structure | Dynamic array | Doubly linked list |
| Random access | Fast O(1) | O(n) |
| Add at end | Amortized O(1) | O(1) |
| Add/remove at known node | Usually O(n) shifting | O(1) relinking |
| Memory | Generally less | More due to node references |
| Search by value | O(n) | O(n) |

**Important:** LinkedList insertion/removal is O(1) only when you already have the relevant node/iterator position. Finding an arbitrary position still takes O(n).

Interview question

**Q: Which one would you use in a real Spring Boot application, ArrayList or LinkedList?**

My recommendation: ArrayList for most ordinary list operations because it offers fast random access and generally better memory locality. Don't choose LinkedList just because you expect frequent insertions; benchmark the actual workload.

---

## 4. Set — HashSet vs LinkedHashSet vs TreeSet

A Set stores unique elements.

For example, in a hospital system, you might want to maintain a unique list of patient registration numbers.

```java
Set<String> patientIds = new HashSet<>();
patientIds.add("P101");
patientIds.add("P102");
patientIds.add("P101");
patientIds.add("P103");
System.out.println(patientIds);
```

Output (order is not guaranteed):

```text
[P101, P102, P103]
```

Notice that `P101` appears only once.

### Three important Set implementations

 **HashSet**

 No guaranteed iteration order. Uses hashing.

 **LinkedHashSet**

 Maintains insertion order.

 **TreeSet**

 Maintains sorted order.

### A. HashSet

```java
Set<Integer> numbers = new HashSet<>();
numbers.add(50);
numbers.add(10);
numbers.add(30);
numbers.add(10);
System.out.println(numbers);
```

The duplicate 10 is removed. The iteration order is unspecified.

### B. LinkedHashSet

```java
Set<Integer> numbers = new LinkedHashSet<>();
numbers.add(50);
numbers.add(10);
numbers.add(30);
numbers.add(10);
System.out.println(numbers);
```

Output:

```text
[50, 10, 30]
```

Insertion order is maintained.

### C. TreeSet

```java
Set<Integer> numbers = new TreeSet<>();
numbers.add(50);
numbers.add(10);
numbers.add(30);
numbers.add(10);
System.out.println(numbers);
```

Output:

```text
[10, 30, 50]
```

TreeSet sorts elements using their natural ordering or a supplied Comparator.

### Comparison

| Feature | HashSet | LinkedHashSet | TreeSet |
|---|---|---|---|
| Duplicates | No | No | No |
| Order | No guarantee | Insertion order | Sorted |
| Internal structure | Hash table | Hash table + linked ordering | Red-Black tree |
| Add/search | Average O(1) | Average O(1) | O(log n) |
| Allows null | One null | One null | Generally no null with natural ordering |

**Interview question:** When would you use TreeSet instead of HashSet?Answer: When I need unique elements maintained in sorted order, or when I need operations such as `first()`, `last()`, `higher()` and `lower()`.

---

## 5. Map — HashMap (Most Important Topic)

Very high interview priority

Map stores data as key-value pairs.

Real-world example:

In a hospital application:

| Patient ID (Key) | Patient Name (Value) |
|---|---|
| 101 | Rahim |
| 102 | Karim |
| 103 | Jamal |

Java implementation:
```java
Map<Integer, String> patients = new HashMap<>();
patients.put(101, "Rahim");
patients.put(102, "Karim");
patients.put(103, "Jamal");
System.out.println(patients.get(102));
```

Output:

```text
Karim
```

### Important Map implementations

| Implementation | Behavior |
|---|---|
| HashMap | No guaranteed order |
| LinkedHashMap | Maintains insertion order by default |
| TreeMap | Sorted by key |
| Hashtable | Legacy synchronized map |
| ConcurrentHashMap | Designed for concurrent access |

### HashMap internal working

This is one of the most frequently asked Java interview questions.

Let's understand it step by step.

Suppose:

```java
Map<Integer, String> map = new HashMap<>();
map.put(101, "Rahim");
map.put(102, "Karim");
map.put(103, "Jamal");
```

How does Java store these values internally?

**Step 1 — Calculate hash**

When you insert a key, Java calculates a hash value using the key's `hashCode()`.

Simplified concept:

```java
int hash = key.hashCode();
```

The actual HashMap implementation performs additional hash spreading.

**Step 2 — Calculate bucket index**

HashMap calculates the bucket index from the hash and internal table capacity.

Conceptually:

```java
int index = (capacity - 1) & hash;
```

This formula assumes a power-of-two table capacity and represents the simplified indexing calculation.

**Step 3 — Store the key-value pair**

The entry is stored in the calculated bucket.

**Step 4 — Handle collisions**

What happens if two different keys produce the same bucket index?

This is called a hash collision.

Example:

```text
Bucket 0 → null
Bucket 1 → Entry A → Entry B
Bucket 2 → Entry C
Bucket 3 → null
```

Java HashMap handles collisions using linked nodes and can convert a sufficiently large collision bin into a balanced Red-Black tree under appropriate conditions.

In modern Java implementations, treeification generally requires a bin to reach 8 nodes, and the table capacity must be at least 64.

**Step 5 — Retrieve data**

When you call:

```java
map.get(101);
```

Java:

- Calculates the hash.
- Finds the bucket.
- Checks the key.
- Uses `equals()` to identify the matching key.
- Returns the corresponding value.

### HashMap important properties

- Allows one null key.
- Allows multiple null values.
- Does not guarantee iteration order.
- Not thread-safe for concurrent structural modifications.
- Average get/put performance is O(1), assuming good hash distribution.

### HashMap interview question

**Q: What happens if two different keys have the same hashCode()?**

Answer:

A collision occurs. HashMap stores both entries in the same bucket. It uses `equals()` to distinguish between the keys. Depending on the bucket size and table capacity, entries are organized using a linked structure or a Red-Black tree.

This answer is much better than simply saying HashMap uses hashing.

---

## 6. equals() and hashCode() — Extremely Important

These two methods are directly connected to HashMap and HashSet.

Let's understand a common problem.

```java
class Employee {
    int id;
    String name;
    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

Now:

```java
Employee e1 = new Employee(101, "Rahim");
Employee e2 = new Employee(101, "Rahim");
System.out.println(e1.equals(e2));
```

Output:

```text
false
```

Why?

Because the class has not overridden `equals()`. The inherited Object implementation compares object identity.

Even though the employee data is the same, these are two different objects.

### Correct implementation

```java
import java.util.Objects;
class Employee {
    private int id;
    private String name;
    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Employee)) return false;
        Employee employee = (Employee) obj;
        return id == employee.id;
    }
    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

Now:

```java
Employee e1 = new Employee(101, "Rahim");
Employee e2 = new Employee(101, "Karim");
System.out.println(e1.equals(e2));
```

Output:

```text
true
```

We compare only the employee ID because we have decided that employee ID uniquely identifies an employee.

### The most important contract

Java requires:

- If two objects are equal according to `equals()`, they must have the same `hashCode()`.
- If two objects have the same `hashCode()`, they do not necessarily have to be equal.
- If an object's equality-relevant fields change, its hash code may change. Avoid mutating such fields while the object is used as a HashMap key or HashSet element.

 **Remember this for interviews** equals() = true

 ↓

 hashCode() must be equal

 **But:**

 hashCode() equal

 ↓

 equals() may be false

**Professional interview question:** What happens if you override equals() but not hashCode()?

Answer: Equal objects may produce different hash codes. HashMap and HashSet may then treat logically equal objects as belonging to different buckets, violating the expected collection behavior.

---

## 7. Comparable vs Comparator

Suppose you have 100 employees and want to sort them by salary.

Java provides two important approaches.

### A. Comparable

Comparable defines the natural ordering of objects.

It uses:

```java
compareTo()
```

Example:

```java
import java.util.*;
class Employee implements Comparable<Employee> {
    int id;
    String name;
    double salary;
    Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }
    @Override
    public int compareTo(Employee other) {
        return Double.compare(this.salary, other.salary);
    }
}
public class Main {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee(1, "Rahim", 50000));
        employees.add(new Employee(2, "Karim", 30000));
        employees.add(new Employee(3, "Jamal", 40000));
        Collections.sort(employees);
        for (Employee e : employees) {
            System.out.println(e.name + " " + e.salary);
        }
    }
}
```

Output:

```text
Karim 30000.0
Jamal 40000.0
Rahim 50000.0
```

### B. Comparator

Comparator provides an external or alternative sorting strategy.

Example:

```java
employees.sort(
    Comparator.comparingDouble(e -> e.salary)
);
```

Sort by name:

```java
employees.sort(
    Comparator.comparing(e -> e.name)
);
```

Sort by salary descending:

```java
employees.sort(
    Comparator.comparingDouble(
        (Employee e) -> e.salary
    ).reversed()
);
```

### Comparison

| Comparable | Comparator |
|---|---|
| `compareTo()` | `compare()` |
| Natural ordering | Custom ordering |
| Implemented in the class | Can be defined externally |
| Usually one natural ordering | Multiple sorting strategies |

**Spring Boot real-world use:** Sorting employee records by name, salary, joining date or department.

---

## 8. ConcurrentHashMap

Advanced interview topic

Imagine your Spring Boot application has 500 users accessing shared data simultaneously.

Multiple threads may read and update the same map.

A normal HashMap is not designed for concurrent modification by multiple threads without external synchronization.

ConcurrentHashMap is designed for concurrent access.

Example:

```java
import java.util.concurrent.*;
public class Main {
    public static void main(String[] args) {
        ConcurrentHashMap map =
                new ConcurrentHashMap<>();
        map.put(101, "Rahim");
        map.put(102, "Karim");
        map.putIfAbsent(103, "Jamal");
        System.out.println(map);
    }
}
```

### How does it work?

Modern Java ConcurrentHashMap uses techniques such as:

- CAS (Compare-And-Swap).
- Synchronization on individual bins when needed.
- Volatile reads and other concurrency mechanisms.

Unlike older Java implementations, modern ConcurrentHashMap does not use a fixed array of segment locks.

### HashMap vs ConcurrentHashMap

| Feature | HashMap | ConcurrentHashMap |
|---|---|---|
| Thread safety | No | Yes, for concurrent operations |
| Null key | One allowed | Not allowed |
| Null value | Allowed | Not allowed |
| Concurrent access | Requires external coordination for writes | Designed for concurrent access |
| Performance | Fast for ordinary single-threaded use | Optimized for concurrent access |

**Interview question:** Why does ConcurrentHashMap not allow null keys or values?Answer: Because concurrent retrieval methods may return null to indicate the absence of a mapping. Allowing null values would make it ambiguous whether a key is absent or mapped to null.

---

## 9. Other important Collections interview topics

### Queue and PriorityQueue

Queue generally follows FIFO (First In, First Out).

Example: Hospital patients waiting for service.

```java
Queue patients = new LinkedList<>();
patients.offer("Rahim");
patients.offer("Karim");
patients.offer("Jamal");
System.out.println(patients.poll());
System.out.println(patients.peek());
```

Output:

```text
Rahim
Karim
```

- `offer()` → Adds an element.
- `poll()` → Removes and returns the head, or null if empty.
- `peek()` → Returns the head without removing it, or null if empty.

PriorityQueue processes elements according to priority rather than insertion order.
```java
PriorityQueue queue = new PriorityQueue<>();
queue.add(50);
queue.add(10);
queue.add(30);
while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
```

Output:

```text
10
30
50
```

### Useful Java Collections methods

| Method | Purpose |
|---|---|
| `add()` | Add element |
| `remove()` | Remove element |
| `contains()` | Check element |
| `size()` | Number of elements |
| `isEmpty()` | Check emptiness |
| `clear()` | Remove all elements |
| `sort()` | Sort list |
| `Collections.reverse()` | Reverse list |
| `Collections.max()` | Find maximum |
| `Collections.min()` | Find minimum |

## 10. Collections in real Spring Boot applications

Let's connect today's knowledge to your upcoming backend development.

Suppose you have an Employee REST API.

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {
    private final EmployeeService employeeService;
    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }
    @GetMapping
    public List<Employee> getEmployees() {
        return employeeService.getAllEmployees();
    }
}
```

Service:

```java
@Service
public class EmployeeService {
    public List<Employee> getAllEmployees() {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee(101, "Rahim"));
        employees.add(new Employee(102, "Karim"));
        return employees;
    }
}
```

Notice:

```java
public List<Employee> getAllEmployees()
```

Why do we use `List` instead of `ArrayList` in the method return type?

Because we program to an interface rather than a concrete implementation.

This makes the code more flexible. The implementation can later change to another List implementation without changing the method contract.

Other examples:

- `Set` for unique permissions.
- `Map` for configuration or lookup data.
- `ConcurrentHashMap` for shared concurrent data.
- `Queue` for processing tasks.

In Spring Data JPA, you will also commonly see:
```java
List<Employee> findByDepartmentId(Long departmentId);
```

---

## 11. Day 2 interview assessment

Now let's check your understanding.

These questions are designed around actual Java developer interview concepts.

Try each question before opening the answer key.

1. **Which Java collection allows duplicates and maintains insertion order?**
   - A. HashSet
   - B. ArrayList
   - C. TreeSet
   - D. HashMap

2. **What is the average time complexity of HashMap get()?**
   - A. O(n)
   - B. O(log n)
   - C. O(1)
   - D. O(n²)

3. **What happens when two HashMap keys have the same hash bucket index?**
   - A. One key is deleted
   - B. Collision occurs
   - C. Application always crashes
   - D. Both values are merged

4. **Which collection maintains insertion order and prevents duplicates?**
   - A. HashSet
   - B. TreeSet
   - C. LinkedHashSet
   - D. ArrayList

5. **If equals() returns true, what must be true about hashCode()?**
   - A. They must be different
   - B. They must be equal
   - C. Both must be zero
   - D. No requirement

6. **Which is generally best for frequent index-based retrieval?**
   - A. LinkedList
   - B. ArrayList
   - C. TreeSet
   - D. PriorityQueue

7. **Which interface defines compareTo()?**
   - A. Comparator
   - B. Comparable
   - C. Collection
   - D. Iterable

8. **Which Map is designed for concurrent access?**
   - A. HashMap
   - B. TreeMap
   - C. ConcurrentHashMap
   - D. LinkedHashMap

<details>
<summary><strong>Answer key</strong></summary>

1. **B. ArrayList** — ArrayList maintains insertion order and allows duplicates.
2. **C. O(1)** — Average O(1), assuming a good distribution of hashes.
3. **B. Collision occurs** — HashMap handles collisions using bucket nodes and, when appropriate, tree bins.
4. **C. LinkedHashSet** — LinkedHashSet maintains insertion order and uniqueness.
5. **B. They must be equal** — Equal objects must have equal hash codes.
6. **B. ArrayList** — ArrayList provides O(1) indexed access.
7. **B. Comparable** — Comparable defines compareTo().
8. **C. ConcurrentHashMap** — ConcurrentHashMap supports concurrent operations.

</details>

 **Day 2 knowledge test**

## 12. Day 2 practical coding assignment

Required assignment

Build a small Employee Collection Management application.

**Requirements:**

- Create an Employee class with `id`, `name`, `salary` and `department`.
- Store employees using ArrayList.
- Find employees with salary greater than 40,000.
- Sort employees by salary.
- Create a HashSet to store unique department names.
- Create a HashMap to store employees using employee ID as the key.
- Demonstrate Comparator by sorting employees by name.
- Override equals() and hashCode() using employee ID.
- Demonstrate duplicate removal using HashSet.

Expected output:
```text
All Employees:
101 Rahim 50000 IT
102 Karim 30000 HR
103 Jamal 60000 IT
104 Hasan 45000 Finance
Employees with salary > 40000:
Rahim
Jamal
Hasan
Departments:
IT
HR
Finance
Employees sorted by salary:
Karim
Hasan
Rahim
Jamal
```

**Advanced challenge:**

Create two threads that update a shared ConcurrentHashMap. Demonstrate `putIfAbsent()` and `computeIfAbsent()`.

---

## 13. Day 2 completion tracker

- [ ] Understand Collection Framework hierarchy
- [ ] Understand ArrayList and LinkedList
- [ ] Understand HashSet and TreeSet
- [ ] Understand HashMap internal working
- [ ] Understand equals() and hashCode() contract
- [ ] Understand Comparable and Comparator
- [ ] Understand ConcurrentHashMap
- [ ] Complete the 8-question assessment
- [ ] Complete Employee Collection Management assignment

## Tomorrow: Day 3 — Java 8+ Features and Stream API

 Day 3 of 30

 Java 8, Lambda Expressions and Stream API

 1. Functional interfaces.

 2. Lambda expressions.

 3. Predicate, Function, Consumer and Supplier.

 4. Stream API.

 5. filter(), map(), flatMap(), reduce().

 6. Optional class.

 7. Method references.

 8. Real-world employee data processing.

 9. Advanced Java interview questions.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

Remember: Understanding HashMap internals, equals/hashCode and collections complexity is particularly valuable in Java backend interviews. Don't skip those topics!

---

[← Day 1: Java OOP Fundamentals](day-01-java-oop-fundamentals.md) · [Day 3: Java 8+, Lambda Expressions & Stream API →](day-03-java-8-lambda-and-stream-api.md) · [Back to course contents](../README.md)
