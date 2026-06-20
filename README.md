# Controlled Chaos — Text Adventure Game

A full-stack, choose-your-own-adventure game built as a **team project** for **CS 506: Introduction to Software Engineering** at the **University of Wisconsin–Madison** (Fall 2025).

Players explore a branching story, make decisions that affect health and inventory, and navigate an interactive SVG story map — all powered by a React frontend, Spring Boot REST API, and MySQL database.

---

## About the Project

**Controlled Chaos** is an interactive text-based adventure game where every choice shapes the outcome. Players read story scenes, pick from branching paths, manage an HP bar and inventory, and track their progress on a live scene graph. The game supports multiple endings, flag-gated choices (e.g. needing a torch to enter a cave), and server-side state so player progress cannot be tampered with in the browser.

This repository is the complete monorepo: frontend, backend, database migrations, Docker deployment, and project documentation.

---

## Team & Agile Development

This was a **six-person team project** developed over the semester using **Agile and Scrum** practices as required by the course:

- **Sprint-based delivery** — work was planned and shipped in timed sprints (Sprint 0 through Sprint 3)
- **Scrum ceremonies** — regular standups, sprint planning, reviews, and retrospectives
- **Rotating roles** — Scrum Master and Product Owner responsibilities rotated each sprint so every member experienced both technical and product leadership
- **User stories & backlog** — features were broken into stories, prioritized, and tracked through the sprint backlog
- **Continuous integration** — GitLab CI runs backend tests and frontend lint/build on each push

| Sprint   | Scrum Master | Product Owner |
| -------- | ------------ | ------------- |
| Sprint 0/1 | Will       | Sreekar       |
| Sprint 2   | Rishabh    | Yasir         |
| Sprint 3   | Zhiwei     | Shams         |

---

## Features

- **Branching narrative** — scenes and choices stored in the database, not hardcoded in the UI
- **Health system** — HP tracked server-side with visual health bar feedback
- **Inventory & flags** — collect items (torch, key, map, etc.) that unlock new choices
- **Interactive story map** — SVG scene graph with nodes, edges, and current-location highlighting
- **Multiple endings** — terminal scenes mark story conclusions
- **REST API** — clean separation between React UI and Spring Boot game logic
- **Dockerized deployment** — full stack runs with a single `docker-compose` command

---

## Tech Stack

| Layer      | Technologies |
| ---------- | ------------ |
| Frontend   | React 19, Vite, React Bootstrap, Vitest |
| Backend    | Java 17, Spring Boot 3, Spring Data JPA, Gradle |
| Database   | MySQL 8.0 |
| DevOps     | Docker, Docker Compose, Nginx, GitLab CI |

```mermaid
flowchart LR
    subgraph Client
        A[React + Vite]
    end
    subgraph Server
        B[Spring Boot REST API]
    end
    subgraph Data
        C[(MySQL)]
    end
    A <-->|HTTP / REST| B
    B <--> C
```

---

## Architecture

The app follows a classic **three-tier architecture** deployed via Docker Compose:

![System architecture diagram](assets/architecture-diagram.png)

1. **Frontend** (`frontend/`) — React components handle UI only: story text, choices, health bar, inventory, and SVG map. Nginx serves the built app and proxies `/api/*` to the backend.
2. **Backend** (`api/`) — Spring Boot owns game logic, session management, and choice validation through `GameController` and `ItemController`.
3. **Database** (`database/`) — MySQL stores scenes, choices, items, and per-player session state (`flags_json`). Schema and seed data are applied on first startup via `V1__schema.sql` and `V2__seed.sql`.

**Key gameplay flow:** when a player clicks a choice, the frontend sends `POST /api/game/session/{id}/choice/{choiceId}`. The backend validates the choice, updates health/inventory flags, advances the scene, persists to the database, and returns the new scene as JSON.

See [Architecture](docs/architecture/ARCHITECTURE.md) and [API Documentation](docs/api/API_DOCUMENTATION.md) for full details.

---

## Project Structure

```
Text_based_game/
├── frontend/          # React + Vite app
├── api/               # Spring Boot REST API
├── database/
│   ├── migrations/    # Schema and seed SQL
│   └── docs/          # Game flow documentation
├── docs/              # Architecture, testing, Docker, research
├── assets/            # Architecture diagram, team logo, design artifacts
├── docker-compose-full.yml
└── Dockerfile.db
```

---

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)
- For local development without Docker: Node.js 20+, Java 17+, MySQL 8.0

### Run with Docker (recommended)

```bash
docker-compose -f docker-compose-full.yml up --build
```

| Service  | URL |
| -------- | --- |
| Frontend | http://localhost |
| API      | http://localhost:8080 |

### Run locally (development)

```bash
# Database — use Docker or a local MySQL instance
docker-compose -f docker-compose-full.yml up db

# Backend
cd api && ./gradlew bootRun

# Frontend
cd frontend && npm install && npm run dev
```

The Vite dev server proxies `/api` requests to `http://localhost:8080`.

See [Docker Setup Guide](docs/docker/DOCKER.md) and [Testing Guide](docs/testing/TESTING.md) for more.

---

## Individual Contributions (Shams)

I contributed across frontend, infrastructure, and data design — always in collaboration with teammates who owned the Spring Boot services, game logic, and story seed content. I also served as **Product Owner in Sprint 3**, prioritizing the backlog and aligning the team on requirements.

### Initial React layout (`AppLayout.jsx`)

Built the first version of the main game screen using React Bootstrap: a **sidebar column** (scene title, inventory, story map) and a **main column** (story text and choice buttons). Set up the shared state pattern — `sceneInfo` and `inventory` in `AppLayout`, passed down via props, updated via callbacks (`onSceneChange`, `handleInventory`) — and defined the shared theme so the UI stayed consistent.

### SVG story map (`StoryMap.jsx`)

Implemented the interactive scene graph. Fetches node/edge data from `GET /api/game/story-map` and renders **SVG elements**: labeled rectangle nodes, directed edges with arrow markers, and a pulse highlight on the player's current location. Edges are styled differently for health changes and flag-gated paths.

### Database schema design

Helped design the core MySQL schema, modeling the story as a **graph in relational tables**: `scenes` (nodes), `choices` (edges with `requires_flag` / `sets_flag`), and `game_sessions` (player position + `flags_json` for health and inventory). Teammates implemented the JPA entities, repositories, and seed data on top of this schema.

### Docker configuration and deployment

Contributed to **`docker-compose-full.yml`** (MySQL + Spring Boot + Nginx frontend on a shared network with DB health checks), **`Dockerfile.db`** (auto-initialize schema/seed on first startup), and the **Nginx reverse proxy** so the frontend calls `/api/...` without hardcoded backend URLs. This gave the whole team a one-command local environment.

---

## Documentation

| Document | Description |
| -------- | ----------- |
| [Architecture](docs/architecture/ARCHITECTURE.md) | System design and data flow |
| [API Documentation](docs/api/API_DOCUMENTATION.md) | REST endpoint reference |
| [Frontend Components](docs/frontend/FRONTEND_COMPONENTS.md) | React component overview |
| [Docker Setup](docs/docker/DOCKER.md) | Container deployment guide |
| [Testing](docs/testing/TESTING.md) | Frontend and backend test instructions |
| [Style Guide](docs/conventions/STYLE.md) | Coding conventions |
| [Game Documentation](database/docs/GAME_DOCUMENTATION.md) | Scene and choice reference |

---

## Course Context

**CS 506: Introduction to Software Engineering** — University of Wisconsin–Madison, Fall 2025.

The course emphasizes real-world software engineering practices: team collaboration, Agile/Scrum methodology, requirements gathering, full-stack implementation, testing, and deployment. This project was our team's semester deliverable, built from specification through working software.
