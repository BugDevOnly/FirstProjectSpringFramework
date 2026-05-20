# First Project Spring Framework – Task 1

## Description
A simple Spring Boot application demonstrating MVC pattern with Thymeleaf.

## Technologies
- Java 21+
- Spring Boot
- Spring Web MVC
- Thymeleaf
- Maven

## How to run
1. Clone the repository
2. Open in IntelliJ IDEA
3. Run `FirstProjectSpringFrameworkApplication.java`
4. Open browser and go to:
    - `http://localhost:8080/` – returns plain text
    - `http://localhost:8080/greeting` – returns HTML page
    - `http://localhost:8080/greeting?name=YourName` – personalized greeting

## Features
- `@RestController` – returns text response
- `@Controller` + Thymeleaf – returns HTML view
- Static image served from `/images/richganben.png`

## Screenshots

### Home page (plain text)
![Home page](screenshots/home.png)

### Greeting page without parameter
![Greeting default](screenshots/greeting-default.png)

### Greeting page with parameter
![Greeting with name](screenshots/greeting-name.png)

## Project structure