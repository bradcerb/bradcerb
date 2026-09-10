---
author: Brad Erb
date_created: 2026-09-10
summary: >-
  A retrieval and belief-maintenance layer over a Karpathy-style LLM wiki. Adds
  a fourth operation, `challenge`, to Karpathy's ingest/query/lint, and replaces
  the linear-growth index.md with a precomputed static bundle served from a CDN.
  Markdown in git stays the source of truth; the bundle is a derived, disposable
  read index. Scoped single-user first, on an architecture where multi-user is
  the same thing repeated.
contributors: []
---

# Personal Knowledge Bundle

## Summary

`bradcerb/kb` implements [Karpathy's LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
faithfully: immutable `raw/`, LLM-maintained `pages/`, a `SCHEMA.md` defining
conventions, and three operations (ingest, query, lint). It works. It is also
about four months from breaking, and it is missing the operation that makes the
whole thing matter.

This spec covers two changes:

1. **Replace `index.md` with a precomputed static bundle.** The current
   "read `index.md` first" instruction costs ~11,000 tokens per conversation and
   grows linearly with the corpus. At the observed rate it becomes unusable
   inside four months.
2. **Add `challenge` as a first-class operation.** Karpathy's three operations
   all act on the wiki. None of them ever check the human. Per
   [Litt](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck),
   that is the actual bottleneck: the artifact stays correct while the person's
   mental model quietly goes stale.

Scope is single-user. The architecture is chosen so that multi-user is the same
system repeated per user, with no shared state to retrofit.

## Motivation

### The index breaks on a schedule

| Metric | Today | ~12 months at current rate |
|---|---|---|
| Pages | 176 | ~1,050 |
| Corpus | 1.12 MB (~287k tokens) | ~7 MB (~1.7M tokens) |
| `index.md` | 44 KB (~11k tokens) | ~250 KB (~62k tokens) |

Observed rate is 176 pages over roughly two months, or ~88/month, across 107
log entries. The orientation step alone becomes unaffordable somewhere around
400 pages. This work happens either deliberately now or under duress later.

### The wiki is only reachable from one place

The corpus lives in git. That makes it available wherever a repo can be cloned
and nowhere else: not from a phone, not from claude.ai, not from Cowork, not in
a client meeting. 176 pages of synthesized thinking are currently unavailable
in most of the moments they would be useful.

### The best content is the least accessible

30 position pages carry `status`, `confidence`, `formed`, `last_challenged`, and
`public_use`. Nothing can query them. "Which approved positions have not been
challenged in 90 days" requires parsing the whole corpus by hand.

### Nothing checks whether the human still understands

Ingest updates the wiki. Query reads it. Lint checks the wiki's health. At
~1.7 ingests per day, no one can recall what they concluded two months ago, and
no operation exists to surface it.

## Requirements

### Content model

- The three-layer model is preserved: `raw/` is immutable source of truth,
  `pages/` is LLM-maintained curation, `SCHEMA.md` is the operating manual.
- Git remains the source of truth for both `raw/` and `pages/`. The bundle is
  derived and MUST be reproducible from a clean checkout.
- `raw/` MUST be committed, or the schema MUST state that citation chains
  terminate at the page. Today `sources:` frontmatter references files absent
  from the repo, so citations dead-end anywhere but one laptop.
- Frontmatter is the contract. Every page MUST carry `title`, `category`,
  `tags`, `updated`. Position pages MUST additionally carry `status`,
  `confidence`, `formed`, `last_challenged`, `public_use`.

### The bundle

- The builder MUST emit a self-contained static bundle: a manifest, chunk text,
  chunk vectors, and a frontmatter index.
- The bundle MUST be servable as plain files from object storage behind a CDN,
  with no database and no always-on compute.
- The bundle MUST be reproducible: same commit in, byte-identical bundle out,
  so it can be cached aggressively and rebuilt without ceremony.
- **The bundle is the export.** There is no proprietary state. Deleting the
  service loses nothing but a rebuild.

### Retrieval surface

- Retrieval is exposed over MCP (streamable HTTP) and a minimal UI reading the
  same bundle. Both are stateless.
- `get_overview` MUST be declared a prerequisite of every search tool, and MUST
  be the only source of valid filter values. It MUST fit in ~500 tokens.
- Search results MUST be chunk-level and MUST carry document identity
  (`page_path`, `chunk_id`) so the agent can escalate to the full page.
- Every empty result MUST echo the filters that were applied, including any the
  server supplied, and name `get_overview` as where real values come from.
- Filter values MUST NOT be pre-validated. An unknown value is sent as given and
  the empty result stands, with the echo above as the recovery path.
- Multiple values for one filter field are OR. No tool may emit a repeated
  filter parameter.
- The retrieval surface MUST be read-only. Writes go through ingest, never
  through the agent-facing API.

### Ingest

- Ingest MUST remain a single step for the user: point at a file, get pages.
- Ingest MUST NOT require the user to author anything. Synthesis is produced
  automatically and presented for reaction, not requested as homework.
- Ingest MUST show what it is about to file before filing it, and accept a
  redirect.
- Ingest is the only metered cost in the system. It MUST be possible to run the
  builder locally with the user's own API key.

### Challenge

- `challenge` is a first-class operation alongside ingest, query, and lint.
- A challenge MUST be produced automatically by ingest when a new source
  contradicts an existing position. It MUST cite the position, the contradicting
  chunk, and the position's `formed` and `last_challenged` dates.
- A challenge MUST be produced on staleness: a position whose
  `last_challenged` exceeds a per-status threshold surfaces for review.
- Resolving a challenge MUST update `last_challenged` and MAY change `status`
  or `confidence`. A change to a position MUST append a dated history entry,
  never silently overwrite, per the existing schema rule.
- Challenges MUST be queryable as a list, so "what needs my attention" is one
  call.

### Out of scope, deliberately

- Multi-user auth, billing, onboarding, and any normie-facing UX. Single-user
  first. The architecture does not foreclose these; this spec does not build
  them.
- Writing to the wiki through MCP. Agents read; the builder writes.
- Replacing Obsidian. The vault must keep working untouched.
- A hierarchy-management UI. Folders are a human affordance and a filter facet,
  not the retrieval mechanism.
- Litt's interactive micro-worlds. The quiz variant of `challenge` is a
  candidate follow-up, not v1.

## Design

### Shape

```mermaid
flowchart LR
    raw[raw/ immutable] --> builder[Builder]
    pages[pages/ markdown + frontmatter] --> builder
    builder --> bundle[(Static bundle<br/>manifest + chunks + vectors + fm index)]
    builder -->|writes new pages| pages
    bundle --> cdn[CDN / object storage]
    cdn --> mcp[Stateless MCP endpoint]
    cdn --> ui[Minimal UI]
    mcp --> agent[Any MCP client]
```

The builder is the only component that writes. Everything downstream is a
read over an immutable artifact, which is why none of it needs a database.

### Bundle format

```
bundle/
  manifest.json        overview payload, filter vocabularies, counts, build id
  chunks.jsonl         {chunk_id, page_path, category, tags, heading, text}
  vectors.bin          int8-quantized, 384-dim, row order matches chunks.jsonl
  frontmatter.json     one record per page, all frontmatter fields, typed
  pages/               the markdown itself, for get_page
```

Sizing against the 12-month projection (~1,050 pages, ~12,000 chunks):

| Component | Size |
|---|---|
| `vectors.bin` (12,000 x 384 int8) | ~4.6 MB |
| `chunks.jsonl` | ~2 MB |
| `frontmatter.json` | ~0.5 MB |
| `manifest.json` | ~15 KB |
| **Total** | **~7 MB, less gzipped** |

Brute-force cosine over 12,000 vectors is single-digit milliseconds. No vector
database is warranted at this scale and adding one would be the single largest
unforced cost in the system.

### `get_overview` response

Replaces `index.md` as the orientation step. Budget: ~500 tokens.

```json
{
  "build_id": "2026-09-10T14:22:01Z/6aa154a",
  "pages": 1047,
  "chunks": 11893,
  "updated": "2026-09-10",
  "categories": {
    "sources": 612, "positions": 84, "topics": 141, "clients": 44,
    "systems": 31, "brands": 9, "people": 18, "projects": 71,
    "decisions": 22, "ideas": 15
  },
  "tags_top": ["ai-agents", "church-digital-strategy", "..."],
  "position_status": {"held": 61, "revised": 15, "retired": 8},
  "public_use": {"private": 52, "candidate": 24, "approved": 8},
  "open_challenges": 7,
  "routing": {
    "positions": "What Brad believes. Query by status/confidence/staleness, do not semantic-search these first.",
    "sources": "Ingest byproducts. Semantic search only, never read whole.",
    "topics": "Durable synthesis. Start here for 'what do I know about X'."
  }
}
```

The `routing` block is the load-bearing part. It is the same idea as Rock's
knowledge base overview: three stores answering three kinds of question, where
picking wrong fails silently rather than loudly.

### MCP tools

| Tool | Purpose |
|---|---|
| `get_overview` | Prerequisite for everything. Corpus shape, filter vocabularies, routing rules. |
| `search` | `query`, optional `category[]`, `tags[]`, `semantic_ratio`, `limit`. Returns chunks with `page_path`. |
| `get_page` | Full markdown by `page_path`. The escalation from a chunk. |
| `query_frontmatter` | Typed query over frontmatter. `category=position, public_use=approved, last_challenged_before=2026-06-12`. No embeddings involved. |
| `list_challenges` | Open challenges, newest first, with the position and the triggering evidence. |

Five tools. `query_frontmatter` is the one no competing product can offer,
because no competing product stores beliefs as typed records.

### Challenge triggers

| Trigger | Fires when | Produces |
|---|---|---|
| Contradiction | Ingest finds a chunk semantically opposed to a held position | Challenge citing position, chunk, source, dates |
| Staleness | `last_challenged` older than threshold by status (held: 180d, candidate: 90d) | Review prompt |
| Citation pressure | A position is retrieved N times in a window without being challenged | Review prompt |
| Quiz (follow-up) | Manual or scheduled | "State the strongest objection to this position" |

Contradiction detection is the one worth building first. It runs on data that
already exists, and if it surfaces even two real contradictions across the
existing 30 positions, the operation has proven itself.

## Verification Steps

1. Builder runs against `bradcerb/kb` at a clean checkout and emits a bundle;
   running it twice on the same commit produces identical output.
2. `get_overview` response is under 600 tokens and its category counts match a
   direct count of files on disk.
3. A search that would previously have required reading three whole source
   pages (~28,700 tokens observed worst case) returns usable chunks under
   3,000 tokens.
4. `query_frontmatter` answers "approved positions not challenged in 90 days"
   in one call, and the result matches a manual grep of the frontmatter.
5. A deliberately contradictory source is ingested; a challenge is produced
   naming the correct position and quoting the contradicting text.
6. Resolving that challenge updates `last_challenged` and appends a dated
   history entry without overwriting the prior view.
7. The bundle is deleted and rebuilt from git with no data loss.
8. The MCP endpoint answers a query with the origin server stopped and only the
   CDN serving, proving statelessness.

## Considered but Rejected

### A vector database
Rejected on scale. 12,000 chunks brute-forces in milliseconds. A managed vector
DB adds a bill, a network hop, an operational dependency, and a migration story,
in exchange for nothing at this corpus size. Revisit above roughly 500k chunks,
which at the current rate is decades away.

### A live search server with a database
Rejected. Precomputing makes the read path a static file, which is what makes
hosting effectively free, self-hosting trivial, and export a non-event. The
database would exist only to be a database.

### Keeping `index.md` as the orientation step
Rejected. It grows linearly with the corpus and is already ~11k tokens. It stays
as a human-readable artifact rendered from `frontmatter.json`, but agents read
`get_overview`.

### Making the user author conclusions
Rejected on evidence. `decisions/` and `ideas/` have zero pages after two months
of near-daily use by the person who wrote the schema. Categories requiring
deliberate authoring do not fill. Synthesis is generated and presented for
reaction instead.

### Treating hierarchy as the retrieval mechanism
Rejected. Folders do not make search fast; chunking, frontmatter, and summaries
do. Flattening the corpus while keeping frontmatter would perform identically.
Hierarchy stays as a human affordance and a source of filter facets.

### Competing with Google Drive on storage cost or search latency
Rejected as a positioning error. Drive is free, subsidized, and fast. The
defensible claims are fewer tokens to a correct answer, and answering questions
Drive cannot take at all (`query_frontmatter`).

### Writes over MCP
Rejected for now. A read-only agent surface keeps the blast radius small and
means the bundle can be treated as immutable. Ingest is a separate,
human-initiated path.

## Related

- [Karpathy, LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (the three operations this extends)
- [Litt, Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck) (the gap `challenge` fills)
- `bradcerb/kb` `SCHEMA.md` (the existing operating manual; this spec adds a fourth operation to its Operations section)
- Rock's `CommunityKnowledgeBaseSkill` spec, `specs/completed/ai/260817-ai-agent-community-knowledge-base-skill.md` (overview-first routing, filter vocabularies, chunk-plus-document identity)
