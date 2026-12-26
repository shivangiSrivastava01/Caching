# Caching with Spring Boot

Demo of in-memory and Redis caching in Spring Boot.

## Tech stack
- Java 17, Spring Boot 3.3.2
- Spring Cache, Spring Data Redis, Spring Data JPA, MySQL, Lombok
- Maven

## Concepts
- `@Cacheable` in-memory cache via `spring-boot-starter-cache`
- Redis-backed cache via `spring-boot-starter-data-redis`

## Run
Start MySQL and Redis locally, set datasource/Redis properties in `application.properties` (use environment variables for credentials), then:

```bash
./mvnw spring-boot:run
```

## Structure
- `src/main/java` — controllers, services, entities
- `src/main/resources` — configuration
