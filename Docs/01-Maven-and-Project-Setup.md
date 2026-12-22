# FinCore – Maven Revision Notes

## 1. Maven
Maven is a Java build automation and dependency management tool.

Main responsibilities:
- Dependency management.
- Build automation.
- Project configuration.

## 2. POM
POM = Project Object Model.

`pom.xml` contains project configuration, dependencies, properties and plugins.

## 3. Parent POM
Provides inherited Maven configuration.

FinCore uses `spring-boot-starter-parent`.

Benefits:
- Dependency version management.
- Plugin configuration.
- Common build defaults.

## 4. Maven coordinates
`groupId : artifactId : version`

Identifies a particular project artifact and version.

## 5. SNAPSHOT
Represents a development version that can change frequently.

## 6. Dependency
An external library required by the application.

Example: Spring WebMVC, Validation.

## 7. Starter
A convenient dependency that brings together commonly required libraries.

## 8. Transitive dependency
A dependency brought into our project indirectly through another dependency.

## 9. Maven plugin
Performs build tasks such as compilation, testing and packaging.

## 10. Maven lifecycle
- clean – remove previous build output.
- compile – compile source code.
- test – execute tests.
- package – create JAR.
- install – install artifact in local Maven repository.

## 11. Dependency scope
`test` scope makes a dependency available for test compilation and execution, not normal production runtime.

## 12. FinCore configuration
- Java: 17
- Spring Boot: 4.2.1
- Build tool: Maven
- Packaging: JAR


Q1. Dependency vs Maven plugin


Interview-ready answer:
- Dependency: Provides libraries and classes that our application uses.
- Plugin: Executes build-related tasks such as compilation, testing, packaging and Spring Boot executable JAR creation.
Remember: Dependencies help build application functionality; plugins help perform build operations.

Q2. Spring Boot parent


You understood inherited configuration and version management.

Interview-ready answer:

Spring Boot starter parent provides common Maven configuration, plugin management and dependency management. This helps maintain compatible dependency versions without specifying every version manually.

Q3. Transitive dependency


Example:
FinCore
   |
   v
Library A
   |
   v
Library B


FinCore directly depends on A. If A requires B, Maven can automatically bring B into FinCore's dependency graph.

B is a transitive dependency of FinCore.