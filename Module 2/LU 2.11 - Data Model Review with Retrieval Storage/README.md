# Incident Retrieval Schema Repair — LU 2.11

This repository contains the repaired PostgreSQL + `pgvector` retrieval schema for the incident-management platform's **"similar past incidents"** AI feature. Authoritative incident records live in `incidents`, while derived chunked text, 1,536-dimension embeddings, and hybrid-retrieval filter metadata live in `incident_chunks`.

---

## Retrieval-Model Decisions

### Decision 1: Native `vector(1536)` Storage and HNSW Cosine ANN Index
Spec said: Each incident's text is split into chunks embedded into a 1,536-dimension vector using the `pgvector` extension, and the "similar incidents on every incident open" retrieval query requires an HNSW ANN index (`idx_incident_chunks_embedding`) using `vector_cosine_ops`.
Schema decided: Enabled `CREATE EXTENSION IF NOT EXISTS vector;` at the top of `migrations/001_retrieval_schema.sql`, changed `incident_chunks.embedding` from `TEXT` to `vector(1536) NOT NULL`, and created `idx_incident_chunks_embedding` using `hnsw (embedding vector_cosine_ops)`.
Reason: Storing embeddings as `TEXT` (or `JSON` / `float8[]`) cannot enforce the 1,536-dimension invariant at write time, cannot use pgvector's `<=>` cosine-distance operator, and cannot be backed by an ANN index — forcing full-table scans and string parsing on every incident open. Using `vector(1536) NOT NULL` guarantees every chunk stores a valid, fixed-dimension vector, and HNSW with `vector_cosine_ops` provides low-latency approximate nearest-neighbour search on live streaming inserts without requiring an offline index rebuild.

### Decision 2: `BIGINT` Foreign Key with `ON DELETE CASCADE` and B-Tree Lookup Index
Spec said: `incident_chunks` is derived data whose authoritative records live in `incidents` (`id BIGSERIAL PRIMARY KEY`), a chunk has no meaning without its parent incident, and `incident_id` requires a plain B-tree index (`idx_incident_chunks_incident_id`) for re-embedding and cascade lookups.
Schema decided: Changed `incident_chunks.id` from `SERIAL` to `BIGSERIAL PRIMARY KEY`, changed `incident_chunks.incident_id` from nullable `INTEGER` to `BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`, and added `CREATE INDEX idx_incident_chunks_incident_id ON incident_chunks (incident_id);`.
Reason: The FK type must match `incidents.id` (`BIGINT`) to avoid 32-bit overflow and type mismatches, especially since `incident_chunks` holds multiple rows per incident. `NOT NULL` prevents orphaned chunks from being inserted, and `ON DELETE CASCADE` ensures deleting an authoritative incident automatically removes its derived chunks so deleted incidents can never leak into AI-grounded summaries. The B-tree index on `incident_id` avoids a sequential scan of `incident_chunks` during cascade deletes and when deleting/replacing chunks during re-embedding.

### Decision 3: Denormalised `team_id` and `severity` Filter Metadata on `incident_chunks`
Spec said: Chunks must be searched by vector similarity combined with relational filters (hybrid retrieval), requiring `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL` on `incident_chunks`, alongside `chunk_text TEXT NOT NULL` and `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`.
Schema decided: Added `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL` directly to `incident_chunks` as denormalised filter-metadata columns, enforced `NOT NULL` on `chunk_text`, and changed `created_at` from `TIMESTAMP` to `TIMESTAMPTZ NOT NULL DEFAULT now()`.
Reason: Hybrid retrieval filters candidate vectors by team and severity on every incident open. Co-locating `team_id` and `severity` on `incident_chunks` lets PostgreSQL apply relational predicates directly against the retrieval table without joining back to `incidents` for every candidate chunk during similarity search. Because `incident_chunks` is derived data that is synced or rebuilt from the authoritative `incidents` table, this access-pattern-driven denormalisation trades a small, manageable sync responsibility for faster hybrid queries. Using `TIMESTAMPTZ NOT NULL DEFAULT now()` also ensures consistent, timezone-aware audit timestamps across regions.

---

## Rejected Shape

### Shape: Single `incidents.embedding TEXT` Column on the Authoritative Table
What it was: `ALTER TABLE incidents ADD COLUMN embedding TEXT;` — a single nullable `TEXT` embedding column bolted directly onto `incidents`, forcing a 1:1 mapping of one embedding vector per incident.
Why rejected: It couples derived AI retrieval state directly into the authoritative transactional table, stores the vector as untyped `TEXT` (breaking native vector operations and ANN indexing), and enforces one vector per incident instead of the required one-to-many `incidents` → `incident_chunks` chunked retrieval model.
What would break: **Chunking and retrieval granularity break down on long, multi-paragraph incidents.**
1. **Context-window truncation:** Long incident descriptions (symptoms, logs, timeline updates, root cause, and resolution notes) exceed embedding model token limits, silently truncating the tail of the incident — often where the actual resolution lives.
2. **Semantic dilution (loss of recall):** Even when an incident fits inside the token limit, compressing multiple distinct topics (e.g., an alert symptom, cascading timeouts, and a specific database fix) into a single averaged 1,536-dimension vector blurs its semantic signal. A responder's focused symptom query will have poor cosine similarity against that blurred whole-incident vector, causing relevant past incidents to drop out of the top-3 results.
3. **Coarse grounding:** Without chunk-level rows (`incident_chunks.chunk_text`), the retrieval layer cannot return the specific matching passage to ground the assistant's summary, forcing the entire raw incident body into the LLM context window.

---

## Verification & Setup

### Prerequisites
- PostgreSQL (v14+) with `pgvector` (≥ 0.5.0 for HNSW) and `pgTAP` (`pg_prove`)
- Node.js + npm

### Quick Start with Docker
```bash
docker run --name incident-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d pgvector/pgvector:pg16
```

### Reset Database and Run Tests
```bash
npm run db:reset
npm test
```

All 20 pgTAP assertions in `tests/schema.test.sql` verify:
- Table existence (`incidents`, `incident_chunks`)
- Column types (`BIGINT`, `TEXT`, `vector(1536)`, `TIMESTAMPTZ`)
- `NOT NULL` constraints on all required `incident_chunks` columns
- Foreign key `incident_chunks.incident_id` → `incidents.id`
- Required indexes (`idx_incident_chunks_embedding` HNSW and `idx_incident_chunks_incident_id` B-tree)
- Removal of the rejected `incidents.embedding` column
- `ON DELETE CASCADE` behaviour when deleting an incident

---

## Project Structure

```
incident-retrieval-repair/
├── migrations/
│   └── 001_retrieval_schema.sql   ← repaired retrieval schema
├── tests/
│   └── schema.test.sql            ← 20 pgTAP schema tests
├── README.md                      ← retrieval-model decisions & rejected shape
└── package.json                   ← db:reset and test scripts
```
