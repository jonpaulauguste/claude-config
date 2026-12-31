# Java

Existing project choices win. These are defaults for new code.

## Tools
- Build with the wrapper if present: `./mvnw verify` or `./gradlew build`.
- Test with JUnit 5.
- Use the Java version set in the build file. For a new project, use a current LTS release.

## Practices
- Prefer immutable data: `record` for data carriers, `final` fields.
- Inject dependencies through constructors.
- Use `Optional` for return values that may be empty, not for fields or parameters.
- Close resources with try-with-resources.
- Catch specific exceptions and keep the cause when rethrowing.
- Use parameterized queries. Never build SQL by joining strings.

## Spring Boot
- Keep controllers thin: controller, service, repository.
- Return DTOs from APIs, not database entities.
- Validate request bodies with Bean Validation.
