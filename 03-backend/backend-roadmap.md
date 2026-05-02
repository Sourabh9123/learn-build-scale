# Backend Engineering Roadmap

Backend engineering is the craft of building reliable services that receive requests, apply business logic, store data, communicate with other systems, and remain observable in production.

## Backend Knowledge Graph

```mermaid
flowchart TD
    A[HTTP and APIs] --> B[Web Framework]
    B --> C[Validation and Serialization]
    C --> D[Databases]
    D --> E[Transactions and Indexes]
    B --> F[Authentication]
    F --> G[Authorization]
    B --> H[Testing]
    D --> I[Caching]
    B --> J[Background Jobs]
    J --> K[Queues]
    B --> L[Logging and Metrics]
    L --> M[Observability]
    B --> N[Docker]
    N --> O[Deployment]
    O --> P[Production Operations]
```

## Phase 1: Web Fundamentals

### Learn

- HTTP methods: GET, POST, PUT, PATCH, DELETE.
- Status codes: 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500.
- Headers, cookies, query params, path params.
- JSON request/response.
- REST conventions.
- Idempotency.
- Pagination.
- Filtering and sorting.

### Build

- Todo API.
- Notes API.
- Contact manager API.

### Interview Questions

- What happens when a user enters a URL in the browser?
- Difference between PUT and PATCH?
- What makes an API idempotent?
- Why should list APIs use pagination?

## Phase 2: Databases

### SQL Topics

- Tables, rows, columns.
- Primary key and foreign key.
- Normalization.
- Joins.
- Indexes.
- Transactions.
- Isolation levels.
- Migrations.
- Query optimization.

### NoSQL Topics

- Document stores.
- Key-value stores.
- Wide-column stores.
- Graph databases.
- Denormalization.
- Eventual consistency.

### Build

- Blog API with users, posts, comments, tags.
- Inventory API with stock movements.

### Must Practice

```sql
SELECT
JOIN
GROUP BY
HAVING
ORDER BY
LIMIT/OFFSET
INSERT
UPDATE
DELETE
EXPLAIN
```

## Phase 3: Auth And Security

### Topics

- Password hashing.
- Sessions.
- JWT.
- OAuth2 basics.
- Role-based access control.
- API keys.
- CORS.
- CSRF.
- SQL injection.
- XSS basics.
- Secrets management.
- Rate limiting.

### Build

- Auth service with registration, login, refresh token, logout.
- Role-based admin endpoints.

### Interview Questions

- JWT vs session auth?
- Where should tokens be stored?
- What is CSRF?
- How do you protect against SQL injection?
- How would you design API rate limiting?

## Phase 4: Production Patterns

### Topics

- Configuration with environment variables.
- Structured logging.
- Metrics.
- Tracing.
- Health checks.
- Retries.
- Timeouts.
- Circuit breakers.
- Background jobs.
- Message queues.
- Caching.
- Docker.
- CI/CD basics.

### Build

- Notification service:
  - API accepts notification request.
  - Queue stores jobs.
  - Worker sends email/SMS mock.
  - Retry failed jobs.
  - Dead-letter failed messages.
  - Admin endpoint shows status.

## Phase 5: API Design Maturity

### Good API Checklist

- Clear resource names.
- Stable IDs.
- Validation errors are useful.
- Pagination exists for large lists.
- Requests are traceable by request ID.
- Mutating requests are idempotent when needed.
- Sensitive data is never logged.
- API docs are generated.
- Backward compatibility is considered.

### Example API Shape

```text
POST   /v1/users
GET    /v1/users/{user_id}
PATCH  /v1/users/{user_id}
GET    /v1/users?limit=50&cursor=abc
POST   /v1/orders
GET    /v1/orders/{order_id}
POST   /v1/orders/{order_id}/cancel
```

## Backend Project Progression

| Project | Concepts |
|---|---|
| Todo API | Routes, validation, CRUD |
| Blog API | Relationships, auth, pagination |
| Expense tracker | Aggregations, reports |
| Notification service | Queue, workers, retries |
| URL shortener | Caching, analytics, rate limits |
| E-commerce backend | Inventory, payments, idempotency |
| AI support bot backend | RAG, streaming, evals |

## Backend Interview Readiness

You should be able to:

- Explain request lifecycle from client to database and back.
- Design schemas for common products.
- Write SQL queries confidently.
- Explain auth flows.
- Build APIs with tests.
- Debug slow endpoints.
- Explain caching and queue tradeoffs.
- Discuss deployment and observability.

