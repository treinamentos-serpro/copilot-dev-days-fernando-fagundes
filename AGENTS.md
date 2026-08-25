# Soc Ops Application Guidelines

## Mandatory Pre-Commit Checklist
Always perform the following before completing requests:
1. **Lint/Verify:** Check code formatting and rules. 
2. **Build:** `cd socops && ./mvnw clean package`
3. **Test:** `cd socops && ./mvnw test`

## Stack & Env
- **Stack:** Java 21, Spring Boot 3.4.2 (Web, Thymeleaf)
- **Run:** `cd socops && ./mvnw spring-boot:run`

## Docs & Rules
- **UI:** Apply UI logic via `.github/instructions/*.instructions.md` rules.
- **Reference:** `workshop/GUIDE.md`, `CONTRIBUTING.md`.
