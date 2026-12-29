# Library App 2

This is the second version of the library app.

The backend is a Maven project with five Spring Boot services. The [root POM](pom.xml) groups them for builds. Each service has its own entry point.

## Find a service

| Module | Responsibility | Maven artifact |
| --- | --- | --- |
| [registr](registr/pom.xml) | Eureka service registry | `registr` |
| [gateway](gateway/pom.xml) | API routing with Spring Cloud Gateway | `api-gateway` |
| [auth](auth/pom.xml) | Authentication and token management | `auth-service` |
| [order](order/pom.xml) | Order processing | `order` |
| [payment](payment/pom.xml) | Payment processing | `payment` |

## Compile locally

Use JDK 17 and Maven. From the directory containing the root `pom.xml`, check that Maven uses the expected JDK and validate the project structure:

```sh
mvn -version
mvn validate
```

To compile all five services, run `mvn compile`. For a change limited to the gateway, select its directory instead:

```sh
mvn -pl gateway -am compile
```

`-pl` selects a module by its path relative to the root. Use `gateway` here even though its artifact ID is `api-gateway`. The `-am` flag includes any required modules from the same build.

Compilation leaves the services stopped. To run tests for one module, use, for example, `mvn -pl order -am test`. Tests that start a Spring context may require additional local configuration.
