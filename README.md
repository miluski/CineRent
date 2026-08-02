<div align="center">

# CineRent 🎬

### Full-stack DVD rental management platform

<p>
  <img src="https://img.shields.io/badge/Java%2021-E76F00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" title="Java 21 — backend business logic" />
  <img src="https://img.shields.io/badge/Spring%20Boot%203.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.5" title="Spring Boot — REST API, security and persistence" />
  <img src="https://img.shields.io/badge/React%2018-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 18" title="React and TypeScript — customer and administration interfaces" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" title="PostgreSQL — production data storage" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" title="Docker Compose — complete development environment" />
</p>

<p>
  <img src="https://img.shields.io/badge/Backend%20tests-776%2B-2EA44F?style=flat-square" alt="More than 776 backend tests" title="More than 776 automated backend tests" />
  <img src="https://img.shields.io/badge/Auth-JWT%20cookies-6F42C1?style=flat-square" alt="JWT authentication using secure cookies" title="JWT authentication with HttpOnly cookie support" />
  <img src="https://img.shields.io/badge/API-OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="OpenAPI documentation" title="Swagger and OpenAPI documentation" />
  <img src="https://img.shields.io/badge/Documents-PDF-D32F2F?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF invoices and receipts" title="Automated PDF invoice and receipt generation" />
</p>

</div>

---

## Overview

CineRent is a full-stack system covering the complete DVD rental workflow: account registration, catalogue browsing, reservations, rentals, returns and transaction documentation.

The application combines a Spring Boot REST API, React and TypeScript frontend, PostgreSQL database, protected file storage and a Docker-based development environment.

### Main capabilities

- user registration, email verification and authentication
- customer profile and avatar management
- DVD catalogue, genres and poster images
- reservation, rental and return workflows
- transaction history
- PDF invoices and receipts
- administration of users, catalogue and reservations
- secure file validation and path-traversal protection
- Swagger/OpenAPI documentation
- HTTPS configuration for local development

---

## Architecture

```mermaid
flowchart LR
    UI["React + TypeScript<br/>Vite"]
    API["Spring Boot REST API<br/>JWT security"]
    DB[("PostgreSQL")]
    FILES["Protected file storage<br/>avatars and posters"]
    PDF["PDF generation"]
    MAIL["Email verification<br/>and reminders"]

    UI <-->|HTTPS / JSON| API
    API --> DB
    API --> FILES
    API --> PDF
    API --> MAIL
```

| Component | Responsibility |
|---|---|
| React frontend | Customer and administration workflows |
| Spring Boot backend | Business rules, REST API, security and integrations |
| PostgreSQL | Production persistence |
| H2 | Isolated automated testing |
| File storage | Protected avatars and public catalogue images |
| Docker Compose | Backend, frontend and database environment |

<!--
Add two or three screenshots once available:
| Catalogue | Rental workflow |
|---|---|
| ![DVD catalogue](docs/images/catalogue.png "CineRent DVD catalogue") | ![Rental workflow](docs/images/rental.png "CineRent rental details") |
-->

---

## Key workflows

### Customer journey

1. Create and verify an account.
2. Browse the DVD catalogue.
3. Reserve an available title.
4. Complete the rental process.
5. Return the item.
6. Review transaction history and generated documents.

### Administration

Administrators can manage users, catalogue entries, genres, reservations and return processing.

### File security

Uploaded images are validated by size and format. Protected resources require authentication, and file paths are validated to reduce path-traversal risk.

---

## Technology stack

| Area | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 3.5, Spring Web, Spring Data JPA |
| Security | JWT, HttpOnly cookies, HTTPS |
| Frontend | React 18, TypeScript, Vite |
| Persistence | PostgreSQL, H2 for tests |
| Documents | iText PDF generation |
| Files | Avatar and poster upload, validation and storage |
| API documentation | Swagger, OpenAPI |
| Testing | JUnit, Spring Boot Test, H2 |
| Delivery | Docker, Docker Compose, Bash setup scripts |

---

## Quick start

### Requirements

- Docker Desktop and Docker Compose
- Git Bash, Bash, WSL or a Unix-like shell
- Java 21+ and Maven 3.8+ for local backend development
- Node.js 22 for local frontend development
- OpenSSL

### Initialise the project

```bash
git clone https://github.com/miluski/CineRent.git
cd CineRent

./scripts/init.sh
```

The initialisation script creates local certificates, environment values, database credentials, JWT configuration and required storage directories.

### Run the complete stack

```bash
docker compose up --build
```

| Service | Address |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend API | `https://localhost:4443` |
| Swagger UI | `https://localhost:4443/` |
| PostgreSQL | `localhost:5432` |

The backend uses a self-signed certificate in the local environment.

### Optional email configuration

```bash
./scripts/configure-email.sh
```

---

## Testing

Run the backend test suite:

```bash
cd backend
./mvnw test
```

The repository contains **more than 776 automated backend tests** covering:

- authentication and JWT handling
- catalogue operations
- reservations, rentals and returns
- transaction processing
- PDF generation
- avatar and poster storage
- image validation
- path-traversal protection
- email verification
- reminder notifications

Tests use an H2 in-memory database and isolated temporary storage.

---

## Project structure

```text
.
├── backend/       # Spring Boot REST API
├── frontend/      # React and TypeScript application
├── docs/          # Additional setup and technical documentation
├── samples/       # Example resources
├── scripts/       # Initialisation and configuration scripts
└── compose.yaml   # Full development environment
```

---

## Security note

CineRent is an educational and portfolio project. Its security mechanisms demonstrate application-level practices, but the project has not been presented as a certified production payment or identity system.
