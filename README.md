# Task Management System

### About Me

**Aditya** - A passionate Java Backend Developer from **Delhi, India**

Driven by creating impactful solutions that improve user experiences and solve real-world problems with Java and Spring Boot.

---

## Project Overview

A **RESTful API** for managing tasks, built using **Spring Boot** and **MySQL** with **UUID** as the primary key.

The system allows users to **Create**, **Read**, **Update**, **Delete** tasks, and automatically updates task status from **PENDING** to **IN_PROGRESS** using an **Asynchronous Scheduler**.

---

## Key Features

1. **CRUD Operations**
   - Create, Retrieve, Update, and Delete Tasks
   - Status transitions: **PENDING** → **IN_PROGRESS** → **COMPLETED**

2. **UUID Support**
   - Tasks identified using unique UUIDs for scalability

3. **Asynchronous Scheduler**
   - Auto-updates task status to **IN_PROGRESS** after 5 minutes from creation

4. **Input Validation & Error Handling**
   - Graceful handling with `@Valid` annotation
   - Centralized exception handling with `@RestControllerAdvice`

5. **DTO Pattern**
   - Data Transfer Objects decouple internal data model
   - Flexibility to refactor without impacting external clients

6. **Request Interceptors**
   - Pre-processing tasks: logging, authentication, validation

7. **Project Lombok**
   - Reduces boilerplate code with annotations
   - Cleaner, more maintainable code

8. **Comprehensive Logging**
   - INFO, DEBUG, ERROR levels for monitoring and debugging

---

## Tech Stack

- **Spring Boot** - Production-ready application framework
- **Spring Data JPA** - Data access layer abstraction
- **MySQL** - Production database
- **H2** - Development in-memory database
- **Maven** - Build and dependency management
- **Lombok** - Reduce boilerplate code

---

## Prerequisites

- **Java 17 or later**
- **Apache Maven**
- **MySQL** (for production)
- **IDE** (IntelliJ IDEA, Eclipse, VSCode, or STS)
- **Postman** or **HTTPie** (for testing APIs)

---

## Setup & Running

### 1. Clone the Repository

```sh
git clone https://github.com/BHIMAVARAPU-MANOJ-KUMAR/Task-Management-System-Using-Spring-Boot.git
cd Task-Management-System-Using-Spring-Boot
```

### 2. Configure MySQL (Production)

Update `application.properties`:

```properties
server.port=8090
spring.datasource.url=jdbc:mysql://localhost:3306/task_management_system_db?createDatabaseIfNotExist=true
spring.datasource.username=your_db_username
spring.datasource.password=your_db_password
spring.jpa.hibernate.ddl-auto=update
```

### 3. Configure H2 (Development)

Update `application-dev.properties`:

```properties
server.port=8080
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
spring.datasource.url=jdbc:h2:file:./h2db-persistence-embedded-mode/devdbtaskmanagement
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 4. Build & Run

```sh
# Build project
mvn clean install

# Package application
mvn clean package

# Run on production
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=prod"

# Run on development
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"

# Run tests
mvn test
```

### 5. Access Application

- **Production**: `http://localhost:8090/v1/tasks`
- **Development**: `http://localhost:8080/v1/tasks`
- **H2 Console** (dev): `http://localhost:8080/h2-console`

---

## API Endpoints

| HTTP Method | Endpoint | Description |
|-------------|----------|-------------|
| **GET** | `/v1/tasks` | Retrieve all tasks |
| **GET** | `/v1/tasks/{id}` | Retrieve task by UUID |
| **POST** | `/v1/tasks` | Create new task |
| **PUT** | `/v1/tasks/{id}` | Update existing task |
| **DELETE** | `/v1/tasks/{id}` | Delete task |
| **PATCH** | `/v1/tasks/{id}/complete` | Mark task as complete |

### Example Requests

**GET all tasks**
```sh
curl -X GET http://localhost:8090/v1/tasks
```

**POST create task**
```sh
curl -X POST http://localhost:8090/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "New Task Title",
    "description": "Task description here",
    "dueDate": "2024-12-31"
  }'
```

**PUT update task**
```sh
curl -X PUT http://localhost:8090/v1/tasks/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Title",
    "description": "Updated description",
    "dueDate": "2024-12-31"
  }'
```

**DELETE task**
```sh
curl -X DELETE http://localhost:8090/v1/tasks/{id}
```

**PATCH mark complete**
```sh
curl -X PATCH http://localhost:8090/v1/tasks/{id}/complete
```

---

## Design Decisions

### Package by Layer Approach
- **Presentation Layer** - Controllers
- **Business Logic Layer** - Services
- **Data Access Layer** - Repositories
- **Infrastructure Layer** - Configuration

### Key Architectural Choices
- **Field-Level Security** with `@JsonIgnore` on sensitive fields
- **Enum for Task Status** - Type safety and lifecycle management
- **Validation Annotations** - `@NotBlank`, `@NotNull`, `@Size`, `@Future`
- **Multiple Profiles** - Production (MySQL) and Development (H2)

---

## Package Structure

```
com.example.taskmanagement
├── controller
├── service
│   ├── taskservice
│   ├── impltaskservice
│   └── utilities
├── repository
├── model
├── dto
│   ├── createtask
│   └── updatetask
├── enums
├── apiresponse
├── applicationconfiguration
├── exceptionhandler
│   ├── customexception
│   └── globalexceptionhandler
├── customvalidationannotation
├── requestinterceptor
├── scheduler
├── schedulerconfiguration
└── mainapplication
```

---

## AWS Deployment (Quick Guide)

### Prerequisites
- AWS Account (Free Tier)
- PuTTY and WinSCP

### Steps
1. **Create RDS MySQL Instance**
   - Standard Create → MySQL → Free Tier
   - Note the endpoint URL

2. **Create EC2 Instance**
   - Amazon Linux 2 → t2.micro
   - Configure security groups (ports 8090, 3306)
   - Download `.pem` key

3. **Connect & Deploy**
   ```sh
   # Install Java
   sudo dnf install java-17-amazon-corretto

   # Transfer JAR file via WinSCP
   # Update application.properties with RDS endpoint

   # Run application
   nohup java -jar your-application.jar &
   ```

4. **Verify Deployment**
   ```sh
   curl -X GET http://<ec2-public-ip>:8090/v1/tasks
   ```

---

## Future Enhancements

- **Spring Security** - JWT authentication & role-based access
- **Task Priority** - HIGH, MEDIUM, LOW priorities
- **Pagination & Filtering** - Dynamic data handling
- **Frontend** - Angular application
- **Swagger UI** - API documentation
- **Docker** - Containerization
- **Monitoring** - Prometheus & Grafana
- **Email Notifications** - Task creation/completion alerts

---

## Skills & Technologies

![Java](https://skillicons.dev/icons?i=java,spring,hibernate,maven,mysql,postgres)
![Tools](https://skillicons.dev/icons?i=docker,aws,git,github,vscode,idea,postman)

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/bhimavarapu-manoj-kumar-reddy)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/BHIMAVARAPU-MANOJ-KUMAR)

---

## Contribution

Contributions are welcome! Fork the repository and submit a pull request for review.

---

**Made with ❤️ by Aditya from Delhi**
