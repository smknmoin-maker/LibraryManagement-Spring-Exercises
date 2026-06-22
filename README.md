# Library Management - Spring Exercises

This repository contains 9 Spring Framework / Spring Boot exercises for the Library Management application.

## Exercises

1. Configuring a Basic Spring Application
2. Implementing Dependency Injection
3. Implementing Logging with Spring AOP
4. Creating and Configuring a Maven Project
5. Configuring the Spring IoC Container
6. Configuring Beans with Annotations
7. Implementing Constructor and Setter Injection
8. Implementing Basic AOP with Spring
9. Creating a Spring Boot Application

## How to Run Exercises 1 to 8

Open the required exercise folder in Eclipse or IntelliJ IDEA.

Run:

```bash
mvn clean install
```

Then run:

```text
src/main/java/com/library/LibraryManagementApplication.java
```

## How to Run Exercise 9

Open `Exercise9_SpringBootApplication`.

Run:

```bash
mvn spring-boot:run
```

Test API:

```text
GET http://localhost:8080/books
POST http://localhost:8080/books
```

## Screenshots

All output screenshots are available in the `screenshots` folder.
