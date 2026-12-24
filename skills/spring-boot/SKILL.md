---
name: spring-boot
description: Builds and reviews Spring Boot services, covering project setup, externalized configuration with application.yml, profiles and @ConfigurationProperties, data access with Spring Data JPA, transactions, Flyway or Liquibase migrations, Spring Security with a SecurityFilterChain bean, testing with @SpringBootTest, slice tests and Testcontainers, and observability with Actuator, Micrometer metrics and tracing. Use when a user asks to create a Spring Boot REST API, review Spring Boot code, fix a bean or configuration error, add JWT or OAuth2 security, fix N+1 queries or LazyInitializationException, write Spring tests, or expose health checks and Prometheus metrics.
---

# Spring Boot Services

Builds Spring Boot services and reviews them against the patterns that cause most production problems.

## When to use

- New Spring Boot service or a new feature in one.
- Code review of controllers, services, repositories, configuration and tests.
- Fixing startup failures, security setup, slow queries or missing metrics.

## When not to use

- Spring Framework apps without Boot, or other JVM frameworks (Quarkus, Micronaut); patterns differ.
- Build tool problems only; handle those as Gradle or Maven work.

## Before you start

- Check the Spring Boot and Java versions in the build file. Spring Boot 3.x needs Java 17 or later and uses `jakarta.*` packages instead of `javax.*`. Spring Boot 4 is a newer major line; read the Spring Boot release notes and migration guide for the version in use before changing dependencies.
- Check the build tool (Maven or Gradle) and the starters in use.
- Ask how config and secrets are supplied in each environment (environment variables, a config server, a secrets manager). Never put secrets in `application.yml` in the repo.
- For new projects, generate with Spring Initializr (start.spring.io).

## Workflow

### 1. Layout

Package by feature (`orders/OrderController`, `orders/OrderService`, `orders/OrderRepository`). Controllers stay thin; business rules live in services; repositories only access data. Use constructor injection (single constructor, final fields), not field `@Autowired`.

### 2. Configuration

```java
@ConfigurationProperties(prefix = "payments")
@Validated
public record PaymentsProperties(@NotBlank String baseUrl, @NotNull Duration timeout) {}
```

Enable with `@EnableConfigurationProperties(PaymentsProperties.class)` or `@ConfigurationPropertiesScan`. Use profiles (`application-dev.yml`, `spring.profiles.active`) for environment differences, and environment variables for secrets (`PAYMENTS_BASEURL` binds to `payments.base-url` through relaxed binding).

### 3. Web layer

- Validate input with `@Valid` on request bodies and Bean Validation annotations on DTOs.
- Return DTOs, never JPA entities.
- Handle errors in one `@RestControllerAdvice`; Spring supports RFC 9457 problem details (`ProblemDetail`).

### 4. Data access

- Spring Data JPA repositories; `@Transactional` on service methods that write, `@Transactional(readOnly = true)` on reads.
- Set `spring.jpa.open-in-view=false` and fetch what each use case needs with fetch joins, `@EntityGraph` or DTO projections. This avoids lazy loading in the web layer and N+1 queries.
- Schema changes through Flyway (`db/migration/V1__init.sql`) or Liquibase; set `spring.jpa.hibernate.ddl-auto=validate` (or `none`) outside local development.
- Turn on SQL logging only locally (`logging.level.org.hibernate.SQL=debug`).

### 5. Security

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/actuator/health").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()));
    return http.build();
}
```

- `WebSecurityConfigurerAdapter` was removed in Spring Security 6; use `SecurityFilterChain` beans.
- JWT resource server: set `spring.security.oauth2.resourceserver.jwt.issuer-uri`.
- Disable CSRF only for stateless token APIs, not for browser session apps.
- Method security: `@EnableMethodSecurity` and `@PreAuthorize`.

### 6. Tests

| Test | Annotation | Use |
|---|---|---|
| Web slice | `@WebMvcTest(OrderController.class)` with `MockMvc` | Controllers, validation, security rules |
| Data slice | `@DataJpaTest` | Repositories and queries |
| Full | `@SpringBootTest` | Wiring and end-to-end flows |

- Use Testcontainers for a real database; Boot 3.1+ supports `@ServiceConnection` on container fields.
- Spring Framework 6.2 added `@MockitoBean`, and Boot 3.4 deprecated `@MockBean` in its favor. Use what the project's version supports.
- Security tests: `spring-security-test` with `@WithMockUser` or `jwt()` request post-processors.

### 7. Observability

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

- Add `spring-boot-starter-actuator`, `micrometer-registry-prometheus` for metrics, and a Micrometer Tracing bridge (for example `micrometer-tracing-bridge-otel`) with an exporter for traces. Check the Spring Boot reference docs ("Observability") for the version's property names.
- Custom metrics with `MeterRegistry` or `@Observed`.
- Structured logs with trace IDs; never log tokens, passwords or personal data.
- Do not expose all actuator endpoints publicly; put them on a separate port (`management.server.port`) or behind auth.

## Checks

- `./mvnw verify` or `./gradlew build` passes, including tests.
- App starts with each profile; config validation fails fast on missing values.
- No secrets in the repo; no entities returned from controllers.
- SQL log of key endpoints shows no N+1 pattern.
- Security: unauthenticated requests get 401, wrong roles get 403, tested.
- `/actuator/health` works; metrics endpoint is not public.

## Common mistakes

- Mixing `javax.*` and `jakarta.*` imports after an upgrade.
- `@Transactional` on private methods or self-calls (proxy does not apply).
- `ddl-auto=update` in production.
- Catching exceptions and returning 200 with an error body.

## Output

- Code changes by file, config added, and test results.
- For reviews: findings ordered by severity, each with file, line, problem and fix.
