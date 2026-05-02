# Portfolio Projects

Projects should prove that you can build, reason, debug, and explain. A good portfolio project has clear requirements, a clean README, tests, architecture diagram, and tradeoff notes.

## Project Dependency Graph

```mermaid
flowchart TD
    A[CLI Tool] --> B[Simple REST API]
    B --> C[Auth + Database API]
    C --> D[Dockerized Backend]
    D --> E[Queue + Worker System]
    E --> F[System Design Project]
    D --> G[RAG App]
    G --> H[Agentic Backend]
    F --> I[Portfolio Ready]
    H --> I
```

## Project 1: Python CLI Productivity Tool

### Features

- Add/list/update/delete tasks.
- Store data locally in JSON or SQLite.
- Search tasks.
- Export report.

### Skills

- Python packaging.
- File I/O.
- CLI arguments.
- Testing.

## Project 2: Notes API

### Features

- CRUD notes.
- Tags.
- Search.
- Pagination.
- Validation.
- Tests.

### Stack

```text
FastAPI
SQLite or PostgreSQL
pytest
Docker
```

## Project 3: Authenticated Blog API

### Features

- Register/login/logout.
- Password hashing.
- JWT or sessions.
- User roles.
- Posts and comments.
- Pagination.
- Rate limiting.

### Interview Value

This gives you examples for auth, API design, database modeling, and testing.

## Project 4: Notification Service

### Features

- API accepts notifications.
- Queue stores jobs.
- Worker processes jobs.
- Retry failed jobs.
- Dead-letter queue.
- Admin status endpoint.
- Metrics.

### Architecture

```mermaid
flowchart LR
    Client --> API[Notification API]
    API --> DB[(PostgreSQL)]
    API --> Queue[(Redis Queue)]
    Queue --> Worker[Worker]
    Worker --> Provider[Email/SMS Mock]
    Worker --> DB
```

## Project 5: URL Shortener With Analytics

### Features

- Shorten URL.
- Redirect.
- Custom aliases.
- Expiry.
- Redis cache.
- Click analytics.
- Rate limiting.

### System Design Topics

- Hot path optimization.
- Cache.
- Async analytics.
- Collision handling.
- Idempotency.

## Project 6: AI Knowledge Base With RAG

### Features

- Upload documents.
- Ingest and chunk documents.
- Generate embeddings.
- Search relevant chunks.
- Ask questions with citations.
- Feedback button.
- Evaluation dataset.

### Architecture

```mermaid
flowchart LR
    Upload[Document Upload] --> Ingest[Ingestion Worker]
    Ingest --> Store[(Object Store or Filesystem)]
    Ingest --> Embed[Embedding Job]
    Embed --> Vector[(Vector DB)]
    User --> API[Chat API]
    API --> Retrieve[Retriever]
    Retrieve --> Vector
    API --> LLM[LLM]
    LLM --> Answer[Answer + Sources]
```

## Project 7: Agentic Interview Coach

### Features

- User uploads resume.
- User adds target job description.
- RAG over resume, notes, and job description.
- Agent creates weekly practice plan.
- Agent asks mock questions.
- Agent evaluates spoken/written answers.
- Dashboard tracks weak areas.

### Tools

- Resume parser.
- Question generator.
- Answer evaluator.
- Study plan updater.
- Calendar-like scheduler.

### Safety

- Do not claim guaranteed hiring outcomes.
- Show uncertainty.
- Keep user data private.
- Log tool calls.
- Allow user confirmation before destructive updates.

## Project README Template

Each project should include:

- Problem statement.
- Features.
- Tech stack.
- Architecture diagram.
- Database schema.
- API examples.
- Local setup.
- Test command.
- Design tradeoffs.
- Known limitations.
- Future improvements.

## Project Polish Checklist

- Clean README.
- Screenshots or API examples.
- Docker setup.
- `.env.example`.
- Tests.
- Lint/format command.
- Seed data.
- Architecture diagram.
- Error handling.
- Logs.
- No secrets in repo.

