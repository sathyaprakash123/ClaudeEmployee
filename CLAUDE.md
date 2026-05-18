# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Employee** — a Spring Boot 4.0.6 REST API scaffold (Java 21). Swagger UI and OpenAPI are included via springdoc. No business logic or database is wired up yet; this is a clean starting point.

## Commands

All commands run from the project root (where `pom.xml` lives):

```bash
./mvnw spring-boot:run        # Run locally (default port 8080)
./mvnw clean package          # Build executable JAR to target/
./mvnw test                   # Run all tests
./mvnw test -Dtest=ClassName  # Run a single test class
```

Swagger UI is available at `/swagger-ui.html` and the OpenAPI schema at `/v3/api-docs` once the app is running.

## Architecture

Minimal Spring Boot skeleton under `src/main/java/com/kubernetes/employee/`:

- **`EmployeeApplication`** — sole entry point (`@SpringBootApplication`), nothing else exists yet.
- **`src/main/resources/application.properties`** — only sets `spring.application.name=employee`; all other Spring Boot defaults apply.

When adding features, follow the standard layered pattern:
- `controller/` — REST controllers (`@RestController`)
- `service/` — business logic
- `repository/` — Spring Data repositories (add `spring-boot-starter-data-jpa` + a JDBC driver when needed)
- `entity/` — JPA entities
- `dto/` — request/response objects

## Dependencies

Current dependencies in `pom.xml`:
- `spring-boot-starter-webmvc` — embedded Tomcat + Spring MVC
- `springdoc-openapi-starter-webmvc-ui:3.0.2` — Swagger UI / OpenAPI 3
- `spring-boot-starter-webmvc-test` (test scope)

No database driver or JPA starter is present yet. Add to `pom.xml` before wiring a `DataSource`.
