# GiveGrid

GiveGrid is a Spring Boot web application for coordinating item-based donations. Instead of asking people to donate money, the platform lets users list items and submit requests to donate available goods.

## What it does

- User registration and login, with buyer and seller roles.
- Seller product listings, including descriptions, quantities and condition.
- Product browsing and search.
- A buyer cart and item-based donation requests.
- Seller review of incoming requests, with pending-request and donation-history views.
- Thymeleaf-rendered web pages backed by a MySQL database.

## Technology

- Java 17
- Spring Boot 3.2.5
- Spring MVC and Thymeleaf
- Spring Data JPA / Hibernate
- Spring Security
- MySQL

## Project structure

```text
src/main/java/com/GiveGrid/store/
├── config/       # Security and application configuration
├── controller/   # Web request handlers
├── entity/       # JPA data models
├── repository/   # Database access
└── service/      # Application and business logic

src/main/resources/
├── static/       # CSS and other static assets
└── templates/    # Thymeleaf pages
```

## Run locally

You will need Java 17, Maven and a running MySQL instance.

1. Create a MySQL database, for example `givegrid`.
2. Set the following environment variables before starting the application:

   ```bash
   export DB_URL="jdbc:mysql://localhost:3306/givegrid"
   export DB_USERNAME="your_mysql_username"
   export DB_PASSWORD="your_mysql_password"
   export REMEMBER_ME_KEY="$(openssl rand -base64 32)"
   ```

   On Windows PowerShell, set the equivalent values with `$env:DB_URL`, `$env:DB_USERNAME`, `$env:DB_PASSWORD` and `$env:REMEMBER_ME_KEY`.

3. Start the application from the repository root:

   ```bash
   mvn spring-boot:run
   ```

4. Open the local address printed by Spring Boot (by default, `http://localhost:8080`).

Hibernate is configured to update the database schema at startup. For a production deployment, use managed schema migrations and review the database configuration before deployment.

## Security notes

- Database credentials and the remember-me signing key are read from environment variables; never commit them to Git.
- If a credential has ever been committed, rotate it. Removing it from the latest version does not remove it from Git history.
- The current Spring Security configuration disables CSRF protection. Review and address this before exposing the application to the public internet.
- Review authentication and authorization rules before a public deployment.

## Project status

This repository contains a development project. It should not be assumed to be a production-hardened or widely deployed donation platform.
