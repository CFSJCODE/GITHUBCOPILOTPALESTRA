🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

Professional Social Bingo for Team Events and Workshops

Soc Ops is a polished Spring Boot application that turns icebreakers into a modern social bingo experience. The project is ideal for event facilitators, workshop leaders, and engineering teams building real-world web applications.

---

## Key Highlights

- **Social-first experience:** Generate randomized bingo boards that prompt meaningful conversation.
- **Modular architecture:** Clean separation between REST API, business logic, and UI templates.
- **Developer-ready:** Includes build, test, lint, and style automation with Maven.
- **Workshop-ready:** Comes with guided learning material in `workshop/`.

---

## What is Soc Ops?

Soc Ops is a social game built for in-person gatherings. Players receive a bingo board filled with conversation prompts, and the first person to connect five matching responses wins.

This repository demonstrates how to build and maintain a production-quality Java web app while offering a practical example for teaching and team collaboration.

---

## Professional Workflow

### Prerequisites

- Java 21 JDK
- Maven 3.9+ or the included Maven Wrapper

### Run locally

```bash
cd socops
./mvnw spring-boot:run
```

Visit `http://localhost:8080`

### Build & validate

```bash
cd socops
./mvnw clean package
./mvnw test
./mvnw spotless:apply
./mvnw verify
```

---

## Architecture overview

- `socops/src/main/java/com/socops/web/BingoRestController.java` — HTTP routes and API endpoints
- `socops/src/main/java/com/socops/service/BoardAssembler.java` — board generation and game logic
- `socops/src/main/java/com/socops/data/IcebreakerPrompts.java` — prompt dataset for the bingo board
- `socops/src/main/resources/templates/game.html` — Thymeleaf-powered frontend view

---

## Why this repo is valuable

Soc Ops provides a controlled yet extensible project template for:

- rapid Java web app prototyping
- teaching Spring Boot and Thymeleaf
- exploring REST API design with a simple game backend
- practicing automated code quality enforcement

---

## Ready to extend

Suggested next steps:

1. Customize game prompts and UX.
2. Add new bingo modes or scoring rules.
3. Create a CI pipeline for automated builds and deployment.

Need a quick onboarding guide? See `WORKSPACE_INSTRUCTIONS.md` and `WELCOME.md`.

---

## Workshop materials

Explore the full workshop content at: [workshop/GUIDE.md](workshop/GUIDE.md)

---

## Contribution

Contributions are welcome. Start by reviewing the codebase, improving test coverage, or adding a new interactive mode.
