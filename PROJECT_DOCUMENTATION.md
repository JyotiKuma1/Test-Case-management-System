# Test Case Management System — Concept, Functionality & Theoretical Architecture

This document explains **what this project does**, the **theoretical principles behind how it works**, **how every layer executes internally**, and **how it creates practical value** for teams, automated systems, and developers.

---

## 1. The Core Concept: What Problem Does This Project Solve?

In software engineering, ensuring software works reliably requires tracking **test cases**—structured definitions of what behavior needs to be verified (for example, *"Login Functionality Test"*), how critical it is, and whether it has passed or failed.

When teams manage test cases informally in spreadsheets, chat messages, or local text files, several problems emerge:
- **No single source of truth**: test statuses become stale or duplicated across team members.
- **No programmatic access**: CI/CD pipelines, dashboards, or scripts cannot easily query failing tests or update results automatically.
- **No structural enforcement**: missing titles, invalid statuses, or inconsistent priority labels creep into the data.
- **Poor scalability**: large lists of test cases become slow to search, filter, and audit.

This project solves those problems by providing a **centralized, stateless, database-backed RESTful microservice** built with **Spring Boot** and **MongoDB**. It acts as a persistent, validated, API-first backend for managing the full lifecycle of software test cases.

---

## 2. Functionality: What the Application Actually Does

At runtime, the application exposes a JSON REST API (on port `8080`), interactive API documentation, and health monitoring endpoints backed by a MongoDB database (`testcase_db`, collection `testcases`).

### 2.1 Core Capabilities

| Capability | Endpoint | Description |
| --- | --- | --- |
| **Create Test Case** | `POST /api/testcases` | Validates input fields (`title`, `status`, `priority`), constructs a new `TestCase` document with a `createdAt` timestamp, saves it in MongoDB, and returns `201 Created`. |
| **List & Filter (Paginated)** | `GET /api/testcases` | Returns a paginated slice (`page`, `size`) of test cases, optionally filtered by `status`, `priority`, or both combined. |
| **Get Single Test Case** | `GET /api/testcases/{id}` | Retrieves a specific test case by its MongoDB ID, or returns `404 Not Found` if it does not exist. |
| **Partial Update** | `PATCH /api/testcases/{id}` | Updates only the fields provided in the JSON request (`title`, `description`, `status`, `priority`) while preserving existing values, stamps `updatedAt`, and returns `200 OK`. |
| **Delete Test Case** | `DELETE /api/testcases/{id}` | Verifies the record exists (returning `404` if missing), removes it from MongoDB, and returns `200 OK`. |
| **Interactive API Explorer** | `GET /swagger-ui.html` | Serves Swagger UI so humans can inspect schemas and invoke API calls directly in a browser. |
| **Machine-Readable Spec** | `GET /api-docs` | Serves the OpenAPI 3 JSON specification for client code generation and automated tooling. |
| **Service Health Check** | `GET /actuator/health` | Reports live application and database status (`UP` / `DOWN`) for Docker health checks and monitoring tools. |

### 2.2 Domain Schema (`TestCase`)

Each document stored in the `testcases` MongoDB collection contains:
- **`id`** (`String`, `@Id`): Unique identifier automatically assigned by MongoDB upon creation.
- **`title`** (`String`, `@NotBlank`): Short name of the test scenario (required).
- **`description`** (`String`, optional): Detailed explanation or verification criteria.
- **`status`** (`Status` enum, `@NotNull`): Current execution stage:
  - `PENDING` — Defined, not yet executed.
  - `IN_PROGRESS` — Currently being tested.
  - `PASSED` — Verification succeeded.
  - `FAILED` — Verification failed.
- **`priority`** (`Priority` enum, `@NotNull`): Business/risk urgency:
  - `LOW`, `MEDIUM`, `HIGH`.
- **`createdAt`** (`Date`): Timestamp recorded when the test case is created.
- **`updatedAt`** (`Date`): Timestamp recorded when the test case is modified via `PATCH`.

---

## 3. Theoretical Functioning: The "Why" and "How" Under the Hood

This section explains the software engineering theories and architectural principles that govern how the project operates.

### 3.1 Layered Architecture & Separation of Concerns

Rather than putting HTTP parsing, business rules, and database queries into a single file, the application separates responsibilities into distinct layers:

```mermaid
flowchart LR
    Client["Client / Consumer (Swagger UI, curl, Frontend, CI)"] --> Controller["Controller Layer (TestCaseController)"]
    Controller --> Advice["Global Exception Handler (GlobalExceptionHandler)"]
    Controller --> Service["Service Layer (TestCaseService)"]
    Service --> Factory["Factory (TestCaseFactory)"]
    Service --> Repo["Repository Interface (TestCaseRepository)"]
    Repo --> DB[("MongoDB (testcase_db.testcases)")]
```

**Why this theory matters:**
1. **Controller (`TestCaseController`)** deals *only* with HTTP concerns: routes (`/api/testcases`), HTTP verbs (`GET`, `POST`, `PATCH`, `DELETE`), request deserialization, validation triggers (`@Valid`), and HTTP status codes (`200`, `201`). It never talks directly to MongoDB.
2. **Service (`TestCaseService`)** encapsulates **business logic**: deciding which query to run based on filter combinations, handling partial field updates (`if (field != null)`), and raising domain-level exceptions (`ResourceNotFoundException`) when an entity does not exist.
3. **Factory (`TestCaseFactory`)** centralizes **object creation**: ensuring every newly created `TestCase` is initialized consistently with its `createdAt` timestamp before persistence.
4. **Repository (`TestCaseRepository`)** abstracts **data persistence**: by extending Spring Data's `MongoRepository<TestCase, String>`, the interface declares *what* data is needed (`findByStatus`, `findByPriority`, `findByStatusAndPriority`), and Spring Data automatically generates the underlying MongoDB queries at runtime.
5. **Cross-Cutting Error Handling (`GlobalExceptionHandler`)** uses `@RestControllerAdvice` (an Aspect-Oriented Programming concept) to intercept exceptions across all controllers in one place, keeping normal endpoint methods clean and readable.

Because each layer depends only on the contract of the layer beneath it, you can change the database, add caching, or change validation rules without rewriting the entire codebase.

---

### 3.2 RESTful API & HTTP Semantics Theory

The application follows **Representational State Transfer (REST)** principles:
- **Resource-Oriented URLs**: Endpoints name *nouns* (`/api/testcases` for the collection, `/api/testcases/{id}` for a specific item), not verbs like `/createTestCase`.
- **Standard HTTP Method Semantics**:
  - `GET` is **safe and idempotent**: reading data never alters server state.
  - `POST` is **non-idempotent**: each valid request creates a new distinct resource with a newly generated MongoDB ID and returns `201 Created`.
  - `PATCH` applies **partial modifications**: unlike `PUT` (which theoretically replaces an entire resource and would wipe omitted fields to `null`), `PATCH` lets a consumer send just `{"status": "PASSED"}` to advance a test case's status without re-sending `title`, `description`, and `priority`.
  - `DELETE` removes a resource by ID and verifies existence beforehand so callers get a clear `404` instead of silent ambiguity.
- **Statelessness**: The server stores zero user session state in memory. Every HTTP request carries all information needed to execute it, meaning multiple application containers can run behind a load balancer without sticky sessions.

---

### 3.3 State Machine & Risk-Based Triage Theory

The `Status` and `Priority` enums turn unstructured QA notes into structured operational dimensions:
- **Execution State Model (`Status`)**: Models the lifecycle of a verification task:
  - `PENDING` → `IN_PROGRESS` → `PASSED` or `FAILED`
  - Querying `GET /api/testcases?status=FAILED` immediately isolates regressions; querying `PENDING` identifies remaining QA work.
- **Risk-Based Prioritization (`Priority`)**: Software teams rarely have infinite testing time before a release. Categorizing test cases into `HIGH`, `MEDIUM`, and `LOW` enables **risk-based testing**—combining filters like `?status=PENDING&priority=HIGH` surfaces the most release-critical unverified behaviors first.

---

### 3.4 Document-Oriented NoSQL Persistence Theory (MongoDB)

Instead of a rigid SQL table with fixed columns and joins, this project stores test cases as **BSON/JSON documents** in MongoDB (`@Document(collection = "testcases")`).

**How it works and why it fits:**
- **Impedance Match**: Java `TestCase` objects map directly to JSON payloads over HTTP and BSON documents in MongoDB with minimal translation overhead.
- **Schema Evolution**: Test case schemas often grow over time (e.g., adding arrays of `steps`, `tags`, `expectedResult`, or `environment` metadata). Document databases allow adding nested structures without expensive relational schema migrations or `JOIN` tables.
- **Spring Data Derived Queries**: Methods in `TestCaseRepository` such as `findByStatusAndPriority(Status, Priority, Pageable)` are parsed by Spring Data at startup into optimized MongoDB filter queries with skip/limit pagination and total document counting.

---

### 3.5 Bounded Retrieval (Pagination Theory)

Returning an entire database collection in one `GET /api/testcases` response does not scale: as test suites grow to thousands of cases, unbounded queries cause memory spikes, slow serialization, and network timeouts.

This project uses Spring Data's `Pageable` / `Page<TestCase>` abstraction:
- The controller defaults to `page=0` and `size=10`.
- `TestCaseService` wraps those into `PageRequest.of(page, size)`.
- MongoDB returns only the requested window of documents, and the JSON response includes metadata (`content`, `totalElements`, `totalPages`, `first`, `last`, `size`, `number`) so any consumer or UI can build page controls reliably.

---

### 3.6 Fail-Fast Input Validation & Defensive Boundaries

Data integrity is enforced at the **API boundary** before reaching the service or database:
- Bean Validation (`jakarta.validation`) inspects incoming `POST` bodies via `@Valid`:
  - `@NotBlank` rejects `null`, `""`, or whitespace-only titles.
  - `@NotNull` ensures `status` and `priority` are present and match valid enum values.
- When validation fails, Spring throws `MethodArgumentNotValidException` before entering `TestCaseController.createTestCase`. `GlobalExceptionHandler` catches it and returns HTTP `400 Bad Request` with field-level diagnostic messages (e.g., `{"title": "Title is required"}`), protecting MongoDB from corrupt or incomplete records.

---

### 3.7 Contract Discoverability (OpenAPI / Swagger) & Containerization Theory

- **Self-Documenting Contracts**: Through `springdoc-openapi-starter-webmvc-ui`, the server inspects controller annotations (`@Tag`, `@Operation`, `@RestController`) and model validation rules at runtime to generate an accurate OpenAPI specification (`/api-docs`) and live test console (`/swagger-ui.html`). Documentation stays synchronized with actual code.
- **Reproducible Containerized Execution**:
  - The `Dockerfile` applies a **multi-stage build**: Stage 1 (`maven:3.9.9-eclipse-temurin-17-alpine`) compiles the Java source into a self-contained executable JAR, and Stage 2 (`eclipse-temurin:17-jre-alpine`) copies *only* that JAR into a slim JRE image running as a non-root user (`appuser`). This shrinks image size and eliminates build-tool attack surface in production.
  - `docker-compose.yml` isolates the application (`testcase-app`) and database (`testcase-mongodb`) onto a private Docker bridge network where the app locates MongoDB via service DNS (`mongodb://mongodb:27017/testcase_db`), waits for MongoDB's `mongosh` ping health check before booting, and persists database files across container restarts using a named Docker volume (`mongodb_data`).

---

## 4. How It Works Internally: End-to-End Request Walkthroughs

### Scenario A: Creating a Test Case (`POST /api/testcases`)
1. Client sends a JSON body (`title`, `description`, `status`, `priority`) to port `8080`.
2. Jackson deserializes JSON into a `TestCase` Java object; enum values are validated against `Status` and `Priority`.
3. Spring's `@Valid` interceptor runs Bean Validation.
   - If `title` is blank or `status`/`priority` is `null`, execution stops and `GlobalExceptionHandler` returns `400 Bad Request` with field error details.
4. `TestCaseController.createTestCase` invokes `TestCaseService.createTestCase(...)`.
5. `TestCaseService` delegates to `TestCaseFactory.createTestCase(...)`, which initializes a `TestCase` object with `createdAt = new Date()`.
6. `TestCaseRepository.save(...)` inserts the document into MongoDB's `testcases` collection, generating a unique string `id`.
7. Controller returns HTTP `201 Created` with the persisted JSON document.

### Scenario B: Filtering & Paging (`GET /api/testcases?status=FAILED&priority=HIGH&page=0&size=5`)
1. `TestCaseController.getAllTestCases` binds query parameters (`status = FAILED`, `priority = HIGH`, `page = 0`, `size = 5`).
2. `TestCaseService.getAllTestCases` creates `PageRequest.of(0, 5)` and evaluates which filter parameters are non-null:
   - Both non-null → `repository.findByStatusAndPriority(status, priority, pageable)`
   - Only `status` → `repository.findByStatus(status, pageable)`
   - Only `priority` → `repository.findByPriority(priority, pageable)`
   - Neither → `repository.findAll(pageable)`
3. MongoDB executes the filtered, bounded query and returns up to 5 matching records along with total counts.
4. Controller wraps the `Page<TestCase>` in `200 OK`.

### Scenario C: Updating Execution Status (`PATCH /api/testcases/{id}`)
1. Tester or CI pipeline sends `{"status": "PASSED"}` to `/api/testcases/{id}`.
2. `TestCaseService.updateTestCase` queries `repository.findById(id)`.
   - If absent, it throws `ResourceNotFoundException`, and `GlobalExceptionHandler` returns `404 Not Found`.
3. If found, the service checks each updatable field (`title`, `description`, `status`, `priority`) for non-null values, updates only what was supplied, sets `updatedAt = new Date()`, and persists via `repository.save(existing)`.
4. Controller returns `200 OK` with the updated document.

---

## 5. How Is This Project Helping?

This project provides concrete value across several roles and use cases:

1. **For QA Engineers & Manual Testers**
   - Centralizes test case definitions and execution results (`PENDING`, `IN_PROGRESS`, `PASSED`, `FAILED`) in a persistent database instead of scattered spreadsheets.
   - Enables instant filtering by priority and status so testers know what needs attention first.

2. **For Automated Testing & CI/CD Pipelines**
   - Because every capability is exposed over clean HTTP/JSON endpoints, test runners (Pytest, JUnit, Playwright, GitHub Actions scripts) can programmatically log new test cases, mark failing tests (`PATCH` with `FAILED`), and block deployments when `HIGH`-priority tests remain `FAILED` or `PENDING`.

3. **For Engineering Managers & Team Leads**
   - Paginated query results (`totalElements`, `totalPages`) combined with status/priority filters make it straightforward to build release-readiness dashboards and track QA progress over time.

4. **For Frontend & External Consumers**
   - Exposes a ready-to-use OpenAPI contract (`/api-docs`) and browser sandbox (`/swagger-ui.html`), allowing React/Angular/Vue frontends or mobile/desktop dashboards to plug in immediately without guessing payload formats.

5. **For DevOps & Team Onboarding**
   - With `Dockerfile` and `docker-compose.yml`, any team member or deployment environment can spin up the complete application + MongoDB stack in a single command (`docker compose up -d --build`) with zero local Java, Maven, or MongoDB setup conflicts.

---

## 6. Current Codebase Implementation Notes

To keep documentation accurate with the exact state of the repository, note these implementation details observed in the existing code:
- **Initial `updatedAt` value**: `TestCaseController.createTestCase` sets `createdAt` and `updatedAt` on the incoming request object, then calls `service.createTestCase(...)` which invokes `TestCaseFactory.createTestCase(...)`. Because the factory creates a fresh `TestCase` and sets only `createdAt`, `updatedAt` remains `null` until the test case is updated via `PATCH`.
- **`PATCH` vs `README.md`**: `README.md` lists `PUT /api/testcases/{id}`, whereas `TestCaseController` implements partial updates via `@PatchMapping("/{id}")`.
- **Test file placement**: `TestCaseControllerTest.java` and `TestCaseServiceTest.java` are currently located inside `src/main/java` rather than `src/test/java`, so `mvn test` only executes `src/test/java/com/example/demo/TestCaseManagementSystemApplicationTests.java`. (`TestCaseControllerTest` also uses older `PUT` / query-parameter `POST` calls that predate the current JSON `@RequestBody` / `PATCH` controller.)
- **Dependencies in `pom.xml`**: `spring-boot-starter-webflux` and duplicate test dependency entries are present in `pom.xml`, though the runtime server operates on Spring MVC (embedded Tomcat).
