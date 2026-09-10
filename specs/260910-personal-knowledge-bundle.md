---
author: Brad Erb
date_created: 2026-09-10
summary: >-
  Storage and retrieval tools for personal knowledge, exposed to agents over
  MCP. The platform stores documents, extracts text, indexes it, and answers
  typed queries. It never calls an LLM. The intelligence lives in whatever agent
  connects, guided by the Karpathy LLM Wiki pattern delivered as the MCP
  server's instructions. One Durable Object per user, one R2 prefix per user,
  zip drop-in for bulk import and migration, zip export for portability.
contributors: []
revision: 3
---

# Knowledge Store for Agents

## Summary

Revisions 1 and 2 of this spec built a wiki: a builder that called an LLM at
ingest, a git repository as source of truth, and a static bundle for retrieval.
That is a product for one person with a specific repository.

This revision builds the disk the wiki lives on. The platform provides storage,
text extraction, indexing, and a tool surface over MCP. It never reasons about
content. The agent that connects does ingest, synthesis, lint, and challenge,
following the [Karpathy LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
delivered as the server's own instructions.

Consequences of that split:

- **Cost per user rounds to zero.** No LLM calls on the platform means the only
  costs are storage and milliseconds of compute, both inside free tiers.
- **Non-technical users need no setup.** They connect their agent. The agent
  reads the instructions and maintains the wiki for them.
- **No schema is privileged.** The platform indexes whatever metadata a document
  carries. The Karpathy pattern is the default instruction set, not a
  constraint the storage enforces.
- **Multi-user is the architecture, not a retrofit.** One Durable Object per
  user is the natural Cloudflare primitive and it isolates tenants at the
  storage boundary.

## Motivation

### Agents need a disk, and the options today are bad

Developers give agents durable context with files in git. That pattern works
and is unavailable to anyone who cannot use git. What everyone else has:

- Vendor memory (auto-extracted, opaque, locked to one assistant).
- Per-project file uploads (siloed, unstructured, no retrieval control).
- Google Drive (stores documents, returns documents, no metadata to query).

None of these is a disk an agent can *maintain*. They are places an agent can
read from. The Karpathy pattern needs a place the agent can write pages,
update an index, append a log, and run lint against. That place does not exist
as a hosted service for normal people.

### The pattern is proven; the substrate is the gap

`bradcerb/kb` has run the pattern for two months: 176 pages, 107 logged
operations, 30 position pages with `confidence` and `last_challenged` dates.
The pattern works. What limits it is that it lives in a git repository, which
means it is reachable only where a repo can be cloned and maintainable only by
someone who knows git. Every limitation is about the disk, not the pattern.

### Sizing input

Observed rate is roughly 88 pages per month. At twelve months: ~1,050 pages,
~7 MB of text, ~12,000 chunks. Raw originals (PDFs, transcripts) will be an
order of magnitude larger than the extracted text. These numbers size the
per-user store below.

## Requirements

### Tenancy and storage

- Each user MUST have exactly one Durable Object holding their index and state
  in SQLite, and exactly one R2 prefix holding their original files.
- Nothing MUST be shared between users. No shared tables, no shared index, no
  cross-user query path. Isolation is a storage boundary, not a `WHERE` clause.
- A user's entire store MUST be exportable in one operation as a zip of
  Markdown files with YAML frontmatter plus their original uploads. The export
  MUST be re-importable into a fresh store and produce the same documents.

### Documents

- A document is a text body plus a metadata object. The body is Markdown. The
  metadata is arbitrary JSON.
- The platform MUST reserve a small set of metadata keys for its own use and
  MUST index all other keys as opaque, queryable values:

| Reserved key | Set by | Purpose |
|---|---|---|
| `path` | Client or import | Unique identifier within the store, slash-separated (for example `pages/positions/agent-accountability.md`) |
| `title` | Client or extraction | Display name; weighted highest in keyword search |
| `content_hash` | Platform | SHA-256 of body; drives idempotency |
| `created`, `updated` | Platform | Timestamps |
| `source_file` | Import | R2 key of the original upload, if any |
| `embedding_model` | Platform | Model that produced this document's vectors, or null |

- Everything else in metadata (`category`, `tags`, `status`, `confidence`,
  `last_challenged`, `public_use`, anything a future schema invents) MUST be
  indexed for typed query without the platform knowing what it means.
- Frontmatter in an uploaded Markdown file MUST be parsed into metadata on
  import and re-emitted as frontmatter on export.

### Import

- A user MUST be able to upload a single file or a zip archive.
- Zip import MUST preserve archive paths as document `path` values, so a
  dropped Obsidian vault or Notion export lands with its structure intact.
- The platform MUST extract text from: `.md`, `.txt`, `.html`, `.pdf`,
  `.docx`, `.vtt`, `.srt`, `.json`. Unknown types MUST be stored in R2 and
  recorded as a document with an empty body and a `source_file`, so nothing
  silently disappears.
- Import MUST be idempotent on content: a file whose `content_hash` matches an
  existing document at the same `path` is a no-op. Same path, different hash
  is an update. This is what makes "re-drop the zip" behave as sync.
- Zip import MUST run asynchronously via a queue and MUST stream archive
  entries rather than buffering the archive in memory. Progress MUST be
  queryable.
- v1 accepts uploads to 100 MB. Larger archives are deferred to multipart.
- Import MUST NOT call an LLM. Extraction is parsing, not reasoning.

### Index

- Every document MUST be chunked deterministically: split on Markdown heading
  boundaries (H2, then H3); sections over ~500 tokens split further on paragraph
  boundaries into ~400-token windows with ~50 tokens of overlap. Each chunk
  records its heading path.
- Keyword search MUST use SQLite FTS5 with column weighting: `title` highest,
  heading path next, body lowest. This is always on and has no external
  dependency.
- Semantic search is optional per user, on by default. When on:
  - Embeddings MUST be computed asynchronously after the write commits, so no
    write ever waits on inference.
  - The model identifier MUST be stored with every vector, so changing models
    is a background re-embed rather than a schema break.
  - Vectors MUST live in the user's Durable Object, not in a shared vector
    store. At ~12,000 chunks, brute-force cosine is milliseconds.
- Hybrid results MUST be fused by reciprocal rank fusion, with a
  `semantic_ratio` parameter weighting the blend. When embeddings are off or
  not yet computed for a chunk, search degrades to keyword-only for that chunk
  rather than failing.

### Tool surface

The MCP server MUST expose these tools and nothing that calls an LLM.

**Orientation**

| Tool | Purpose |
|---|---|
| `get_overview` | Store shape: document count, chunk count, every metadata key seen with its value vocabulary and counts, embedding status, last activity. Declared prerequisite of every search tool and the only source of valid filter values. Budget ~600 tokens. |

**Read**

| Tool | Purpose |
|---|---|
| `search` | `query`, optional `filter` (metadata equality, OR within a key), `semantic_ratio`, `limit`. Returns chunks with `path`, `heading`, `score`, and the document's metadata. |
| `get_document` | Full body and metadata by `path`, or one section by `heading`. Returns an outline when the document exceeds ~4,000 tokens and no heading was requested. |
| `query_metadata` | Typed query over metadata only. Equality, `in`, and comparison on dates and numbers. No text search involved. This is the tool that answers "positions not challenged in 90 days." |
| `list_recent` | Documents changed since a timestamp, and the tail of the log. |

**Write**

| Tool | Purpose |
|---|---|
| `put_document` | Create or replace a document by `path`. Body and metadata. Returns the new `content_hash`. Chunking and keyword indexing happen synchronously; embedding is enqueued. |
| `patch_metadata` | Update metadata keys on an existing document without touching the body. This is how `last_challenged` gets bumped. |
| `delete_document` | Remove a document and its chunks. Original upload in R2 is kept unless `purge_source` is set. |
| `append_log` | Append an entry to the store's operation log with an `operation` tag and free text. The log is a document too and is searchable. |

**Import and export**

| Tool | Purpose |
|---|---|
| `import_status` | Progress of an in-flight zip import: files seen, imported, skipped as unchanged, failed with reasons. |
| `request_export` | Produce a zip of the whole store and return a time-limited download URL. |

Binary upload itself is an HTTP endpoint (or the UI), not an MCP tool, because
MCP is the wrong channel for a 100 MB file. The tool surface reports on it.

- Every response MUST carry the store's `revision` (a monotonic counter bumped
  on every write) so a client can detect that its cached overview is stale.
- Every empty search result MUST echo the filters applied and name
  `get_overview` as the source of valid values. Filters are never
  pre-validated; an unknown value is sent as given and the empty result stands.

### Instructions

- The MCP server MUST return the default instruction set in the `initialize`
  response's `instructions` field, and MUST also expose it via a
  `get_instructions` tool for clients that ignore `initialize`.
- The default instruction set is the Karpathy LLM Wiki pattern, generalized
  from `bradcerb/kb` `SCHEMA.md`, expressed against the tools above. It is a
  separate document (`skills/llm-wiki/SKILL.md`) and is treated as content, not
  code: editing it never requires a deploy.
- A user MAY replace the instruction set for their store. The platform stores
  it as a document at a reserved path and serves whatever is there.
- The platform MUST NOT enforce anything the instructions say. Categories,
  frontmatter contracts, and the four operations are conventions the agent
  follows. Only the reserved metadata keys are enforced.

### Authentication

- Every MCP request MUST be authenticated and scoped to exactly one user's
  store.
- v1 MUST support OAuth so that claude.ai and Claude Desktop custom connectors
  work without header configuration. Bearer tokens MUST also be supported for
  Claude Code, scripts, and development.
- There is no unauthenticated surface. A store with no auth is a public copy of
  someone's notes.

### Out of scope, deliberately

- Any LLM call on the platform, for any reason. Synthesis, summarization,
  contradiction detection, and quiz generation are the connecting agent's job.
- Git sync. Zip drop-in with content hashing covers the v1 need.
- A UI beyond an upload page, an import progress view, and an export button.
- Sharing between users or any multi-user store.
- Reranking. Hybrid search with fusion is enough at this scale; a golden-query
  eval decides otherwise.
- Sub-document access control. Everything in a store belongs to its one user.
  Boundary rules about confidential material are the agent's instructions to
  follow, not the platform's to enforce.

## Design

### Shape

```mermaid
flowchart LR
    user[User] -->|drops file or zip| upload[Upload endpoint]
    upload --> r2[(R2: user prefix)]
    upload --> q[Queue]
    q --> extract[Extractor Worker]
    extract -->|text + metadata| do
    subgraph do [Durable Object per user, SQLite]
        docs[documents]
        chunks[chunks + FTS5]
        vecs[vectors]
        log[log]
    end
    do -->|enqueue| embed[Embed job, Workers AI]
    embed -->|vectors| vecs
    agent[Any MCP client] <-->|OAuth| mcp[MCP Worker]
    mcp <--> do
    mcp -->|instructions| agent
```

Nothing in this diagram calls a language model. The Workers AI node computes
embeddings, which is indexing; it is optional and can be switched off per user.

### Durable Object schema

```sql
create table documents (
  path            text primary key,
  title           text,
  body            text not null,
  metadata        text not null,        -- JSON, everything non-reserved
  content_hash    text not null,
  source_file     text,                 -- R2 key or null
  embedding_model text,                 -- null until embedded
  created         text not null,
  updated         text not null
);

create table chunks (
  chunk_id     text primary key,        -- hash(path, heading_path, text)
  path         text not null references documents(path) on delete cascade,
  ordinal      integer not null,
  heading_path text,
  text         text not null
);

create virtual table chunks_fts using fts5(
  title, heading_path, text,
  content='', tokenize='porter unicode61'
);

create table vectors (
  chunk_id text primary key references chunks(chunk_id) on delete cascade,
  model    text not null,
  dims     integer not null,
  vec      blob not null                -- float32 or int8, per model
);

create table metadata_index (           -- one row per (path, key, value)
  path  text not null,
  key   text not null,
  value text not null,                  -- stringified; typed compare in code
  primary key (path, key, value)
);

create table log (
  id        integer primary key,
  at        text not null,
  operation text not null,
  text      text not null
);

create table imports (
  import_id text primary key,
  started   text not null,
  finished  text,
  seen      integer default 0,
  imported  integer default 0,
  skipped   integer default 0,
  failed    text                        -- JSON array of {file, reason}
);

create table store_meta (
  key   text primary key,
  value text
);                                      -- revision, embeddings_enabled, instructions_path
```

`metadata_index` is the table that makes the store schema-agnostic and
`query_metadata` fast. Every non-reserved key on every document is exploded
into rows. A query for `category = position AND last_challenged < 2026-06-12`
is two index lookups and an intersection, with no knowledge of what a
"position" is.

### Import pipeline

1. Upload lands in R2 at `{user}/uploads/{upload_id}/{filename}`.
2. A queue message carries `{user, upload_id, kind: file | zip}`.
3. The extractor Worker opens the object as a stream. For a zip, it iterates
   entries with a streaming unzip; for a file, the entry is the file.
4. Per entry: skip directories and hidden files; pick an extractor by
   extension; produce `{path, title, body, metadata}`. Markdown frontmatter
   becomes metadata. PDF, DOCX, VTT, SRT, HTML become plain text with the
   original kept as `source_file`.
5. Hash the body. Call the user's DO with `upsert(document)`. The DO compares
   the hash at that path and returns `unchanged | created | updated`.
6. The DO chunks, indexes FTS5 synchronously, explodes metadata, bumps
   `revision`, appends a log entry, and enqueues an embed job if embeddings
   are on.
7. The extractor updates the `imports` row as it goes. `import_status` reads
   it.

Extraction is deterministic. The same file produces the same document on
every run, which is what makes step 5 meaningful.

### Embedding job

A queue consumer batches chunk texts (prefixed with title and heading path),
calls Workers AI with the pinned model, and writes vectors with the model ID.
If Workers AI is unavailable, the job retries with backoff and search stays
keyword-only for those chunks in the meantime. Switching embeddings off deletes
the `vectors` rows; switching on re-enqueues every chunk.

### `get_overview` response

```json
{
  "revision": 4127,
  "documents": 1047,
  "chunks": 11893,
  "embeddings": {"enabled": true, "model": "bge-small-en-v1.5", "pending": 0},
  "last_activity": "2026-09-10T14:22:01Z",
  "metadata_keys": {
    "category": {"sources": 612, "positions": 84, "topics": 141, "...": 0},
    "status":   {"held": 61, "revised": 15, "retired": 8},
    "public_use": {"private": 52, "candidate": 24, "approved": 8},
    "tags": {"ai-agents": 88, "church-digital-strategy": 41, "...": 0}
  },
  "open_challenges": 7,
  "instructions_path": "_system/instructions.md"
}
```

`metadata_keys` is computed from `metadata_index`, so it reflects whatever
schema the agent is actually using. If a user's agent invents a `mood` key,
`mood` shows up here with its vocabulary. `open_challenges` is a convenience
count of documents where `category = challenge AND status = open`, and is
zero for anyone not using that convention.

### The default instructions

`skills/llm-wiki/SKILL.md` is the Karpathy pattern generalized from
`bradcerb/kb` `SCHEMA.md` and expressed against this tool surface:

| Operation | What the agent does with the tools |
|---|---|
| **Ingest** | `search` for existing pages the new source touches; `get_document` on the closest ones; write or update pages with `put_document`; write a source summary page; `append_log`. Before writing a position-adjacent page, `search` for held positions that the source might contradict and, if found, write a challenge document. |
| **Query** | `get_overview` first; `search` or `query_metadata` by routing rule; `get_document` to escalate; answer with citations to `path`s; offer to file durable answers as pages. |
| **Lint** | `query_metadata` for orphan candidates and stale dates; `search` for near-duplicate titles; propose fixes; `append_log`. |
| **Challenge** | `query_metadata(category=position, last_challenged < threshold)` for staleness; `query_metadata(category=challenge, status=open)` for the queue; on resolution, `patch_metadata` to bump `last_challenged` and `put_document` to append a dated history entry. |

The categories, the frontmatter contract, the position record fields, and the
boundary rules for confidential material all come from `SCHEMA.md`, made
generic (no references to Brad, Triumph, or specific clients). This document
is content. Changing it is a `put_document` to a reserved path, not a deploy.

### Technology

**TypeScript throughout**, one toolchain for the MCP Worker, the extractor,
and the embed consumer.

| Concern | Choice | Notes |
|---|---|---|
| Runtime | Cloudflare Workers | Free tier covers a personal user many times over |
| Per-user state | Durable Objects with SQLite storage | The per-user database, managed. Verify the current per-object storage ceiling against the sizing below |
| Agent framework | Cloudflare `agents` SDK, `McpAgent` | A Durable-Object-backed MCP server is its flagship pattern; use it rather than wiring the transport by hand |
| MCP protocol | `@modelcontextprotocol/sdk`, streamable HTTP | Via `McpAgent` |
| Auth | `@cloudflare/workers-oauth-provider` | Turns the Worker into an OAuth server for claude.ai and Claude Desktop connectors; bearer tokens alongside |
| Originals | R2 | Zero egress. One prefix per user |
| Async work | Cloudflare Queues | Import and embed jobs. Verify free-tier eligibility and limits |
| Embeddings | Workers AI, `@cf/baai/bge-small-en-v1.5` (384 dims), pinned | Off switch per user. `bge-m3` if multilingual matters later |
| Streaming unzip | `fflate` or `@zip.js/zip.js` | Entry-by-entry, no whole-archive buffering |
| PDF text | `unpdf` | Workers-compatible; verify on scanned PDFs (no OCR in v1) |
| DOCX text | Parse `word/document.xml` from the DOCX zip directly | Avoids Node-only libraries; DOCX is a zip |
| VTT / SRT | Small hand-written parser | Strip timestamps, keep speaker labels as headings when present |
| Frontmatter | `gray-matter` or equivalent | Parse on import, emit on export |

**Alternatives considered:** a single container on Fly.io with per-user SQLite
files is the same architecture without Cloudflare's primitives, at roughly
$5/month with no scale-to-zero. It is the fallback if Workers limits bite. A
Node.js server with Postgres is a different and worse architecture: shared
tables, a bill, and tenant isolation by `WHERE` clause.

### Sizing per user

| Item | 12-month projection | Comfortable within |
|---|---|---|
| Documents | ~1,050 | SQLite, trivially |
| Extracted text | ~7 MB | DO storage |
| Chunks | ~12,000 | FTS5, trivially |
| Vectors (12,000 x 384 x float32) | ~18 MB | DO storage; int8 halves it twice over if needed |
| `metadata_index` rows | ~10,000 | Trivial |
| Originals in R2 | ~100 MB to 1 GB | R2 free tier is 10 GB |

Brute-force cosine over 12,000 vectors inside the DO is single-digit
milliseconds. Nothing here approaches a limit that would justify a shared
vector database.

### Cost model

| Item | Cost |
|---|---|
| Workers requests | Free tier (100k/day) covers a personal user hundreds of times over |
| Durable Object storage and requests | Inside free or near-free allowances at this size; verify current pricing |
| R2 storage and operations | Free tier 10 GB, zero egress |
| Queues | Verify free-tier eligibility; volumes here are tiny |
| Workers AI embeddings | ~12,000 chunks a year is well inside the free daily allowance |
| LLM calls | **Zero.** The platform makes none. The user's agent spends the user's tokens. |

For a single user the bill is zero. For a thousand users it is a Workers Paid
plan plus storage, still cents per user per month, because the expensive part
(reasoning) never runs here.

## Verification Steps

1. Two users' stores are provably isolated: a `search` in one never returns a
   document from the other, and the DO IDs and R2 prefixes differ.
2. Dropping the `bradcerb/kb` vault as a zip imports 176 documents with paths,
   titles, and frontmatter intact; `get_overview` shows `category` with the
   same counts as the folders on disk. Dropping the same zip again reports
   176 skipped and 0 imported.
3. A PDF, a DOCX, and a VTT upload each produce a document with a non-empty
   body and a `source_file` pointing at the original in R2.
4. `put_document` followed immediately by `search` finds the new text by
   keyword before its embedding exists; after the embed job runs, a paraphrase
   query also finds it.
5. Turning embeddings off empties `vectors` and search still works; turning
   them on re-enqueues every chunk.
6. `query_metadata(category=position, last_challenged < 90 days ago)` matches a
   manual grep of the imported frontmatter.
7. `get_document` on the largest page returns an outline with no `heading` and
   a single section with one.
8. `initialize` returns the instruction set; an agent following it can perform
   an ingest, a query, and a challenge resolution using only the documented
   tools.
9. `request_export` produces a zip; importing it into a fresh store yields
   identical documents and metadata.
10. A request with no credentials is rejected; OAuth from a claude.ai custom
    connector and a bearer token from Claude Code both succeed.

## Considered but Rejected

### Running an LLM on the platform (revisions 1 and 2)
Rejected. It made the platform the author of the wiki and put the cost of
reasoning on the operator. Moving intelligence to the connecting agent is what
makes the service free to run, schema-neutral, and portable across assistants.

### Git as source of truth (revisions 1 and 2)
Rejected for this product. Git is the right substrate for one developer and
the wrong one for anyone else. Zip import and export preserve everything git
provided that users care about: portability, structure, and the ability to
leave.

### A static bundle (revision 2)
Rejected. It solved a problem this architecture does not have. The Durable
Object is already per-user, already cheap, and already the index; there is
nothing to precompute.

### A shared vector database (Vectorize, Pinecone, or similar)
Rejected. Vectors live in the user's DO. At ~12,000 chunks per user, brute
force is milliseconds, and a shared store would be the only component that
crossed the tenant boundary.

### FTS5 only, no embeddings
Not rejected, demoted to a per-user switch. Keyword search over disciplined
Karpathy-pattern pages is genuinely good. Embeddings earn their place because
the querier is an agent that does not know the user's vocabulary. Users who
want a store with no inference of any kind can have one.

### Unzipping in the browser before upload
Rejected for v1. It simplifies the server but breaks the promise of "drop a
zip"; the queue-based streaming import is not much harder and keeps the UX
honest.

### Enforcing the Karpathy schema in storage
Rejected. It would make `bradcerb/kb`'s conventions the only conventions. The
schema is instructions the agent follows; the platform enforces reserved keys
and nothing else.

### Sub-document access control or sharing
Deferred. Everything in a store belongs to one user. Sharing is a real future
feature and a different spec.

## Related

- [Karpathy, LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (the default instruction set)
- [Litt, Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck) (why `challenge` is in the instructions)
- `bradcerb/kb` `SCHEMA.md` (source of the default instructions, to be generalized into `skills/llm-wiki/SKILL.md`)
- Rock's `CommunityKnowledgeBaseSkill` spec (overview-first routing, server-supplied filter vocabularies, chunk-plus-document identity)

## Revision history

- **r3 (2026-09-10).** Architecture change. The platform is storage and tools;
  the agent is the intelligence. Replaced git-as-source-of-truth and the static
  bundle with one Durable Object per user plus an R2 prefix. Removed every
  platform-side LLM call. Added write tools to the MCP surface, zip import with
  content-hash idempotency, deterministic text extraction, embeddings as an
  async per-user toggle, the Karpathy pattern as MCP `instructions`, and OAuth
  in v1. Cost model now rounds to zero.
- **r2 (2026-09-10).** Review pass on r1: chunking, hybrid search, auth,
  privacy, two-path build, contradiction mechanism, eval, technology, cost.
- **r1 (2026-09-10).** Initial draft.
