# AI-Powered Incident Management & Root-Cause Analysis Platform

A production-oriented incident management platform built with Java 21 and Spring Boot. The project starts with incident CRUD APIs and will evolve into an asynchronous, AI-assisted root-cause analysis system.

## Current stack
- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- PostgreSQL
- Validation
- Actuator
- Maven

## Current API
- `GET /api/incidents`
- `GET /api/incidents/{id}`
- `POST /api/incidents`
- `PATCH /api/incidents/{id}/status?value=INVESTIGATING`
- `DELETE /api/incidents/{id}`

## Roadmap
1. Incident management foundation
2. Authentication and RBAC
3. Log ingestion and correlation
4. Redis-backed asynchronous processing
5. Java concurrency and worker pools
6. AI-assisted root-cause analysis
7. React operations dashboard
8. Docker and GitHub Actions CI/CD
9. AWS deployment

## Run locally
Create a PostgreSQL database named `incidentdb`, then run:

```bash
mvn spring-boot:run
```

Environment variables: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `PORT`.
