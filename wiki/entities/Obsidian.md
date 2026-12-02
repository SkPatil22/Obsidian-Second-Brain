---
type: entity
entity_type: product
title: "Obsidian"
status: stub
sources: ["[[Karpathy - LLM Wiki]]"]
created: 2026-06-24
updated: 2026-12-02
tags: [entity, tool]
---

# Obsidian

A local-first Markdown knowledge app. Files are plain `.md` on disk, so the vault stays yours (and is a git repo — free version history).

## Role in this vault
The **front-end** for this second brain — "the IDE" in [[Andrej Karpathy|Karpathy's]] analogy (see [[Karpathy - LLM Wiki]]). Sits at the top of the [[Three-Layer Architecture]] as the browsing layer; the [[LLM Wiki Pattern]] defines what the LLM writes into it. Claude writes the `wiki/`; you browse it in Obsidian — following `[[wikilinks]]`, reading updated pages, and using the **graph view** to see the shape of the [[Compounding Knowledge Artifact]] as it grows. This places Obsidian squarely on the wiki side of [[Wiki vs RAG]] — the synthesis is pre-compiled; you browse it rather than querying raw documents at query time.

## Useful features (per the source)
- **Graph view** — best way to see the shape of the wiki.
- **Web Clipper** — browser extension to convert articles to Markdown into `.raw/`, feeding the [[Ingest Query Lint|ingest]] loop.
- **Dataview** — queries over YAML frontmatter → dynamic tables; extends the [[Index and Log]] navigation layer at scale.
- **Marp** — Markdown slide decks generated from wiki content.

## In *this* setup
The canonical vault lives on the Raspberry Pi; see [[overview]] for the current vault state. Obsidian on Windows/phone will be a git-synced client (Phase 1.5 — sync, see [[Second Brain Roadmap]]). This Pi also has a desktop, so Obsidian can open the vault locally too.

When the wiki scales past ~100 sources, [[qmd]] adds hybrid BM25+vector search on top — Obsidian for browsing, qmd for retrieval. The two are complementary, not competing. Nightly Lint passes produce the [[meta/maintenance/_index|Maintenance archive]] — the structured daily reports that prove the wiki is staying healthy; Obsidian is where you read them.

Obsidian's graph view and wikilink trails are the modern realization of what the [[Memex]] called "associative trails" — the connective tissue between documents that [[Vannevar Bush|Bush]] argued was as valuable as the documents themselves.

Developing Obsidian proficiency — Dataview queries, graph view navigation, Templater workflows, Marp slide generation — is an active learnable skill; track that mastery in [[learning/_index|Learning]]. Discovering new features and automation opportunities — canvas, plugin workflows, Dataview report templates — also sparks vault improvement ideas; file those in [[ideas/_index|Ideas]]. Obsidian setup guides, plugin configurations, and workflow documentation belong in [[resources/_index|Resources]] alongside other tool reference material. Obsidian surfaces all life domains through its graph view and wikilink navigation — [[areas/_index|Areas]] (health, finance, career, home), [[recipes/_index|Recipes]], [[travel/_index|Travel]], [[projects/_index|Projects]], [[people/_index|People]], and the full knowledge layer.

_← [[entities/_index|Entities]] · [[sources/_index|Sources]] — introduced via [[Karpathy - LLM Wiki]] · [[concepts/_index|Concepts]] — the compiled knowledge it surfaces · [[projects/_index|Projects]] — front-end for the active vault project · [[Second Brain Roadmap]] — the staged build-out whose phases (1.5 sync, Phase 4 retrieval) directly configure how Obsidian is used · [[qmd]] — the complementary retrieval layer; together they form the browsing+retrieval pair of the [[LLM Wiki Pattern]] at scale · [[resources/_index|Resources]] — setup guides, plugin configurations, and workflow documentation · [[areas/_index|Areas]] — the life-domain content it surfaces · [[travel/_index|Travel]] — trip and destination pages it makes browsable · [[recipes/_index|Recipes]] — cooking content it surfaces · [[people/_index|People]] — relationships and people notes it surfaces · [[learning/_index|Learning]] — Obsidian proficiency (Dataview, graph view, Templater, Marp) is active skill-building · [[ideas/_index|Ideas]] — new Obsidian features and workflows spark vault improvement ideas · [[meta/conventions|Conventions]] — the schema governing the wiki it browses · [[meta/maintenance/_index|Maintenance archive]] — the nightly Lint reports you read here · [[log]] — the chronological operations record it makes readable · [[overview]] — the current vault state Obsidian surfaces · [[hot]] — the most recent working context_

_Stub._
