# Soc Ops Application Guidelines

## Mandatory Pre-Commit Checklist
Always perform the following before completing requests:
1. **Lint/Verify:** Check code formatting and rules. 
2. **Build:** `cd socops && ./mvnw clean package`
3. **Test:** `cd socops && ./mvnw test`

## Stack & Env
- **Stack:** Java 21, Spring Boot 3.4.2 (Web, Thymeleaf)
- **Run:** `cd socops && ./mvnw spring-boot:run`

## Design Guide
- **Aesthetic:** "Retro-Fun / Pop Art" with bouncy interactions, overriding generic UI conventions.
- **Colors:** Neon gradient backgrounds (`#1A0B2E` to `#4B1D52`), teal (`#00E5FF`), hot pink (`#FF2A54`), and bright amber/yellow accents.
- **Typography:** `Syne` for bold/expressive headings, `DM Sans` for readable body text.
- **Motion:** Staggered load animations (`tile-enter`), playful scaling/popping interactions, and bouncy transitions.
- **Style:** Glassmorphism on base cells, deep drop-shadows on buttons, and chunky offset shadows to give a tactile feel.

## Docs & Rules
- **UI:** Apply UI logic via `.github/instructions/*.instructions.md` rules.
- **Reference:** `workshop/GUIDE.md`, `CONTRIBUTING.md`.
