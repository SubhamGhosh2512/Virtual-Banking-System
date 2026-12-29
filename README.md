# Virtual Banking System (VBS)

Full-stack banking web application built for Value-Based Studies, featuring a customer dashboard and an admin dashboard.

## Tech Stack
- *Backend:- Java 17, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, Maven
- *Database:- MySQL
- *Frontend:- HTML5, CSS, JavaScript
- *Version Control:- Git

## Features & Rules
- Customer and admin dashboards
- Balance checks, recipient verification, and rejection of invalid amounts or self-transfers
- Overdraft protection and guardrails preventing deletion of accounts that still hold funds
- Dual-sided transaction logging so balances and history stay consistent

## Local Setup
1. Create src/main/resources/application.properties locally (ignored via .gitignore):
   properties
   spring.datasource.url=jdbc:mysql://localhost:3306/virtual_banking_db
   spring.datasource.username=YOUR_DB_USERNAME
   spring.datasource.password=YOUR_DB_PASSWORD
   spring.jpa.hibernate.ddl-auto=update
   
2. Run the app:
   bash
   .\mvnw.cmd spring-boot:run
   
3. Open
4. http://localhost:8080.

## Author
*Subham Sandip Ghosh* — [@SubhamGhosh2512](https://github.com/SubhamGhosh2512)
