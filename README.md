# Todo App

![CI](https://github.com/evleh/todo-app/actions/workflows/CI.yml/badge.svg)

A full-stack todo application with a Spring Boot 3 / Java 21 REST API backend and a Vue 3 frontend.
Todos can have one level of subtasks.
Started as example code from a backend development course and extended independently to practice and refine full-stack fundamentals — including layered architecture, database persistence, authentication, authorization, and frontend-backend integration.
Also serves as a testbed for learning how to best use Claude Code as a development tool.

![Demo of the todo app](docs/images/demo.gif)

To make completing todos more fun, a small reward system plays a canvas sketch when a todo is marked done.
Currently there is one reward showing a star in which some parameters are randomized to make it unique.

![Star reward sketch](docs/images/randomStar.png)


## Tech Stack

### Backend
- **Java 21** / **Spring Boot 3**
- **Spring Security** — authentication and role-based / resource-level authorization
- **Spring Data JPA** / **Hibernate** — ORM and database access
- **PostgreSQL** — relational database, run via Docker
- **Maven** — build tool
- **JUnit 5** / **Mockito** — unit testing
- **Springdoc OpenAPI** — API documentation via Swagger UI

### Frontend
- **Vue 3** — component-based UI framework (Composition API, `<script setup>`)
- **TypeScript** — static typing
- **Vite** — build tool and dev server
- **PrimeVue** — UI component library (Aura theme)
- **Tailwind CSS** — utility-first CSS framework
- **Axios** — HTTP client for API calls
- **Zod** — schema validation for forms
- **p5.js** — canvas-based reward animation shown when a todo is completed

## Getting Started

**0. Configure environment variables**
```bash
cd backend
cp .env.example .env
```
Then replace the `JWT_SECRET` placeholder in `backend/.env` with a generated key (64 hex characters):
```bash
openssl rand -hex 32
```
`backend/.env` is gitignored. The app refuses to start without a valid `JWT_SECRET`.

**1. Start the database**
```bash
cd backend
docker compose up
```

**2. Run the backend**
```bash
cd backend
./mvnw spring-boot:run
```

**3. Run the frontend**
```bash
cd frontend
npm install
npm run dev
```

**4. Explore the API**

Swagger UI: http://localhost:8080/swagger.html

## API Overview

### Authentication
| Method | Path | Access | Description |
|--------|------|--------|-------------|
| `POST` | `/users` | Public | Register a new user |
| `POST` | `/auth/token` | Public | Login — returns an access token |

### Todos
| Method | Path | Access | Description |
|--------|------|--------|-------------|
| `GET` | `/todos` | Authenticated | Get all top-level todos owned by the current user, each with its nested `subtasks` |
| `GET` | `/todos/{id}` | Owner or Admin | Get a single todo |
| `POST` | `/todos` | Authenticated | Create a new todo |
| `POST` | `/todos/{parentId}/subtasks` | Owner of parent or Admin | Create a subtask under a todo |
| `PUT` | `/todos/{id}` | Owner or Admin | Update a todo |
| `DELETE` | `/todos/{id}` | Owner or Admin | Delete a todo (its subtasks are deleted too) |

**Subtasks:** nesting is limited to one level. Creating a subtask under a subtask returns `400 Bad Request`. A subtask always belongs to the owner of its parent.

### Users
| Method | Path | Access | Description |
|--------|------|--------|-------------|
| `GET` | `/users` | Admin only | List all users |
| `GET` | `/users/{id}` | Self or Admin | Get a user |
| `PUT` | `/users/{id}` | Self or Admin | Update a user |
| `DELETE` | `/users/{id}` | Admin only | Delete a user |

**Auth flow:**
1. Register via `POST /users`
2. Login via `POST /auth/token` with `{ "username": "...", "password": "..." }` — receive an `accessToken` (JWT)
3. Pass the token in subsequent requests: `Authorization: Bearer <accessToken>`

## Architecture

3-layer architecture with clear separation of concerns:

```
Controller  →  Service  →  Repository
   (HTTP)     (Logic)      (Database)
```

- **Controller** (`controller/`) — HTTP routing and request/response mapping. One controller per entity.
- **Service** (`service/`) — All business logic. Controllers delegate here.
- **Repository** (`repository/`) — JPA interfaces backed by Hibernate/PostgreSQL.
- **DTOs** (`dto/`) — Separate request/response objects used at API boundaries, keeping JPA entities out of the HTTP layer.
- **Security** (`security/`) — Spring Security configuration, token filter, and principal wrappers.

## Running Tests

```bash
cd backend
./mvnw test
```

## Continuous Integration

Two GitHub Actions workflows run on every push and pull request to `master`.

**CI** (`.github/workflows/CI.yml`) — can also be triggered manually:

- **`backend_tests`** — starts a PostgreSQL service container and runs `./mvnw test` against it.
- **`build_frontend`** — installs dependencies with `npm ci`, runs the linter (`npm run lint`), then `npm run build`.

**CodeQL** (`.github/workflows/codeql.yml`) — static security analysis with the `security-extended` query suite. Scans the Java backend, the TypeScript/Vue frontend, and the workflow files themselves. Findings show up as PR annotations and under the repo's *Security → Code scanning* tab.

## Known Limitations / What's next

- **Schema is recreated on every restart** — `ddl-auto=create` is set for development convenience; this would need to change before any production use.
- **No shared Axios instance** — services import `axios` directly; a shared instance with a request interceptor (to attach the JWT automatically) and a response interceptor (to handle 401s globally) should be extracted to `src/services/api.ts`.


