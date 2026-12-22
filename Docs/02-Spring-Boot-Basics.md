# Lesson 2 – Spring Boot Startup

## 1. @SpringBootApplication

A composite annotation combining:

- @SpringBootConfiguration
- @EnableAutoConfiguration
- @ComponentScan

## 2. @SpringBootConfiguration
Indicates that the class provides Spring configuration. Specialized form of @Configuration.

## 3. @EnableAutoConfiguration
Enables conditional automatic configuration based on available dependencies, beans and configuration.

## 4. @ComponentScan
Discovers Spring components in the current package and its subpackages by default.

## 5. SpringApplication.run()
Starts the Spring Boot application and initiates the Spring application context and application startup process.

## 6. ApplicationContext
Spring IoC container responsible for managing application beans and providing additional application infrastructure.

## 7. FinCore main class
FincoreApplication.java is the entry point of our Spring Boot application.

## Interview questions
1. What is @SpringBootApplication?
2. What are its three constituent annotations?
3. What is auto-configuration?
4. What is component scanning?
5. Why should the main class be in the root package?
6. What does SpringApplication.run() do?
7. What is ApplicationContext?