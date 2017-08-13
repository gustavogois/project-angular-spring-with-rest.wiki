# Macro Architecture / Tools

- backend: Spring Boot, Spring Framework (MVC, Data JPA)
    - Spring initializr: https://start.spring.io/
    - Postman: API Testing
- MySQL
- Security: HTTPS, Token and OAuth 2 (password flow)

# [Step 01: Initial Configuration]()

# Spring configuration

## Dependencies
- Spring Initializer: Web, JPA, DevTools 
    - spring-boot-starter-data-jpa: offers many facilities to JPA Configuration
    - spring-boot-starter-web: offers built-in tomcat
    - spring-boot-devtools: automatic deploy
    - spring-boot-starter-test
    - spring-boot-maven-plugin

*Note: maven is already built into the project, so you do not need to have maven installed to run the project*

## ```pt.gois.algaworks.algamoneyapi.AlgamoneyApiApplication``` - criada para inicializar a nossa aplicação.