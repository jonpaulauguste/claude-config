# Java testing

Existing project choices win.

- Run with `./mvnw test` or `./gradlew test`. Use `verify` or `build` if integration tests are bound to those.
- JUnit 5, with `@ParameterizedTest` for many inputs to the same behaviour.
- AssertJ for readable assertions, Mockito for mocks.
- Spring Boot: plain unit tests for services, `@WebMvcTest` for controllers, `@DataJpaTest` for repositories, `@SpringBootTest` only for full integration.
- Use Testcontainers when behaviour depends on the real database.
- Inject a `Clock` for time-based logic.
