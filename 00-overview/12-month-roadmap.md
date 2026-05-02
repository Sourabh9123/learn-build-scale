# 12 Month Roadmap

This roadmap assumes you want strong backend interview readiness plus practical GenAI/agent skills. If you can study full time, compress two months into one. If you are working or in college, keep the order but stretch it.

## Roadmap Graph

```mermaid
gantt
    title 12 Month Backend + DSA + System Design + GenAI Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  Month %m

    section Core Foundations
    Python refresh + tooling          :a1, 2026-05-01, 30d
    Linux + OS basics                 :a2, 2026-05-01, 60d
    Git + shell workflow              :a3, 2026-05-01, 30d

    section DSA
    Arrays strings hashing            :b1, 2026-05-15, 45d
    Linked lists stacks queues        :b2, after b1, 30d
    Trees graphs recursion            :b3, after b2, 60d
    DP greedy advanced patterns       :b4, after b3, 60d
    Timed mock coding                 :b5, after b4, 90d

    section Backend
    HTTP APIs databases testing       :c1, 2026-06-01, 60d
    Auth caching queues Docker        :c2, after c1, 60d
    Observability deployment          :c3, after c2, 45d

    section System Design
    Fundamentals                      :d1, 2026-08-01, 45d
    Common systems                    :d2, after d1, 75d
    Deep dives and mocks              :d3, after d2, 90d

    section GenAI and Agents
    LLM fundamentals                  :e1, 2026-11-01, 30d
    RAG systems                       :e2, after e1, 30d
    Agents tools evals guardrails     :e3, 2027-01-01, 45d

    section Final Prep
    Portfolio polish                  :f1, 2027-01-01, 60d
    Mock interviews and applications  :f2, 2027-03-01, 60d
```

## Phase 1: Months 1-2 - Foundations

### Goals

- Become comfortable in Python, shell, Git, and Linux.
- Build daily DSA consistency.
- Understand HTTP, APIs, JSON, SQL basics, and testing.

### Topics

- Python: data types, functions, OOP, exceptions, modules, virtual environments, pip, pytest.
- Linux: filesystem, permissions, process management, package management, networking commands.
- Git: branch, commit, rebase basics, merge conflict resolution, pull request workflow.
- DSA: arrays, strings, hash maps, two pointers, sliding window, sorting, binary search.
- Backend: HTTP methods, status codes, request/response lifecycle, REST API basics.

### Output

- 60-80 DSA problems.
- One CLI tool in Python.
- One simple REST API with tests.
- Notes for 30 Linux commands.

## Phase 2: Months 3-4 - Backend Core

### Goals

- Build real APIs with databases.
- Learn authentication and authorization.
- Start system design foundations.

### Topics

- FastAPI or Django REST Framework.
- SQL: schema design, indexes, joins, transactions, isolation basics.
- PostgreSQL, Redis, background jobs.
- API design: pagination, filtering, idempotency, validation, versioning.
- Security: password hashing, JWT/session auth, rate limiting, CORS, secrets.
- DSA: linked lists, stacks, queues, recursion, binary trees.
- System design: requirements, capacity estimate, API design, data model.

### Output

- CRUD service with auth.
- PostgreSQL migrations.
- Background job worker.
- 80-100 more DSA problems.
- 4 system design write-ups.

## Phase 3: Months 5-6 - Advanced Problem Solving And Systems

### Goals

- Get comfortable with graphs, heaps, tries, and dynamic programming.
- Build production-style backend services.
- Design common systems end to end.

### Topics

- DSA: BFS, DFS, topological sort, union find, heap, interval problems, tries, DP.
- Backend: caching, queues, retries, circuit breakers, observability, Docker.
- System design: load balancing, sharding, replication, consistency, CDN, message queues.
- Linux/OS: memory, CPU scheduling, file descriptors, sockets, signals.

### Output

- 120-150 more DSA problems.
- Dockerized backend with logs and metrics.
- Design URL shortener, rate limiter, notification system, chat app, news feed.
- Debugging notes for CPU, memory, disk, network, and process issues.

## Phase 4: Months 7-8 - GenAI, RAG, And Agent Foundations

### Goals

- Understand how LLM apps differ from normal backend apps.
- Build RAG pipelines.
- Learn the foundations of agent tool use, state, memory, guardrails, and evals.

### Topics

- LLM basics: tokens, context windows, prompting, structured outputs, tool calling.
- Embeddings: vector search, chunking, reranking, metadata filters.
- RAG: ingestion, retrieval, generation, citations, hallucination reduction.
- Agents: planning, tool calls, handoffs, guardrails, traces, retries, state.
- Evals: golden datasets, retrieval metrics, answer quality, latency, cost.
- Backend integration: async APIs, queues, streaming responses, rate limits.

### Output

- RAG app over personal notes or documents.
- First agent prototype that uses at least 3 tools.
- Evaluation dataset with 30-50 questions.
- Cost/latency report for your AI app.

## Phase 5: Months 9-10 - Interview Specialization

### Goals

- Convert knowledge into interview performance.
- Practice explaining tradeoffs under time pressure.
- Polish portfolio projects.

### Topics

- DSA timed practice.
- System design mocks.
- Backend deep dives: database internals, cache invalidation, distributed failures.
- Python internals: GIL, async event loop, generators, descriptors, context managers.
- OS/networking: TCP, DNS, TLS, ports, processes, memory.
- Agent deepening: guardrails, tool permissions, tracing, and failure review.

### Output

- 20 timed DSA mocks.
- 10 system design mocks.
- 2 polished portfolio projects.
- One-page resume project stories.

## Phase 6: Months 11-12 - Application And Mock Loop

### Goals

- Apply, interview, review, improve.
- Fill final gaps based on rejections or weak mocks.

### Weekly Loop

```mermaid
flowchart LR
    A[Apply] --> B[Mock or Real Interview]
    B --> C[Write Feedback]
    C --> D[Pick Top 2 Weak Areas]
    D --> E[Study and Drill]
    E --> F[Update Resume or Project]
    F --> A
```

### Output

- 50-100 targeted applications.
- 2-3 mocks per week.
- Error log for DSA and system design.
- Final portfolio demo links.

## Monthly Checkpoints

| Month | Checkpoint |
|---:|---|
| 1 | Comfortable with Python, shell, Git, arrays, strings |
| 2 | Simple API with tests and SQL basics |
| 3 | Authenticated API with database migrations |
| 4 | Redis, queues, Docker basics |
| 5 | Trees, graphs, heaps, system design fundamentals |
| 6 | Production-style backend project |
| 7 | LLM fundamentals and RAG ingestion working |
| 8 | RAG app built, evaluated, and cited |
| 9 | 300+ DSA problems total |
| 10 | Agentic app with tools, state, guardrails, and 15+ system design write-ups |
| 11 | Resume polished, projects demo-ready |
| 12 | Mock loop and applications |

## Daily Minimum

On low-energy days, do this:

- 1 DSA problem.
- 20 minutes Linux/Python/backend reading.
- 10 minutes revising old notes.

Consistency beats dramatic study bursts.
