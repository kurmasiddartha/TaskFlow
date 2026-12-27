# TodoApp — Spring Boot Task Manager

A simple, database-backed web application for managing everyday tasks, built with **Java 21**, **Spring Boot**, **Thymeleaf**, **Spring Data JPA**, and **MySQL**.

## Features

- View all saved tasks in a clean card layout
- Add new tasks using a server-side form (Post-Redirect-Get flow)
- Toggle tasks between pending and completed (with strikethrough styling)
- Delete tasks permanently from MySQL

## Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 4.2.1 (`webmvc`, `data-jpa`, `thymeleaf`)
- **Database:** MySQL (`mysql-connector-j`)
- **Utilities:** Lombok
- **Frontend:** Thymeleaf + Bootstrap 6 (alpha CDN)
- **Build Tool:** Maven (with included Maven Wrapper `mvnw` / `mvnw.cmd`)

## Project Structure

```text
todoapp/
├── src/
│   ├── main/
│   │   ├── java/com/app/todoapp/
│   │   │   ├── TodoappApplication.java
│   │   │   ├── controller/
│   │   │   │   └── TaskController.java
│   │   │   ├── models/
│   │   │   │   └── Task.java
│   │   │   ├── repository/
│   │   │   │   └── TaskRepository.java
│   │   │   └── services/
│   │   │       └── TaskService.java
│   │   └── resources/
│   │       ├── templates/
│   │       │   └── tasks.html
│   │       └── application.properties   # Ignored by Git (create locally)
│   └── test/
│       └── java/com/app/todoapp/
│           └── TodoappApplicationTests.java
├── .gitignore
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Render the task list page |
| `POST` | `/` | Create a new task (`title` request parameter) |
| `GET` | `/{id}/toggle` | Toggle completion status of a task |
| `GET` | `/{id}/delete` | Delete a task by ID |

## Prerequisites

- **Java 21** or higher
- **MySQL** server running locally on port `3306`

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd todoapp
```

### 2. Create the MySQL database

```sql
CREATE DATABASE todoapp;
```

### 3. Configure `application.properties`

`src/main/resources/application.properties` is excluded via `.gitignore` to keep local credentials private. Create it with your own database details:

```properties
spring.application.name=todoapp
spring.datasource.url=jdbc:mysql://localhost:3306/todoapp
spring.datasource.username=<your-mysql-username>
spring.datasource.password=<your-mysql-password>
spring.jpa.hibernate.ddl-auto=update
```

### 4. Run the application

**Windows (PowerShell):**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw spring-boot:run
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

## Running Tests

Make sure MySQL is running and `application.properties` is configured, then run:

```powershell
.\mvnw.cmd test
```

## Future Improvements

- Switch toggle and delete actions from `GET` to `POST` / `DELETE`
- Add server-side input validation and custom error handling (e.g., 404 for invalid task IDs)
- Support editing task titles and filtering by status (all / active / completed)
- Add unit and MockMvc tests with an in-memory database (e.g., H2)
- Externalize database configuration with environment variables
