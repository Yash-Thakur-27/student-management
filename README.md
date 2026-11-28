# Student Management System (Spring Boot REST API)

A secured RESTful web service for managing **students** and the **courses** they are enrolled in, built with **Spring Boot**, **Spring Data JPA** and **MySQL** as part of the *Enterprise Java (EJ) Lab*.

> **Author:** Yash Thakur
> **Lab:** Enterprise Java (EJ) Lab - `IIIT SONEPAT`
> **Submitted to:** `Dr Sagar Bansal`

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Database Design](#database-design)
5. [Implementation Steps](#implementation-steps)
6. [How to Run the Application](#how-to-run-the-application)
7. [API Reference](#api-reference)
8. [Running the Tests](#running-the-tests)
9. [Security and Configuration Notes](#security-and-configuration-notes)
10. [Key Concepts and Learning Outcomes](#key-concepts-and-learning-outcomes)
11. [Known Limitations and Future Improvements](#known-limitations-and-future-improvements)

---

## Features

- Full **CRUD** for students (create, read, update, delete)
- Add **courses** to a student (one-to-many relationship)
- **Search** students by exact name, partial name, or email
- **Pagination** and **sorting** of student lists
- **Input validation** (name required, valid email format) with clean JSON error messages
- **HTTP Basic authentication** protecting every endpoint except `/hello`
- Automatic table creation through Hibernate (`ddl-auto=update`)

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.1.1 |
| Web | Spring Web MVC (`@RestController`) |
| Persistence | Spring Data JPA + Hibernate |
| Database | MySQL 8.x |
| Validation | Jakarta Bean Validation |
| Security | Spring Security (HTTP Basic) |
| Build tool | Maven (Maven Wrapper included) |
| Testing | JUnit 5 + MockMvc |

## Project Structure

```
student-management/
├── pom.xml                                   # Maven dependencies and build config
├── mvnw / mvnw.cmd                           # Maven Wrapper (no Maven install needed)
├── application-local.properties.example      # Template for private settings
└── src/
    ├── main/
    │   ├── java/com/example/uit067/studentmanagement/
    │   │   ├── StudentManagementApplication.java   # Entry point (@SpringBootApplication)
    │   │   ├── Student.java                        # Entity + validation rules
    │   │   ├── Course.java                         # Entity (many courses -> one student)
    │   │   ├── controller/HelloController.java     # All REST endpoints
    │   │   ├── repository/
    │   │   │   ├── StudentRepository.java          # JpaRepository + derived queries
    │   │   │   └── CourseRepository.java
    │   │   ├── exception/GlobalExceptionHandler.java  # Validation errors -> HTTP 400 JSON
    │   │   └── config/SecurityConfig.java          # Security filter chain
    │   └── resources/application.properties        # App config (no secrets)
    └── test/java/.../StudentManagementApplicationTests.java
```

## Database Design

Two tables are generated automatically from the entity classes:

```
students                         course
┌──────────────┐                 ┌──────────────────┐
│ id (PK)      │ 1 ────────── *  │ id (PK)          │
│ name         │                 │ course_name      │
│ email        │                 │ credits          │
└──────────────┘                 │ student_id (FK)  │
                                 └──────────────────┘
```

- One **Student** can have many **Courses** (`@OneToMany`, `cascade = ALL`, `orphanRemoval = true`).
- Deleting a student also deletes their courses.

## Implementation Steps

The project was built incrementally, one layer at a time:

1. **Project setup** - Generated a Spring Boot project with Spring Initializr (Web, Data JPA, MySQL Driver, DevTools) and opened it in IntelliJ IDEA.
2. **First endpoint** - Created `HelloController` with `GET /hello` to confirm the app runs.
3. **Entity** - Created the `Student` entity and mapped it to the `students` table with JPA annotations.
4. **Database connection** - Configured MySQL in `application.properties` and let Hibernate create tables (`ddl-auto=update`).
5. **Repository layer** - Added `StudentRepository` extending `JpaRepository` to get CRUD with no SQL.
6. **CRUD endpoints** - Implemented `GET`, `POST`, `PUT`, `DELETE` for `/students`, returning proper `404` responses with `ResponseEntity`.
7. **Derived queries** - Added `findByName`, `findByNameContaining`, `findByEmail` and exposed them as search endpoints.
8. **Pagination and sorting** - Added `/students/page` (using `Pageable`) and `/students/sort/name` (using `Sort`).
9. **Relationships** - Created the `Course` entity and linked it to `Student` with `@OneToMany` / `@ManyToOne`; used `@JsonManagedReference` / `@JsonBackReference` to prevent infinite JSON recursion.
10. **Validation** - Added `@NotBlank` and `@Email` on `Student` and `@Valid` on controller parameters.
11. **Global exception handling** - Added `GlobalExceptionHandler` (`@RestControllerAdvice`) so validation failures return a readable `400` JSON body.
12. **Security** - Added Spring Security with HTTP Basic auth; only `GET /hello` is public.
13. **Testing** - Wrote MockMvc tests for the hello endpoint and for validation errors.
14. **Version control** - Pushed the project to GitHub with secrets kept out of the repository.

## How to Run the Application

### Prerequisites

| Requirement | Version | Check with |
|---|---|---|
| JDK | 25 | `java -version` |
| MySQL Server | 8.x | `mysql --version` |
| Git | any recent | `git --version` |

> Maven does **not** need to be installed - the included `mvnw` wrapper downloads it.

### Step 1 - Clone the repository

```bash
git clone https://github.com/<your-username>/student-management.git
cd student-management
```

### Step 2 - Start MySQL

Make sure the MySQL server is running on `localhost:3306`. The database `studentdb` is created automatically on first run.

### Step 3 - Create your private configuration

Passwords are **not** stored in this repository. Create your own local settings file:

**Windows (PowerShell / CMD)**
```bash
copy application-local.properties.example src\main\resources\application-local.properties
```

**Linux / macOS**
```bash
cp application-local.properties.example src/main/resources/application-local.properties
```

Open `src/main/resources/application-local.properties` and fill in your values:

```properties
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.security.user.name=YOUR_APP_USERNAME
spring.security.user.password=YOUR_APP_PASSWORD
```

> This file is listed in `.gitignore`, so it will never be uploaded to GitHub.

*Alternative:* instead of the file, set environment variables `DB_USERNAME`, `DB_PASSWORD`, `APP_USERNAME`, `APP_PASSWORD`.

### Step 4 - Run

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Or run `StudentManagementApplication` directly from IntelliJ IDEA.

### Step 5 - Verify

The server starts on **http://localhost:8081**

```bash
curl http://localhost:8081/hello
# Hello, Yash Thakur!
```

## API Reference

All endpoints **except `GET /hello`** require HTTP Basic authentication (`-u username:password`).

### Students

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/hello` | Public health-check message |
| `GET` | `/students` | List all students |
| `GET` | `/students/{id}` | Get one student (404 if not found) |
| `POST` | `/students` | Create a student (validated) |
| `PUT` | `/students/{id}` | Update name and email |
| `DELETE` | `/students/{id}` | Delete a student and their courses |
| `GET` | `/students/search/name/{name}` | Exact name match |
| `GET` | `/students/search/name/contains/{keyword}` | Partial name match |
| `GET` | `/students/search/email/{email}` | Search by email |
| `GET` | `/students/page?page=0&size=5&sort=name,asc` | Paginated list |
| `GET` | `/students/sort/name` | All students sorted by name |

### Courses

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/courses` | List all courses |
| `POST` | `/students/{studentId}/courses` | Add a course to a student |

### Example requests

```bash
# Create a student
curl -u USER:PASS -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul","email":"rahul@example.com"}'

# Add a course to student 1
curl -u USER:PASS -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Enterprise Java","credits":4}'

# Search by partial name
curl -u USER:PASS http://localhost:8081/students/search/name/contains/Rah

# Paginated + sorted
curl -u USER:PASS "http://localhost:8081/students/page?page=0&size=2&sort=name,asc"
```

### Validation error example

Request: `POST /students` with `{"name":"","email":"not-an-email"}`

Response: `400 Bad Request`
```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

### Status codes used

| Code | Meaning |
|---|---|
| `200 OK` | Successful read / update / delete |
| `400 Bad Request` | Validation failed |
| `401 Unauthorized` | Missing or wrong credentials |
| `404 Not Found` | Student ID does not exist |

## Running the Tests

```bash
./mvnw test        # Windows: mvnw.cmd test
```

The tests use `@SpringBootTest`, so **MySQL must be running** and your private configuration must be in place. Tests are written with `MockMvc` and cover the `/hello` endpoint and validation-error responses.

## Security and Configuration Notes

**Public in this repository**
- All source code, `pom.xml`, Maven Wrapper, tests
- `application.properties` (contains only placeholders such as `${DB_PASSWORD}`)
- `application-local.properties.example` (template with fake values)
- `.gitignore`, `README.md`

**Deliberately kept private (never committed)**
- `src/main/resources/application-local.properties` - real database and login passwords
- `.idea/`, `target/`, `*.log` - IDE settings and build output
- Any `.env` file or key/certificate files

If you ever commit a password by mistake, **changing the password is mandatory** - deleting the file in a later commit does not remove it from Git history.

## Key Concepts and Learning Outcomes

| Concept | Where it is used in this project |
|---|---|
| **Spring Boot auto-configuration** | `@SpringBootApplication` starts the whole app with almost no XML/config |
| **Dependency Injection (IoC)** | Repositories injected into the controller through the constructor |
| **REST API design** | Proper HTTP verbs, URLs, status codes and JSON bodies |
| **Layered architecture** | Controller -> Repository -> Database; separate config and exception packages |
| **ORM with JPA/Hibernate** | `@Entity`, `@Id`, `@GeneratedValue`, `@Table` map Java classes to MySQL tables |
| **Spring Data JPA repositories** | `JpaRepository` gives CRUD, paging and sorting without writing SQL |
| **Derived query methods** | `findByName`, `findByNameContaining`, `findByEmail` generated from method names |
| **Pagination and sorting** | `Pageable` and `Sort` for scalable list endpoints |
| **Entity relationships** | `@OneToMany` / `@ManyToOne`, cascade and orphan removal |
| **JSON serialization control** | `@JsonManagedReference` / `@JsonBackReference` to avoid circular references |
| **Bean Validation** | `@NotBlank`, `@Email`, `@Valid` for server-side input checks |
| **Centralized exception handling** | `@RestControllerAdvice` converts errors into consistent responses |
| **Spring Security** | Security filter chain, HTTP Basic auth, public vs protected routes |
| **Externalized configuration** | Environment variables and a git-ignored properties file keep secrets out of code |
| **Automated testing** | JUnit 5 + MockMvc to test controllers without launching a server |
| **Maven** | Dependency management and the Maven Wrapper for reproducible builds |
| **Git and GitHub** | `.gitignore`, staging, committing, remotes and pushing; handling sensitive data |

**What I achieved:** I can design and build a complete layered enterprise REST application, connect it to a relational database through JPA, validate and secure it, test it, and publish it to version control while following good practice for protecting credentials.

## Known Limitations and Future Improvements

- Only a **single in-memory user** exists; a real system should store hashed passwords in the database with roles (admin / student)
- **CSRF protection is disabled** (acceptable for a stateless API used with Basic auth, but JWT would be better for production)
- Entities are returned directly; using **DTOs** would separate the API from the database model
- Course input is **not validated** yet, and `ddl-auto=update` should be replaced by migrations (Flyway/Liquibase) in production
- Add a **front-end** (React/Thymeleaf), Swagger/OpenAPI documentation, and Docker support
