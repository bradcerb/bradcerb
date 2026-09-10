---
author: Brad Erb
date_created: 2026-09-10
summary: >-
  A retrieval and belief-maintenance layer over a Karpathy-style LLM wiki. Adds
  a fourth operation, `challenge`, to Karpathy's ingest/query/lint, and replaces
  the linear-growth index.md with a precomputed static bundle deployed with a
  stateless MCP Worker. Markdown in git stays the source of truth; the bundle is
  a derived, disposable read index. Two build paths: a local CLI that spends LLM
  tokens (ingest, challenge) and a deterministic CI build that spends none.
  Scoped single-user first, on an architecture where multi-user is the same
  thing repeated.
contributors: []
revision: 2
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
- Git remains the source of truth for `raw/`, `pages/`, and `challenges/`. The
  bundle is derived and MUST be reproducible from a clean checkout with no
  network access and no API keys.
- Frontmatter is the contract. Every page MUST carry `title`, `category`,
  `tags`, `updated`. Position pages MUST additionally carry `status`,
  `confidence`, `formed`, `last_challenged`, `public_use`.
- Every page MAY carry `visibility: public | private`. Default is `public`,
  meaning "included in the bundle". Pages marked `private`, and everything under
  `raw/`, MUST be excluded from the bundle. This is how the existing
  `private_context_only` / `needs_permission` boundary rules become enforceable
  rather than advisory.
- `sources:` frontmatter continues to name `raw/` filenames. Because `raw/` is
  never bundled, the MCP surface MUST return the citation as a name only and
  SHOULD state that the underlying file is available in the repository, not
  through the API.

### Chunking

- Pages MUST be split on Markdown heading boundaries first (H2, then H3).
- A heading section over ~500 tokens MUST be split further on paragraph
  boundaries into windows of ~400 tokens with ~50 tokens of overlap.
- Each chunk's embedded text MUST be prefixed with the page title and heading
  path (for example `Agent Capability Without Surrendering Accountability >
  Boundaries`). The prefix is embedded but not returned as chunk text.
- Frontmatter MUST be stripped from chunk text and carried as chunk metadata.
- Chunk IDs MUST be stable across rebuilds when content is unchanged (hash of
  `page_path` + heading path + normalized text), so caches survive rebuilds.

### The bundle

- The builder MUST emit a self-contained static bundle: a manifest, chunk text,
  chunk vectors, a keyword index, and a frontmatter index.
- The bundle MUST be servable as plain files with no database and no
  always-on compute beyond the stateless request handler.
- The bundle MUST be reproducible: same commit in, byte-identical bundle out.
  The embedding model is pinned by exact revision to make this true.
- **The bundle is the export.** There is no proprietary state. Deleting the
  service loses nothing but a rebuild.
- Bundle output MUST be written outside the Obsidian vault (or gitignored) so
  the vault is untouched.

### Retrieval surface

- Retrieval is exposed over MCP (streamable HTTP). A minimal UI reading the same
  bundle is optional and out of v1.
- `get_overview` MUST be declared a prerequisite of every search tool, and MUST
  be the only source of valid filter values. It MUST fit in ~500 tokens.
- Search MUST be hybrid: BM25 over chunk text plus cosine over chunk vectors,
  fused by reciprocal rank fusion, with `semantic_ratio` weighting the blend.
- Search results MUST be chunk-level and MUST carry document identity
  (`page_path`, `chunk_id`, `heading`) so the agent can escalate to the page.
- `get_page` MUST accept an optional `heading` argument returning one section,
  and MUST return an outline (headings with token counts) when the full page
  exceeds ~4,000 tokens and no heading was requested. The largest page today is
  ~9,500 tokens; returning it whole on every call defeats the purpose.
- Every empty result MUST echo the filters that were applied, including any the
  server supplied, and name `get_overview` as where real values come from.
- Filter values MUST NOT be pre-validated. An unknown value is sent as given and
  the empty result stands, with the echo above as the recovery path.
- Multiple values for one filter field are OR. No tool may emit a repeated
  filter parameter.
- Every response MUST carry `build_id` so a client can detect a stale cache.
- The retrieval surface MUST be read-only. Writes go through the CLI, never
  through the agent-facing API.

### Authentication

- The MCP endpoint MUST require authentication. A read-only endpoint over a
  personal corpus with no auth is a public copy of the corpus.
- v1 MUST accept a static bearer token (sufficient for Claude Code and any
  client that sends headers).
- v1.5 SHOULD add OAuth so claude.ai and Claude Desktop custom connectors can
  connect without header configuration.

### Ingest

- Ingest MUST remain a single step for the user: point at a file, get pages.
- Ingest MUST NOT require the user to author anything. Synthesis is produced
  automatically and presented for reaction, not requested as homework.
- Ingest MUST show what it is about to file before filing it, and accept a
  redirect.
- Ingest MUST be idempotent on source content: re-ingesting an unchanged raw
  file is a no-op, detected by content hash recorded in the source page.
- Ingest is the only metered cost in the system. It MUST run locally with the
  user's own API key and MUST NOT run in CI.

### Challenge

- `challenge` is a first-class operation alongside ingest, query, and lint.
- A challenge MUST be produced automatically by ingest when a new source
  contradicts an existing position. It MUST cite the position, the contradicting
  chunk, the source, and the position's `formed` and `last_challenged` dates.
- A challenge MUST be produced on staleness: a position whose
  `last_challenged` exceeds a per-status threshold surfaces for review.
- Challenges MUST be stored as Markdown files under `challenges/` with
  frontmatter (`position`, `source`, `chunk_id`, `kind`, `status`, `created`),
  so they are visible in Obsidian, versioned in git, and included in the bundle.
- Resolving a challenge is a write and therefore happens through the CLI, which
  MUST update the position's `last_challenged`, MAY change `status` or
  `confidence`, MUST append a dated history entry to the position (never
  silently overwrite), and MUST set the challenge's `status` to `resolved`.
- Open challenges MUST be queryable as a list, so "what needs my attention" is
  one call.

### Out of scope, deliberately

- Multi-user auth, billing, onboarding, and any normie-facing UX. Single-user
  first. The architecture does not foreclose these; this spec does not build
  them.
- Writing to the wiki through MCP. Agents read; the CLI writes.
- Replacing Obsidian. The vault must keep working untouched.
- A hierarchy-management UI. Folders are a human affordance and a filter facet,
  not the retrieval mechanism.
- A reranking stage. Hybrid search with fusion is enough at this corpus size;
  revisit if the golden-query eval (below) shows misses.
- Litt's interactive micro-worlds. The quiz variant of `challenge` is a
  candidate follow-up, not v1.

## Design

### Shape

```mermaid
flowchart LR
    subgraph local [Local CLI, spends tokens]
        raw[raw/] --> ingest[kb ingest]
        ingest -->|writes| pages[pages/]
        ingest -->|writes| chal[challenges/]
        resolve[kb resolve] -->|writes| pages
        resolve -->|writes| chal
    end
    subgraph ci [CI, deterministic, no keys]
        pages --> build[kb build]
        chal --> build
        build --> bundle[(bundle/)]
        bundle --> deploy[wrangler deploy]
    end
    deploy --> worker[Worker: MCP + static assets]
    worker --> agent[Any MCP client]
```

Two build paths, kept strictly separate. The local CLI is the only thing that
calls an LLM and the only thing that writes to git. CI is deterministic,
key-free, and produces a byte-identical bundle from a given commit. This split
is what makes the reproducibility requirement achievable and keeps API keys out
of CI entirely.

### Bundle format

```
bundle/
  manifest.json        overview payload, filter vocabularies, counts, build_id
  chunks.jsonl         {chunk_id, page_path, heading, category, tags, text}
  vectors.bin          int8-quantized, 384-dim, row order matches chunks.jsonl
  keyword.json         serialized BM25 index over chunk text
  frontmatter.json     one record per page, all frontmatter fields, typed
  pages/               markdown, for get_page (public pages only)
  challenges/          markdown, for list_challenges
```

Sizing against the 12-month projection (~1,050 pages, ~12,000 chunks):

| Component | Size |
|---|---|
| `vectors.bin` (12,000 x 384 int8) | ~4.6 MB |
| `chunks.jsonl` | ~2 MB |
| `keyword.json` | ~1.5 MB |
| `frontmatter.json` | ~0.5 MB |
| `pages/` | ~7 MB |
| `manifest.json` | ~15 KB |
| **Total** | **~16 MB, roughly half that gzipped** |

Brute-force cosine over 12,000 int8 vectors is single-digit milliseconds. No
vector database is warranted at this scale and adding one would be the single
largest unforced cost in the system. Quantization to int8 is a size choice for
the deploy artifact, not a performance necessity; if the per-asset size limit
of the hosting platform allows it, float16 is simpler and equally fast.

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
    "positions": "What Brad believes. Query by status/confidence/staleness with query_frontmatter; do not semantic-search these first.",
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
| `search` | `query`, optional `category[]`, `tags[]`, `semantic_ratio` (0 to 1, default 0.5), `limit` (default 8). Hybrid BM25 + cosine, RRF fused. Returns chunks with `page_path`, `heading`, `score`. |
| `get_page` | Full markdown by `page_path`, or one section by `heading`. Returns an outline instead of the body when the page is large and no heading was given. |
| `query_frontmatter` | Typed query over frontmatter. `category=position, public_use=approved, last_challenged_before=2026-06-12`. No embeddings involved. |
| `list_challenges` | Open challenges, newest first, with the position, the triggering evidence, and the source. |

Five tools. `query_frontmatter` is the one no competing product can offer,
because no competing product stores beliefs as typed records.

### Contradiction detection

Cosine similarity finds *related* text, not *opposed* text. Detecting a
contradiction requires a judgment step, so the mechanism is retrieve-then-judge:

1. After a new source is chunked and embedded, take the union of the top 3
   position pages by similarity for each new chunk, capped at 8 candidate
   positions per source.
2. Make one LLM call per source with structured output: the source text, the
   candidate positions (title, body, `confidence`), and a schema returning, per
   position, `verdict: supports | contradicts | unrelated`, a one-sentence
   reason, and the quoted span from the source.
3. Each `contradicts` verdict becomes a file in `challenges/` with
   `kind: contradiction`.

One call per ingest, not one per chunk-pair. Candidate retrieval is free (it
reuses the bundle vectors); the judgment is the only cost.

### Challenge triggers

| Trigger | Fires when | Produces |
|---|---|---|
| Contradiction | Ingest judgment returns `contradicts` | Challenge citing position, chunk, source, dates |
| Staleness | `last_challenged` older than threshold by status | Challenge with `kind: stale` |
| Citation pressure | A position appears in search results N times in a window without being challenged (requires opt-in query logging) | Challenge with `kind: pressure` |
| Quiz (follow-up) | Manual or scheduled | "State the strongest objection to this position" |

Initial staleness thresholds: `held` 180 days, `candidate` 90 days, `revised`
120 days. These are starting guesses to be tuned against how often challenges
turn out to be worth the interruption.

Contradiction detection is the one worth building first. It runs on data that
already exists, and if it surfaces even two real contradictions across the
existing 30 positions, the operation has proven itself.

### Retrieval quality eval

A `golden.jsonl` of 20 to 30 questions, each with the `page_path` that should
answer it, lives in the repo. `kb eval` runs them against the bundle and reports
hit@5 and mean reciprocal rank. This is the only way to know whether a chunking
or `semantic_ratio` change helped, and it turns "search feels worse" into a
number. Target: hit@5 above 0.85 before any tuning is considered done.

### Technology choices

**Language: TypeScript throughout.** One language for the CLI, the builder, and
the Worker. The MCP SDK is first-class in TypeScript, it is the language that
runs on the free edge tier below, and it is already the language of Rock's
Obsidian framework. Splitting into Python for the builder and TypeScript for the
server would double the toolchain for a weekend project.

**Repository layout.** A separate `bradcerb/kb-tools` repo, pnpm workspace,
three packages:

| Package | Runs | Contains |
|---|---|---|
| `core` | Node and Workers | Chunking, bundle format, hybrid search, frontmatter query. No I/O, no LLM. |
| `cli` | Node 22, local | `kb ingest`, `kb build`, `kb challenge`, `kb resolve`, `kb eval`. Only package that imports the Anthropic SDK. |
| `mcp` | Cloudflare Workers | The five tools over `core`, reading the bundle from static assets. |

Keeping `core` free of I/O is what lets the same search code run in the CLI
eval and in the Worker.

**Embeddings: local, in the builder, via `@huggingface/transformers`** running
`BAAI/bge-small-en-v1.5` (384-dim) as ONNX, pinned to an exact model revision.
Embedding 12,000 chunks on a laptop is a few minutes and costs nothing, which is
what makes CI key-free and the free tier genuinely free. A hosted embedding API
is a one-line swap if quality ever warrants it.

**Hybrid search: Orama** (`@orama/orama`), which does BM25 and vector search in
one library, serializes its index to a file, and runs unchanged in Node and
Workers. If its vector path proves immature, the fallback is MiniSearch for
BM25 plus a ~30-line cosine scan over `vectors.bin`; RRF fusion is trivial either
way. Verify current library state before committing.

**LLM: `@anthropic-ai/sdk`.** Two roles:

| Role | Model | Why |
|---|---|---|
| Ingest synthesis (source to pages) | `claude-opus-5` | Quality of the page is the product. Adaptive thinking on. Structured output for the filing plan so the "show before you file" step is a typed object, not parsed prose. |
| Contradiction judgment | `claude-sonnet-5` | An LLM-judge role with a fixed schema; the cheaper current-generation model is appropriate. Structured output for the per-position verdicts. |

Backfilling contradiction checks across the existing 90 sources against 30
positions is a one-time job; run it through the Message Batches API at half
price. Use `output_config.format` for structured outputs and
`thinking: {type: "adaptive"}`; do not use `budget_tokens` or assistant
prefill, both of which are rejected on current models.

**MCP server: `@modelcontextprotocol/sdk`** with streamable HTTP transport on
Cloudflare Workers, using Cloudflare's Workers MCP template as the starting
point. Auth v1 is a bearer token checked in the Worker. Auth v1.5 is
`@cloudflare/workers-oauth-provider`, which turns the Worker into an OAuth
server so claude.ai and Claude Desktop custom connectors can connect.

**Hosting: Cloudflare Workers with Static Assets.** The bundle deploys *with*
the Worker as static assets, so there is no separate storage fetch and no
cold-start download: the request handler opens the manifest and index from
assets, caches parsed structures per isolate keyed by `build_id`, and answers.
`wrangler deploy` is the entire release process. Free tier limits (requests per
day, CPU time per request, per-asset size) comfortably cover one user; verify
the current per-asset size ceiling against `vectors.bin` and split the file if
needed.

**CI: GitHub Actions in `bradcerb/kb`.** On push to main: check out, run
`kb build`, run `kb eval` (fail the build if hit@5 regresses below target),
then `wrangler deploy`. The only secret is `CLOUDFLARE_API_TOKEN`. No Anthropic
key exists in CI by construction.

**UI: none in v1.** Agents are the interface. If one is ever wanted, it is a
static HTML page served from the same Worker calling the same `core` functions.

**Obsidian: unchanged.** `challenges/` is plain Markdown with frontmatter and
shows up in the vault like any other folder. Bundle output is gitignored.

### Cost model

Search costs nothing. Hosting rounds to zero. The only line items are LLM calls
in the local CLI, at first-party API list prices:

| Operation | Model | Approx. tokens | Approx. cost |
|---|---|---|---|
| Ingest one ~10k-token source (synthesis) | `claude-opus-5` | 15k in, 3k out | ~$0.15 |
| Contradiction judgment for that source | `claude-sonnet-5` | 12k in, 1k out | ~$0.03 |
| **Per source ingested** | | | **~$0.20** |
| At the observed 88 sources/month | | | **~$18/month** |
| One-time backfill, 90 sources, via Batches | | | ~$1 |

That $18 is the whole bill, it is paid to Anthropic rather than to any hosting
provider, and it is proportional to how much is actually being learned. Effort
can be lowered on synthesis for short or routine sources if cost ever matters.

## Verification Steps

1. `kb build` against `bradcerb/kb` at a clean checkout, with no network and no
   API keys, emits a bundle; running it twice on the same commit produces
   byte-identical output.
2. `get_overview` response is under 600 tokens and its category counts match a
   direct count of public pages on disk. No `private` page and nothing from
   `raw/` appears anywhere in the bundle.
3. `kb eval` reports hit@5 of at least 0.85 on the golden set.
4. A search that would previously have required reading three whole source
   pages (~28,700 tokens observed worst case) returns usable chunks under
   3,000 tokens.
5. `get_page` on the largest page (~9,500 tokens) with no `heading` returns an
   outline, and with a `heading` returns only that section.
6. `query_frontmatter` answers "approved positions not challenged in 90 days"
   in one call, and the result matches a manual grep of the frontmatter.
7. A deliberately contradictory source is ingested; exactly one challenge file
   appears in `challenges/` naming the correct position and quoting the
   contradicting span. Re-ingesting the same file is a no-op.
8. `kb resolve` on that challenge updates `last_challenged`, appends a dated
   history entry without overwriting the prior view, and marks the challenge
   resolved. The next build reflects all three.
9. The MCP endpoint rejects a request with no bearer token and answers one with
   a valid token.
10. The bundle directory is deleted and rebuilt from git with no data loss, and
    Obsidian opens the vault with no new or missing files it did not already know.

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

### Hosted embeddings
Rejected for v1 in favor of a local ONNX model. The cost is tiny either way
(cents per full rebuild), but a local model is what lets CI run with no keys and
lets the free/self-host path be actually free. Swap later if retrieval quality
demands it; the eval will say.

### Python for the builder
Rejected. It has the richer embedding ecosystem, but the same models run fine
via Transformers.js, and a two-language stack doubles the toolchain for a
weekend project while blocking the edge deployment path.

### C# / .NET
Rejected despite being the day-job stack. The .NET MCP SDK exists, but hosting
a .NET service near-free means a container rather than an edge function, and
the local embedding story is weaker. If Workers limits ever bite, a Fly.io
container is the fallback, and at that point .NET becomes viable again.

### Managed RAG services (AutoRAG, Vectara, LlamaCloud, hosted file search)
Rejected. They are the fastest route to a demo and the slowest route to owning
the one part of the system that matters. Their per-document pricing fights the
free tier, and their retrieval is a black box the golden eval cannot tune.

### A reranking stage
Deferred. A cross-encoder in the Worker is too heavy for the free tier and an
LLM rerank adds latency to every query. Hybrid search with RRF should be enough
at this size; the eval decides.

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
Rejected. A read-only agent surface keeps the blast radius small and means the
bundle can be treated as immutable. Ingest and resolve are separate,
human-initiated CLI paths that write to git.

### No authentication on a personal endpoint
Rejected. It was listed as out of scope in revision 1; that was wrong. A
read-only endpoint over a personal corpus with no auth is a public copy of the
corpus. A bearer token is a few lines and non-negotiable.

## Related

- [Karpathy, LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (the three operations this extends)
- [Litt, Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck) (the gap `challenge` fills)
- `bradcerb/kb` `SCHEMA.md` (the existing operating manual; this spec adds a fourth operation to its Operations section and a `visibility` field to its frontmatter convention)
- Rock's `CommunityKnowledgeBaseSkill` spec, `specs/completed/ai/260817-ai-agent-community-knowledge-base-skill.md` (overview-first routing, filter vocabularies, chunk-plus-document identity)

## Revision history

- **r2 (2026-09-10).** Review pass. Added: chunking strategy, keyword index in
  the bundle, hybrid search with RRF, `get_page` outline mode for large pages,
  `visibility` frontmatter and hard exclusion of `raw/` from the bundle,
  authentication as a requirement (was wrongly out of scope), ingest
  idempotency, `challenges/` as the storage location, resolve as a CLI write
  path, the two-path build (local CLI spends tokens, CI spends none),
  retrieve-then-judge mechanism for contradiction detection, a golden-query
  eval, technology choices, and a cost model. Corrected verification step 8
  (r1) which described a stateless origin that did not exist.
- **r1 (2026-09-10).** Initial draft.
