# Complete Interview Roadmap

This workspace is a structured roadmap for becoming interview-ready across:

- DSA and problem solving
- System design
- Backend engineering
- Python backend engineering
- GenAI, RAG, and agents
- Linux and operating systems
- Interview question practice
- Portfolio projects

Use this like a training program, not just notes. Every topic has:

- What to learn
- What to build
- What to practice
- What interviewers usually test
- A measurable output

## Folder Map

```text
road_map/
+-- 00-overview/
|   +-- 12-month-roadmap.md
|   +-- progress-tracker.md
+-- 01-dsa/
|   +-- dsa-roadmap.md
+-- 02-system-design/
|   +-- system-design-roadmap.md
+-- 03-backend/
|   +-- backend-roadmap.md
+-- 04-python-backend/
|   +-- python-backend-roadmap.md
+-- 05-genai-agents/
|   +-- genai-agents-roadmap.md
+-- 06-linux-os/
|   +-- linux-os-roadmap.md
+-- 07-interview-bank/
|   +-- interview-questions.md
+-- 08-projects/
|   +-- portfolio-projects.md
+-- 09-templates/
    +-- weekly-study-template.md
```

## Master Learning Graph

```mermaid
flowchart TD
    A[Programming Foundations] --> B[Python Core]
    A --> C[Linux and OS Basics]
    B --> D[DSA]
    C --> E[Backend Fundamentals]
    B --> E
    D --> F[Coding Interviews]
    E --> G[Databases and Caching]
    G --> H[System Design]
    E --> I[Python Backend Frameworks]
    I --> J[Production Backend Projects]
    H --> K[Distributed Systems]
    B --> L[GenAI Basics]
    E --> L
    L --> M[RAG Applications]
    M --> N[Agents and Tool Use]
    N --> O[AI Backend Systems]
    F --> P[Interview Ready]
    K --> P
    J --> P
    O --> P
```

## Recommended Order

1. Start with `00-overview/12-month-roadmap.md`.
2. Open `00-overview/progress-tracker.md` and mark your starting level.
3. Study DSA and backend in parallel.
4. Add Linux/OS practice from week 1.
5. Begin system design once backend basics feel comfortable.
6. Start GenAI after you can build APIs, use databases, and debug services.
7. Build portfolio projects while learning, not after finishing everything.
8. Use the interview bank weekly.

## Weekly Time Split

For 12-18 hours/week:

### Months 1-4

| Area | Hours/week | Output |
|---|---:|---|
| DSA | 5 | 8-12 problems |
| Backend/Python | 5 | Code, APIs, tests |
| System design | 1 | 1 small design drill |
| Linux/OS | 1.5 | Commands, notes, debugging |
| GenAI/Agents | 0 | Defer until API/database basics are solid |
| Interview review | 1.5 | Flashcards, mock answers |

### Months 5-8

| Area | Hours/week | Output |
|---|---:|---|
| DSA | 4 | 6-10 problems plus review |
| Backend/Python | 3 | Production features and debugging |
| System design | 2.5 | 1 design write-up |
| Linux/OS | 1 | Debugging recipes |
| GenAI/Agents | 2.5 | RAG and agent experiments |
| Interview review | 1 | Mock answers and error log |

### Months 9-12

| Area | Hours/week | Output |
|---|---:|---|
| DSA | 4 | Timed mocks and weak patterns |
| Backend/Python | 2 | Project polish |
| System design | 3 | Mock designs aloud |
| Linux/OS | 1 | Interview/debugging refresh |
| GenAI/Agents | 2 | Evals, guardrails, and portfolio polish |
| Interview review | 2 | Behavioral stories and mock feedback |

For 25+ hours/week, double projects and mock interviews before adding new theory.

## Definition Of Interview Ready

You are ready to apply seriously when you can:

- Solve medium DSA problems in 30-40 minutes with explanation.
- Explain time and space complexity without guessing.
- Design common systems such as URL shortener, feed, chat, search, payments, and file storage.
- Build a production-style API with auth, database migrations, testing, Docker, logging, and deployment.
- Explain Python internals enough to discuss async, GIL, memory, iterators, decorators, and typing.
- Debug Linux processes, ports, logs, permissions, system resources, and networking issues.
- Build a RAG app and explain retrieval, chunking, embeddings, evals, latency, cost, safety, and failure modes.
- Answer behavioral questions with clear examples using STAR: Situation, Task, Action, Result.
