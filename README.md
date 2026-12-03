# Student Management

A Java and Spring Boot REST API for managing students and the courses associated
with them. The application uses Spring Data JPA to persist data in MySQL and
Spring Security HTTP Basic authentication to protect its API.

## Technology

- Java 21
- Spring Boot 4.1.1
- Spring MVC for REST endpoints
- Spring Data JPA and Hibernate
- MySQL
- Jakarta Bean Validation
- Spring Security
- Maven

## Prerequisites

- JDK 21
- MySQL Server running locally
- A MySQL account with permission to create and modify tables

Maven is not required separately; the project includes the Maven Wrapper.

## Configure the database

Create the database used by the application:

```sql
CREATE DATABASE studentdb;
```

In `src/main/resources/application.properties`, configure the MySQL URL,
username, and password for your local environment. The default URL points to
`localhost:3306/studentdb`. Do not commit real database or application
credentials; use local-only configuration or environment-specific secret
management.

The application listens on port `8081`. Hibernate is configured to update the
schema automatically (`spring.jpa.hibernate.ddl-auto=update`), and SQL
statements are logged during development.

## Run the application

From the project root in PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

When startup completes, the API is available at `http://localhost:8081`.

The `GET /hello` endpoint is public. Other endpoints require HTTP Basic
authentication. The configured username and password are set in
`application.properties`; change the defaults before using the application
outside a local learning environment.

## API overview

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/hello` | Public health/example message |
| `GET` | `/student` | Return a sample student (not persisted) |
| `GET` | `/students` | List all students |
| `GET` | `/students/{id}` | Get a student by ID |
| `POST` | `/students` | Create a student |
| `PUT` | `/students/{id}` | Update a student's name and email |
| `DELETE` | `/students/{id}` | Delete a student |
| `GET` | `/students/page` | List students using Spring pagination parameters |
| `GET` | `/students/sort/name` | List students sorted by name |
| `GET` | `/students/search/name/{name}` | Find students by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Find students whose names contain a keyword |
| `GET` | `/students/search/email/{email}` | Find students by exact email |
| `GET` | `/courses` | List all courses |
| `POST` | `/students/{studentId}/courses` | Add a course to a student |

For example, a student request body is:

```json
{
  "name": "Asha Patel",
  "email": "asha@example.com"
}
```

Create a student with `POST /students` and `Content-Type: application/json`.
The `name` and `email` fields are required, and the email must have a valid
format. Invalid student input returns `400 Bad Request` with field-level error
messages. Requests to protected endpoints must include the HTTP Basic
credentials configured in `application.properties`.

Add a course with `POST /students/{studentId}/courses`, for example:

```json
{
  "courseName": "Database Systems",
  "credits": 3
}
```

The student ID in the path determines which student the course belongs to. If
the student does not exist, the endpoint returns `404 Not Found`.

## Implementation and request flow

1. `StudentManagementApplication` starts the Spring Boot application.
2. `Student` and `Course` are JPA entities mapped to database tables. A student
   can have multiple courses; deleting a student also removes its associated
   courses.
3. `StudentRepository` and `CourseRepository` extend `JpaRepository`, providing
   persistence operations. Student repository method names also define exact
   and partial-match searches.
4. `HelloController` handles HTTP requests, invokes the repositories, and
   returns data or appropriate HTTP responses.
5. `@Valid` and Jakarta constraints validate student creation and updates.
   `GlobalExceptionHandler` formats validation failures into a JSON response.
6. `SecurityConfig` permits unauthenticated access only to `GET /hello` and
   requires HTTP Basic authentication for other requests.
7. Spring Data pagination and sorting are demonstrated through dedicated
   student endpoints.

## Run the tests

```powershell
.\mvnw.cmd test
```

The tests cover application context startup, the public hello endpoint, and
validation of invalid student data. Since the application uses MySQL, make
sure its configured database is reachable when running the tests.

## Course concepts and learning outcomes

This project practices the following concepts:

- Building and running a Java application with Maven and Spring Boot.
- Designing REST endpoints with Spring MVC annotations and HTTP methods.
- Modeling relational data with JPA entities and a one-to-many relationship.
- Using Spring Data repositories for CRUD operations, derived queries,
  pagination, and sorting.
- Persisting application data in MySQL through Hibernate.
- Validating request bodies and returning useful API error responses.
- Securing endpoints with Spring Security and HTTP Basic authentication.
- Testing application behavior with Spring Boot Test and MockMvc.

After working through the project, a learner should be able to trace a request
from an HTTP endpoint through a controller and repository to database
persistence, and understand how validation, exception handling, security, and
automated tests fit into a small Spring application.
