
<div align="center">

# Yashraj Yadav

**Backend Engineer · Applied AI Engineer**

Building reliable backend systems, retrieval pipelines, and AI-powered applications.

**Open to full-time Backend Engineering and Applied AI Engineering roles.**

[Portfolio](https://yrjdev.vercel.app) · [LinkedIn](https://linkedin.com/in/yrjdeveloper) · [Email](mailto:mintuser65@gmail.com)

</div>

---

## About Me

Software engineer with 3+ years of experience building, deploying, and operating web applications.

My work focuses on backend architecture, database performance, asynchronous processing, system reliability, and applied AI.

I'm currently deepening my understanding of database internals, distributed systems, and information retrieval through source-code exploration and practical experiments.

I'm looking to join an engineering team where I can solve meaningful technical problems, contribute to existing systems, and grow alongside experienced engineers.

## Selected Engineering Work

### [BillingRelay](https://github.com/ameghcoder/billingrelay)

**Fault-tolerant billing infrastructure**

An open-source billing layer between PayPal and application backends, built and tested using PayPal Sandbox.

- Idempotent payment processing, webhook verification, and transactional outbox.
- Append-only credit ledger with atomic consumption tested under 50 concurrent requests.
- Failure recovery tested against worker crashes, duplicate events, and unknown payment outcomes.
- One-way synchronization between independent PostgreSQL databases.
- AI-assisted configuration and incident investigation with human approvals and restricted MCP tools.

`TypeScript` `PostgreSQL` `PayPal API` `Docker` `MCP`

---

### [PixEarn](https://yrjdev.vercel.app/projects/pixearn)  *(Closed)*

**Creator marketplace | Operated until August 2026**

Designed, built, and operated a creator marketplace with:

- 2,200+ creators and 15,000+ monthly active users.
- 2.5M+ monthly API requests and 1.2M+ monthly database queries.
- Approximately $38/month in infrastructure costs.
- Production database optimization involving a 5.9M-row table, partial indexes, query predicates, and retry management.

`TypeScript` `Node.js` `PostgreSQL` `Next.js` `Railway`

---

### [Solandra](https://solandra.io)

**AI customer support and knowledge retrieval platform**

Built a multi-tenant AI support platform that answers customer questions using website content and documentation.

- Hybrid retrieval combining vector search and PostgreSQL full-text search.
- Source-grounded answer generation and retrieval confidence gating.
- Website crawling, document ingestion, and knowledge-gap detection.
- Retrieval and answer-quality evaluation.

`TypeScript` `Python` `PostgreSQL` `Qdrant` `Redis` `RAG`

---

### [QIndex-RAG](https://github.com/ameghcoder/qindex-rag)

**Question-indexed retrieval experiment**

Explores an alternative retrieval approach by indexing generated questions instead of raw document chunks.

- Structure-aware document chunking.
- Question-to-question similarity and source resolution.
- Confidence-based abstention and investigation of retrieval failure cases.

`Python` `Qdrant` `OpenAI` `Information Retrieval`

---

### [CreatorJot](https://yrjdev.vercel.app/projects/creatorjot) *(Closed)*

**Multi-LLM background processing pipeline**

- Coordinated GPT, Claude, and Gemini through pg-boss job queues across five deployment nodes.
- Implemented transcript segmentation, structured outputs, and schema-versioned intermediate results.
- Reduced per-call LLM token usage by approximately 85% through context reuse.

`TypeScript` `PostgreSQL` `pg-boss` `LLM Orchestration`

---

## Open Source

| Project | Description |
| --- | --- |
| [STL](https://stl-table.vercel.app) | Framework-agnostic table DSL, parser, and CLI with 14,000+ npm downloads. |
| [Regify](https://github.com/ameghcoder/regify) | Component registry generator using TypeScript AST analysis and dependency resolution. |
| [Fysk](https://fysk.dev) | State-aware, shadcn-compatible React component library. |

## Technical Stack

| Domain | Technologies |
| --- | --- |
| **Languages** | TypeScript, Python, SQL, JavaScript |
| **Backend** | Node.js, Express.js, FastAPI, pg-boss, REST APIs |
| **Data** | PostgreSQL, Redis, Qdrant, Supabase |
| **Applied AI** | RAG, hybrid retrieval, LLM orchestration, evaluation, MCP |
| **Infrastructure** | Docker, Linux, GitHub Actions, Railway, AWS S3 |
| **Frontend** | React, Next.js, Tailwind CSS |

## Current Learning Focus

- PostgreSQL internals and database performance.
- Concurrency, transactions, and distributed system reliability.
- Information retrieval and AI system evaluation.
- Reading and contributing to established open-source codebases.

## Technical Writing

- [I Had the Index. My Query Was Still Timing Out.](https://yrjdev.vercel.app/blog/i-had-the-index-my-postgres-query-was-still-timing-out)
- [Your RAG System Is Lying to You: Index Questions, Not Chunks.](https://yrjdev.vercel.app/blog/qindex-index-questions-not-chunks)

Read more on my [portfolio](https://yrjdev.vercel.app).

---

<div align="center">

**Open to Backend Engineer and Applied AI Engineer opportunities.**

Remote · Full-time · Open to relocation

[Portfolio](https://yrjdev.vercel.app) · [LinkedIn](https://linkedin.com/in/yrjdeveloper) · [Get in touch](mailto:mintuser65@gmail.com)

</div>
