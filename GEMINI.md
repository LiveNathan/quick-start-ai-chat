# Project Overview

This is a Vaadin and Spring Boot project that implements a simple chat bot. The project is configured to use Maven for
dependency management and building. The chat bot is a proof of concept to demonstrate the sticky scroll feature in
Vaadin. It does not connect to any AI service and simply echoes back the user's message.

# Building and Running

## Running the application

To run the application, use the following Maven command:

```bash
mvn spring-boot:run
```

The application will be available at http://localhost:8080/.

## Running in production mode

To run the application in production mode, use the following command:

```bash
mvn spring-boot:run -Pproduction
```

## Running integration tests

To run the integration tests, use the following command:

```bash
mvn verify -Pit,production
```

# Development Conventions

## Code Formatting

The project uses the Spotless code formatter to ensure consistent code style. To format the code, run the following
command:

```bash
mvn spotless:apply
```

## Project Structure

The project follows the standard Maven project structure.

* `src/main/java`: Contains the Java source code for the application.
* `src/main/frontend`: Contains the client-side source code (TypeScript, CSS, etc.).
* `src/main/resources`: Contains the application resources, such as configuration files.
* `src/test/java`: Contains the Java source code for the tests.