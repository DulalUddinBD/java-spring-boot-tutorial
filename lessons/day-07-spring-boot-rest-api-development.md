# Day 7 — Spring Boot REST API Development

30-Day Interview Preparation Day 7 of 30

Today we'll learn how to build a **professional REST API using Spring Boot**, step by step, with a Hospital Management System example.

By the end of this lesson, you should be able to create Patient CRUD APIs, validate incoming data, return proper HTTP status codes, and handle errors globally.

## 1. What is a REST API?

REST stands for **Representational State Transfer**. It is an architectural style for building web services.

Imagine a hospital application:

- Java Swing desktop application sends a request.
- Spring Boot receives the request.
- Spring Boot processes it.
- Oracle/MySQL stores or retrieves the data.
- Spring Boot sends a response, usually JSON.

 **REST API communication** **Client** Swing / React / Mobile / Postman

 HTTP request and JSON response

 **Spring Boot REST Controller**

 **Service Layer — Business Logic**

 **Repository — Database Operations**

 **Oracle / MySQL Database**

## 2. HTTP methods — very important for interviews

HTTP methods tell the server what operation the client wants.

| Method | Purpose | Example |
|---|---|---|
| GET | Read data | Get patient |
| POST | Create data | Add patient |
| PUT | Replace/update a resource | Update patient |
| PATCH | Partially update a resource | Update phone |
| DELETE | Delete data | Delete patient |

### PUT vs PATCH — interview favorite

Suppose a patient has:

```json
{
  "id": 101,
  "name": "Rahim",
  "age": 35,
  "phone": "01711111111"
}
```

**PUT:** Send the complete updated representation.

```json
{
  "name": "Rahim",
  "age": 36,
  "phone": "01822222222"
}
```

**PATCH:** Send only the field that should change.

```json
{
  "phone": "01822222222"
}
```

Remember: PUT generally represents replacement; PATCH represents partial modification.

## 3. Spring Boot mapping annotations

These annotations map HTTP requests to Java methods.

```java
@RestController
@RequestMapping("/api/patients")
public class PatientController {
    @GetMapping
    public String getAllPatients() {
        return "All patients";
    }
    @GetMapping("/{id}")
    public String getPatient(@PathVariable Long id) {
        return "Patient ID: " + id;
    }
    @PostMapping
    public String savePatient() {
        return "Patient saved";
    }
    @PutMapping("/{id}")
    public String updatePatient(@PathVariable Long id) {
        return "Patient updated: " + id;
    }
    @PatchMapping("/{id}")
    public String patchPatient(@PathVariable Long id) {
        return "Patient partially updated: " + id;
    }
    @DeleteMapping("/{id}")
    public String deletePatient(@PathVariable Long id) {
        return "Patient deleted: " + id;
    }
}
```

`@RestController` combines `@Controller` and `@ResponseBody`. Return values are written to the HTTP response body, commonly as JSON.

## 4. @PathVariable vs @RequestParam

This is a very common interview question.

**@PathVariable** gets a value from the URL path.

```java
@GetMapping("/{id}")
public String getPatient(@PathVariable Long id) {
    return "Patient ID: " + id;
}
```

Request:

```http
GET /api/patients/101
```

**@RequestParam** gets a value from the URL query string.

```java
@GetMapping("/search")
public String searchPatient(
        @RequestParam String name,
        @RequestParam(required = false) Integer age) {
    return "Name: " + name + ", Age: " + age;
}
```

Request:

```http
GET /api/patients/search?name=Rahim&age=35
```

| Annotation | Value comes from | Example |
|---|---|---|
| `@PathVariable` | URL path | `/patients/101` |
| `@RequestParam` | Query string | `?name=Rahim` |
| `@RequestBody` | HTTP request body | JSON object |

## 5. @RequestBody — receive JSON

Suppose a client sends this JSON:

```json
{
  "name": "Rahim",
  "age": 35,
  "phone": "01711111111"
}
```

Spring Boot converts JSON into a Java object using its HTTP message converters (commonly Jackson).

```java
@PostMapping
public String savePatient(@RequestBody Patient patient) {
    return "Saved: " + patient.getName();
}
```

The conversion happens automatically. You don't need to manually parse JSON.

## 6. DTO vs Entity — professional development concept

DTO means **Data Transfer Object**.

An Entity represents database data. A DTO represents the data your API accepts or returns.

Why should we use DTOs?

- Avoid exposing internal database structure.
- Prevent clients from changing protected fields such as database IDs or account status.
- Control exactly which information is returned.
- Keep API contracts independent of database changes.

For example, your database entity might contain:
```java
@Entity
public class Patient {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Integer age;
    private String phone;
    private String internalNotes;
    private boolean active;
    // Getters and setters
}
```

But the client should not necessarily see `internalNotes`.

Create separate DTOs:

**PatientRequest.java**

```java
public class PatientRequest {
    @NotBlank(message = "Patient name is required")
    private String name;
    @NotNull(message = "Age is required")
    @Min(value = 0, message = "Age cannot be negative")
    @Max(value = 150, message = "Invalid age")
    private Integer age;
    @NotBlank(message = "Phone is required")
    private String phone;
    // Getters and setters
}
```

**PatientResponse.java**

```java
public class PatientResponse {
    private Long id;
    private String name;
    private Integer age;
    private String phone;
    // Getters and setters
}
```

Notice that the request does not contain `id`, `active`, or `internalNotes`. The response also excludes internal notes.

## 7. ResponseEntity — control the HTTP response

`ResponseEntity` allows you to control:

- Response body
- HTTP status code
- HTTP headers

Example:
```java
@GetMapping("/{id}")
public ResponseEntity<String> getPatient(
        @PathVariable Long id) {
    return ResponseEntity.ok("Patient ID: " + id);
}
```

Useful HTTP status codes:

| Status | Meaning | When to use |
|---|---|---|
| 200 | OK | Successful GET/update |
| 201 | Created | Successfully created |
| 204 | No Content | Successful delete without body |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Insufficient permission |
| 404 | Not Found | Patient doesn't exist |
| 500 | Internal Server Error | Unexpected server error |

Example of a create response:
```java
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(patientResponse);
```

## 8. Validation with @Valid

Imagine someone sends this request:

```json
{
  "name": "",
  "age": -5,
  "phone": ""
}
```

We should reject it before saving to the database.

Add the validation dependency if it isn't already present:

```text
org.springframework.boot
    spring-boot-starter-validation
```

We already added validation annotations to `PatientRequest`.

Now use `@Valid` in the controller:

```java
@PostMapping
public ResponseEntity<Void> createPatient(
        @Valid @RequestBody PatientRequest request) {
    // Service call goes here
    return ResponseEntity.status(HttpStatus.CREATED).build();
}
```

**What happens internally?**

- Client sends JSON.
- Spring converts JSON into `PatientRequest`.
- `@Valid` triggers Bean Validation.
- If validation fails, Spring throws `MethodArgumentNotValidException`.
- The request is rejected before the controller method completes.

## 9. Global exception handling

Without global exception handling, every controller may need its own try-catch blocks.

Instead, use `@RestControllerAdvice`.

First create a custom exception:

**PatientNotFoundException.java**

```java
public class PatientNotFoundException
        extends RuntimeException {
    public PatientNotFoundException(Long id) {
        super("Patient not found with ID: " + id);
    }
}
```

Then create a global handler:

**GlobalExceptionHandler.java**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(PatientNotFoundException.class)
    public ResponseEntity<String> handlePatientNotFound(
            PatientNotFoundException ex) {
        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return ResponseEntity
                .badRequest()
                .body(errors);
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneralException(
            Exception ex) {
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("An unexpected error occurred");
    }
}
```

Now errors are handled centrally.

Example validation response:

```json
{
  "name": "Patient name is required",
  "age": "Age cannot be negative",
  "phone": "Phone is required"
}
```

In a production application, use a consistent error-response DTO and log unexpected exceptions. Avoid returning stack traces or internal exception details to clients.

---

## 10. Build a complete Patient CRUD REST API

Let's combine today's concepts into one practical project.

Practical project **Hospital Management System — Patient API**

### Project structure

```text
src/main/java/com/hospital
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
├── dto
│   ├── PatientRequest.java
│   └── PatientResponse.java
│
└── exception
    ├── PatientNotFoundException.java
    └── GlobalExceptionHandler.java
```

### Step 1 — Entity

```java
@Entity
@Table(name = "PATIENT")
public class Patient {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Integer age;
    private String phone;
    // Getters and setters
}
```

*Note:* `GenerationType.IDENTITY` depends on database support. For Oracle, sequence-based ID generation is often more appropriate.

### Step 2 — Repository

```java
@Repository
public interface PatientRepository
        extends JpaRepository<Patient, Long> {
}
```

Spring Data JPA automatically provides methods such as:

```java
save()
findById()
findAll()
deleteById()
existsById()
```

You don't need to write basic CRUD SQL manually.

### Step 3 — Service

```java
@Service
public class PatientService {
    private final PatientRepository repository;
    public PatientService(PatientRepository repository) {
        this.repository = repository;
    }
    public List<PatientResponse> getAllPatients() {
        return repository.findAll()
                .stream()
                .map(this::toResponse)
                .toList();
    }
    public PatientResponse getPatient(Long id) {
        Patient patient = repository.findById(id)
                .orElseThrow(() ->
                    new PatientNotFoundException(id));
        return toResponse(patient);
    }
    public PatientResponse createPatient(PatientRequest request) {
        Patient patient = new Patient();
        patient.setName(request.getName());
        patient.setAge(request.getAge());
        patient.setPhone(request.getPhone());
        Patient saved = repository.save(patient);
        return toResponse(saved);
    }
    public PatientResponse updatePatient(
            Long id, PatientRequest request) {
        Patient patient = repository.findById(id)
                .orElseThrow(() ->
                    new PatientNotFoundException(id));
        patient.setName(request.getName());
        patient.setAge(request.getAge());
        patient.setPhone(request.getPhone());
        return toResponse(repository.save(patient));
    }
    public void deletePatient(Long id) {
        if (!repository.existsById(id)) {
            throw new PatientNotFoundException(id);
        }
        repository.deleteById(id);
    }
    private PatientResponse toResponse(Patient patient) {
        PatientResponse response = new PatientResponse();
        response.setId(patient.getId());
        response.setName(patient.getName());
        response.setAge(patient.getAge());
        response.setPhone(patient.getPhone());
        return response;
    }
}
```

### Step 4 — Controller

```java
@RestController
@RequestMapping("/api/patients")
public class PatientController {
    private final PatientService service;
    public PatientController(PatientService service) {
        this.service = service;
    }
    @GetMapping
    public ResponseEntity<List<PatientResponse>> getAll() {
        return ResponseEntity.ok(service.getAllPatients());
    }
    @GetMapping("/{id}")
    public ResponseEntity<PatientResponse> getById(
            @PathVariable Long id) {
        return ResponseEntity.ok(service.getPatient(id));
    }
    @PostMapping
    public ResponseEntity<PatientResponse> create(
            @Valid @RequestBody PatientRequest request) {
        PatientResponse response = service.createPatient(request);
        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }
    @PutMapping("/{id}")
    public ResponseEntity<PatientResponse> update(
            @PathVariable Long id,
            @Valid @RequestBody PatientRequest request) {
        return ResponseEntity.ok(
                service.updatePatient(id, request));
    }
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(
            @PathVariable Long id) {
        service.deletePatient(id);
        return ResponseEntity.noContent().build();
    }
}
```

This example implements complete CRUD with DTO conversion, validation, constructor injection, and centralized error handling. For a production API, add pagination, authorization, logging, and a consistent error-response format. Also, this PUT endpoint replaces the editable fields as a group; a PATCH endpoint needs separate partial-update logic.

## 11. Test your REST API using Postman

Run your Spring Boot application. The default port is usually `8080`.

 **1. Create a patient**

 POST

 /api/patients

```json
{
    "name": "Rahim",
    "age": 35,
    "phone": "01711111111"
  }
```

 Expected status: `201 Created` **2. Get all patients**

 GET `/api/patients`

 Expected status: `200 OK`

 **3. Get one patient**

 GET `/api/patients/1`

 Expected status: `200 OK`

 **4. Update a patient**

 PUT `/api/patients/1`

```json
{
    "name": "Rahim Uddin",
    "age": 36,
    "phone": "01822222222"
  }
```

 Expected status: `200 OK` **5. Delete a patient**

 DELETE `/api/patients/1`

 Expected status: `204 No Content`

You can also test from the terminal with curl:

```bash
curl -X GET http://localhost:8080/api/patients
```

```bash
curl -X POST http://localhost:8080/api/patients \
-H "Content-Type: application/json" \
-d '{"name":"Rahim","age":35,"phone":"01711111111"}'
```

## 12. Important REST API interview questions

Try answering these without looking at the lesson.

- What is REST? What are its main characteristics?
- What is the difference between `@Controller` and `@RestController`?
- What is the difference between `@PathVariable` and `@RequestParam`?
- What is the purpose of `@RequestBody`?
- What is the difference between PUT and PATCH?
- Why do we use DTOs instead of directly exposing JPA entities?
- What is `ResponseEntity`?
- What is the purpose of `@Valid`?
- What is the difference between `@ControllerAdvice` and `@RestControllerAdvice`?
- What happens when a requested patient ID does not exist?
- Why should business logic be placed in the service layer?
- What is the difference between HTTP 400, 401, 403, and 404?

## 13. Day 7 quiz

Try each question before opening the answer key.

1. **Which annotation maps an HTTP GET request?**
   - A. @PostMapping
   - B. @GetMapping
   - C. @RequestBody
   - D. @Service

2. **Which annotation reads a value from /patients/101?**
   - A. @RequestParam
   - B. @RequestBody
   - C. @PathVariable
   - D. @Autowired

3. **Which annotation converts incoming JSON into a Java object?**
   - A. @RequestBody
   - B. @ResponseBody
   - C. @PathVariable
   - D. @Entity

4. **Which method is intended for partial updates?**
   - A. GET
   - B. POST
   - C. PUT
   - D. PATCH

5. **Which HTTP status means a resource was created?**
   - A. 200
   - B. 201
   - C. 204
   - D. 404

6. **Why use DTOs?**
   - A. To replace the database
   - B. To control API data exposure
   - C. To start threads
   - D. To configure Maven

7. **What triggers Bean Validation on a request DTO?**
   - A. @Entity
   - B. @Valid
   - C. @Table
   - D. @Bean

8. **Which annotation handles exceptions across REST controllers?**
   - A. @RestControllerAdvice
   - B. @ComponentScan
   - C. @RequestMapping
   - D. @Primary

9. **Which status is appropriate when a patient ID does not exist?**
   - A. 200
   - B. 201
   - C. 404
   - D. 500

10. **Where should business logic normally live?**
   - A. Controller
   - B. Service
   - C. Entity
   - D. Main method

<details>
<summary><strong>Answer key</strong></summary>

1. **B. @GetMapping** — @GetMapping maps HTTP GET requests.
2. **C. @PathVariable** — The ID is part of the URL path.
3. **A. @RequestBody** — Spring's message converters deserialize the JSON.
4. **D. PATCH** — PATCH represents a partial modification.
5. **B. 201** — 201 Created is the standard successful creation response.
6. **B. To control API data exposure** — DTOs define what data the API accepts and returns.
7. **B. @Valid** — @Valid triggers validation of the request object.
8. **A. @RestControllerAdvice** — @RestControllerAdvice provides centralized REST exception handling.
9. **C. 404** — 404 Not Found indicates the requested resource does not exist.
10. **B. Service** — The service layer owns business operations and rules.

</details>

 **Test your knowledge**

## 14. Day 7 coding assignment

Hands-on practice

Build a Patient REST API yourself without copying the complete example.

**Requirements:**

- [ ] Create Patient Entity with ID, name, age, phone, and email.
- [ ] Create PatientRequest and PatientResponse DTOs.
- [ ] Create PatientRepository using `JpaRepository`.
- [ ] Implement PatientService.
- [ ] Implement all five CRUD endpoints.
- [ ] Add `@Valid` validation.
- [ ] Create `PatientNotFoundException`.
- [ ] Implement `@RestControllerAdvice`.
- [ ] Test all endpoints using Postman.
- [ ] Return correct HTTP status codes.

**Bonus — professional-level tasks**- Add `GET /api/patients/search?name=Rahim`.
- Add pagination using `Pageable`.
- Add sorting by patient name.
- Add a PATCH endpoint to update only the phone number.
- Prevent duplicate patient email addresses.

## 15. Day 7 completion checklist

- [ ] I understand REST and HTTP methods.
- [ ] I understand PUT vs PATCH.
- [ ] I can use @GetMapping, @PostMapping, @PutMapping and @DeleteMapping.
- [ ] I understand @PathVariable and @RequestParam.
- [ ] I understand @RequestBody and ResponseEntity.
- [ ] I understand Entity vs DTO.
- [ ] I can validate requests using @Valid.
- [ ] I can handle exceptions globally.
- [ ] I can build layered CRUD REST APIs.

 **Your Day 7 progress**

## Day 8 preview — Spring Data JPA and Hibernate

Tomorrow we'll cover:

- JPA vs Hibernate vs Spring Data JPA.
- Entity relationships: `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`.
- Lazy vs Eager fetching.
- JPQL vs Native SQL.
- Derived query methods.
- Pagination and sorting.
- N+1 query problem and how to solve it.
- Practical Hospital Management System database relationships.

Before moving on, re-check any quiz questions you missed and make sure your assignment code compiles and runs.

---

[← Day 6: Spring Boot Fundamentals & Internal Architecture](day-06-spring-boot-fundamentals-and-architecture.md) · [Day 8: Spring Data JPA and Hibernate →](day-08-spring-data-jpa-and-hibernate.md) · [Back to course contents](../README.md)
