# Python Backend Roadmap

Python backend interviews test both backend fundamentals and Python-specific depth. You should be able to write clean Python, build APIs, debug async behavior, and explain language internals.

## Python Backend Graph

```mermaid
flowchart TD
    A[Python Core] --> B[Typing and Clean Code]
    A --> C[Testing]
    A --> D[Packaging and Environments]
    B --> E[FastAPI or Django]
    C --> E
    E --> F[ORM and Database]
    F --> G[Auth and Security]
    E --> H[Async and Concurrency]
    H --> I[Background Jobs]
    I --> J[Production Deployment]
    J --> K[Observability]
```

## Python Core

### Must Know

- Lists, tuples, dicts, sets.
- Mutability and references.
- Comprehensions.
- Functions and closures.
- Decorators.
- Generators and iterators.
- Context managers.
- Exceptions.
- Dataclasses.
- Type hints.
- Modules and packages.
- Virtual environments.

### Interview Questions

- What is the difference between list and tuple?
- How does a dictionary work internally?
- What are mutable default arguments and why are they dangerous?
- What is a decorator?
- What is a generator?
- What is a context manager?
- What is the GIL?

## Python Web Frameworks

Choose one primary framework:

- FastAPI for modern async APIs, type hints, OpenAPI docs, and microservices.
- Django for batteries-included web apps, admin, ORM, auth, and mature ecosystem.

For interview prep, FastAPI is often faster for portfolio APIs. Django is excellent if you want deep full-stack backend maturity.

## FastAPI Track

### Learn

- Path and query params.
- Pydantic models.
- Dependency injection.
- Request validation.
- Response models.
- Middleware.
- Exception handlers.
- Background tasks.
- Async endpoints.
- OpenAPI docs.

### Build

- Notes API.
- Auth API.
- File upload API.
- Job processing API.

### Production Stack

```text
FastAPI
Uvicorn/Gunicorn
PostgreSQL
SQLAlchemy or SQLModel
Alembic
Redis
Celery/RQ/Arq
Pytest
Docker
```

## Django Track

### Learn

- Models.
- Views.
- URLs.
- Forms/serializers.
- Django ORM.
- Admin.
- Middleware.
- Auth.
- Django REST Framework.
- Migrations.
- Signals.

### Build

- Blog with admin.
- E-commerce backend.
- REST API with DRF.

## Database Layer

### SQLAlchemy Topics

- Engine and session.
- Declarative models.
- Relationships.
- Lazy vs eager loading.
- Transactions.
- Alembic migrations.
- Connection pooling.

### Django ORM Topics

- QuerySets.
- `select_related`.
- `prefetch_related`.
- Aggregations.
- Transactions.
- Migrations.

### Interview Questions

- What is the N+1 query problem?
- What is a transaction?
- What is an index?
- How do you handle database migrations safely?
- What is connection pooling?

## Async Python

### Learn

- `async` and `await`.
- Event loop.
- Coroutines.
- Tasks.
- `asyncio.gather`.
- Blocking vs non-blocking I/O.
- Async database drivers.
- When not to use async.

### Common Mistake

Using async endpoints but calling blocking libraries inside them. This can block the event loop and reduce concurrency.

### Interview Questions

- What is the difference between concurrency and parallelism?
- How does `asyncio` work?
- Does async make CPU-bound code faster?
- How would you run CPU-heavy tasks in a Python backend?

## Testing

### Test Types

- Unit tests.
- Integration tests.
- API tests.
- Database tests.
- Contract tests.

### Tools

- pytest.
- pytest-asyncio.
- httpx test client.
- factory_boy or model_bakery.
- coverage.py.

### Minimum Test Checklist

- Success path.
- Validation error.
- Auth failure.
- Permission failure.
- Not found.
- Database constraint.
- Idempotency if relevant.

## Python Production Checklist

- Dependency lock file.
- Environment-specific config.
- Structured logs.
- Request IDs.
- Database migrations.
- Health endpoint.
- Graceful shutdown.
- Timeouts.
- Error handling.
- Metrics.
- Dockerfile.
- CI test command.
- Secrets outside code.

## Python Backend Capstone

Build a job board API:

- User registration/login.
- Company profiles.
- Job posts.
- Search/filter jobs.
- Applications.
- Resume upload.
- Admin moderation.
- Background email notifications.
- Redis cache for popular searches.
- PostgreSQL full-text search or external search.
- Tests and Docker.

