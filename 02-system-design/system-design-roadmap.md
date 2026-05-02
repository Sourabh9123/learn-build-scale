# System Design Roadmap

System design is about tradeoffs. The interviewer is not looking for one perfect architecture. They are looking for your ability to clarify requirements, size the system, design APIs and data models, identify bottlenecks, and evolve a simple system into a scalable one.

## System Design Interview Flow

```mermaid
flowchart TD
    A[Clarify Requirements] --> B[Functional Requirements]
    A --> C[Non-functional Requirements]
    B --> D[APIs]
    C --> E[Capacity Estimate]
    D --> F[Data Model]
    E --> G[High-Level Design]
    F --> G
    G --> H[Deep Dives]
    H --> I[Scaling]
    H --> J[Consistency]
    H --> K[Failure Handling]
    H --> L[Security]
    I --> M[Final Tradeoffs]
    J --> M
    K --> M
    L --> M
```

## Universal Design Template

Use this order in every mock:

1. Clarify the problem.
2. Define functional requirements.
3. Define non-functional requirements.
4. Estimate scale.
5. Design APIs.
6. Design data model.
7. Draw high-level architecture.
8. Deep dive into bottlenecks.
9. Discuss failure modes.
10. Summarize tradeoffs.

## Core Concepts

### Networking

- HTTP/HTTPS.
- DNS.
- TCP vs UDP.
- TLS.
- Load balancing.
- Reverse proxy.
- CDN.

### Data

- SQL vs NoSQL.
- Primary key and secondary index.
- Partitioning and sharding.
- Replication.
- Read replicas.
- Transactions.
- Consistency models.

### Performance

- Caching.
- Pagination.
- Denormalization.
- Async processing.
- Batching.
- Compression.
- Backpressure.

### Reliability

- Retries with backoff.
- Idempotency.
- Circuit breakers.
- Timeouts.
- Health checks.
- Rate limiting.
- Graceful degradation.

### Observability

- Logs.
- Metrics.
- Traces.
- Alerts.
- SLO, SLA, SLI.

## Scaling Graph

```mermaid
flowchart LR
    A[Single Server] --> B[Separate DB]
    B --> C[Load Balancer + App Replicas]
    C --> D[Cache Layer]
    D --> E[Read Replicas]
    E --> F[Queue + Workers]
    F --> G[CDN/Object Storage]
    G --> H[Sharding]
    H --> I[Multi-Region]
```

## Systems To Practice

### Beginner

- URL shortener.
- Rate limiter.
- Pastebin.
- File upload service.
- Notification service.

### Intermediate

- Instagram feed.
- Twitter/X timeline.
- Chat/messaging.
- Ride sharing.
- Food delivery.
- Search autocomplete.
- Video streaming.
- Online judge.

### Advanced

- Distributed cache.
- Distributed queue.
- Payment system.
- Metrics/monitoring system.
- Collaborative document editor.
- Cloud file storage.
- Feature flag platform.
- Ad click tracking.

## Example: URL Shortener

### Requirements

- Shorten long URLs.
- Redirect short URL to original URL.
- Optional custom aliases.
- Expiration.
- Analytics.

### APIs

```text
POST /links
GET /{short_code}
GET /links/{id}/analytics
DELETE /links/{id}
```

### Data Model

```text
links(
    id,
    short_code,
    original_url,
    user_id,
    created_at,
    expires_at
)

click_events(
    id,
    link_id,
    timestamp,
    referrer,
    country,
    device
)
```

### Architecture

```mermaid
flowchart LR
    U[User] --> LB[Load Balancer]
    LB --> API[API Service]
    API --> C[(Redis Cache)]
    API --> DB[(PostgreSQL)]
    API --> Q[Event Queue]
    Q --> W[Analytics Worker]
    W --> A[(Analytics Store)]
```

### Tradeoffs

- Random short codes are simple but need collision handling.
- Counter-based IDs are compact but need coordination at scale.
- Redirect path must be fast, so use cache aggressively.
- Analytics should be asynchronous so redirects stay low-latency.

## Deep Dive Topics

### Rate Limiting

- Fixed window.
- Sliding window log.
- Sliding window counter.
- Token bucket.
- Leaky bucket.
- Distributed rate limiting with Redis.

### Caching

- Cache-aside.
- Write-through.
- Write-behind.
- TTL.
- Eviction policies.
- Cache stampede.
- Hot keys.

### Queues

- Producer/consumer.
- At-least-once delivery.
- At-most-once delivery.
- Exactly-once as an application-level illusion.
- Dead-letter queue.
- Idempotent workers.

### Databases

- Index design.
- Query planning.
- N+1 queries.
- Transaction isolation.
- Replication lag.
- Sharding keys.
- Consistent hashing.

## System Design Scorecard

| Skill | What Good Looks Like |
|---|---|
| Requirements | Asks clear questions before drawing |
| APIs | Uses clean resources, idempotency, pagination |
| Data model | Explains indexes and access patterns |
| Scaling | Scales bottlenecks one by one |
| Reliability | Handles retries, timeouts, partial failure |
| Tradeoffs | Says why one approach is chosen |
| Communication | Keeps interviewer oriented |

## Weekly System Design Routine

- Weekday 1: Read one concept.
- Weekday 2: Design one small system in 45 minutes.
- Weekday 3: Review a known design and redraw from memory.
- Weekend: Do one mock design aloud and record yourself.

