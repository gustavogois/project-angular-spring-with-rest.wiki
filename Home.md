# Macro Architecture / Tools

- backend: Spring Boot, Spring Framework (MVC, Data JPA)
    - Spring initializr: https://start.spring.io/
    - Postman: API Testing
    - Flyway: database migration
- MySQL
- Security: HTTPS, Token and OAuth 2 (password flow)

# [Step 01: Initial Setup](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/Step-01---Initial-Setup)

# Spring configuration

## Dependencies
- Spring Initializer: Web, JPA, DevTools 
    - spring-boot-starter-data-jpa: offers many facilities to JPA Configuration
    - spring-boot-starter-web: offers built-in tomcat
    - spring-boot-devtools: automatic deploy
    - spring-boot-starter-test
    - spring-boot-maven-plugin
    - mysql
    - flyway

*Note: maven is already built into the project, so you do not need to have maven installed to run the project*

## Sources and Annotations

- ```pt.gois.algaworks.algamoneyapi.AlgamoneyApiApplication``` - created to start our application.
    - ```@SpringBootApplication``` - embeds several annotations, such as ```@EnableAutoConfiguration``` (checks the dependencies and execute the downloads), ```@ComponentScan``` (**scan all classes under this**)

## Database connection

```\resources\application.properties```

### Flyway (DB Migration)

- create ```db\migration``` under ```resources```
