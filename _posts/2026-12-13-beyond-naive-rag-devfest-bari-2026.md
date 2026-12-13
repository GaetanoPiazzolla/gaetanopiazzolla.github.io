---
title: "Beyond Naive RAG in Action: Lessons, Slides, and Code from Google DevFest Bari 2026"
layout: post
date: 2026-12-13 16:00:00 +0100
image: /assets/devfest-bari-2026-stage.jpg
excerpt: A recap of our Google DevFest Bari 2026 session on Knowledge Graphs and GraphRAG — complete with slides, full source code, a 7-system benchmark, Personalized PageRank, Text2Cypher, and an MCP server.
categories:
  - AI
  - Graph Database
  - RAG
lang: en
---

Yesterday wrapped up **Google DevFest Bari 2026**, and it was a genuinely memorable experience.

More than anything, it reminded me that there are still people who believe deeply in local tech communities — and who actively push back against the isolation and alienation that so easily creep into our profession.

The talks were top-notch, the room was full of curious students and engineers, and the Q&A sparked sharp, grounded conversations. It felt refreshing to discuss where AI is actually heading with credible practitioners, rather than reading the latest Reddit hot take from someone who spawned seven hundred subagents to clone GTA 6 on their desktop and immediately started lecturing everyone with *"It's over"*, *"It's insane"*, and *"We are cooked"*.

A huge thank-you goes to **[Fabio Montagna](https://www.linkedin.com/in/fabio-montagna/)** (AI Lead and co-author of *Knowledge Graphs and LLMs in Action*, Manning) for sharing the stage, his expertise, and weeks of benchmark iterations with me — *and yes, Fabio, I forgot to give you your book back!*

{% include image.html src="/assets/devfest-bari-2026-stage.jpg" alt="Fabio Montagna and Gaetano Piazzolla on stage at Google DevFest Bari 2026" caption="On stage with Fabio Montagna at Google DevFest Bari 2026 — Beyond Naive RAG: GraphRAG in Action" %}

For everyone who attended our session — **"Beyond Naive RAG: Grounding LLMs with Knowledge Graphs and GraphRAG in Action"** ([previously announced here](https://gaetanopiazzolla.github.io/ai/graph%20database/rag/2026/11/09/devfest-bari-2026.html)) — or anyone who wants to dig into the numbers and run the pipeline locally, the complete repository with slides and code is now public:

- **GitHub Repository:** **[https://github.com/GaetanoPiazzolla/devfest2026](https://github.com/GaetanoPiazzolla/devfest2026)**
- **Slides (PDF, 47 pages):** **[slides/devfest-2026-graphrag.pdf](https://github.com/GaetanoPiazzolla/devfest2026/blob/master/slides/devfest-2026-graphrag.pdf)**

> **Note:** Since our session at DevFest Bari was delivered in Italian, both the slide deck and the repository documentation/UI are in Italian — this article doubles as an English walkthrough of the architecture, code, and benchmark findings.

Below is a technical walkthrough of the main takeaways from the talk and the benchmark results.

## 1. Where Even "Optimized" RAG Breaks

Most GraphRAG demos compare their graph pipeline against a straw-man vector search, declare victory, and call it a day. We wanted an honest baseline first.

We built our evaluation on **[MultiHop-RAG](https://huggingface.co/datasets/yixuantt/MultiHopRAG)**, taking the **253 technology and business news articles** (from 21 outlets such as TechCrunch, The Verge, Fortune, and the Sydney Morning Herald, published between September and December 2023), split into **2,544 sentence-aligned chunks** (~200 words each). We tuned parameters on 100 dev questions and ran our test benchmark across **1,295 questions** (1,281 from the dataset + 14 handwritten multi-hop chain and corpus-wide aggregation questions) where every required evidence sentence is known in advance.

Before touching a graph, we pushed non-graph RAG as far as we reasonably could:

1. **Naive RAG:** `gemini-embedding-2` cosine similarity over all 2,544 chunks, returning top-5 chunks (plus *self-querying* metadata filtering whenever a question names specific news outlets).
2. **Optimized RAG:** hybrid retrieval combining `gemini-embedding-2` vector search (top 15) and Neo4j's Lucene/BM25 full-text index (top 15), deduplicated and re-scored by a **`bge-reranker-v2-m3`** cross-encoder, with a diversity cap of at most 2 chunks per article.

Even with hybrid search, self-querying, diversity caps, and a cross-encoder reranker, **Naive RAG retrieves all required hops in 10.4% of queries, and Optimized RAG in 26.2%** (**33.0%** when given an 8-chunk budget) — leaving roughly two-thirds of multi-hop questions with incomplete evidence.

Across the talk, we tracked **four recurring failure modes**:

- **Scattered facts:** the question describes an unnamed company through 3–4 facts reported in separate articles; vector similarity grabs one or two and misses the rest.
- **One verbose article crowding out the top-K:** when comparing how two outlets cover the same story, a long article that repeats the query phrasing monopolizes top ranks and pushes the second outlet out of the window.
- **The missing link (multi-hop chains):** *"Which company's assets were taken over by the logistics firm that bought Deliverr from Shopify?"* One article states that **Flexport** bought Deliverr from Shopify; a completely separate article about Uber's Q3 numbers mentions in passing that **Convoy** shut down and its assets were *"gobbled up by Flexport"*. Because the second chunk shares no vocabulary with *Shopify* or *Deliverr*, similarity search never surfaces it.
- **Corpus-wide questions:** *"Which investors invested in more than one organization in the archive?"* Top-K chunk retrieval returns text snippets; answering global questions requires counting and joining across the entire archive.

> **What about 1M-token context windows or an agent running `grep`?**
> On 253 articles (~450,000 words, >500k tokens), stuffing the whole archive into every prompt works — at roughly **$0.45 per question versus ~$0.005 for GraphRAG (~100×)**, scaling linearly as the corpus grows. An agent grepping files sequentially can also piece chains together, but pays for multiple serial LLM round-trips and still struggles to count deterministically across an entire corpus.

## 2. Building the Knowledge Graph (~$7.50 One-Time Cost)

Instead of discarding RAG, we pair chunks and vectors with a two-layer **Knowledge Graph in Neo4j**:

- **Lexical layer (where text comes from):** `(:Chunk)-[:FROM_DOCUMENT]->(:Document)` and `[:NEXT_CHUNK]` links across the 2,544 chunks, each carrying its text and embedding.
- **Domain layer (what the text talks about):** `(:Chunk)-[:MENTIONS]->(:Entity)` connecting passages to **6,046 resolved entities** and **2,075 typed domain relationships**.

### Closed-Schema Structured Extraction

Letting an LLM invent arbitrary node labels and relationship names produces an unqueryable graph (`ACQUIRED` in one article, `BOUGHT` in the next). Instead:

1. We start from a minimal domain schema tailored to the questions we care about (`Person`, `Organization`, `Product`, etc.).
2. `make schema` feeds **25 sample articles** (never the benchmark questions) to Gemini to propose missing domain concepts — yielding a frozen schema in `data/schema.json` with **6 entity types** (`Person`, `Organization`, `Product`, `Location`, `Event`, `LegalIssue`) and **12 relationship types** (`ACQUIRED`, `INVESTED_IN`, `PARTNERED_WITH`, `SUED_BY`, `FOUNDED`, etc.).
3. `make extract` runs one `gemini-3.8-flash` call per chunk using **structured output** constrained to that closed enum, capturing an entity `description` (used later for deduplication) and the verbatim `fact` quote on every relationship (which we also embed).

### Entity Resolution: Fixing Broken Bridges

Without Entity Resolution (ER), a bridge entity split across surface forms breaks multi-hop paths. In our news corpus, **`Bankman-Fried`** (50 mentions), **`Sam Bankman-Fried`** (48 mentions), and **`SBF`** (14 mentions) initially appear as three disconnected `Person` nodes: anyone starting from `SBF` only sees 3 of the 15 articles.

Basic string and legal-suffix normalization merges `OpenAI` and `OpenAI, Inc.` (6,877 raw names → 6,785), but cannot connect `SBF` to `Bankman-Fried`. Our ER pipeline solves this in three steps:

1. **Contextual Entity Vectors:** for each entity, we embed `type + name + top 3 extracted descriptions` with `gemini-embedding-2`. Because both `SBF` and `Bankman-Fried` descriptions mention *FTX*, *Alameda*, and *fraud trial*, their vectors land at **0.84 cosine similarity** even though the strings look nothing alike.
2. **Candidate Selection:** within each entity type, we keep the top-5 neighbors above `0.80` cosine similarity (8,635 candidate pairs across the archive — including nearby co-defendants like *Wang*, *Singh*, and *Yedidia* who share FTX trial context).
3. **LLM Adjudication & Aliasing:** Gemini inspects each anchor and its 5 candidates with strict negative rules (*parent vs. subsidiary, company vs. product, person vs. company — if unsure, do not merge*) and outputs `{"same_as": [1, 2]}`. Confirmed duplicates collapse into a single canonical node preserving all surface forms in `aliases: ["Bankman-Fried", "SBF", "Sam Bankman-Fried"]` (**6,785 names → 6,046 entities**).

*(Bonus in the repo: `demo/scripts/` also includes an offline **agentic ER workflow** — `make er-export` and `make er-import` — that batches candidate pairs so an IDE coding agent like Antigravity can adjudicate duplicates directly with zero Gemini API calls.)*

Building the entire graph takes roughly 30 minutes and costs **~$7.50 once** ($6.20 extraction, $1.20 ER, $0.18 embeddings). Every step writes to `data/cache/`, so `make load-cache` reloads Neo4j in seconds without spending a cent.

## 3. Benchmarking 7 Systems: Why Personalized PageRank Wins on Chains

To make comparisons fair, every graph-enabled system returns **8 chunks**, and we evaluate 8-chunk controls for both Naive RAG and Optimized RAG alongside the 5-chunk versions.

### The Trap of Chunk-Anchored Graph Expansion

Our first graph approaches (**GraphRAG** and **GraphRAG + Optimized RAG**) take the 5 chunks returned by initial search, look up the entities they mention, traverse 1–2 hops (`ANY SHORTEST (e1)-[r]-{1,2}(e2)`), and pick 3 additional chunks by query similarity.

On overall test recall, **GraphRAG + Optimized RAG** reaches **33.8% all-hops hit rate** vs. **33.0%** for 8-chunk Optimized RAG — barely a tie. Why?

The slide walkthrough on a chain query (*"Who sued the AI lab created in 2021 by ~15 former OpenAI engineers and scientists?"* → `OpenAI` → `Anthropic` → `Concord Music Group`) shows exactly what happens:

1. Optimized RAG finds the chunk about Anthropic's founding, while the chunk about music publishers suing Anthropic sits way down at **similarity rank 98**.
2. Those initial 5 chunks mention **40 entities** — not just `Anthropic` (14 chunks), but mega-hubs like `Amazon` (323 chunks), `Google` (257), and `OpenAI` (132).
3. Expanding 1–2 hops from all 40 entities pulls in **1,838 out of 2,544 chunks (72% of the entire archive)**. Ranked by similarity to the question, the lawsuit chunk stays stuck at **rank 89** and misses the 3-chunk cut.

### Entering from the Query with Personalized PageRank (HippoRAG 2 Style)

To isolate the bridge entity instead of drowning in hubs, **Systems 6 and 7** enter the graph *directly from the question*:

1. Compare the question vector against all **2,075 relationship vectors** (`triple + verbatim fact`) and take the top 5 matches (which immediately surfaces `Anthropic —SUED_BY→ Concord Music Group` at 0.99).
2. Seed Personalized PageRank from those relationships' entities weighted by **`score / doc_freq`** — so rare, specific entities (`Concord Music Group`, 1 chunk → weight `0.99`) start high, while ubiquitous hubs (`OpenAI`, 132 chunks → weight `0.01`) are dampened near zero.
3. Run **Personalized PageRank** (`damping = 0.5`) over all 8,590 graph nodes in RAM in **~15 ms**.

On that exact chain query, Personalized PageRank promotes the missing lawsuit chunk from **98th by vector similarity to 2nd overall**.

### Injecting the Graph Path into the Prompt

When passing graph-retrieved chunks to the LLM, we prepend the explicit relationship path that surfaced each passage (`Percorso nel grafo`, i.e., *Graph path*):

```text
[6] Music Business Worldwide — NMPA: Generative AI is 'the greatest risk...'
[Percorso nel grafo: Anthropic —SUED_BY→ Concord Music Group; Anthropic —SUED_BY→ ABKCO]
Universal Music Group, Concord Music Group and ABKCO sued Anthropic over the alleged
infringement of their copyrighted song lyrics...
```

Here is how the key systems compare on our **end-to-end answer benchmark** (164 answerable test queries + 50 unanswerable `null_query` controls, where every system abstained 50/50 with **100% faithfulness** and zero hallucinations):

| System (8-chunk budget) | All Queries Correct (164) | Chain Queries Correct (11) | Chain Evidence Recall | Avg Input Tokens |
| :--- | ---: | ---: | ---: | ---: |
| **Naive RAG (8 chunks)** | 34.8% | 36.4% | 56.4% | 2,151 |
| **Optimized RAG (8 chunks)** | 37.8% | 27.3% | 51.4% | 2,148 |
| **GraphRAG + Optimized RAG** *(chunk-anchored)* | 43.3% | 54.5% | 65.0% | 2,392 |
| **GraphRAG w/ PageRank + Optimized RAG** *(5 + 3 hybrid)* | **44.5%** | **63.6%** | 71.4% | 2,272 |
| **GraphRAG w/ PageRank** *(pure graph, ~14 ms retrieval)* | 39.0% | **63.6%** | **80.0%** | 2,394 |

Notably, stripping that single `[Percorso nel grafo: ...]` header line from the exact same 8 chunks drops hybrid PageRank accuracy from **44.5% down to 40.9%**: telling the LLM *why* a chunk is connected matters almost as much as retrieving it.

## 4. Global Queries & Agents: Text2Cypher and FastMCP

For corpus-wide counting and cross-filtering (*"Which investors invested in more than one organization?"*, *"Which organizations both raised funding and faced lawsuits or investigations?"*), chunk retrieval is the wrong tool — you want a database query.

### Guardrailed Text2Cypher

Our `text2cypher()` pipeline separates query generation, read-only execution, and grounded synthesis:

- **Compact Schema Injection (~600 tokens):** `gemini-3.8-flash` receives the frozen `data/schema.json` (6 labels, 12 directed relationships with descriptions, exact node properties), the live top-20 entities by `doc_freq`, and an explicit rule to match names case-insensitively across `e.aliases`.
- **Protected Execution:** queries run on Neo4j 2026 with `RoutingControl.READ`, a 15-second timeout, write-clause rejection (`CREATE`/`MERGE`/`DELETE`), and at most **1 automatic self-correction retry** if Neo4j raises a syntax/Cypher error.
- **Rows-Only Synthesis:** the second LLM call sees *only* the returned JSON rows (capped at 50), never raw archive text. Across our global aggregation test queries, generated Cypher matched handwritten reference queries **100%**.

### Exposing Everything via FastMCP 4.x

In real applications, users don't choose between "hybrid GraphRAG" and "Text2Cypher" — an agent should route automatically.

`demo/src/mcp_server.py` wraps the entire pipeline in a **FastMCP 4.x** server over Streamable HTTP (`http://localhost:8765/mcp`), preloading `bge-reranker-v2-m3`, the 8,590-node PageRank index, and the Neo4j driver once at startup (`@lru_cache`), and exposing three typed tools:

- `get_graph_schema()` — inspects node labels, directed relationships, and top entities.
- `search_graphrag(query)` — runs hybrid **GraphRAG with PageRank + Optimized RAG** for scattered facts, outlet comparisons, and multi-hop chains.
- `search_text2cypher(question)` — runs read-only **Text2Cypher** for global counts, rankings, and structural intersections.

Point any MCP client (Antigravity CLI, Claude Code, Cursor, Gemini CLI) at `localhost:8765/mcp`, ask a natural-language question, and the agent autonomously picks traversal or Cypher aggregation without needing a Neo4j driver on the client side.

---

Thanks again to the **GDG Bari** organizers, all the speakers, and everyone who stopped by to chat after the session. If you try the [repo](https://github.com/GaetanoPiazzolla/devfest2026) or adapt the PageRank / MCP setup to your own domain, let me know how it goes!
