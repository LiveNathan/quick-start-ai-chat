# Project Base for Vaadin and Spring Boot

This project can be used as a starting point to create your own Vaadin application with Spring Boot.
It contains all the necessary configuration and some placeholder files to get you started.

This project contains a simple chat application that demonstrates the sticky scroll feature in Vaadin. The chat bot will
simply echo back the user's message.

## Running the Application

To run the application, use the following command:

```bash
mvn spring-boot:run
```

After the application has started, you can view it at http://localhost:8080/ in your browser.

If you want to run the application locally in the production mode, use `spring-boot:run -Pproduction` command instead.

### Running Integration Tests

To run the tests using Google Chrome, execute

`mvn verify -Pit,production`

## Structure

Vaadin web applications are full-stack and include both client-side and server-side code in the same project.

| Directory                                  | Description |
|:-------------------------------------------| :--- |
| `src/main/frontend/`                       | Client-side source directory |
| `src/main/java/<groupId>/`                 | Server-side source directory |

## Code Formatting

The project includes the Spotless code formatter.

To use it from the command line, run `mvn spotless:apply`

## Useful links

- Read the documentation at [vaadin.com/docs](https://vaadin.com/docs).
- Follow the tutorials at [vaadin.com/tutorials](https://vaadin.com/tutorials).
- Create new projects at [start.vaadin.com](https://start.vaadin.com/).
- Search UI components and their usage examples at [vaadin.com/components](https://vaadin.com/components).
- Ask questions on [Stack Overflow](https://stackoverflow.com/questions/tagged/vaadin) or join our [Discord channel](https://discord.gg/MYFq5RTbBn).
- Report issues, create pull requests in [GitHub](https://github.com/vaadin/platform).