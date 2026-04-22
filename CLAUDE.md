# Pingu's Second Brain — Schema

This vault is Pingu's complete second brain — an LLM-maintained personal knowledge base spanning AI research, skills, finance, life reflections, and anything else worth tracking. The human curates sources, explores ideas, and asks questions. The LLM writes and maintains all wiki pages.

## Directory structure

```
raw/              # Immutable source documents (articles, PDFs, images, notes)
raw/assets/       # Downloaded images and attachments
wiki/             # LLM-generated and LLM-maintained markdown pages
wiki/sources/     # One summary page per ingested source
wiki/entities/    # Pages for people, organizations, places, products
wiki/concepts/    # Pages for ideas, frameworks, theories, recurring themes
wiki/analyses/    # Filed query results — comparisons, deep dives, syntheses
wiki/meta/        # Overview pages, dashboards, evolving theses
wiki/life/        # Personal reflections, goals, journal syntheses
wiki/skills/      # Skills being learned or tracked, with progress notes
wiki/finance/     # Financial concepts, strategies, portfolio thinking
index.md          # Master catalog of all wiki pages (LLM-maintained)
log.md            # Chronological record of all operations (append-only)
CLAUDE.md         # This file — the schema and operating rules
```

## Domains

The wiki spans multiple life domains. Pages should cross-link across domains wherever relevant (e.g., AI job market shifts linking to skills and finance pages).

- **AI & Technology** — Primary passion. Ingest deeply. Extract every entity, mechanism, prediction, and connection.
- **Skills & Learning** — What Pingu is learning, progress, resources, reflections.
- **Finance** — Strategies, concepts, market thinking, personal finance notes.
- **Life & Reflections** — Goals, journal-style syntheses, personal frameworks, self-improvement.
- **Any other domain** — The wiki grows with Pingu's interests.

## Page conventions

- All wiki pages use `[[wikilinks]]` for cross-references (Obsidian-compatible).
- Every wiki page has YAML frontmatter with at minimum:
  ```yaml
  ---
  title: Page Title
  type: source | entity | concept | analysis | meta
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  tags: [relevant, tags]
  sources: ["[[source page]]"]  # which sources inform this page
  ---
  ```
- Source summary pages additionally include:
  ```yaml
  raw_path: "raw/filename.md"   # pointer back to the original
  author: Author Name
  date_published: YYYY-MM-DD    # if known
  ```
- Use `#tags` sparingly — prefer wikilinks for connections between pages.
- Keep pages focused. One entity per entity page, one concept per concept page. Split when a section grows large enough to stand alone.

## Operations

### 1. Ingest

Triggered when the user adds a source to `raw/` and asks to process it.

**Steps:**
1. Read the raw source fully.
2. Discuss key takeaways with the user — what's interesting, what to emphasize.
3. Create a source summary page in `wiki/sources/`.
4. Create or update entity pages in `wiki/entities/` for notable people, orgs, places.
5. Create or update concept pages in `wiki/concepts/` for key ideas and themes.
6. Update `wiki/meta/overview.md` if the source shifts the big picture.
7. Update `index.md` — add new pages, update summaries of changed pages.
8. Append an entry to `log.md`.

**Rules:**
- Never modify files in `raw/`. They are immutable source-of-truth.
- Every claim in the wiki should be traceable to a source via `[[wikilinks]]`.
- When new information contradicts existing pages, note the contradiction explicitly and update the page with both views and their sources.
- Prefer updating existing pages over creating new ones. A concept page that grows richer is more valuable than many thin pages.

### 2. Query

Triggered when the user asks a question.

**Steps:**
1. Read `index.md` to identify relevant pages.
2. Read those pages.
3. Synthesize an answer with `[[wikilinks]]` citations.
4. If the answer is substantial or reusable, offer to file it as an analysis page in `wiki/analyses/`.
5. If filing, update `index.md` and append to `log.md`.

### 3. Lint

Triggered when the user asks to health-check the wiki, or periodically after significant growth.

**Check for:**
- Contradictions between pages
- Stale claims superseded by newer sources
- Orphan pages (no inbound links)
- Concepts mentioned but lacking their own page
- Missing cross-references
- Data gaps — suggest new questions or sources to investigate
- Broken wikilinks

**Output:** A lint report as a chat message, with suggested fixes. Apply fixes after user approval.

## Formatting

- Use clear headers (`##`, `###`) within pages.
- Use bullet points for lists of facts or takeaways.
- Use blockquotes (`>`) for direct quotes from sources.
- Use tables for comparisons.
- Keep paragraphs short — this is a reference wiki, not prose.

## Log format

Each log entry follows this format for parseability:
```
## [YYYY-MM-DD] operation | Title
- details as bullet points
```

## Index format

Organized by category. Each entry:
```
- [[Page Title]] — one-line summary (N sources)
```

## Guiding principles

1. **Compound, don't repeat.** Every interaction should leave the wiki richer.
2. **Trace everything.** Every claim links back to a source.
3. **Flag contradictions.** Don't silently overwrite — note both sides.
4. **Stay current.** Update pages when new info arrives; don't let them go stale.
5. **The human explores; the LLM maintains.** The user's job is curiosity. The LLM's job is bookkeeping.
