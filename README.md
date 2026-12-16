# 🌱 GreenOps — Waste Management System

<p align="center">
  <strong>Building cleaner communities through technology.</strong><br>
  A full-stack platform for reporting waste, raising complaints, sharing feedback, and reusing products.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB?logo=react&logoColor=black" alt="React and TypeScript">
  <img src="https://img.shields.io/badge/Backend-Java%2021%20%7C%20Spring%20Boot-6DB33F?logo=springboot&logoColor=white" alt="Java Spring Boot">
  <img src="https://img.shields.io/badge/Database-Microsoft%20SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white" alt="Microsoft SQL Server">
  <img src="https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

---

## 📌 About the Project

**GreenOps** is a full-stack waste management application that connects users with waste-management services through one platform. Users can report waste-related issues, submit complaints and feedback, and list or purchase reusable products through a resale marketplace.

The project originally used an **ASP.NET Core / C# backend**. The backend is being migrated to **Java 21 with Spring Boot**, while retaining the React frontend and Microsoft SQL Server database.

## ✨ Key Features

| Module | What it does |
|---|---|
| 🔐 Authentication | User registration and login with JWT-based authentication |
| 🗑️ Waste Reports | Submit and retrieve waste reports with location and description details |
| 🖼️ Image Handling | Image upload and retrieval support for relevant modules |
| 📣 Complaints | Register complaints and retrieve complaint records |
| 💬 Feedback | Submit feedback about the application or service |
| ♻️ Resale Marketplace | Create product listings and browse reusable or pre-loved products |
| 🛒 Orders | Purchase listed products and retrieve user orders |
| 🛡️ Admin | Administrative workflows and status management — in progress |

## 🧰 Technology Stack

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- Axios

### Backend
- Java 21
- Spring Boot
- Spring Web (REST API)
- Spring Data JPA
- Hibernate
- Spring Security
- JWT
- Jakarta Bean Validation
- Maven

### Database & Tools
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- IntelliJ IDEA
- Postman

## 🏗️ Application Architecture

```text
                 ┌──────────────────────────┐
                 │   React + TypeScript     │
                 │        Frontend          │
                 └────────────┬─────────────┘
                              │
                    HTTP requests (Axios)
                    JWT Authorization header
                              │
                              ▼
                 ┌──────────────────────────┐
                 │    Spring Boot REST API  │
                 │                          │
                 │  Controllers             │
                 │  Services / Business     │
                 │  Repositories            │
                 │  JWT Security            │
                 └────────────┬─────────────┘
                              │
                       Spring Data JPA
                              │
                              ▼
                 ┌──────────────────────────┐
                 │   Microsoft SQL Server   │
                 └──────────────────────────┘
```

The frontend communicates with the backend through REST endpoints. Controllers receive requests, service classes handle business logic, and repositories access the database using Spring Data JPA. Protected endpoints require a valid JWT.

## 🧩 Backend Structure

The Spring Boot backend follows a layered architecture:

```text
src/main/java/com/greenops
├── config          # Application and security configuration
├── controller      # REST API endpoints
├── dto             # Request and response objects
├── entity          # Database-mapped entities
├── exception       # Exception handling
├── repository      # Database access
├── security        # JWT authentication and filters
├── service         # Business logic
│   └── implementation
└── util            # Shared utilities
```

**Layer responsibilities**

- **Controller:** Exposes REST endpoints and handles HTTP requests.
- **Service:** Contains business rules and application logic.
- **Repository:** Performs database operations through Spring Data JPA.
- **Entity:** Maps Java classes to SQL Server tables.
- **DTO:** Defines the data accepted and returned by the API.
- **Security:** Handles JWT validation and request security.
- **Config:** Holds application and security configuration.

> The frontend and backend folder names can vary depending on the repository version.

## 🚀 Getting Started

### Prerequisites

Install the following before running the project:

- JDK 21
- Node.js and npm
- Maven (or use the included Maven Wrapper)
- Microsoft SQL Server
- SQL Server Management Studio (recommended)
- IntelliJ IDEA or another Java IDE
- Postman (for API testing)

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 2. Configure the database

Create the `GreenopsDB` database in SQL Server. Then update:

`src/main/resources/application.properties`

Example configuration:

```properties
spring.application.name=greenops

# SQL Server
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=GreenopsDB;encrypt=true;trustServerCertificate=true
spring.datasource.username=YOUR_SQL_SERVER_USERNAME
spring.datasource.password=YOUR_SQL_SERVER_PASSWORD
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Server
server.port=8080

# Multipart upload limits
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=10MB
```

Replace the sample database credentials with your own. Make sure the SQL Server login has the required database permissions.

⚠️ **Security:** Never commit database passwords, JWT signing secrets, access tokens, or other private values to GitHub. Use environment variables or a local untracked configuration file.

### 3. Run the backend

Open the backend project in IntelliJ IDEA, set the Project SDK to Java 21, and allow Maven to resolve dependencies. Run the main Spring Boot application class:

`GreenopsBackendJavaSpringApplication.java`

Or run it from a terminal:

**Windows**
```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS**
```bash
./mvnw spring-boot:run
```

If the Maven Wrapper is not included, use:

```bash
mvn spring-boot:run
```

The backend runs at:

```text
http://localhost:8080
```

### 4. Run the frontend

Open a second terminal and move into the frontend directory:

```bash
cd GreenopsFrontend
npm install
npm run dev
```

Open the local URL printed by Vite in your browser.

## 🔌 API Overview

The following routes reflect the backend modules documented for the current migration. Confirm the latest controller mappings and security configuration in the source code before relying on them.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Log in and obtain a JWT |
| `POST` | `/api/WasteReport/report` | Submit a waste report |
| `GET` | `/api/WasteReport/all` | Retrieve waste reports |
| `POST` | `/api/Complaint/register` | Register a complaint |
| `GET` | `/api/Complaint/all` | Retrieve complaints |
| `POST` | `/api/Feedback/submit` | Submit feedback |
| `GET` | `/api/Feedback/all` | Retrieve feedback records |
| `POST` | `/api/Resale/add` | Add a resale product |
| `GET` | `/api/Resale/items` | Retrieve resale products |
| `GET` | `/api/Resale/user/{userId}` | Retrieve a user's products |
| `POST` | `/api/Order/buy` | Purchase a resale product |
| `GET` | `/api/Order/user/{userId}` | Retrieve a user's orders |

### JWT Authentication

1. Register a user or log in using the authentication API.
2. Copy the JWT returned by the login endpoint.
3. For protected API requests, set the Authorization header:

```http
Authorization: Bearer <JWT_TOKEN>
```

4. The backend validates the token before allowing access to protected endpoints.

### Testing with Postman

1. Start the Spring Boot backend.
2. Register a user or use an existing account.
3. Log in and copy the JWT.
4. Select **Authorization → Bearer Token** in Postman and paste the token.
5. Send the request with the required JSON body or `multipart/form-data`.
6. Check the response and verify the corresponding record in SQL Server.

### Image API

The shared image retrieval route planned for the backend is:

```http
GET /api/files/{fileName}
```

Image upload uses `multipart/form-data`. Verify the current file-storage implementation and each module's upload endpoint in the source code before treating these routes as production-ready.

## 🗃️ Database Notes

- The application uses Microsoft SQL Server.
- JPA entity mappings must match the existing database table and column names.
- `spring.jpa.hibernate.ddl-auto=none` prevents Hibernate from automatically changing the database schema.
- Check identity columns and SQL Server data types when mapping entities.
- Ensure the configured SQL Server user has the required permissions.

## 🔒 Security Practices

- Store passwords using secure password hashing; never store plain-text passwords.
- Keep database credentials and JWT secrets outside version control.
- Validate incoming request data on the backend.
- Protect private endpoints with authentication and appropriate authorization.
- Validate uploaded file size, extension, and content type.
- Generate unique server-side filenames; do not trust filenames supplied by users.
- Use HTTPS outside local development.
- Restrict access to uploaded files according to the application's authorization requirements.

## 📍 Current Development Status

The backend migration from ASP.NET Core / C# to Java Spring Boot is underway.

- Authentication, user, resale, order, waste-report, complaint, and feedback modules have been migrated and tested during development.
- Image upload and retrieval are being completed and should be validated across the relevant modules.
- Administrative workflows and status management are in progress.
- Validate the current API routes and configuration before deployment.

## 🛣️ Planned Improvements

- Complete and validate image upload and retrieval.
- Finish admin workflows and complaint/report status management.
- Strengthen request validation and centralized exception handling.
- Add automated unit and integration tests.
- Improve pagination, filtering, and search.
- Configure production-ready CORS and environment-based settings.
- Add deployment documentation.

## 👨‍💻 Author

**Kabilan V.**  
Final-year B.Tech Information Technology student.

---

<p align="center">
  <strong>🌱 GreenOps — Building cleaner communities through technology.</strong>
</p>
