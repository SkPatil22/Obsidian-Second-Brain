---
type: entity
entity_type: tool
title: "qmd"
status: stub
source_url: "https://github.com/tobi/qmd"
sources: ["[[Karpathy - LLM Wiki]]"]
created: 2026-06-24
updated: 2026-12-01
tags: [entity, tool, search]
---

# qmd

A local search engine for Markdown files — hybrid **BM25 + vector search with LLM re-ranking**, all on-device. By Tobi (tobi/qmd).

## Why it matters here
[[Andrej Karpathy]] (via [[Karpathy - LLM Wiki]]) names it as the obvious tool to add **once the wiki outgrows [[Index and Log|the index file]]** (~100+ sources). It exposes both a **CLI** (the LLM can shell out to it) and an **MCP server** (native tool use) — so it slots on top of [[Three-Layer Architecture]] alongside [[Obsidian]] (the browsing layer) without changing the substrate. The wiki it searches is built pass by pass from [[sources/_index|Sources]] — so qmd retrieves from synthesized knowledge, not raw documents. The [[meta/maintenance/_index|Maintenance archive]] is part of that wiki layer: at scale, qmd retrieves from the daily Lint reports just as it retrieves from any other wiki page. It's the scale-out retrieval layer of the [[LLM Wiki Pattern]] — specifically the Query step of [[Ingest Query Lint]] at scale.

Crucially, qmd sits *on top of* the [[Compounding Knowledge Artifact]], not instead of it — the synthesis stays; you just navigate it faster. This is what keeps qmd firmly on the wiki side of the [[Wiki vs RAG]] spectrum: nothing is re-derived from raw sources at query time. In the lineage of the [[Memex]] ([[Vannevar Bush]], 1945), qmd is the search piece of the modern realization: [[Obsidian]] for browsing the trails, Claude for maintaining them, qmd for retrieving them at scale.

## Status for this vault
**Not needed yet.** The index-first approach covers small/medium scale. Revisit when search latency or recall degrades. A simpler home-grown search script is also a valid first step. Tracked as Phase 4 in [[Second Brain Roadmap]]. See [[overview]] for the current vault state.

When Phase 4 begins, learning qmd's CLI, MCP server integration, and BM25+vector tuning parameters will be active skill-building — track that in [[learning/_index|Learning]]. qmd's capabilities (native MCP tool use, hybrid ranking, on-device search) also spark ideas about vault automation and integration beyond simple retrieval; file those in [[ideas/_index|Ideas]]. Once installed, qmd's setup guide, CLI usage notes, and MCP integration documentation belong in [[resources/_index|Resources]]. At Phase 4, qmd retrieves from all wiki layer pages — including ongoing life domain pages in [[areas/_index|Areas]], trip and destination notes in [[travel/_index|Travel]], recipe and technique pages in [[recipes/_index|Recipes]], and people notes in [[people/_index|People]] — giving full-text search coverage across all of Sachet's life domains, not just the PKM knowledge layer.

_← [[entities/_index|Entities]] · [[sources/_index|Sources]] — the wiki it retrieves from is built pass by pass from these · [[concepts/_index|Concepts]] — the synthesized knowledge it retrieves at scale · Phase 4 of the active vault project — see [[projects/_index|Projects]] · [[Second Brain Roadmap]] — the build-out that assigns qmd its Phase 4 role · [[Obsidian]] — the complementary browsing layer; together they form the browsing+retrieval pair of the [[LLM Wiki Pattern]] at scale · [[resources/_index|Resources]] — setup guide, CLI usage, and MCP integration documentation for qmd · [[areas/_index|Areas]] — the ongoing life domain pages qmd retrieves from at Phase 4 scale · [[travel/_index|Travel]] — trip and destination notes qmd retrieves from at Phase 4 · [[recipes/_index|Recipes]] — recipe and technique pages in the retrieval pool · [[people/_index|People]] — person notes qmd will search at Phase 4 · [[learning/_index|Learning]] — qmd CLI, MCP server integration, and BM25+vector tuning are Phase 4 skill-building · [[ideas/_index|Ideas]] — qmd capabilities spark vault automation and integration ideas · [[log]] — the raw chronological record of vault operations it will search at scale · [[meta/maintenance/_index|Maintenance archive]] — the daily Lint reports it will search at scale · [[overview]] — the current vault state it will retrieve from · [[hot]] — the most recent working context_

_Stub — candidate for the future retrieval layer (Stage 4 of the larger plan)._
