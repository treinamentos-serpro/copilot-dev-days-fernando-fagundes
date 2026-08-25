# Soc Ops

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

> A Java + Spring Boot workshop project where you build a playable **Social Bingo** game while learning how to work with **GitHub Copilot in Agent Mode**.

[🚀 Open the Lab Guide](workshop/GUIDE.md) · [🎮 Live Demo](https://copilot-dev-days.github.io/agent-lab-java/) · [📘 Workshop Site](https://copilot-dev-days.github.io/agent-lab-java/docs/)

---

## Why this project exists

Soc Ops is the hands-on lab for exploring modern AI-assisted development in VS Code. Instead of reading about agents in the abstract, you improve a real app:

- generate better context for Copilot
- redesign a frontend with design-first prompting
- create custom quiz content with specialized agents
- ship new features with multi-agent and TDD workflows

---

## What you build

By the end of the workshop, you will have a lightweight in-person mixer game where players:

- start a new Social Bingo board
- find people who match each prompt
- mark matching squares as they go
- get a celebratory win state when they complete 5 in a row

The app is intentionally small, which makes it ideal for experimenting with prompt quality, agent collaboration, and iterative UI changes.

---

## Workshop journey

| Part | Focus | Outcome |
|------|-------|---------|
| [**00**](workshop/00-overview.md) | Overview | Understand the lab flow and success criteria |
| [**01**](workshop/01-setup.md) | Context Engineering | Teach Copilot how this codebase works |
| [**02**](workshop/02-design.md) | Design-First Frontend | Reimagine the experience with stronger UI direction |
| [**03**](workshop/03-quiz-master.md) | Custom Agent | Generate fresh bingo prompts with a quiz specialist |
| [**04**](workshop/04-multi-agent.md) | Multi-Agent Development | Add features using coordinated agents and TDD |

> 📝 Prefer offline reading? Everything is also available in [`workshop/`](workshop/).

---

## Quick start

### Prerequisites

- [Java 21 JDK](https://adoptium.net/) or higher
- [Apache Maven 3.9+](https://maven.apache.org/) or the included Maven Wrapper
- VS Code with GitHub Copilot

### Run locally

```bash
cd socops
./mvnw spring-boot:run
```

Then open the app in your browser and start iterating.

### Build

```bash
cd socops
./mvnw clean package
```

### Test

```bash
cd socops
./mvnw test
```

---

## Tech stack

- **Java 21**
- **Spring Boot 3.4.2**
- **Thymeleaf**
- **Custom CSS utility classes**
- **GitHub Copilot agent workflows in VS Code**

---

## Best entry points

- `/workshop/GUIDE.md` — main workshop hub
- `/socops/src/main/resources/templates/game.html` — primary UI
- `/socops/src/main/resources/static/css/app.css` — utility styling system
- `/socops/src/main/java/com/socops/web/BingoRestController.java` — backend game API

---

## Deployment

The workshop site deploys automatically to GitHub Pages on push to `main`.
