---
type: meta
title: "Log"
created: 2026-06-24
updated: 2026-12-01
tags: [meta, log]
---

# Log — Operations Record

Chronological record of every [[Ingest Query Lint|Ingest · Query · Lint]] operation against this vault — the [[LLM Wiki Pattern]] in practice. Newest first. The chronological half of the [[Index and Log]] navigation pattern — [[index]] is the catalog half. The vault these operations build is at [[overview]]. Operations follow the format and mandate in [[meta/conventions]].
Entries use a grep-able prefix: `grep "^## \[" log.md | tail -5` → recent ops. Full maintenance summaries (structured, one per day) in [[meta/maintenance/_index|Maintenance archive]]. The recent-context companion (what are we working on right now?) is [[hot]]. Ingested sources cataloged in [[sources/_index|Sources]] (the vault's first and foundational source is [[Karpathy - LLM Wiki]] by [[Andrej Karpathy]]); extracted concepts in [[concepts/_index|Concepts]] and entities in [[entities/_index|Entities]]; domain pages produced in those same ingest passes are cataloged in [[recipes/_index|Recipes]], [[travel/_index|Travel]], [[resources/_index|Resources]], [[areas/_index|Areas]], [[projects/_index|Projects]], [[people/_index|People]], [[ideas/_index|Ideas]], and [[learning/_index|Learning]]. The [[Second Brain Roadmap]] is the staged build-out these operations execute, phase by phase. The cumulative record here — every Lint pass, ingest, and query since vault creation — is the living proof that the [[Memex]] maintenance problem ([[Vannevar Bush]], 1945) is solved; the LLM runs these passes so the associative trails don't rot.

## [2026-12-02] librarian | Nightly maintenance pass

- **LINK (2 links, 1 file):** `wiki/entities/Obsidian.md` body+footer → [[people/_index|People]]: body enumerates life domains Obsidian surfaces (areas, recipes, travel, projects) but omitted people; [[qmd]] (the symmetric retrieval partner) already has people since pass #118; people is a first-class domain in overview/index at the same level as the others; added to body domain enumeration and footer strip. 2 links, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "119+ nightly passes" → "120+" (this is pass #120).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-12-01)" → "(as of 2026-12-02)"; body "129 days post-return" → "130 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 129 days" → "pending at 130 days". Bake still `untested` (130 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-12-02]]

## [2026-12-01] librarian | Nightly maintenance pass

- **LINK (3 links, 3 files):** Obsidian↔qmd browsing+retrieval tool-pair bidirectional + Memex→Karpathy entity lineage. (1) `wiki/entities/Obsidian.md` footer → [[qmd]]: body-to-footer gap — body explicitly calls qmd "complementary, not competing" and describes "Obsidian for browsing, qmd for retrieval"; footer had Second Brain Roadmap (which names Phase 4 retrieval) but not the specific tool that Phase 4 introduces; added "[[qmd]] — the complementary retrieval layer; together they form the browsing+retrieval pair of the [[LLM Wiki Pattern]] at scale" after SBR entry; 1 link, 1 file. (2) `wiki/entities/qmd.md` footer → [[Obsidian]]: bidirectional close — qmd body "alongside [[Obsidian]] (the browsing layer)"; same body-to-footer gap as #1; closes the tool-pair in both directions; 1 link, 1 file. (3) `wiki/entities/Memex.md` footer → [[Andrej Karpathy]]: Memex body opens with "[[Andrej Karpathy]] (via [[Karpathy - LLM Wiki]]) frames the [[LLM Wiki Pattern]] as the spiritual successor to the Memex"; footer had [[Vannevar Bush]] (conceived it) but not [[Andrej Karpathy]] (identified the LLM as the missing piece that realizes it); Bush → Karpathy is the core intellectual lineage of the Memex concept; added after [[Vannevar Bush]]: "[[Andrej Karpathy]] — frames the [[LLM Wiki Pattern]] as the Memex's modern realization"; 1 link, 1 file. Total: 3 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "118+ nightly passes" → "119+" (this is pass #119).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-30)" → "(as of 2026-12-01)"; body "128 days post-return" → "129 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 128 days" → "pending at 129 days". Bake still `untested` (129 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-12-01]]

## [2026-11-30] librarian | Nightly maintenance pass

- **LINK (3 links, 1 file):** `wiki/entities/qmd` body + footer → [[travel/_index|Travel]], [[recipes/_index|Recipes]], [[people/_index|People]]: qmd at Phase 4 retrieves from ALL wiki pages; body already said "ongoing life domain pages in [[areas/_index|Areas]]" but Obsidian (the symmetric tool entity) enumerates travel/recipes individually in body+footer; qmd body extended to: "including ongoing life domain pages in [[areas/_index|Areas]], trip and destination notes in [[travel/_index|Travel]], recipe and technique pages in [[recipes/_index|Recipes]], and people notes in [[people/_index|People]]"; footer extended to match; 3 links, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "117+ nightly passes" → "118+" (this is pass #118).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-29)" → "(as of 2026-11-30)"; body "127 days post-return" → "128 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 127 days" → "pending at 128 days". Bake still `untested` (128 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-30]]

## [2026-11-29] librarian | Nightly maintenance pass

- **LINK (1 link, 1 file):** `wiki/entities/_index` body → [[projects/_index|Projects]]: bidirectional close — `projects/_index` already links to entities ("Projects often involve specific entities…see [[entities/_index|Entities]]"); `sources/_index` and `concepts/_index` both carry a projects link; `entities/_index` was the last knowledge-layer catalog without the reverse direction; entities like [[qmd]] and [[Obsidian]] are explicitly Phase 4 and Phase 1.5 project components in [[Second Brain Roadmap]]; added after [[ideas/_index|Ideas]] sentence: "Entities with a clear project-worthy arc…connect to [[projects/_index|Projects]] when that work earns a finish line"; 1 link, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "116+ nightly passes" → "117+" (this is pass #117).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-28)" → "(as of 2026-11-29)"; body "126 days post-return" → "127 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 126 days" → "pending at 127 days". Bake still `untested` (127 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-29]]

## [2026-11-28] librarian | Nightly maintenance pass

- **LINK (1 link, 1 file):** `wiki/meta/maintenance/_index` footer → [[Second Brain Roadmap]]: body-to-footer gap — archive body has "These nightly passes are the active execution of the Lint phase in [[Second Brain Roadmap]]" since pass #80; every other page whose body references SBR carries it in the footer strip (all 6 concept pages, all 5 PKM entity pages, source page, all 8 domain catalog pages); the archive — the page most tightly coupled to SBR as the daily executor of its Lint phase — was the last nav page missing it in the footer; reverse direction (SBR → archive) already existed since pass #97; added after [[meta/conventions|Conventions]] in the footer nav strip; 1 link, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "115+ nightly passes" → "116+" (this is pass #116).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-27)" → "(as of 2026-11-28)"; body "125 days post-return" → "126 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 125 days" → "pending at 126 days". Bake still `untested` (126 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-28]]

## [2026-11-27] librarian | Nightly maintenance pass

- **LINK (1 link, 1 file):** `wiki/meta/maintenance/_index` intro → [[Karpathy - LLM Wiki]]: archive cited [[Andrej Karpathy]] personally ("coined by [[Andrej Karpathy]]") but not the essay; every other LWP-attribution page (conventions, log, overview, all 6 concept footers) cites both person and essay; the reverse direction (essay → archive) has existed since pass #97; the archive is the daily executor of the essay's Lint step — the most tightly coupled page — yet was the last to cite only the author. Added "([[Karpathy - LLM Wiki]])" after "coined by [[Andrej Karpathy]]"; 1 link, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "114+ nightly passes" → "115+" (this is pass #115).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-26)" → "(as of 2026-11-27)"; body "124 days post-return" → "125 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 124 days" → "pending at 125 days". Bake still `untested` (125 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-27]]

## [2026-11-26] librarian | Nightly maintenance pass

- **LINK (3 links, 1 file):** `projects/Second Brain Roadmap` footer body-to-footer closure. The SBR body (Phase 1 bullet) explicitly names [[sources/_index|Sources]] ("a [[sources/_index|source summary]]"), [[entities/_index|Entities]] ("produced [[entities/_index|4 entity pages]]"), and [[meta/conventions|Conventions]] ("schema written to [[meta/conventions]]") — none were in the footer nav strip. Sources and entities are the two knowledge-layer ingest-output catalogs alongside concepts/_index (which the footer already had); SBR drives the ingest loop that builds all three. Conventions is the Phase-1-established schema page; every PKM entity, concept page, and domain catalog already carries it in their footer; SBR — the project that sets up conventions — was the last major page without it. Added after the existing Concepts sentence: "; the raw source summaries and extracted people/tools/places each ingest pass produces are in [[sources/_index|Sources]] and [[entities/_index|Entities]]. The schema rules governing how all pages produced by these phases are written — established in Phase 1 — are in [[meta/conventions|Conventions]]." 3 links, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "113+ nightly passes" → "114+" (this is pass #114).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-25)" → "(as of 2026-11-26)"; body "123 days post-return" → "124 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 123 days" → "pending at 124 days". Bake still `untested` (124 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-26]]

## [2026-11-25] librarian | Nightly maintenance pass

- **LINK (9 links, 5 files):** Two clusters. (1–8) Domain content pages → [[log]] + [[sources/_index|Sources]] sweep: 4 recipe/resource content pages ([[Raspberry Chocolate Cake]], [[Baking - Berries and Moisture]], [[Thin Ribeye Recipes]], [[Running Shoes - Flat Feet]]) ended their See Also with [[overview]] + [[hot]] but were missing both [[log]] and [[sources/_index|Sources]]; every other tier (entity pages, concept pages, catalog _index pages, navigation files) already carries both; domain content pages were the last tier without them; each gains log + sources/_index entries; 8 links, 4 files. (9) [[Seattle Trip 2026-07]] footer → [[sources/_index|Sources]]: trip page had [[log]] in footer since pass #106 but sources/_index was absent; last domain content footer without it; closes the gap at all five content pages; 1 link, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "112+ nightly passes" → "113+" (this is pass #113).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-24)" → "(as of 2026-11-25)"; body "122 days post-return" → "123 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 122 days" → "pending at 123 days". Bake still `untested` (123 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-25]]

## [2026-11-24] librarian | Nightly maintenance pass

- **LINK (8 links, 7 files):** Three clusters. (1–2) `concepts/Index and Log` → [[Vannevar Bush]] + [[Memex]]: IaL was the last of the 6 PKM concept pages without the Bush/Memex intellectual-lineage connection; every other concept page (CKA, IQL, LWP, 3LA, WvRAG) names Bush and the Memex; Index and Log specifically solves the findability problem Bush identified in 1945 — his Memex vision required that associative trails remain navigable as the knowledge base grows; IaL is precisely that navigational substrate; added closing sentence "The Index and Log pattern solves the findability problem [[Vannevar Bush]] identified in his [[Memex]] vision (1945)..." before the See [[Karpathy - LLM Wiki]] attribution; 2 links, 1 file. (3) `meta/maintenance/_index` → [[Andrej Karpathy]]: the archive executes HIS Lint step and yet the archive intro never named him; added "coined by [[Andrej Karpathy]]" after [[LLM Wiki Pattern]] in the first paragraph; 1 link, 1 file. (4–8) 4 PKM entity footers (Karpathy, Obsidian, qmd, Memex) + Karpathy source footer → [[Second Brain Roadmap]]: body-to-footer gap — all 5 bodies explicitly name [[Second Brain Roadmap]] (Karpathy entity: "see [[Second Brain Roadmap]] for the build plan"; Obsidian: "Phase 1.5 — sync, see [[Second Brain Roadmap]]"; qmd: "Tracked as Phase 4 in [[Second Brain Roadmap]]"; Memex: "See [[Second Brain Roadmap]] for how this vault builds out that realization"; source: "See [[Second Brain Roadmap]] for how the implementation is staged"); [[Vannevar Bush]] entity ALREADY has SBR in footer (pass #94, Nov 01); these 5 were the remaining systematic gap; each footer gains "[[Second Brain Roadmap]] — [descriptor]" after [[projects/_index|Projects]]; 5 links, 5 files. Total: 8 links, 7 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "111+ nightly passes" → "112+" (this is pass #112).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-23)" → "(as of 2026-11-24)"; body "as of 2026-11-23 (121 days post-return)" → "as of 2026-11-24 (122 days post-return)". `travel/Seattle Trip 2026-07` callout header "(as of 2026-11-22)" → "(as of 2026-11-24)" — 2-day lag (pass #111 bumped body dates but left the callout header one day behind); body "as of 2026-11-23 (121 days post-return)" → "as of 2026-11-24 (122 days post-return)". `wiki/overview.md` "pending at 121 days" → "pending at 122 days". Bake still `untested` (122 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-24]]

## [2026-11-23] librarian | Nightly maintenance pass

- **LINK (10 links, 4 files):** Four clusters. (1) `meta/conventions.md` → [[log]]: intro names [[meta/maintenance/_index|Maintenance archive]] but not [[log]]; conventions govern the ingest operation whose step 5 says "append to [[log]]"; added "and the raw operational record in [[log]]" extending the archive sentence; 1 link, 1 file. (2) `entities/Obsidian` footer → [[travel/_index|Travel]] + [[recipes/_index|Recipes]]: body (line 32) explicitly names both ("Obsidian surfaces all life domains...[[recipes/_index|Recipes]], [[travel/_index|Travel]]"); both were absent from the footer nav strip; body-to-footer gap; 2 links, 1 file. (3) `projects/Second Brain Roadmap` footer → [[people/_index|People]] + [[areas/_index|Areas]]: body (Phase 3 section) has "Person-specific reminders...accrete in [[people/_index|People]]" and "Daily notes and life-domain content...accrete into [[areas/_index|Areas]]"; neither in footer sentence; body-to-footer gap; 2 links, 1 file. (4) `wiki/log.md` header domain-catalog list extended: pass #109 added [[recipes/_index|Recipes]] + [[travel/_index|Travel]] + [[resources/_index|Resources]] but left out [[areas/_index|Areas]], [[projects/_index|Projects]], [[people/_index|People]], [[ideas/_index|Ideas]], [[learning/_index|Learning]]; all 8 domain catalogs now named; 5 links, 1 file. Total: 10 links, 4 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "110+ nightly passes" → "111+" (this is pass #111).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout header "(as of 2026-11-22)" → "(as of 2026-11-23)"; body "as of 2026-11-20 (120 days post-return)" → "as of 2026-11-23 (121 days post-return)" — lag fix: pass #110 updated the callout header but the body still read 2026-11-20. `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 120 days" → "pending at 121 days". Bake still `untested` (121 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-23]]

## [2026-11-22] librarian | Nightly maintenance pass

- **LINK (10 links, 9 files):** Two clusters. (1–8) Domain-layer catalog → [[log]] symmetry closed: all 8 domain `_index` pages (`areas`, `ideas`, `people`, `learning`, `resources`, `projects`, `travel`, `recipes`) gain `[[log]]` sentence before `[[hot]]` in footer; pass #109 closed this for knowledge-layer catalogs (concepts/_index + entities/_index); sources/_index already had it; this pass closes the domain-layer half; each follows the pattern "The chronological record of operations that produced [X] pages here lives in [[log]]"; 8 links, 8 files. (9–10) `sources/Karpathy - LLM Wiki` body + footer → `[[areas/_index|Areas]]`: last PKM source/entity/concept cohort member without Areas; all 6 concept pages got it pass #106 (Nov 13); all 4 PKM entity pages got it pass #108 (Nov 20); source page was the remaining gap; 2 links, 1 file. Total: 10 links, 9 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "109+ nightly passes" → "110+" (this is pass #110).
- **FLAG — stale date bump + bake tracking + lag fix (3 files):** `recipes/Raspberry Chocolate Cake` callout "(as of 2026-11-21)" → "(as of 2026-11-22)"; "119 days post-return" → "120 days post-return". `travel/Seattle Trip 2026-07` callout header "(as of 2026-11-21)" → "(as of 2026-11-22)" AND body "as of 2026-11-20 (119 days)" → "as of 2026-11-22 (120 days)" — lag fix: pass #109 updated the header but not the body date; both corrected this pass. `wiki/overview.md` "pending at 119 days" → "pending at 120 days". Bake still `untested` (120 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-22]]

## [2026-11-21] librarian | Nightly maintenance pass

- **LINK (5 links, 3 files):** Knowledge-layer catalog → log symmetry gap closed. (1) `concepts/_index` → [[log]]: sources/_index has "The chronological record of when each source was ingested lives in [[log]]"; concepts/_index was the only knowledge-layer catalog without this link; added "The chronological record of when each concept page was produced — the ingest operations that created them — lives in [[log]]." before [[hot]]; 1 link, 1 file. (2) `entities/_index` → [[log]]: same gap; added matching sentence; 1 link, 1 file. (3) `log.md` header → [[recipes/_index|Recipes]] + [[travel/_index|Travel]] + [[resources/_index|Resources]]: header named the three knowledge-layer catalogs (sources, concepts, entities) produced by ingest but not the domain-layer catalogs produced in those same passes; extended the existing "Ingested sources..." sentence to add domain catalog references; 3 links, 1 file. Total: 5 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "108+ nightly passes" → "109+" (this is pass #109).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout "(as of 2026-11-20)" → "(as of 2026-11-21)"; "118 days post-return" → "119 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 118 days" → "pending at 119 days". Bake still `untested` (119 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-21]]

## [2026-11-20] librarian | Nightly maintenance pass

- **LINK (11 links, 5 files):** Two clusters. (1–8) 4 PKM entity pages → [[areas/_index|Areas]] body+footer: `Andrej Karpathy`, `Vannevar Bush`, `qmd`, `Memex` each gain a body sentence connecting their scope to the ongoing life domains catalog + a footer entry; this is the entity-layer counterpart of pass #106's concept-layer Areas sweep; Obsidian entity already had Areas (pass #103); place entities had it since earlier passes; these 4 PKM entities were the last cluster without it; 8 links, 4 files. (9–11) `sources/Karpathy - LLM Wiki` footer → [[projects/_index|Projects]] + [[meta/conventions|Conventions]] + [[meta/maintenance/_index|Maintenance archive]]: all three are in the source body ("The project this source directly spawned...is tracked in Projects"; "Every convention in meta/conventions traces back here"; "The vault's running implementation of his Lint step is archived in Maintenance archive") but none appeared in the footer strip; added all three between ideas/_index and log; 3 links, 1 file. Total: 11 links, 5 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "107+ nightly passes" → "108+" (this is pass #108).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout "(as of 2026-11-19)" → "(as of 2026-11-20)"; "117 days post-return" → "118 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 117 days" → "pending at 118 days". Bake still `untested` (118 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-20]]

## [2026-11-19] librarian | Nightly maintenance pass

- **LINK (4 links, 3 files):** Three closure clusters. (1) `entities/Memex` footer → `[[sources/_index|Sources]]`: body has "The source that introduced the Memex to this vault is archived in [[sources/_index|Sources]]"; footer had entities, Bush, concepts, projects, resources, learning, ideas, log, archive, overview, hot — but not sources/_index; Karpathy, Obsidian, qmd, and Vannevar Bush entity footers all carry sources/_index; Memex was the last PKM entity footer without it; added "[[sources/_index|Sources]] — the foundational essay that introduced the Memex to this vault is archived there" after [[Vannevar Bush]] in the footer strip; 1 link, 1 file. (2) `entities/Vannevar Bush` → `[[meta/conventions|Conventions]]`: conventions.md → Vannevar Bush was added in pass #96 (Nov 03) alongside conventions → Memex; Bush → conventions was the missing direction; Karpathy entity has conventions in footer (the two PKM-lineage human entities should be symmetric); Bush is the intellectual ancestor of this vault's design; conventions governs the vault his vision built; added new bullet to Bush's "direct realization" list — "**[[meta/conventions|Conventions]]** → the schema rules governing how every note in this vault follows the design principles his vision articulated" — and footer entry "[[meta/conventions|Conventions]] — the schema rules governing the vault his vision built"; 2 links, 1 file. (3) `wiki/meta/maintenance/_index` → `[[LLM Wiki Pattern]]`: archive intro already links IQL (the Lint operation), SBR, Memex, and Vannevar Bush; LWP is the umbrella concept these all serve; the archive is the daily execution proof that the LWP's Lint step runs; added "— the third step of the [[LLM Wiki Pattern]]" inline after "Each pass implements the [[Ingest Query Lint|Lint]] operation"; 1 link, 1 file. Total: 4 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "106+ nightly passes" → "107+" (this is pass #107).
- **FLAG — stale date bump + bake tracking (3 files):** `recipes/Raspberry Chocolate Cake` callout "(as of 2026-11-13)" → "(as of 2026-11-19)"; "111 days post-return" → "117 days post-return". `travel/Seattle Trip 2026-07` same two-field correction. `wiki/overview.md` "pending at 111 days" → "pending at 117 days". Bake still `untested` (117 days since Jul 25 return).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-19]]

## [2026-11-13] librarian | Nightly maintenance pass

- **LINK (6 links, 6 files):** Systematic concept-pages → [[areas/_index|Areas]] close. All 6 PKM concept pages (`Compounding Knowledge Artifact`, `Index and Log`, `Ingest Query Lint`, `LLM Wiki Pattern`, `Three-Layer Architecture`, `Wiki vs RAG`) had `[[learning/_index|Learning]]`, `[[ideas/_index|Ideas]]`, and `[[resources/_index|Resources]]` downstream pointers in their body prose (from passes #101–#103) but were missing `[[areas/_index|Areas]]`. The PKM concepts exist to organize all of Sachet's ongoing life domains; `areas/_index` already links to `concepts/_index` ("Concepts extracted from sources often inform how you think about life domains"); the reverse direction from each individual concept page was the remaining systematic gap. Each page received a natural sentence connecting the concept's scope to the life-domain catalog — e.g. CKA: "The artifact ultimately encompasses all of Sachet's ongoing life domains — health, finance, career, home; as area-specific sources are ingested their synthesis accretes into [[areas/_index|Areas]]." Total: 6 links, 6 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "105+ nightly passes" → "106+" (today is pass #106).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-11-12)" → "(as of 2026-11-13)"; "110 days post-return" → "111 days post-return". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 110 days" → "pending at 111 days". Bake still `untested`.
- **FLAG — stale frontmatter dates corrected (2 files):** `wiki/meta/conventions.md` `updated: 2026-10-27` → `2026-11-13` (last content edit was 2026-11-03; not updated at that time). `wiki/index.md` `updated: 2026-11-04` → `2026-11-13` (last content edit was 2026-11-10 by pass #103; not updated at that time).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-13]]

## [2026-11-12] librarian | Nightly maintenance pass

- **LINK (14 links, 6 files):** Systematic entity + source footer closure — the same body-to-footer gap pattern that passes 95–111 addressed for other pointer types. All 5 PKM entity pages and the foundational source page have [[learning/_index|Learning]] and [[ideas/_index|Ideas]] in their BODY prose but their footer nav strips never reflected this. Closed in one sweep. (1) `entities/Andrej Karpathy` footer → [[learning/_index|Learning]] + [[ideas/_index|Ideas]]: body has "studying his methodology...is active skill-building; track that mastery in Learning. His writing...sparks half-formed ideas...file those in Ideas."; footer had entities/sources/concepts/projects/resources/conventions/archive/log/overview/hot but not learning or ideas; 2 links, 1 file. (2) `entities/Vannevar Bush` body + footer → [[learning/_index|Learning]] + [[ideas/_index|Ideas]]: Bush was the only entity page with NEITHER in body nor footer — unlike all other PKM entities whose bodies already carried both; added body paragraph "Understanding Bush's original design goals...deepens understanding of why the [[LLM Wiki Pattern]] works; track that background in Learning. His vision...continues to spark ideas...file those in Ideas." + footer entries; 4 links, 1 file. (3) `entities/Obsidian` footer → [[learning/_index|Learning]] + [[ideas/_index|Ideas]]: body has "Developing Obsidian proficiency...is an active learnable skill; track that mastery in Learning. Discovering new features...sparks vault improvement ideas; file those in Ideas."; footer had resources/areas but not learning/ideas; 2 links, 1 file. (4) `entities/qmd` footer → [[learning/_index|Learning]] + [[ideas/_index|Ideas]]: body has "learning qmd's CLI...will be active skill-building — track that in Learning. qmd's capabilities...spark ideas...file those in Ideas."; footer had resources but not learning/ideas; 2 links, 1 file. (5) `entities/Memex` footer → [[learning/_index|Learning]] + [[ideas/_index|Ideas]]: body (line 21) has "Understanding Bush's original design goals...track that background in Learning. The Memex concept...continues to spark ideas...file those in Ideas."; footer had resources but not learning/ideas; 2 links, 1 file. (6) `sources/Karpathy - LLM Wiki` footer → [[learning/_index|Learning]] + [[ideas/_index|Ideas]]: body has "Active skill-building around the LLM Wiki methodology...belongs in Learning. Ideas and half-formed improvements...belong in Ideas."; footer had sources/concepts/entities/resources/log/overview/hot but not learning/ideas; 2 links, 1 file. Total: 14 links, 6 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "104+ nightly passes" → "105+" (today is pass #105).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-11-11)" → "(as of 2026-11-12)"; "109 days post-return" → "110 days post-return". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 109 days" → "pending at 110 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-12]]

## [2026-11-11] librarian | Nightly maintenance pass

- **LINK (5 links, 3 files):** Three clusters. (1) `wiki/log.md` header → [[Memex]] + [[Vannevar Bush]]: the log is the cumulative proof that Bush's 1945 open question ("who does the maintenance?") is answered; the maintenance _index has carried this framing since Sept 12 and Nov 1; the log header had [[LLM Wiki Pattern]] but no Bush/Memex lineage; added closing sentence to the header paragraph; 2 links; 1 file. (2) `wiki/concepts/_index.md` → [[Andrej Karpathy]]: "produced by the [[Karpathy - LLM Wiki]] source ingest" extended with "authored by [[Andrej Karpathy]]" — consistent with sources/_index (Oct 30) and index.md (Nov 4); concepts catalog was the last catalog page without author attribution; 1 link; 1 file. (3) `wiki/learning/_index.md` → [[LLM Wiki Pattern]] + [[Ingest Query Lint]]: the learning page pointed to [[concepts/_index|Concepts]] as a whole but never named the specific pattern and loop that IS the core skill being developed; added sentence "The core skill domain this vault's daily use develops — applying the [[LLM Wiki Pattern]], running the [[Ingest Query Lint|ingest loop]], and co-evolving the schema — is a primary candidate for pages here as the vault matures."; 2 links; 1 file. Total: 5 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "103+ nightly passes" → "104+" (today is pass #104).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-11-10)" → "(as of 2026-11-11)"; "108 days post-return" → "109 days post-return". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 108 days" → "pending at 109 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-11]]

## [2026-11-10] librarian | Nightly maintenance pass

- **LINK (8 links, 7 files):** Two clusters. (1–6) Domain content pages → [[overview]]: all 4 recipe/resource content pages (`Raspberry Chocolate Cake`, `Thin Ribeye Recipes`, `Baking - Berries and Moisture`, `Running Shoes - Flat Feet`) had [[hot]] as the final See also entry but no [[overview]] anywhere; pass #102 closed this gap for entity and concept footers; pass #103 closes it for domain content pages; each received `[[overview]] — the vault this recipe/technique/guide belongs to` immediately before [[hot]] in See also; 4 links, 4 files. `travel/Seattle Trip 2026-07` footer → [[overview]]: footer had [[travel/_index]], [[entities/_index]], [[log]], [[hot]] but not [[overview]]; added before [[hot]]; 1 link, 1 file. `projects/Second Brain Roadmap` footer → [[overview]]: body already had "see [[overview]] for the current state of the vault" but footer prose never received it; added "The vault these phases build toward is [[overview]]." before [[hot]]; 1 link, 1 file. (7–8) `wiki/index.md` "Recently ingested" last entry → [[concepts/_index|6 concepts]] + [[entities/_index|4 entities]]: the entry "→ 6 concepts, 4 entities" was plain text with no wikilinks; both counts now link to their respective catalogs; 2 links, 1 file. Total: 8 links, 7 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "102+ nightly passes" → "103+" (today is pass #103).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-11-09)" → "(as of 2026-11-10)"; "107 days post-return" → "108 days post-return". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 107 days" → "pending at 108 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-10]]

## [2026-11-09] librarian | Nightly maintenance pass

- **LINK (13 links, 11 files):** Three clusters. (1–6) All 6 concept page footers → `[[overview]]`: systematic body-to-footer gap — every concept page body names [[overview]] ("the operating model of [[overview|this entire vault]]", "[[overview|this vault]] is that artifact", etc.) but none of the footer strips carried it; the standard concept footer ended at `[[projects/_index|Projects]]` and `[[hot]]`; all 11 catalog _indexes, the place entity trio, and Vannevar Bush entity already carried overview in their footers; the PKM concept cluster was the last footer-strip absence; 6 links, 6 files. (7–10) 4 PKM entity footers → `[[overview]]`: same body-to-footer gap — Karpathy, Obsidian, qmd, Memex bodies all reference overview; Vannevar Bush entity footer had it (added Nov 03); place entities had it (added Nov 06); the 4 PKM entity footers were the last entity cluster without it; 4 links, 4 files. (11–12) qmd + Memex entity footers → `[[meta/maintenance/_index|Maintenance archive]]`: qmd body had it since Nov 05 pass; Memex body has it in the Relevance section; Karpathy, Obsidian, Vannevar Bush entity footers all carry the archive link; qmd and Memex were the last two PKM entity footers without it; 2 links, 2 files (combined with the overview link edits in the same 2 files). (13) `sources/Karpathy - LLM Wiki` footer → `[[overview]]`: source body says "see [[overview]] for the current state of the vault"; footer had sources+concepts+entities+resources+log+hot but not overview; closes the last navigation-layer page footer without it; 1 link, 1 file. Total: 13 links, 11 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "101+ nightly passes" → "102+" (today is pass #102).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-11-08)" → "(as of 2026-11-09)"; "106 days post-return" → "107 days post-return". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 106 days" → "pending at 107 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-09]]

## [2026-11-08] librarian | Nightly maintenance pass

- **LINK (8 links, 8 files):** Two clusters. (1–2) Entity footer → resources gap: `entities/Obsidian` and `entities/qmd` footers each gained `[[resources/_index|Resources]]` — both bodies already reference resources for setup guides and documentation (Oct 03 pass added body sentences; Nov 03 pass closed Karpathy entity footer; Memex and Bush footers already carried it; Obsidian and qmd were the last two PKM tool entity footers without it); 2 links, 2 files. (3–8) All 6 concept pages → `[[resources/_index|Resources]]`: systematic gap — the standard downstream pointer sequence in concept page bodies ended at `[[learning/_index|Learning]]` and `[[ideas/_index|Ideas]]` with no resources pointer; every concept page references tools (Obsidian, qmd, the Claude CLI) whose setup guides belong in resources; resources_index already links back to concepts_index ("Resource pages can also apply and explain concepts from the knowledge layer") but concept pages → resources was open; closed all 6 individually with tool-specific sentences; 6 links, 6 files. Total: 8 links, 8 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "100+ nightly passes" → "101+" (today is pass #101).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-11-07)" → "(as of 2026-11-08)"; "105 days post-return" → "106 days post-return". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 105 days" → "pending at 106 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-08]]

## [2026-11-07] librarian | Nightly maintenance pass

- **LINK (3 links, 3 files):** Body-to-footer closure gaps — same pattern as Oct 28, Oct 29, and Nov 2 passes. (1) `entities/Andrej Karpathy` footer → `[[meta/maintenance/_index|Maintenance archive]]`: Obsidian and Vannevar Bush entity footers both carry the archive link; Karpathy's body has it ("the daily Lint record" in "In this vault") but the footer strip never mirrored it; Karpathy is the author of the pattern these passes implement — his footer was the last PKM-entity footer without it; 1 link; 1 file. (2) `sources/Karpathy - LLM Wiki` footer → `[[log]]`: Oct 15 pass added [[log]] to the source body; Oct 29 pass added [[hot]] to the source footer ("all source/concept/entity page footers now uniformly carry hot") but [[log]] was not in scope; source footer had sources+concepts+entities+resources+hot but not log; every concept and entity page footer carries log; foundational source footer was the last absence; 1 link; 1 file. (3) `entities/qmd` footer → `[[sources/_index|Sources]]`: qmd retrieves from the wiki built from sources ("The wiki it searches is built pass by pass from [[sources/_index|Sources]]"); Karpathy entity and Obsidian entity footers both include sources/_index; qmd footer had entities+concepts+projects+log+hot but not sources; closes the last PKM entity footer ↔ sources asymmetry; 1 link; 1 file. Total: 3 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` — "99+ nightly passes" → "100+" (today is pass #100).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout header "(as of 2026-11-04)" → "(as of 2026-11-07)"; body "as of 2026-11-06 (104 days post-return)" → "as of 2026-11-07 (105 days post-return)". `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 104 days" → "pending at 105 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-07]]

## [2026-11-06] librarian | Nightly maintenance pass

- **LINK (10 links, 5 files):** Two clusters. (1–6) Place entity trio → [[overview]] + [[log]]: `entities/Mount Rainier National Park`, `entities/Olympic National Park`, `entities/Pike Place Market` each gained two navigation pointers in their See also sections — [[overview]] (current vault state) and [[log]] (operations record). All five PKM entity pages (Karpathy, Bush, Obsidian, qmd, Memex) already carried both; the three place entities were the last navigation gap; 6 links, 3 files. (7) `travel/Seattle Trip 2026-07` footer → [[log]]: trip footer had [[travel/_index]], [[entities/_index]], and [[hot]] but not [[log]]; the `/brain` research pass that produced this page is recorded in the log; added "[[log]] — the operations record" to the footer nav strip; 1 link, 1 file. (8–10) `wiki/overview.md` → [[Mount Rainier National Park]] + [[Olympic National Park]] + [[Pike Place Market]]: overview status section named [[Seattle Trip 2026-07]] but not the three destination entity pages individually; added "(destinations: [[Mount Rainier National Park|Rainier]], [[Olympic National Park|Olympic]], [[Pike Place Market|Pike Place]])" after the trip link; 3 links, 1 file. Total: 10 links, 5 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "98+ nightly passes" → "99+" (today is pass #99).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` + `Seattle Trip 2026-07` + `overview.md`: "(as of 2026-11-05)" → "(as of 2026-11-06)"; "103 days post-return" → "104 days post-return". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; place entity cluster is now navigation-symmetric with PKM entity cluster. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-06]]

## [2026-11-05] librarian | Nightly maintenance pass

- **LINK (6 links, 3 files):** Three clusters. (1–3) `entities/Memex` body → `[[Vannevar Bush]]` ×3: three bare-word "Bush" references in the Relevance section — "Bush's vision was closer to…", "The part Bush couldn't solve: who does the maintenance", "Understanding Bush's original design goals" — all in contexts well past the opening `[[Vannevar Bush]]'s 1945 vision…` line; same bare-word pattern as the Obsidian instance fixed 2026-11-04; the Nov 4 pass called that the "last" unlinked Bush reference but missed these three; now fully closed; 3 links; 1 file. (4–5) `entities/Obsidian` body+footer → `[[meta/maintenance/_index|Maintenance archive]]`: Obsidian is the browsing layer for all wiki content including nightly Lint reports; the entity described graph view and browsing at length but never pointed to the archive; added body sentence in "In *this* setup" + footer nav strip entry; 2 links; 1 file. (6) `entities/qmd` body → `[[meta/maintenance/_index|Maintenance archive]]`: at scale qmd retrieves from all wiki-layer Markdown including maintenance reports; the entity described retrieving from synthesized knowledge without noting the archive is part of that wiki layer; added body sentence in "Why it matters here"; 1 link; 1 file. Total: 6 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "97+ nightly passes" → "98+" (today is pass #98).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` + `Seattle Trip 2026-07` + `overview.md`: "(as of 2026-11-04)" → "(as of 2026-11-05)"; "102 days post-return" → "103 days post-return". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-05]]

## [2026-11-04] librarian | Nightly maintenance pass

- **LINK (2 links, 2 files):** Two residual plain-text reference gaps. (1) `entities/Obsidian` body → `[[Vannevar Bush]]`: the sentence "the connective tissue between documents that Bush argued was as valuable as the documents themselves" named Bush in plain text; the Oct 31 sweep linked Bush in 10 files but this instance used the bare word "Bush" (not "Vannevar Bush") and was missed; [[Memex]] in the same sentence was already linked; fixed to `[[Vannevar Bush|Bush]]`; last unlinked Bush reference in the vault; 1 link; 1 file. (2) `wiki/index.md` "Recently ingested" → `[[Andrej Karpathy]]`: the master index listed `[[Karpathy - LLM Wiki]]` without naming the author; `sources/_index` was updated 2026-10-30 to add "by [[Andrej Karpathy]]"; the master index was not updated at that time; added "by [[Andrej Karpathy]]" for consistency; 1 link; 1 file. Total: 2 links, 2 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "96+ nightly passes" → "97+" (today is pass #97).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` + `Seattle Trip 2026-07` + `overview.md`: "(as of 2026-11-03)" → "(as of 2026-11-04)"; "101 days post-return" → "102 days post-return". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-04]]

## [2026-11-03] librarian | Nightly maintenance pass

- **LINK (6 links, 3 files):** Three clusters. (1–2) `entities/Andrej Karpathy` footer → `[[projects/_index|Projects]]` + `[[resources/_index|Resources]]`: Karpathy was the last PKM entity footer without either — all others (Obsidian, qmd, Memex, Vannevar Bush) carry both; body already had projects; new body sentence closes resources direction: "Setup guides and documentation for the tools his essay recommends belong in [[resources/_index|Resources]]"; 2 links; 1 file. (3–4) `meta/conventions` intro → `[[Memex]]` + `[[Vannevar Bush]]`: conventions is the foundational schema page — it linked Karpathy and the [[LLM Wiki Pattern]] extensively but never named the intellectual ancestor; added "the modern realization of the [[Memex]] ([[Vannevar Bush]], 1945)" to the intro sentence; last PKM-layer page without the Bush/Memex lineage; 2 links; 1 file. (5–6) `entities/Vannevar Bush` body+footer → `[[overview]]`: Bush entity listed all vault artifacts (archive, SBR, log, Memex, IQL, etc.) but never linked the vault overview; all other PKM entities (Karpathy, Obsidian, Memex) link overview; added as new body bullet "**[[overview]]** → the current state of the vault his vision inspired" and footer nav pointer; 2 links; 1 file. Total: 6 links, 3 files.
- **FLAG — stale count corrected (1 file):** `entities/_index` footer still read "four of the **seven** current entity pages" — should be eight; Vannevar Bush entity was added 2026-10-31 making count 8; `sources/Karpathy - LLM Wiki` was corrected 2026-11-02; the entities catalog footer was the last remaining "seven"; corrected to "eight".
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "95+ nightly passes" → "96+" (today is pass #96).
- **FLAG — stale date bump + bake tracking (3 files):** `Raspberry Chocolate Cake` + `Seattle Trip 2026-07` + `overview.md`: "(as of 2026-11-02)" → "(as of 2026-11-03)"; "100 days post-return" → "101 days post-return". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-03]]

## [2026-11-02] librarian | Nightly maintenance pass

- **LINK (5 links, 4 files):** Two clusters. (1) PKM entity footer log symmetry — `entities/Andrej Karpathy` footer → `[[log]]`: body has log since the Oct 17 pass; all other PKM entity footers (Obsidian, qmd, Memex) carry log; Karpathy's footer was the last gap; follows the body/footer asymmetry pattern established by the Oct 28 hot-footer sweep; 1 link; 1 file. (2) Vannevar Bush entity — archive + log closure: `entities/Vannevar Bush` body → `[[meta/maintenance/_index|Maintenance archive]]` (new bullet in "direct realization" list: "the daily proof his open question — *who does the maintenance?* — is answered; the LLM runs these passes so the trails don't rot") + footer → `[[meta/maintenance/_index|Maintenance archive]]` + `[[log]]`; the Memex entity (Bush's artifact) already linked both — Bush himself didn't; 3 links; 1 file. (3) `meta/maintenance/_index` → `[[Vannevar Bush]]`: archive intro credited Memex for the maintenance-problem framing but never named its author; added "posed by [[Vannevar Bush]] in 1945" inline; closes the archive ↔ Bush bidirectional; 1 link; 1 file. Total: 5 links, 4 files.
- **FLAG — missed correction re-applied (1 file):** `sources/Karpathy - LLM Wiki` footer still read "4 of the **7** current entity pages" — the 2026-11-01 pass logged this 7→8 correction but the file was never actually changed; corrected today.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "94+ nightly passes" → "95+" (today is pass #95).
- **FLAG — stale date bump + bake milestone (3 files):** `Raspberry Chocolate Cake` + `Seattle Trip 2026-07` + `overview.md`: 99 days → **100 days** post-return (2026-07-25 → 2026-11-02). Bake still `untested` at the 100-day mark.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-02]]

## [2026-11-01] librarian | Nightly maintenance pass

- **LINK (5 links, 3 files):** Three clusters. (1–2) `concepts/Ingest Query Lint` → `[[Vannevar Bush]]` + `[[Memex]]`: IQL was the only concept page not connecting to Bush's maintenance-problem framing, despite Lint being specifically the operation that solves it; added sentence to Lint section body: "The Lint step is the LLM's answer to the maintenance problem [[Vannevar Bush]] identified in 1945 — his [[Memex]] vision required continuous curation to keep associative trails alive, a task he saw no scalable solution for. The LLM running Lint daily is that solution." Closes last open concept-page → Bush/Memex direction; 2 links; 1 file. (3) `projects/Second Brain Roadmap` → `[[Vannevar Bush]]`: SBR already linked [[Memex]]; the `([[Vannevar Bush]], 1945)` suffix pattern exists in 10+ pages across the vault; SBR's bare [[Memex]] reference was the last instance missing it; 1 link; 1 file. (4–5) `entities/Vannevar Bush` → `[[Second Brain Roadmap]]` + `[[projects/_index|Projects]]`: Bush entity was created yesterday with full concept/entity/source links but without SBR (the project executing his vision) or the projects catalog; added SBR as a new body bullet in "Relevance to this vault" and added both to the footer nav strip; 2 links; 1 file. Total: 5 links, 3 files.
- **FLAG — stale count corrected (2 files):** `concepts/Index and Log` "93+ nightly passes" → "94+" (today is pass #94). `sources/Karpathy - LLM Wiki` "4 of the 7 entity pages" → "4 of the 8 entity pages" (Vannevar Bush entity was added yesterday; entity count is now 8).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout "(as of 2026-10-31)" → "(as of 2026-11-01)"; "98 days post-return" → "99 days post-return". `Seattle Trip 2026-07` same. `overview.md` "pending at 98 days" → "pending at 99 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-11-01]]

## [2026-10-31] librarian | Nightly maintenance pass

- **LINK (10 links, 10 files):** Vannevar Bush entity created and linked across the vault. Bush is named as "Vannevar Bush, 1945" in 7 concept/entity/source pages plus overview, but had no entity page — not even in `entities/Memex.md`, the page for the artifact he conceived. Created `entities/Vannevar Bush.md` (author of "As We May Think", 1945; the [[Memex]] is his; the [[LLM Wiki Pattern]]'s open-maintenance-problem framing traces to him). Added `[[Vannevar Bush]]` inline to: `entities/Memex` (body + footer), `entities/Andrej Karpathy` (Facts), `concepts/LLM Wiki Pattern`, `concepts/Three-Layer Architecture`, `concepts/Compounding Knowledge Artifact`, `concepts/Wiki vs RAG`, `sources/Karpathy - LLM Wiki`, `entities/qmd`, `overview`, `entities/_index` (listing). Entities count: 7→8. Total: 10 new links, 10 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "92+ nightly passes" → "93+" (today is pass #93).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout: "(as of 2026-10-30)" → "(as of 2026-10-31)"; "97 days post-return" → "98 days post-return". `Seattle Trip 2026-07` same correction. `overview.md` entity count 7→8 + "pending at 97 days" → "pending at 98 days".
- **ORPHANS:** none; all pages maintain ≥1 inbound content link (Vannevar Bush linked from entities/_index + 9 content pages at birth).
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-31]]

## [2026-10-30] librarian | Nightly maintenance pass

- **LINK (1 link, 1 file):** Sources catalog author attribution gap. `sources/_index` listing gains `by [[Andrej Karpathy]]`. Every other reference to the vault's foundational source names the author (log.md, concepts/_index, entities/_index footers); the sources catalog listing was the one remaining context without explicit author attribution. Total: 1 link, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "91+ nightly passes" → "92+" (today is pass #92).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout: "(as of 2026-10-29)" → "(as of 2026-10-30)"; "96 days post-return" → "97 days post-return". `Seattle Trip 2026-07` same correction. `overview.md` "pending at 96 days" → "pending at 97 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-30]]

## [2026-10-29] librarian | Nightly maintenance pass

- **LINK (1 link, 1 file):** Source page footer-strip hot closure. `sources/Karpathy - LLM Wiki` footer strip gains `[[hot]]`. Rationale: Oct 17 pass added [[hot]] to the *body* of the source page; footer was never updated. Same pattern as IaL concept (Oct 28) and Karpathy entity (Oct 28) where body had hot but footer strip didn't. All concept page footers (Oct 27-28), all entity page footers (Oct 27-28), and now all source page footers carry [[hot]] uniformly. Total: 1 link, 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "90+ nightly passes" → "91+" (today is pass #91).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout: "(as of 2026-10-28)" → "(as of 2026-10-29)"; "95 days post-return" → "96 days post-return". `Seattle Trip 2026-07` same correction. `overview.md` "pending at 95 days" → "pending at 96 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-29]]

## [2026-10-28] librarian | Nightly maintenance pass

- **LINK (2 links, 2 files):** Two footer-strip symmetry closures. (1) `concepts/Index and Log` footer → [[hot]]: the Oct 17 pass added [[hot]] to the IaL body text ("The third navigation companion alongside these two files is [[hot]]"); the footer nav strip was never updated to match; the Oct 27 pass added [[hot]] to the footer strips of the other 5 concept pages and declared "all 6 concept pages now carry [[hot]]" — true at body level, but the footer strip was the last gap; IaL footer strip now matches the other 5 concept pages uniformly; 1 link; 1 file. (2) `entities/Andrej Karpathy` footer → [[hot]]: the Oct 18 pass added [[hot]] to the Karpathy entity body text; the footer strip was not updated; the Oct 26 pass added it to Obsidian/qmd/Memex footer strips; the Oct 27 pass added it to all 3 place entity footer strips and declared "all 7 entity pages now carry [[hot]]" — again true at body level but the Karpathy footer strip was the last gap; now all 7 entity page footer strips uniformly carry [[hot]]; 1 link; 1 file. Total: 2 links, 2 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "89+ nightly passes" → "90+" (today is pass #90).
- **FLAG — stale date bump + callout header sync + bake warning (3 files):** `Raspberry Chocolate Cake` callout header "(as of 2026-10-26)" → "(as of 2026-10-28)"; body "2026-10-27 (94 days post-return)" → "2026-10-28 (95 days post-return)" (header had lagged one day behind body since Oct 27 pass). `Seattle Trip 2026-07` same two-field correction. `overview.md` "pending at 94 days" → "pending at 95 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-28]]

## [2026-10-27] librarian | Nightly maintenance pass

- **LINK (14 links, 14 files):** Four clusters. (1–5) 5 remaining concept pages → [[hot]]: `concepts/LLM Wiki Pattern`, `concepts/Compounding Knowledge Artifact`, `concepts/Ingest Query Lint`, `concepts/Three-Layer Architecture`, `concepts/Wiki vs RAG` each gain `[[hot]]` in footer strip — IaL concept got it Oct 17; PKM entities got it Oct 18 + Oct 26; all 11 catalog _indexes got it Oct 25; these 5 concept pages were the last PKM-cluster tier without the navigation companion; all 6 concept pages now carry [[hot]]; 5 links, 5 files. (6–8) 3 place entities → [[hot]]: `entities/Mount Rainier NP`, `entities/Olympic NP`, `entities/Pike Place Market` each gain [[hot]] in footer stub — PKM entities got it Oct 26; place entities were the other half of the entities catalog left behind; all 7 entity pages now carry [[hot]]; 3 links, 3 files. (9–13) 5 domain content pages → [[hot]]: `travel/Seattle Trip`, `recipes/Raspberry Cake`, `recipes/Thin Ribeye`, `recipes/Baking`, `resources/Running Shoes` each gain [[hot]] in See Also / nav section — catalogs and entity pages all had it; domain content pages were the last tier; full vault coverage now achieved; 5 links, 5 files. (14) `meta/conventions` → [[hot]]: conventions is the core schema artifact; every other navigation-layer file already had [[hot]]; added to intro paragraph closing sentence after Maintenance archive reference; 1 link, 1 file. Total: 14 links, 14 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "88+ nightly passes" → "89+" (today is pass #89).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-26 (93 days post-return)" → "as of 2026-10-27 (94 days post-return)". `Seattle Trip 2026-07` same. `overview.md` "pending at 93 days" → "pending at 94 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-27]]

## [2026-10-26] librarian | Nightly maintenance pass

- **LINK (6 links, 6 files):** Two clusters. (1–3) PKM entity trio → [[hot]]: `entities/Obsidian`, `entities/qmd`, `entities/Memex` each gain `[[hot]]` in their footer nav strip — [[Andrej Karpathy]] entity got hot on 2026-10-18; the other three PKM entities were never updated to match; all 11 catalogs got hot on 2026-10-25; the individual entity pages were the last tier without it; 3 links, 3 files. (4–5) PKM entity pair → [[log]]: `entities/qmd` and `entities/Memex` each gain `[[log]]` in their footer — Obsidian and Karpathy entity already link log; qmd is the retrieval layer for the vault the log records; Memex's open maintenance problem is solved by the LLM running these logged passes daily; 2 links, 2 files. (6) `concepts/Wiki vs RAG` → `[[log]]`: five of six concept pages already link log (LLM Wiki Pattern, CKA, 3LA, IQL, IaL); WvRAG was the only holdout; WvRAG already links the maintenance archive; added raw log reference after the archive sentence; 1 link, 1 file. Total: 6 links, 6 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "87+ nightly passes" → "88+" (today is pass #88).
- **FLAG — stale date bump + bake warning (4 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-25 (92 days post-return)" → "as of 2026-10-26 (93 days post-return)". `Seattle Trip 2026-07` same. `overview.md` "pending at 92 days" → "pending at 93 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-26]]

## [2026-10-25] librarian | Nightly maintenance pass

- **LINK (11 links, 11 files):** Catalog navigation hub → [[hot]] sweep — all 11 catalog _index pages gain [[hot]] as the current-context companion pointer. Every main navigation artifact in the vault (log, overview, SBR, maintenance archive, IaL concept, Karpathy source, Karpathy entity) already links to hot; the 11 domain and knowledge-layer catalog _indexes were the last navigation tier missing this link. Concretely: `areas/_index`, `projects/_index`, `travel/_index`, `recipes/_index`, `resources/_index`, `learning/_index`, `people/_index`, `ideas/_index`, `concepts/_index`, `entities/_index`, `sources/_index` — each gains a closing sentence "For the most recent working context — what's currently in focus right now — see [[hot]]." in their footer paragraph. Closes the systematic gap where no catalog page pointed to hot; all 11 catalog pages now participate in the navigation triad (index · log · hot). Total: 11 links, 11 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "86+ nightly passes" → "87+" (today is pass #87).
- **FLAG — stale date bump + bake warning (4 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-24 (91 days post-return)" → "as of 2026-10-25 (92 days post-return)". `Seattle Trip 2026-07` same. `overview.md` "pending at 91 days" → "pending at 92 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-25]]

## [2026-10-24] librarian | Nightly maintenance pass

- **LINK (4 links, 4 files):** Two clusters. (1–2) Oct 22 sweep follow-up — `concepts/Ingest Query Lint` → `[[log]]` (IQL defines the three operations, each of which produces a log entry; the concept said "Operations are recorded in [[Index and Log]]" but never linked log.md directly; last open edge in the concept-page → log symmetry; 1 link; 1 file) + `concepts/Three-Layer Architecture` → `[[log]]` (3LA is the architecture every logged operation runs within; "Daily health" bullet already linked the archive; raw chronological log was the missing companion; added as new "Operations log" bullet in "In this vault" section; 1 link; 1 file). (3–4) Source/overview individual-page gaps — `sources/Karpathy - LLM Wiki` → `[[resources/_index|Resources]]` (all four PKM entity pages — Karpathy, Obsidian, qmd, Memex — link resources/_index in their footers; the foundational source page had concepts + entities but not resources; tools it introduces — Obsidian, qmd — have setup guides that belong there; adds resources as fourth footer pointer; 1 link; 1 file) + `overview.md` → `[[Running Shoes - Flat Feet]]` (Status section names Seattle Trip and Raspberry Cake individually but only catalog-links the one resource guide; by symmetric treatment, Running Shoes should be named directly — all three are from the same trip-prep cluster; 1 link; 1 file). Total: 4 links, 4 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "85+ nightly passes" → "86+" (today is pass #86).
- **FLAG — stale date bump + bake warning (4 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-23 (90 days)" → "as of 2026-10-24 (91 days post-return)". `Seattle Trip 2026-07` same. `overview.md` "pending at 90 days" → "pending at 91 days". `hot.md` overwritten. Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-24]]

## [2026-10-23] librarian | Nightly maintenance pass

- **LINK (8 links, 8 files):** Two clusters. (1–5) Domain _index ↔ SBR reverse-direction close: `ideas/_index`, `learning/_index`, `recipes/_index`, `resources/_index`, `travel/_index` all gained `[[Second Brain Roadmap]]` — each was linked from SBR but didn't link back; `areas/_index` and `people/_index` already had it. The five missing reverse directions are now closed (5 links, 5 files). (6–8) Place entity → [[sources/_index|Sources]] close: `entities/Mount Rainier National Park`, `entities/Olympic National Park`, `entities/Pike Place Market` each gained `[[sources/_index|Sources]]` in their catalog-navigation "See also" line — all four PKM entities (Andrej Karpathy, Obsidian, qmd, Memex) had this pointer but the three place entities did not; asymmetry in entity-catalog navigation now closed (3 links, 3 files). Total: 8 links, 8 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "84+ nightly passes" → "85+" (today is pass #85).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-22 (89 days)" → "as of 2026-10-23 (90 days post-return)". `Seattle Trip 2026-07` same. `overview.md` "pending at 89 days" → "pending at 90 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-23]]

## [2026-10-22] librarian | Nightly maintenance pass

- **LINK (6 links, 5 files):** Two clusters. (1–2) `LLM Wiki Pattern` → `[[log]]` + `wiki/log.md` → `[[LLM Wiki Pattern]]`: bidirectional close — pattern page listed the maintenance archive but not the raw ops log; log header named IQL but not the umbrella pattern (2 links; 2 files). (3) `Compounding Knowledge Artifact` → `[[log]]`: CKA already linked the archive as "daily health ledger" but not the raw record that builds the artifact (1 link; 1 file). (4) `Obsidian` → `[[log]]`: entity footer listed every catalog except the log despite Obsidian being the browser that surfaces it (1 link; 1 file). (5–6) `Second Brain Roadmap` → `[[travel/_index|Travel]]` + `[[recipes/_index|Recipes]]`: SBR footer linked areas, learning, ideas, resources but not the two other established populated domains (2 links; 1 file). Total: 6 links, 5 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "83+ nightly passes" → "84+" (today is pass #84).
- **FLAG — stale date bump + bake warning (4 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-20" + body "as of 2026-10-21 (88 days)" → "as of 2026-10-22 (89 days post-return)". `Seattle Trip 2026-07` same. `overview.md` "pending at 88 days" → "pending at 89 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-22]]

## [2026-10-21] librarian | Nightly maintenance pass

- **LINK (3 links, 3 files):** Two clusters. (1) `wiki/log.md` → `[[Andrej Karpathy]]` entity: log header already cited `[[Karpathy - LLM Wiki]]` source; entity page had `[[log]]` in its "In this vault" enumeration but the reverse direction was open — added "by [[Andrej Karpathy]]" inline; closes log → entity (1 link; 1 file). (2) conventions ↔ Obsidian bidirectional: `meta/conventions.md` → `[[Obsidian]]` (conventions describes the schema governing the wiki Obsidian browses, yet never linked the tool; added "navigated via [[Obsidian]]" to the vault description line; 1 link; 1 file) + `entities/Obsidian.md` → `[[meta/conventions]]` (Obsidian entity footer listed every domain catalog but not the schema that governs the wiki it browses; added to footer; closes the bidirectional; 1 link; 1 file). Total: 3 links, 3 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "82+ nightly passes" → "83+" (today is pass #83).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-21 (88 days post-return)". `overview.md` "pending at 87 days" → "pending at 88 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-21]]

## [2026-10-20] librarian | Nightly maintenance pass

- **LINK (2 links, 2 files):** Memex ↔ qmd bidirectional close — the last open edge in the PKM entity quadrilateral. (1) `entities/Memex` → `[[qmd]]`: "modern implementation" extended from "Obsidian + Claude" to include "and [[qmd]] for retrieval at scale (Phase 4)" — qmd is the third tool of the modern Memex realization alongside Obsidian and Claude; it was absent from the description despite being Phase 4 of [[Second Brain Roadmap]]; (1 link; 1 file). (2) `entities/qmd` → `[[Memex]]`: closing sentence added to "Why it matters here" — "In the lineage of the [[Memex]] (Vannevar Bush, 1945), qmd is the search piece of the modern realization: [[Obsidian]] for browsing the trails, Claude for maintaining them, qmd for retrieving them at scale." All four PKM entities (Andrej Karpathy, Obsidian, qmd, Memex) now fully cross-link each other — 12/12 edges in the quadrilateral (1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "81+ nightly passes" → "82+" (today is pass #82).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-20 (87 days post-return)". `overview.md` "pending at 86 days" → "pending at 87 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-20]]

## [2026-10-19] librarian | Nightly maintenance pass

- **LINK (8 links, 5 files):** Two clusters. (1–2) `concepts/Three-Layer Architecture` → `[[Memex]]` (closes 3LA ↔ Memex bidirectional; Memex→3LA existed since the entity was written; 3LA→Memex was the missing half — 3LA is the structural realization of Bush's three-part Memex design) + → `[[meta/maintenance/_index|Maintenance archive]]` (3LA was the only concept page without a Maintenance archive link; five others already had it; added as fourth bullet in "In this vault" section; 2 links, 1 file). (3–4) `concepts/Wiki vs RAG` → `[[meta/maintenance/_index|Maintenance archive]]` (WvRAG was the other concept page missing it; WvRAG is the conceptual argument for the wiki approach; archive is the daily empirical proof it works) + → `[[concepts/_index]]` (text said "extracted concepts and [[entities/_index|entities]]" — linking entities but not concepts; asymmetry fix; 2 links, 1 file). (5–8) Knowledge-layer catalogs ↔ SBR: `concepts/_index` → `[[Second Brain Roadmap]]`, `entities/_index` → `[[Second Brain Roadmap]]`, `sources/_index` → `[[Second Brain Roadmap]]` — all three catalog pages had SBR pointing to them but none pointed back; closes the three missing directions in the SBR ↔ knowledge-layer-catalogs bidirectional cluster (3 links, 3 files). Total: 8 links, 5 files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "80+ nightly passes" → "81+" (today is pass #81).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-19 (86 days post-return)". `overview.md` "pending at 85 days" → "pending at 86 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-19]]

## [2026-10-18] librarian | Nightly maintenance pass

- **LINK (3 links, 3 files):** Memex ↔ maintenance-archive triad. (1) `entities/Andrej Karpathy` → `[[hot]]` — the entity page's "In this vault" enumeration named log, archive, SBR, overview as operational reference files; hot is the missing recent-context companion; added "and [[hot]] for the most recent working context" to the list; closes Karpathy-entity → hot (source → hot closed 2026-10-17; entity → log closed 2026-10-17; entity → hot was the last open edge; 1 link; 1 file). (2) `entities/Memex` → `[[meta/maintenance/_index|Maintenance archive]]` — the "modern implementation" section describes how the LLM solves Bush's open maintenance problem; the archive is the daily proof the LLM runs these passes so the trails don't rot; added alongside SBR and overview; 1 link; 1 file. (3) `meta/maintenance/_index` → `[[Memex]]` — the archive's opening never acknowledged its intellectual lineage; these nightly passes are the concrete realization of Bush's Memex vision; added "the proof that the [[Memex|Memex's open problem of who does the maintenance]] is solved"; closes the archive ↔ Memex bidirectional; 1 link; 1 file.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "79+ nightly passes" → "80+" (today is pass #80).
- **FLAG — stale date + callout header correction (3 files):** `Raspberry Chocolate Cake` callout header "as of 2026-10-16" → "as of 2026-10-18"; body "2026-10-17 (84 days)" → "2026-10-18 (85 days)". `Seattle Trip 2026-07` same two-field correction (header had lagged behind body since Oct 17 pass). `overview.md` "pending at 84 days" → "pending at 85 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-18]]

## [2026-10-17] librarian | Nightly maintenance pass

- **LINK (5 links, 5 files):** Two clusters. (1) Navigation-layer triad close — `concepts/Index and Log` gains `[[hot]]` as the third navigation companion (the concept page defined index.md and log.md but omitted hot.md, which completes the index/log/hot triad; 1 link; 1 file); `wiki/hot.md` gains `[[Index and Log]]` as the reverse direction (hot → concept describing the navigation system it belongs to; closes the IaL ↔ hot bidirectional; 1 link; 1 file). (2) Karpathy cluster completions — `entities/Andrej Karpathy` → `[[log]]` (entity page linked maintenance archive and overview but not the raw operations record that his three-step pattern directly defines; 1 link; 1 file); `sources/Karpathy - LLM Wiki` → `[[hot]]` (source page already linked log and maintenance archive; hot completes the navigation-file trio from the source page; 1 link; 1 file). (3) `entities/Obsidian` → `[[areas/_index|Areas]]` (Obsidian is the front-end for all life domains; the entity page linked every domain catalog except areas; closes that gap; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "78+ nightly passes" → "79+" (today is pass #79).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-17 (84 days post-return)". `overview.md` "pending at 83 days" → "pending at 84 days". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-17]]

## [2026-10-16] librarian | Nightly maintenance pass

- **LINK (9 links, 9 files):** Two clusters. (1) Domain-catalog ↔ conventions bidirectional close — all 8 domain catalog pages (`areas/_index`, `projects/_index`, `recipes/_index`, `travel/_index`, `resources/_index`, `learning/_index`, `people/_index`, `ideas/_index`) each gain a [[meta/conventions|Conventions]] pointer in their footer. The knowledge-layer catalogs (`concepts/_index`, `entities/_index`, `sources/_index`) received this link in the 2026-09-20 pass; the 8 domain catalogs lagged — today closes the systematic gap so all 11 catalog pages now reference the schema that governs them. Conventions lists every domain folder in its Folders section; the domain catalogs now point back (8 links; 8 files). (2) `log.md` header → `[[Karpathy - LLM Wiki]]` (the 2026-10-15 pass added source → log; the reverse was left open — as the vault's first and only ingested source, a direct log → source pointer makes the log header a complete navigation hub for all operational artifacts; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "77+ nightly passes" → "78+" (today is pass #78).
- **FLAG — stale date bump + bake warning (3 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-16 (83 days post-return)". `overview.md` "pending at 81 days" updated to "pending at 83 days" (set 2026-10-14; missed in 2026-10-15 pass). Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-16]]

## [2026-10-15] librarian | Nightly maintenance pass

- **LINK (4 links, 4 files):** Two clusters. (1) SBR symmetry across concept pages — three of six concept pages (`Ingest Query Lint`, `Wiki vs RAG`, `Index and Log`) were missing a direct `[[Second Brain Roadmap]]` link while the other three (`LLM Wiki Pattern`, `Three-Layer Architecture`, `Compounding Knowledge Artifact`) already had it; added a direct SBR pointer to each of the three lagging pages, completing the 6-concept-page symmetry (3 links; 3 files). (2) `Karpathy - LLM Wiki` source → `[[log]]` (source defines the three operations — ingest, query, lint — whose every execution is recorded in log.md; the maintenance archive was already linked; the raw chronological record direction was the missing half; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "76+ nightly passes" → "77+" (today is pass #77).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-15 (82 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-15]]

## [2026-10-14] librarian | Nightly maintenance pass

- **LINK (4 links, 3 files):** Three clusters. (1) `meta/conventions` → `[[Wiki vs RAG]]` (Ingestion Contract section lacked the concept that names the compile-at-ingest vs. re-derive tradeoff; added "This compile-at-ingest contract is what puts the vault on the wiki side of [[Wiki vs RAG]]" after step 5; 1 link; 1 file). (2) `overview` → `[[Seattle Trip 2026-07]]` + `[[Raspberry Chocolate Cake]]` (Status section described vault phases/infrastructure but never linked to actual content — added concrete content summary line naming the completed trip and the pending bake; both are first direct overview→content-page links; 2 links; 1 file). (3) `Andrej Karpathy` → `[[meta/conventions]]` (conventions → Karpathy was added 2026-10-08; reverse was missing — Karpathy's patterns are the direct origin of the conventions schema rules; added to entity footer; closes the conventions ↔ Karpathy bidirectional; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "75+ nightly passes" → "76+" (today is pass #76).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` callout headers + body bumped to "as of 2026-10-14 (81 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-14]]

## [2026-10-13] librarian | Nightly maintenance pass

- **LINK (9 links, 9 files):** Two clusters — domain catalogs close the vault-overview gap; SBR closes the hot bidirectional. (1–8) All 8 domain catalog pages (`areas/_index`, `projects/_index`, `travel/_index`, `recipes/_index`, `resources/_index`, `learning/_index`, `ideas/_index`, `people/_index`) each gain `[[overview]]` in their footer paragraph. Knowledge-layer catalogs (`concepts/_index`, `entities/_index`, `sources/_index`) received this link on 2026-09-14; domain catalogs lagged — today closes the systematic gap so all 11 catalog pages now anchor to the vault overview (8 links; 8 files). (9) `Second Brain Roadmap` footer → `[[hot]]` (hot references SBR throughout every pass; SBR linked log + maintenance archive + overview but never pointed back to the current-context companion; added "For current working context and recent activity against this roadmap, see [[hot]]"; closes the SBR ↔ hot bidirectional; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "74+ nightly passes" → "75+" (today is pass #75).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-13 (80 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-13]]

## [2026-10-12] librarian | Nightly maintenance pass

- **LINK (5 links, 5 files):** One cluster — trip-prep recipe/resource pages close the resources catalog direction; log closes the SBR bidirectional. (1) `recipes/Raspberry Chocolate Cake` → `[[resources/_index|Resources]]` (links [[Running Shoes - Flat Feet]] individually but not the resources catalog; all other domain catalog pointers already present; Running Shoes is the one resource page in the vault that links back to all three recipe pages — the recipe → resource-catalog direction was the missing half; 1 link; 1 file). (2) `recipes/Thin Ribeye Recipes` → `[[resources/_index|Resources]]` (same gap; links Running Shoes directly and notes the trip-prep cluster shared Pike Place day; catalog pointer was absent; 1 link; 1 file). (3) `recipes/Baking - Berries and Moisture` → `[[resources/_index|Resources]]` (same gap in the third trip-prep recipe/technique page; all three recipe pages now link the resources catalog as Running Shoes has always linked back to them; cluster is now fully symmetric; 1 link; 1 file). (4) `resources/Running Shoes - Flat Feet` → `[[recipes/_index|Recipes]]` (links all three individual recipe pages without pointing to the catalog; symmetric gap to (1)–(3); adds the recipes catalog pointer alongside the three individual recipe links, consistent with how Seattle Trip, parks, and market entity pages treat both individual pages and catalogs; 1 link; 1 file). (5) `log.md` header → `[[Second Brain Roadmap]]` (SBR → log was added 2026-10-10; log.md header links overview, conventions, archive, hot, sources/concepts/entities catalogs — SBR as the build-out plan driving these operations was the one missing pointer; closes the log ↔ SBR bidirectional; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "73+ nightly passes" → "74+" (today is pass #74).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-12 (79 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-12]]

## [2026-10-11] librarian | Nightly maintenance pass

- **LINK (2 links, 2 files):** One cluster — last open cross-catalog bidirectional in the domain-index graph. `recipes/_index` ↔ `projects/_index` bidirectional close. `recipes/_index` footer gains `[[projects/_index|Projects]]` (recipes linked every other domain catalog; projects was the last gap — recipe development with a finish line, such as testing/perfecting a recipe or planning a dinner party, graduates naturally to a project; the 78-day untested [[Raspberry Chocolate Cake]] is the concrete exhibit; 1 link; 1 file). `projects/_index` footer gains `[[recipes/_index|Recipes]]` (bidirectional close; projects linked all other domain catalogs but not recipes; cooking with a defined goal is a classic project shape; 1 link; 1 file). Closes the last missing cross-catalog bidirectional between any two domain _index files.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "72+ nightly passes" → "73+" (today is pass #73).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-11 (78 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-11]]

## [2026-10-10] librarian | Nightly maintenance pass

- **LINK (6 links, 5 files):** Four clusters — entity catalog closes bidirectional with recipe catalog; Memex gains resources direction; two operational-backbone bidirectionals close; sources catalog gains log + navigation-pattern directions. (1) `entities/_index` → `[[recipes/_index|Recipes]]` (recipes/_index → entities was added 2026-09-21 for ingredients/markets/places; three of the seven current entity pages link from recipe pages; reverse direction was the last open bidirectional in the domain-catalog graph; 1 link; 1 file). (2) `Memex` footer → `[[resources/_index|Resources]]` (Bush's "As We May Think" is the canonical historical PKM reference; natural future resource to ingest; resources/_index → entities/_index already exists; Memex was the only PKM-cluster entity not pointing toward resources; 1 link; 1 file). (3) `meta/maintenance/_index` → `[[Second Brain Roadmap]]` (SBR → archive exists in SBR footer; the archive IS the daily evidence of the SBR's Lint phase being live; added to intro paragraph; 1 link; 1 file). (4) `Second Brain Roadmap` footer → `[[log]]` (SBR links maintenance archive but not log; log.md is the raw chronological operations record; completing the SBR → operational-backbone direction; 1 link; 1 file). (5+6) `sources/_index` → `[[log]]` + `[[Index and Log]]` (log → sources was added 2026-09-12; Index and Log → sources was already present; sources catalog had no pointer back to either; "The chronological record of when each source was ingested lives in [[log]] — part of the [[Index and Log]] navigation pattern"; 2 links; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "71+ nightly passes" → "72+" (today is pass #72).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-10 (77 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-10]]

## [2026-10-09] librarian | Nightly maintenance pass

- **LINK (10 links, 7 files):** Three clusters — PKM entity/source footers gain missing catalog pointers; log header gains concept/entity output directions; catalog indexes close bidirectionals with resources. (1) `Andrej Karpathy` footer → `[[sources/_index|Sources]]` + `[[concepts/_index|Concepts]]` (authored the vault's only source; originated all 6 concept pages; footer was `← entities` alone — Obsidian+Memex got multi-directional footers Oct 7, Karpathy's footer was behind; 2 links; 1 file). (2) `Karpathy - LLM Wiki` footer → `[[concepts/_index|Concepts]]` + `[[entities/_index|Entities]]` (source produced 6 concept pages and 4 entity pages — both already in body, both belong in footer; closes source ↔ output-catalog triangle in the footer; 2 links; 1 file). (3) `Obsidian` footer → `[[concepts/_index|Concepts]]` (Obsidian is the front-end for browsing compiled knowledge; entity page had entities+sources+projects in footer but not concepts — the content it surfaces; 1 link; 1 file). (4) `qmd` footer → `[[concepts/_index|Concepts]]` (qmd retrieves from synthesized knowledge including concepts at scale; entity page had entities+projects but not concepts; 1 link; 1 file). (5) `log.md` header → `[[concepts/_index|Concepts]]` + `[[entities/_index|Entities]]` (log records all ingest operations which produce concepts and entities, not just source summaries; header already cited sources/_index but not the co-produced concept/entity outputs; 2 links; 1 file). (6) `concepts/_index` → `[[resources/_index|Resources]]` (resources often introduce or elaborate concepts — books, courses, tools; resources/_index already links concepts/_index back; closing the bidirectional; 1 link; 1 file). (7) `entities/_index` → `[[resources/_index|Resources]]` (tool entities like Obsidian+qmd have associated resource pages; resources/_index already links entities/_index back; closing the bidirectional; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "70+ nightly passes" → "71+" (today is pass #71).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-09 (76 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-09]]

## [2026-10-08] librarian | Nightly maintenance pass

- **LINK (10 links, 10 files):** Three clusters — concept pages → projects catalog; PKM entity pages → projects catalog; conventions → author entity. (1) All 6 concept pages (`LLM Wiki Pattern`, `Three-Layer Architecture`, `Compounding Knowledge Artifact`, `Ingest Query Lint`, `Index and Log`, `Wiki vs RAG`) each gain `· see [[projects/_index|Projects]] for the active implementation` in their footer — all had learning+ideas from 2026-09-28 and SBR links in the body; projects catalog was the last domain catalog absent from every concept page; completes the concept → all-domain-catalogs sweep; 6 links; 6 files. (2) `qmd` → `[[projects/_index|Projects]]` (Phase 4 of SBR; mirrors Karpathy source+entity which got it on 2026-10-07; 1 link; 1 file). (3) `Obsidian` → `[[projects/_index|Projects]]` (front-end for the vault project; same cluster; 1 link; 1 file). (4) `Memex` → `[[projects/_index|Projects]]` (vault is building out Bush's vision; footer extended alongside entities+concepts; 1 link; 1 file). (5) `meta/conventions` → `[[Andrej Karpathy]]` (conventions page linked [[Karpathy - LLM Wiki]] as the source but not the author entity; added inline "by [[Andrej Karpathy]]"; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "69+ nightly passes" → "70+" (today is pass #70).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-08 (75 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-08]]

## [2026-10-07] librarian | Nightly maintenance pass

- **LINK (9 links, 7 files):** Three clusters — PKM concept pages → entities catalog; Index and Log body → knowledge-layer catalogs; source + entity pages → projects/sources catalogs. (1) `Compounding Knowledge Artifact` → `[[entities/_index|Entities]]` (closing paragraph linked sources/_index as the raw material; entities are the co-produced catalog; symmetry closes; 1 link; 1 file). (2) `Wiki vs RAG` → `[[entities/_index|Entities]]` (closing line linked sources/_index; wiki-side compiles entities too at ingest time; description now complete; 1 link; 1 file). (3) `Index and Log` → wikilink "entities, concepts, sources" in body (index.md section reads "Organized by category (entities, concepts, sources…)" — all three were plain text; converted to [[entities/_index|entities]], [[concepts/_index|concepts]], [[sources/_index|sources]]; makes navigation structure explicit; 3 links; 1 file). (4) `Karpathy - LLM Wiki` → `[[projects/_index|Projects]]` (source page links SBR directly and closes with learning/ideas; the source *spawned* SBR — projects catalog was the last domain catalog not reachable from this page; 1 link; 1 file). (5) `Andrej Karpathy` → `[[projects/_index|Projects]]` (entity page links ideas/learning but not projects; his essay is the direct precursor of SBR; 1 link; 1 file). (6) `Memex` → `[[sources/_index|Sources]]` (entity links entities/_index + concepts/_index + learning + ideas; sources catalog direction was missing; added closing sentence; last foundational PKM entity without this direction; 1 link; 1 file). (7) `Obsidian` → `[[sources/_index|Sources]]` (footer was entities/_index alone; extended to entities · sources — introduced via [[Karpathy - LLM Wiki]]; mirrors Memex footer pattern; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "68+ nightly passes" → "69+" (today is pass #69).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-07 (74 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-07]]

## [2026-10-06] librarian | Nightly maintenance pass

- **LINK (5 links, 5 files):** One cluster — trip-prep recipe/resource pages → concepts catalog + SBR → concepts catalog. (1) `Raspberry Chocolate Cake` → `[[concepts/_index|Concepts]]` (recipe links entities/_index since 2026-10-04 but not concepts/_index; cooking-science concepts — moisture chemistry, fat chemistry, berry-suspension physics, ganache temperature dynamics — surface naturally from baking research; WA entity pages got concepts direction on 2026-10-05; individual recipe pages were the last cluster members without it; 1 link; 1 file). (2) `Thin Ribeye Recipes` → `[[concepts/_index|Concepts]]` (same gap; meal-prep science concepts — fat rendering, protein chemistry, acid-based sauce stability in transit — are the intellectual framework here; 1 link; 1 file). (3) `Baking - Berries and Moisture` → `[[concepts/_index|Concepts]]` (this page is itself a concepts extraction — moisture chemistry, berry-suspension physics, ganache temperature dynamics; already links entities/_index and recipes/_index; concepts catalog direction was the last missing pointer; 1 link; 1 file). (4) `Running Shoes - Flat Feet` → `[[concepts/_index|Concepts]]` (resource links entities/_index since 2026-09-29 but not concepts/_index; biomechanics concepts — flat-foot mechanics, heel-drop effects, medial-posting principles — underlie this resource; last trip-prep cluster page without concepts direction; 1 link; 1 file). (5) `Second Brain Roadmap` → `[[concepts/_index|Concepts]]` (SBR links all 6 individual concept pages in its body but not their catalog; footer already has projects, ideas, learning, resources, maintenance archive; concepts catalog was the one missing knowledge-layer catalog pointer; added to footer alongside individual concept links; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "67+ nightly passes" → "68+" (today is pass #68).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-06 (73 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-06]]

## [2026-10-05] librarian | Nightly maintenance pass

- **LINK (3 links, 3 files):** WA destination entity pages → concepts catalog. `Mount Rainier National Park`, `Olympic National Park`, and `Pike Place Market` each gain `[[concepts/_index|Concepts]]` in See also (all three entities already link areas, learning, and ideas but not the concepts catalog; [[travel/_index|Travel]] and [[Seattle Trip 2026-07]] already route to concepts at catalog/trip level; individual place-entity pages were the last cluster members without this direction; Rainier + Olympic: alpine ecology, wildflower phenology, volcanic geology, rainforest ecology, coastal intertidal biology; Pike Place: PNW food geography, seasonal sourcing frameworks, food-systems concepts; 3 links; 3 files).
- **CONTENT — overview Status updated (1 file):** `overview.md` Status section was stale (last edited 2026-09-12); added media parsing (TikTok / Reddit / X / Instagram / YouTube) and the `/brain` skill as the manual ingest front-door; both marked live in [[Second Brain Roadmap]] and [[hot]]; date bumped to 2026-10-05.
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "66+ nightly passes" → "67+" (today's pass is number 67).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-05 (72 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-05]]

## [2026-10-04] librarian | Nightly maintenance pass

- **LINK (5 links, 5 files):** One cluster — trip-prep cluster → entities catalog. (1) `Raspberry Chocolate Cake` → `[[entities/_index|Entities]]` (page links three specific place entity pages — Rainier, Olympic, Pike Place — but not the catalog; Running Shoes got this link on 2026-09-29 for brand entities; completing the four-page trip-prep cluster symmetry; 1 link; 1 file). (2) `Thin Ribeye Recipes` → `[[entities/_index|Entities]]` (same gap; links all three destination entities but not the catalog; 1 link; 1 file). (3) `Baking - Berries and Moisture` → `[[entities/_index|Entities]]` (same gap; links Rainier, Olympic, Pike Place individually but not the catalog; 1 link; 1 file). (4) `Seattle Trip 2026-07` footer → `[[entities/_index|Entities]]` (trip page links all three destination entity pages in body; every other domain catalog is present in logistics — people, areas, learning, ideas, concepts, resources, recipes — entities catalog was the last gap; added to footer alongside travel catalog pointer; 1 link; 1 file).
- **FLAG — stale count corrected (1 file):** `concepts/Index and Log` "61+ nightly passes" → "66+" (count last corrected 2026-09-28; five more passes have since run: Sep 29, Sep 30, Oct 01, Oct 03, today Oct 04).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-04 (71 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-04]]

## [2026-10-03] librarian | Nightly maintenance pass

- **LINK (8 links, 8 files):** Four clusters. (1) Domain-catalog bidirectionals: `learning/_index` → `[[concepts/_index|Concepts]]` (the mastery catalog acknowledges the concept layer that fuels skill-building; reverse direction already present from Sep 27 sweep; 1 link; 1 file); `people/_index` → `[[sources/_index|Sources]]` (closes the bidirectional from 2026-10-01's sources/_index → people/_index; people pages are sometimes produced directly by source ingestion; 1 link; 1 file). (2) WA park entities → people catalog: `Mount Rainier NP` and `Olympic NP` each gain `[[people/_index|People]]` (travel companions and trip contacts; completes park/market → people symmetry — Pike Place got this on 2026-10-01 for dining reservations; parks connect via hiking companions and overnight contacts in Port Angeles; 2 links; 2 files). (3) Tool entities → resources catalog: `Obsidian` and `qmd` each gain `[[resources/_index|Resources]]` (both are tools; setup guides, plugin configs, and CLI usage notes will live in resources/_index; 2 links; 2 files). (4) Trip and project → concept catalog: `Seattle Trip 2026-07` gains `[[concepts/_index|Concepts]]` in Logistics (travel/_index → concepts/_index was added 2026-09-30; individual trip page was not updated then; ecological/navigational frameworks from the trip belong there; 1 link; 1 file); `Second Brain Roadmap` gains `[[resources/_index|Resources]]` in footer (infrastructure config guides for Obsidian, Telegram bot, sync scripts belong in resources/_index; 1 link; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-03 (70 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-03]]

## [2026-10-01] librarian | Nightly maintenance pass

- **LINK (11 links, 9 files):** Three clusters. (1) recipes/_index ↔ resources/_index bidirectional — the two catalogs had never been linked despite being natural neighbors (cooking tools/kitchen equipment/ingredient guides are classic resource pages); adds a pointer in each direction (2 links; 2 files). (2) Knowledge-layer catalog completeness — `concepts/_index` → `[[projects/_index|Projects]]` (concepts graduate to projects when they earn a finish line; the concept → ideas → projects chain was implicit; direct link closes the concept-to-project shortcut; 1 link; 1 file); `projects/_index` → `[[entities/_index|Entities]]` (projects involve specific entities — SBR uses Obsidian and qmd; entities/_index was missing from the projects footer; 1 link; 1 file); `sources/_index` → `[[people/_index|People]]` (the domain-pages-produced-by-ingest list named recipes/travel/resources/areas/projects but omitted people; a source can produce a person page; 1 link; 1 file). (3) Park/market entities → resources catalog — `Mount Rainier NP`, `Olympic NP`, and `Pike Place Market` all link the specific [[Running Shoes - Flat Feet]] resource page but not `[[resources/_index|Resources]]` as a catalog; individual page + catalog serve different navigation purposes; 3 links; 3 files. Bonus: `Pike Place Market` → `[[people/_index|People]]` — restaurant reservations (Kashiba, Pink Door) and dining companions are exactly the content people/_index holds; 1 link; same file.
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-10-01 (68 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-10-01]]

## [2026-09-30] librarian | Nightly maintenance pass

- **LINK (6 links, 4 files):** Domain index → concepts/_index triangle completed. (1) `recipes/_index` → `[[concepts/_index|Concepts]]`: culinary sources can surface cooking-science concepts (moisture chemistry, flavor pairing, fermentation) worth extracting; recipes was one of three domain indexes missing the concepts link (1 link; 1 file). (2) `travel/_index` → `[[concepts/_index|Concepts]]`: travel research produces ecological and navigational frameworks worth extracting; travel was one of three domain indexes missing the concepts link (1 link; 1 file). (3) `people/_index` → `[[concepts/_index|Concepts]]`: mentors and relationships introduce frameworks and mental models worth extracting as concept pages; people was the last domain index missing the concepts link (1 link; 1 file). (4) `concepts/_index` → `[[recipes/_index|Recipes]]` + `[[travel/_index|Travel]]` + `[[people/_index|People]]`: bidirectional closures completing the concepts ↔ {recipes, travel, people} triangles (3 links; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-30 (67 days post-return)". Callout header date inconsistency fixed (header stuck at "2026-09-25"; now matches body). Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-30]]

## [2026-09-29] librarian | Nightly maintenance pass

- **LINK (16 links, 9 files):** Four clusters. Recipe/resource cluster → learning + ideas: `Thin Ribeye Recipes`, `Baking - Berries and Moisture`, `Raspberry Chocolate Cake`, `Running Shoes - Flat Feet` — all four had no `[[learning/_index|Learning]]` or `[[ideas/_index|Ideas]]` in their See also (8 links; 4 files; Running Shoes also gains `[[entities/_index|Entities]]` for shoe brands). areas/_index ↔ knowledge layer: `areas/_index` gains `[[entities/_index|Entities]]` + `[[concepts/_index|Concepts]]`; `entities/_index` gains `[[areas/_index|Areas]]`; `concepts/_index` gains `[[areas/_index|Areas]]` (4 links; 3 files; bidirectionals now complete). LLM Wiki Pattern → output catalogs: "Implemented here via" list gains `[[concepts/_index|Concepts]]` + `[[entities/_index|Entities]]` — had sources/_index (input) but not the output catalogs each ingest produces (2 links; 1 file). ideas/_index → recipes/_index: recipe sparks are first-class idea content; ideas was the only domain index missing this pointer (1 link; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-29 (66 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-29]]

## [2026-09-28] librarian | Nightly maintenance pass

- **LINK (10 links, 5 files):** Concept → learning + ideas downstream sweep — five remaining concept pages each gain `[[learning/_index|Learning]]` + `[[ideas/_index|Ideas]]`: `concepts/Compounding Knowledge Artifact` (maximizing compounding dynamics is active skill-building; new compounding approaches spark ideas; 2 links; 1 file); `concepts/Index and Log` (fluency with the pattern is learnable; new navigation approaches spark ideas; 2 links; 1 file); `concepts/Ingest Query Lint` (IQL loop is the core operational skill; workflow improvements are idea-worthy; 2 links; 1 file); `concepts/Three-Layer Architecture` (layer interaction and schema co-evolution is architectural learning; variations spark ideas; 2 links; 1 file); `concepts/Wiki vs RAG` (understanding the spectrum is active learning; hybrid/wiki-push approaches spark ideas; 2 links; 1 file). All six concept pages now link both downstream domains.
- **FLAG — stale claim corrected (1 file):** `concepts/Index and Log` "89+ nightly passes" corrected to "61+" based on archive count (June: 3, July: 23, August: 7, September: 27 = 60 as of Sep 27, 61 after today).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-28 (65 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-28]]

## [2026-09-27] librarian | Nightly maintenance pass

- **LINK (18 links, 11 files):** Three clusters closed. PKM entity/concept → learning + ideas sweep: `entities/Andrej Karpathy` + `entities/Memex` + `concepts/LLM Wiki Pattern` + `entities/qmd` each gain `[[learning/_index|Learning]]` + `[[ideas/_index|Ideas]]` (8 links; 4 files); `entities/Obsidian` gains `[[ideas/_index|Ideas]]` only — already has learning (1 link; 1 file). Catalog bidirectional sweep: `entities/_index` ↔ `ideas/_index` bidirectional closed (2 links; 2 files); `concepts/_index` → `[[learning/_index|Learning]]` — reverse already present (1 link; 1 file); `recipes/_index` gains `[[ideas/_index|Ideas]]` + `[[entities/_index|Entities]]` (2 links; 1 file). Domain catalog completeness: `projects/_index` gains `[[sources/_index|Sources]]` + `[[concepts/_index|Concepts]]` (2 links; 1 file); `resources/_index` gains `[[entities/_index|Entities]]` + `[[concepts/_index|Concepts]]` (2 links; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-27 (64 days post-return)". Bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-27]]

## [2026-09-26] librarian | Nightly maintenance pass

- **LINK (5 links, 5 files):** Park entity ↔ recipes catalog symmetry — `entities/Mount Rainier National Park` and `entities/Olympic National Park` both gain `[[recipes/_index|Recipes]]` in See also (both entities link three individual recipe pages without pointing to the catalog; Pike Place got this link in the Sep 24 pass; trip-cluster place-entity symmetry now complete for all three; 2 links; 2 files). Seattle Trip → recipes catalog — `travel/Seattle Trip 2026-07` Logistics gains a "Recipes" bullet pointing to `[[recipes/_index|Recipes]]` (trip references three individual recipe pages in meal-prep + bake bullets without pointing to the catalog; recipes is a primary food-planning dimension alongside footwear and destinations; 1 link; 1 file). Second Brain Roadmap → learning — `projects/Second Brain Roadmap` footer gains `[[learning/_index|Learning]]` (building the brain develops active skills — PKM design, Claude API patterns, Linux admin, Telegram bot deployment; the skills outcome was the last missing forward-link from the active project; 1 link; 1 file). Karpathy source → ideas — `sources/Karpathy - LLM Wiki` gains `[[ideas/_index|Ideas]]` in "Relevance to this vault" (essay sparks half-formed ideas about vault features and PKM design; learning was added Sep 25; ideas is the upstream spark layer before graduating to projects; 1 link; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-26 (63 days post-return)". Bake still `untested`.
- **DATE FIXES (6 content + 4 meta files):** `wiki/entities/Mount Rainier National Park.md` 2026-09-24→2026-09-26; `wiki/entities/Olympic National Park.md` 2026-09-24→2026-09-26; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-25→2026-09-26; `wiki/projects/Second Brain Roadmap.md` 2026-09-25→2026-09-26; `wiki/sources/Karpathy - LLM Wiki.md` 2026-09-25→2026-09-26; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-25→2026-09-26; `wiki/log.md` + `wiki/hot.md` + `wiki/index.md` + `wiki/meta/maintenance/_index.md`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-26]]

## [2026-09-25] librarian | Nightly maintenance pass

- **LINK (6 links, 6 files):** maintenance archive → Index and Log concept — `meta/maintenance/_index` footer links the log and index *files* but not the *concept* that defines them as a navigation pattern; `[[Index and Log]]` linked to the archive in the Sep 24 pass; the reverse was absent; added to footer nav strip as `[[Index and Log|Index & Log pattern]]` (1 link; 1 file). entities catalog → learning — `entities/_index` gains `[[learning/_index|Learning]]`; every other knowledge-layer catalog links learning/_index; entities was the last gap; an entity page (tool, researcher, place) can trigger active skill-building (1 link; 1 file). Obsidian → learning — `entities/Obsidian` gains `[[learning/_index|Learning]]`; the entity page described Dataview/Templater/Marp features without routing to where mastery is tracked; added as a closing note (1 link; 1 file). Second Brain Roadmap → ideas — `projects/Second Brain Roadmap` footer gains `[[ideas/_index|Ideas]]`; ideas→projects link exists at catalog level; SBR is the most active project and natural source of half-formed improvement ideas; SBR never acknowledged its ideas upstream (1 link; 1 file). Karpathy source → learning — `sources/Karpathy - LLM Wiki` gains `[[learning/_index|Learning]]` in "Relevance to this vault"; active PKM skill-building is the natural consequence of this foundational essay; sources/_index has the general principle; individual page was the last PKM-cluster page without it (1 link; 1 file). learning catalog → entities — `learning/_index` gains `[[entities/_index|Entities]]`; learning is often about specific entities (mastering Obsidian, studying qmd's query syntax); every other knowledge-layer catalog cross-links entities/_index; learning was the last missing edge (1 link; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-25 (62 days post-return)". Bake still `untested`.
- **DATE FIXES (8 content + 3 meta files):** `wiki/meta/maintenance/_index.md` 2026-09-24→2026-09-25; `wiki/entities/_index.md` 2026-09-20→2026-09-25; `wiki/entities/Obsidian.md` 2026-09-21→2026-09-25; `wiki/projects/Second Brain Roadmap.md` 2026-09-18→2026-09-25; `wiki/sources/Karpathy - LLM Wiki.md` 2026-09-11→2026-09-25; `wiki/learning/_index.md` 2026-09-16→2026-09-25; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-24→2026-09-25; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-24→2026-09-25; `wiki/log.md` + `wiki/hot.md` + `wiki/index.md`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-25]]

## [2026-09-24] librarian | Nightly maintenance pass

- **LINK (11 links, 7 files):** Recipe trio → travel catalog gap — `recipes/Raspberry Chocolate Cake`, `recipes/Thin Ribeye Recipes`, `recipes/Baking - Berries and Moisture` all link specific trip entities and the trip page but not `travel/_index` — `Running Shoes - Flat Feet` has this link; all three recipes are explicit trip-prep; added `[[travel/_index|Travel]]` to See also of each (3 links; 3 files). `concepts/Index and Log` → maintenance archive — the Index and Log concept page explains log.md without ever linking the archive where the daily Lint record actually lives; `Ingest Query Lint` links it; this gap closed (1 link; 1 file). Place entities → learning + ideas domain triad — `Mount Rainier NP`, `Olympic NP`, and `Pike Place Market` all link `areas/_index` but not `learning/_index` or `ideas/_index`; the trip page and travel catalog connect to those domains; individual place entities lagged; added `[[learning/_index|Learning]]` + `[[ideas/_index|Ideas]]` to each (6 links; 3 files); also added `[[recipes/_index|Recipes]]` to Pike Place (links all three trip-prep recipe pages individually but not the catalog; 1 link; same file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-24 (61 days post-return)". Bake still `untested`.
- **DATE FIXES (7 content + 3 meta files):** `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-23→2026-09-24; `wiki/recipes/Thin Ribeye Recipes.md` 2026-09-21→2026-09-24; `wiki/recipes/Baking - Berries and Moisture.md` 2026-09-22→2026-09-24; `wiki/concepts/Index and Log.md` 2026-09-18→2026-09-24; `wiki/entities/Mount Rainier National Park.md` 2026-09-19→2026-09-24; `wiki/entities/Olympic National Park.md` 2026-09-19→2026-09-24; `wiki/entities/Pike Place Market.md` 2026-09-19→2026-09-24; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-23→2026-09-24; `wiki/log.md` + `wiki/hot.md` + `wiki/meta/maintenance/_index.md`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-24]]

## [2026-09-23] librarian | Nightly maintenance pass

- **LINK (3 links, 2 files):** Trip page → ideas catalog gap — `travel/Seattle Trip 2026-07` → `[[ideas/_index|Ideas]]` (travel/_index↔ideas bidirectional exists at catalog level; individual trip page linked areas, learning, people, sources, projects, recipes, resources, and entities but not ideas; trip experiences — places to revisit, new concepts, impressions — naturally feed ideas/_index; added to Life domains logistics bullet; 1 link; 1 file). Trip page → resources catalog gap — `travel/Seattle Trip 2026-07` → `[[resources/_index|Resources]]` (individual resource page Running Shoes - Flat Feet already linked from the trip; resources/_index←→travel/_index bidirectional already complete at catalog level; trip page lacked the catalog pointer alongside the individual page; added to Footwear logistics bullet; 1 link; same file). qmd → sources chain gap — `entities/qmd` → `[[sources/_index|Sources]]` (qmd retrieves from the wiki; the wiki is compiled from sources; qmd already linked [[Three-Layer Architecture]] which describes the sources layer but never pointed directly to the sources catalog; added to "Why it matters here": "The wiki it searches is built pass by pass from [[sources/_index|Sources]] — so qmd retrieves from synthesized knowledge, not raw documents"; 1 link; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-23 (60 days post-return)". Bake still `untested`.
- **DATE FIXES (3 content + 3 meta files):** `wiki/travel/Seattle Trip 2026-07.md` 2026-09-22→2026-09-23; `wiki/entities/qmd.md` 2026-08-31→2026-09-23; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-22→2026-09-23; `wiki/log.md` + `wiki/hot.md` + `wiki/meta/maintenance/_index.md`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-23]]

## [2026-09-22] librarian | Nightly maintenance pass

- **LINK (8 links, 7 files):** Trip-prep cluster people-link sweep completed — `recipes/Baking - Berries and Moisture` → `[[people/_index|People]]` (Sep 21 pass added people links to Raspberry Cake + Thin Ribeye; Baking technique page was the missed member of the trip-prep cluster; baking/cooking is social; "baking for an occasion or sharing food are social acts"; 1 link; 1 file) + `resources/Running Shoes - Flat Feet` → `[[people/_index|People]]` (same gap; Sep 21 missed the resource page; trip gear for a group trip; travel companions share footwear decisions; 1 link; 1 file). Running Shoes → travel catalog — `resources/Running Shoes - Flat Feet` → `[[travel/_index|Travel]]` (resources/_index already links travel at catalog level; individual page links specific trip entities but not the catalog; specifically trip-prep; 1 link; same file). Trip ↔ learning gap — `travel/Seattle Trip 2026-07` → `[[learning/_index|Learning]]` (travel/_index↔learning bidirectional exists at catalog level; trip page had all other domain links except learning; trip sparks new skills — trail techniques, PNW geography, cooking with local produce; added to Life domains logistics bullet; 1 link; 1 file). PKM concept cluster tightened — `concepts/Compounding Knowledge Artifact` → `[[sources/_index|Sources]]` (CKA body says "each new source links into everything already there" without linking the sources catalog; sources are the upstream of the CKA; 1 link; 1 file). `entities/Memex` → `[[concepts/_index|Concepts]]` (Memex links five individual PKM concepts but not the catalog; Memex is the conceptual ancestor of all six vault concepts; added to footer; 1 link; 1 file). `concepts/LLM Wiki Pattern` → `[[sources/_index|Sources]]` (Implemented here via list covered every implementation artifact except sources catalog; the pattern processes sources into a persistent wiki; sources catalog is the living record; 1 link; 1 file). `concepts/Wiki vs RAG` → `[[sources/_index|Sources]]` (wiki side compiles from sources; sources catalog is the concrete implementation; closes concept → implementation catalog gap; 1 link; 1 file).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-22 (59 days post-return)". Bake still `untested`.
- **DATE FIXES (8 content + 3 meta files):** `wiki/recipes/Baking - Berries and Moisture.md` 2026-09-18→2026-09-22; `wiki/resources/Running Shoes - Flat Feet.md` 2026-09-17→2026-09-22; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-21→2026-09-22; `wiki/concepts/Compounding Knowledge Artifact.md` 2026-09-12→2026-09-22; `wiki/entities/Memex.md` 2026-08-31→2026-09-22; `wiki/concepts/LLM Wiki Pattern.md` 2026-09-08→2026-09-22; `wiki/concepts/Wiki vs RAG.md` 2026-08-31→2026-09-22; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-21→2026-09-22; `wiki/log.md` + `wiki/hot.md` + `wiki/meta/maintenance/_index.md`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-22]]

## [2026-09-21] librarian | Nightly maintenance pass

- **LINK (11 links, 8 files):** people↔resources bidirectional — `people/_index` → `[[resources/_index|Resources]]` (mentors/relationships surface worthwhile books and tools; people linked every other domain but not resources; 1 link; 1 file) + `resources/_index` → `[[people/_index|People]]` (resources are often discovered through people; resources linked areas/projects/travel/sources/ideas/learning but not people; 1 link; 1 file; bidirectional now complete). IQL output-layer triangle — `concepts/Ingest Query Lint` Ingest section "updates relevant entity/concept pages" wording changed to link `[[entities/_index|entity]]` and `[[concepts/_index|concept]]` pages directly (IQL linked sources/_index but not the other two output catalogs; output-layer triangle now complete; 2 links; 1 file). Obsidian↔Wiki vs RAG — `entities/Obsidian` gains `[[Wiki vs RAG]]` in Role section (Wiki vs RAG named Obsidian as the wiki-side browser; reverse was never closed; added "This places Obsidian squarely on the wiki side of [[Wiki vs RAG]]"; 1 link; 1 file). sources/_index↔Three-Layer Architecture — `sources/_index` opening revised to "Sources are the raw layer of the [[Three-Layer Architecture]]" (sources described itself as an audit trail without linking the architecture it documents; 1 link; 1 file) + `concepts/Three-Layer Architecture` gains sentence after table: "The wiki layer's catalogs — [[sources/_index|source summaries]], [[concepts/_index|extracted concepts]], and [[entities/_index|entities]] — are the concrete output of this architecture" (3LA described the wiki layer without linking its concrete catalogs; 3 links; 1 file). Raspberry Cake + Thin Ribeye → people — `recipes/Raspberry Chocolate Cake` and `recipes/Thin Ribeye Recipes` both gain `[[people/_index|People]]` in See also (cooking is social; both trip-cluster pages linked every domain except people; 2 links; 2 files).
- **FLAG — stale date bump + bake warning (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-21 (58 days post-return)". Bake still `untested`.
- **DATE FIXES (9 files):** `wiki/people/_index.md` 2026-09-17→2026-09-21; `wiki/resources/_index.md` 2026-09-16→2026-09-21; `wiki/concepts/Ingest Query Lint.md` 2026-09-15→2026-09-21; `wiki/entities/Obsidian.md` 2026-08-31→2026-09-21; `wiki/sources/_index.md` 2026-09-20→2026-09-21; `wiki/concepts/Three-Layer Architecture.md` 2026-08-31→2026-09-21; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-20→2026-09-21; `wiki/recipes/Thin Ribeye Recipes.md` 2026-09-17→2026-09-21; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-20→2026-09-21.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-21]]

## [2026-09-20] librarian | Nightly maintenance pass

- **LINK (6 links, 6 files):** schema↔catalog bidirectional closure — `concepts/_index` → `[[meta/conventions|Conventions]]` (conventions listed concepts/ in its folder table; the reverse was absent; added "frontmatter schema and filing rules governing concept pages are in [[meta/conventions|Conventions]]" to footer; 1 link; 1 file). `entities/_index` → `[[meta/conventions|Conventions]]` (same gap for the entities catalog; added "frontmatter schema and entity_type conventions are in [[meta/conventions|Conventions]]"; 1 link; 1 file). `sources/_index` → `[[meta/conventions|Conventions]]` (the 5-step ingestion contract lives in conventions; sources/_index described itself as an "audit trail" but never linked the rules governing it; added "step-by-step ingestion contract is defined in [[meta/conventions|Conventions]]"; 1 link; 1 file). `recipes/_index` → `[[people/_index|People]]` (people/_index → recipes/_index was added 2026-09-16; the reverse direction — "cooking and meals are social" — was never closed; 1 link; 1 file). `entities/Andrej Karpathy` → `[[sources/_index|Sources]]` (entity page links the specific source page + concepts catalog; the sources catalog pointer was absent — he's the vault's only source author; added to "In this vault" section; 1 link; 1 file). `meta/maintenance/_index` → `[[hot]]` (hot already links to the archive; the reverse navigation was absent from the archive footer; added [[hot]] to footer nav strip; 1 link; 1 file).
- **FLAG — stale date bump + callout header fix (2 files):** `Raspberry Chocolate Cake` — body: "as of 2026-09-19 (56 days)" → "as of 2026-09-20 (57 days)"; callout header: "as of 2026-09-18" → "as of 2026-09-20" (header had lagged 1 day behind body since 2026-09-19 pass). `Seattle Trip 2026-07` — same fixes. Bake still `untested`.
- **DATE FIXES (9 files):** `wiki/concepts/_index.md` 2026-09-14→2026-09-20; `wiki/entities/_index.md` 2026-09-14→2026-09-20; `wiki/sources/_index.md` 2026-09-16→2026-09-20; `wiki/recipes/_index.md` 2026-09-16→2026-09-20; `wiki/entities/Andrej Karpathy.md` 2026-09-18→2026-09-20; `wiki/meta/maintenance/_index.md` 2026-09-19→2026-09-20; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-19→2026-09-20; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-19→2026-09-20; `wiki/index.md` 2026-09-19→2026-09-20.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-20]]

## [2026-09-19] librarian | Nightly maintenance pass

- **LINK (7 links, 5 files):** index.md Counts → `[[sources/_index|Sources]]` + `[[concepts/_index|Concepts]]` + `[[entities/_index|Entities]]` (3 links; Counts section used bare text "Sources: 1, Concepts: 6, Entities: 7" while the tables above used wikilinks; Counts row is the first health-scan target; all three count items now navigable directly to their catalogs; 1 file). areas/_index→sources/_index — bidirectional close (sources/_index already links to areas as a domain ingest produces pages for; the reverse was the last domain-index ↔ sources gap; added "Source ingestion...see [[sources/_index|Sources]] for the raw-to-wiki audit trail" to areas/_index footer; 1 link; 1 file). Three place entities → areas/_index (3 links; 3 files): `entities/Mount Rainier National Park` (hiking/outdoor fitness = health life area; parallel to Running Shoes + Thin Ribeye → areas, Sep 17), `entities/Olympic National Park` (multi-day wilderness hiking; closes park-entities ↔ areas gap for both Washington parks), `entities/Pike Place Market` (food market/produce sourcing → diet/health/lifestyle areas; parallel to Thin Ribeye + Baking + Raspberry Cake → areas Sep 17–18).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-19 (56 days post-return)". Bake still `untested`.
- **DATE FIXES (7 files):** `wiki/entities/Mount Rainier National Park.md` 2026-08-31→2026-09-19; `wiki/entities/Olympic National Park.md` 2026-08-31→2026-09-19; `wiki/entities/Pike Place Market.md` 2026-08-31→2026-09-19; `wiki/areas/_index.md` 2026-09-16→2026-09-19; `wiki/index.md` 2026-09-18→2026-09-19; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-18→2026-09-19; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-18→2026-09-19.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-19]]

## [2026-09-18] librarian | Nightly maintenance pass

- **LINK (6 links, 6 files):** Seattle Trip→areas — `travel/Seattle Trip 2026-07` gains `[[areas/_index|Areas]]` as a `**Life domains:**` bullet in Logistics (health/fitness decisions from trips; closes individual-trip ↔ areas gap; all trip-prep content nodes now have areas links). SBR→sources/_index — `projects/Second Brain Roadmap` Phase 1 bullet gains `[[sources/_index|source summary]]` (Phase 1 produced 3 knowledge catalog pages: concepts/_index + entities/_index were linked 2026-09-15; sources/_index was the absent third; three-catalog symmetry now complete). Karpathy entity→concepts/_index — `entities/Andrej Karpathy` Facts bullet gains `[[concepts/_index|Concepts]]` catalog link (he originated all 6 concepts individually listed; catalog pointer was absent). Baking→areas — `recipes/Baking - Berries and Moisture` See also gains `[[areas/_index|Areas]]` (baking/cooking techniques serve health, diet, lifestyle; parallel to Running Shoes + Thin Ribeye added Sep 17). Raspberry Cake→areas — `recipes/Raspberry Chocolate Cake` See also gains `[[areas/_index|Areas]]` (baking, social cooking, celebrations serve life-area domains; last trip-prep cluster page without an areas link). Index and Log→conventions — `concepts/Index and Log` closing paragraph gains `[[meta/conventions]]` (conventions is the schema layer that governs how index.md + log.md are updated; concept described the two-file pattern but never linked the rules that enforce it).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-18 (55 days post-return)". Bake still `untested`.
- **DATE FIXES (7 files):** `wiki/travel/Seattle Trip 2026-07.md` 2026-09-17→2026-09-18; `wiki/projects/Second Brain Roadmap.md` 2026-09-15→2026-09-18; `wiki/entities/Andrej Karpathy.md` 2026-09-13→2026-09-18; `wiki/recipes/Baking - Berries and Moisture.md` 2026-08-31→2026-09-18; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-17→2026-09-18; `wiki/concepts/Index and Log.md` 2026-08-31→2026-09-18; `wiki/index.md` 2026-09-17→2026-09-18.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-18]]

## [2026-09-17] librarian | Nightly maintenance pass

- **LINK (7 links, 4 files):** travel→areas+learning+ideas — `travel/_index` had been the destination of 6 new inbound links added over recent passes (areas→travel since 2026-07-21; ideas→travel + learning→travel both added 2026-09-16) but never sent traffic back; added `[[areas/_index|Areas]]` (health/lifestyle decisions from trips; closes areas↔travel bidirectional), `[[learning/_index|Learning]]` (trip discoveries → skills; closes learning↔travel bidirectional), and `[[ideas/_index|Ideas]]` (travel sparks; closes ideas↔travel bidirectional) to the travel/_index footer (3 links; 1 file). people→ideas+learning — `people/_index` was the destination for two links added 2026-09-16 (`ideas/_index` → people; `learning/_index` → people) but never sent traffic back; added `[[ideas/_index|Ideas]]` (conversations spark ideas; closes ideas↔people bidirectional) and `[[learning/_index|Learning]]` (relationships and mentors catalyze mastery; closes learning↔people bidirectional) to the people/_index footer (2 links; 1 file). Running Shoes→areas — `resources/Running Shoes - Flat Feet` serves the health/fitness life area directly; now links to `[[areas/_index|Areas]]` (1 link; 1 file). Thin Ribeye→areas — `recipes/Thin Ribeye Recipes` serves the diet/health life area directly; now links to `[[areas/_index|Areas]]` (1 link; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` and `Seattle Trip 2026-07` bake warnings bumped to "as of 2026-09-17 (54 days post-return)". Bake still `untested`.
- **DATE FIXES (7 files):** `wiki/travel/_index.md` 2026-09-06→2026-09-17; `wiki/people/_index.md` 2026-09-16→2026-09-17; `wiki/resources/Running Shoes - Flat Feet.md` 2026-08-31→2026-09-17; `wiki/recipes/Thin Ribeye Recipes.md` 2026-08-31→2026-09-17; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-16→2026-09-17; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-16→2026-09-17; `wiki/index.md` 2026-09-16→2026-09-17.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-17]]

## [2026-09-16] librarian | Nightly maintenance pass

- **LINK (12 links, 9 files):** areas↔recipes bidirectional — `areas/_index` → `[[recipes/_index|Recipes]]` (food/diet is among the most frequent life-area domains; areas/_index listed every other domain but not recipes; closes the most consequential missing domain cross-link in the vault; 1 link; 1 file) and `recipes/_index` → `[[areas/_index|Areas]]` (bidirectional close; 1 link; 1 file). index→IQL — `index.md` Counts section "Updated on each ingest" → "Updated on each [[Ingest Query Lint|ingest]]" (the master catalog never linked the operation that maintains it; 1 link; 1 file). sources→areas+projects — `sources/_index` added `[[areas/_index|Areas]]` (morning briefs route life-domain daily notes here) and `[[projects/_index|Projects]]` (foundational sources can spawn projects — Karpathy source spawned SBR) to the list of domains source ingestion populates directly; sources listed recipes/travel/resources but not areas or projects (2 links; 1 file). people→recipes — `people/_index` → `[[recipes/_index|Recipes]]` (cooking and meals are social; people listed areas/travel/projects/entities but not recipes; 1 link; 1 file). projects↔resources bidirectional — `projects/_index` → `[[resources/_index|Resources]]` (projects rely on tools and reference material; 1 link; 1 file) and `resources/_index` → `[[projects/_index|Projects]]` (bidirectional close; tools/guides are the working substrate of most project work; 1 link; 1 file). ideas→people+travel — `ideas/_index` → `[[people/_index|People]]` (ideas sparked by people/conversations) + `[[travel/_index|Travel]]` (travel discoveries generate sparks; 2 links; 1 file). learning→people+travel — `learning/_index` → `[[people/_index|People]]` (learn from relationships) + `[[travel/_index|Travel]]` (travel sparks new skills; 2 links; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-15, 52 days post-return)" → "(as of 2026-09-16, 53 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (11 files):** `wiki/areas/_index.md` 2026-09-10→2026-09-16; `wiki/recipes/_index.md` 2026-09-06→2026-09-16; `wiki/index.md` 2026-09-05→2026-09-16; `wiki/sources/_index.md` 2026-09-14→2026-09-16; `wiki/people/_index.md` 2026-09-14→2026-09-16; `wiki/projects/_index.md` 2026-09-14→2026-09-16; `wiki/resources/_index.md` 2026-09-14→2026-09-16; `wiki/ideas/_index.md` 2026-09-09→2026-09-16; `wiki/learning/_index.md` 2026-09-09→2026-09-16; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-15→2026-09-16; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-15→2026-09-16.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-16]]

## [2026-09-15] librarian | Nightly maintenance pass

- **LINK (5 links, 4 files):** IQL→sources/_index — `concepts/Ingest Query Lint` Ingest section: "writes a summary page" → "writes a [[sources/_index|source summary]] page" (the concept describing the Ingest operation named the output without linking where it lands; 1 link; 1 file). log→IQL — `log.md` header: "Chronological record of every operation" now "every [[Ingest Query Lint|Ingest · Query · Lint]] operation" (log records all three operations by name; the concept that names them was linked from every surrounding file — index.md, conventions, maintenance archive — but the log header itself never linked it; 1 link; 1 file). conventions→CKA — `meta/conventions` preamble: appended "building a [[Compounding Knowledge Artifact]] session by session" to the LLM Wiki Pattern sentence (conventions is the schema mechanism that builds the CKA; the preamble named the pattern and the source but not the artifact the pattern produces; CKA is reachable via LLM Wiki Pattern in 1 hop but the direct link fits the preamble's purpose; 1 link; 1 file). SBR→knowledge-layer catalogs — `projects/Second Brain Roadmap` Phase 1 bullet: "first ingest ([[Karpathy - LLM Wiki]])" → "first ingest ([[Karpathy - LLM Wiki]]) — produced [[concepts/_index|6 concept pages]] and [[entities/_index|4 entity pages]]" (SBR is the build-out plan; Phase 1 is when the knowledge layer was seeded; SBR linked individual concepts and entities but never their catalog indexes — the catalog links make the Phase 1 output directly navigable from the implementation plan; 2 links; 1 file). maintenance _index→IQL — `meta/maintenance/_index` opening: "Each pass audits the vault" → "Each pass implements the [[Ingest Query Lint|Lint]] operation — auditing the vault" (the archive IS the Lint record; naming the specific operation and linking it from the archive's own opening sentence closes the last gap between the concept and its living record; 1 link; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-14, 51 days post-return)" → "(as of 2026-09-15, 52 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (7 files):** `wiki/concepts/Ingest Query Lint.md` 2026-09-05→2026-09-15; `wiki/log.md` 2026-09-14→2026-09-15; `wiki/meta/conventions.md` 2026-09-10→2026-09-15; `wiki/projects/Second Brain Roadmap.md` 2026-09-09→2026-09-15; `wiki/meta/maintenance/_index.md` 2026-09-14→2026-09-15; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-14→2026-09-15; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-14→2026-09-15.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-15]]

## [2026-09-14] librarian | Nightly maintenance pass

- **LINK (6 files, 6 new wikilinks):** areas↔resources bidirectional close — `resources/_index` → `[[areas/_index|Areas]]` (`areas/_index` has linked to resources since 2026-07-15; resources indexed learning, travel, sources, ideas but never acknowledged areas as the primary destination of resource pages — a gear guide serves a life domain; 1 link; 1 file). projects↔people bidirectional close — `projects/_index` → `[[people/_index|People]]` (project collaborators and stakeholders accrete in people/; projects listed areas, learning, ideas, travel but not people — every active project involves people; 1 link; 1 file) and `people/_index` → `[[projects/_index|Projects]]` (closes the reverse; people linked areas and travel but not projects; 1 link; 1 file). Knowledge-layer indexes → overview orientation gap — `concepts/_index`, `entities/_index`, `sources/_index` each added `[[overview]]` (individual concept pages all gained overview links in the 2026-08-25 pass; their catalog/index pages lagged behind; added "these N pages form the foundational knowledge layer of [[overview|this vault]]" or equivalent to each; 3 links; 3 files; closes the last navigation gap between the knowledge-layer entry points and the vault front page).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-13, 50 days post-return)" → "(as of 2026-09-14, 51 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (8 files):** `wiki/resources/_index.md` 2026-09-13→2026-09-14; `wiki/projects/_index.md` 2026-09-13→2026-09-14; `wiki/people/_index.md` 2026-09-07→2026-09-14; `wiki/concepts/_index.md` 2026-09-10→2026-09-14; `wiki/entities/_index.md` 2026-09-10→2026-09-14; `wiki/sources/_index.md` 2026-09-05→2026-09-14; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-13→2026-09-14; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-13→2026-09-14.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-14]]

## [2026-09-13] librarian | Nightly maintenance pass

- **LINK (3 files, 3 new wikilinks):** entity↔implementation-artifacts triad close — `entities/Andrej Karpathy` "In this vault" → `[[meta/maintenance/_index|Maintenance archive]]` (the `sources/Karpathy - LLM Wiki` page links all three implementation artifacts: SBR + overview + archive; the Karpathy entity page's "In this vault" section mirrored only SBR + overview, leaving the archive absent; the author entity now has the full set — symmetry with the source page closed; 1 link; 1 file). Projects←→Ideas bidirectional close — `projects/_index` → `[[ideas/_index|Ideas]]` (`ideas/_index` promotes sparks to `[[projects/_index|Project]]`; the Projects index never acknowledged Ideas as its upstream origin; "projects often graduate from ideas" direction was the missing half; 1 link; 1 file). Resources←→Ideas bidirectional close — `resources/_index` → `[[ideas/_index|Ideas]]` (`ideas/_index` routes actionable sparks to `[[resources/_index|Resources]]`; the Resources index pointed back to sources, learning, and travel but not to ideas as origin; 1 link; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-12, 49 days post-return)" → "(as of 2026-09-13, 50 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (5 files):** `wiki/entities/Andrej Karpathy.md` 2026-08-31→2026-09-13; `wiki/projects/_index.md` 2026-09-04→2026-09-13; `wiki/resources/_index.md` 2026-09-06→2026-09-13; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-12→2026-09-13; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-12→2026-09-13.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-13]]

## [2026-09-12] librarian | Nightly maintenance pass

- **LINK (3 files, 4 new wikilinks):** overview↔Memex bidirectional close — `wiki/overview.md` intro → `[[Memex]]` (Memex entity page already linked to overview; the reverse was absent — the overview describes Karpathy's pattern without naming its historical ancestor; added "the modern realization of the [[Memex]] (Vannevar Bush, 1945)" to the opening paragraph; 1 link; 1 file). CKA→implementation gap — `concepts/Compounding Knowledge Artifact` closing paragraph → `[[Second Brain Roadmap]]` + `[[meta/maintenance/_index|Maintenance archive]]` (CKA is the concept; SBR is the staged build-out of that concept; the archive is the daily health ledger proving it; CKA's closing referenced overview and Karpathy but not the two operational artifacts; 2 links; 1 file). Log→sources navigation — `wiki/log.md` header → `[[sources/_index|Sources]]` (the log records every source ingest; the sources catalog is the direct cross-reference; the log header already linked to index, hot, maintenance archive, and conventions, but not to the one domain most directly populated by ingest operations; 1 link; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-11, 48 days post-return)" → "(as of 2026-09-12, 49 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (5 files):** `wiki/overview.md` 2026-09-08→2026-09-12; `wiki/concepts/Compounding Knowledge Artifact.md` 2026-08-31→2026-09-12; `wiki/log.md` 2026-09-11→2026-09-12; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-11→2026-09-12; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-11→2026-09-12.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-12]]

## [2026-09-11] librarian | Nightly maintenance pass

- **LINK (1 file, 2 new wikilinks):** source→output-catalogs bidirectional close — `sources/Karpathy - LLM Wiki` → `[[concepts/_index|Concepts]]` + `[[entities/_index|Entities]]` (the 2026-09-10 pass added concepts/_index → Karpathy source and entities/_index → Karpathy source; the reverse was missing — the source page describes "the ideas are broken out into linked concept pages" without pointing to the concepts catalog, and mentions entities via the structure section without pointing to the entities catalog; added "This source produced the [[concepts/_index|6 concept pages]] and [[entities/_index|4 of the 7 entity pages]] currently in the vault" to the Relevance section; closes the bidirectional introduced yesterday; 2 links; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-10, 47 days post-return)" → "(as of 2026-09-11, 48 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (3 files):** `wiki/sources/Karpathy - LLM Wiki.md` 2026-09-05→2026-09-11; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-10→2026-09-11; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-10→2026-09-11.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-11]]

## [2026-09-10] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** areas↔SBR bidirectional close — `areas/_index` → `[[Second Brain Roadmap]]` (yesterday's pass added SBR → areas; the reverse was missing — Phase 3 morning briefs route life-domain content into Areas, SBR documents that plan; 1 link). conventions↔SBR bidirectional close — `meta/conventions` → `[[Second Brain Roadmap]]` (SBR → conventions existed since 2026-07-10; conventions linked to overview and maintenance archive but not to the staged build-out it governs; 1 link). Knowledge-provenance chain — `concepts/_index` → `[[Karpathy - LLM Wiki]]` (all 6 concept pages produced by this single source; footer linked to sources/_index but not to the specific origin; 1 link). `entities/_index` → `[[Karpathy - LLM Wiki]]` (same gap on entities side — 4 of 7 entity pages produced by this source; named which four in the footer; 1 link).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-09, 46 days post-return)" → "(as of 2026-09-10, 47 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (6 files):** `wiki/areas/_index.md` 2026-09-03→2026-09-10; `wiki/meta/conventions.md` 2026-09-05→2026-09-10; `wiki/concepts/_index.md` 2026-09-03→2026-09-10; `wiki/entities/_index.md` 2026-09-03→2026-09-10; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-09→2026-09-10; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-09→2026-09-10.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-10]]

## [2026-09-09] librarian | Nightly maintenance pass

- **LINK (6 files, 6 new wikilinks):** log↔hot bidirectional — `log.md` header never linked to `[[hot]]` despite hot consistently linking back to log; the two companion meta-files now fully cross-reference each other (1 link; 1 file). learning↔sources bidirectional close — `learning/_index` → `[[sources/_index|Sources]]` (2026-09-03 pass added sources→learning; reverse was absent — skills arise from ingested sources; 1 link). ideas↔concepts bidirectional close — `ideas/_index` → `[[concepts/_index|Concepts]]` (concepts/_index already noted "concepts can spark ideas"; reverse was absent; 1 link). trip-to-people close — `Seattle Trip 2026-07` → `[[people/_index|People]]` (trip mentions Kashiba/Pink Door reservations; travel/_index→people exists; trip page itself never linked; added logistics bullet; 1 link). archive→index navigation — `meta/maintenance/_index` footer → `[[index]]` (index already lists the archive in its System section; archive never linked back to the catalog it's indexed in; 1 link). SBR Phase 3 → [[areas/_index|Areas]] — morning brief (weather/markets/sports) creates life-domain daily notes; Areas is where that content accretes; Phase 3 bullet never pointed there (1 link; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-08, 45 days post-return)" → "(as of 2026-09-09, 46 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (7 files):** `wiki/log.md` 2026-09-08→2026-09-09; `wiki/learning/_index.md` 2026-09-04→2026-09-09; `wiki/ideas/_index.md` 2026-09-03→2026-09-09; `wiki/travel/Seattle Trip 2026-07.md` 2026-09-08→2026-09-09; `wiki/meta/maintenance/_index.md` 2026-09-08→2026-09-09; `wiki/projects/Second Brain Roadmap.md` 2026-09-07→2026-09-09; `wiki/recipes/Raspberry Chocolate Cake.md` 2026-09-08→2026-09-09.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-09]]

## [2026-09-08] librarian | Nightly maintenance pass

- **LINK (2 files, 4 new wikilinks):** knowledge-layer navigation gap — `wiki/overview.md` "Where things live" paragraph used backtick code spans for `sources/`, `concepts/`, `entities/`; the parallel "How it works" Step 2 already wikilinks them, but readers in the "Where things live" section couldn't navigate directly; converted all three to `[[sources/_index|sources/]]`, `[[concepts/_index|concepts/]]`, `[[entities/_index|entities/]]` (3 links; 1 file). LLM Wiki Pattern gap — `concepts/LLM Wiki Pattern` "Implemented here via" list named 6 implementation artifacts but omitted the [[meta/maintenance/_index|Maintenance archive]], which is the daily proof the Lint operation (the third of Ingest Query Lint) runs in this vault; added as final bullet (1 link; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "(as of 2026-09-07, 44 days post-return)" → "(as of 2026-09-08, 45 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (4 files):** `wiki/overview.md` 2026-09-04→2026-09-08; `concepts/LLM Wiki Pattern` 2026-08-31→2026-09-08; `recipes/Raspberry Chocolate Cake` 2026-09-07→2026-09-08; `travel/Seattle Trip 2026-07` 2026-09-07→2026-09-08.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-08]]

## [2026-09-07] librarian | Nightly maintenance pass

- **LINK (2 files, 2 new wikilinks):** people↔infrastructure gap — `people/_index` → `[[Second Brain Roadmap]]` (the "scheduler will read this for reminders" sentence referenced Phase 3 of the SBR without naming it; People is the data layer for the reminder system, SBR is the infrastructure roadmap that builds it; 1 link); `projects/Second Brain Roadmap` → `[[people/_index|People]]` (bidirectional close: Phase 3 reminders will read People entries as the scheduler matures; SBR described the reminder loop without pointing to where per-person data lands; 1 link).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning callout "(as of 2026-09-06)" → "(as of 2026-09-07)"; "(43 days post-return)" → "(44 days post-return)"; `Seattle Trip 2026-07` warning same. Bake still `untested`.
- **DATE FIXES (4 files):** `recipes/Raspberry Chocolate Cake` 2026-09-06→2026-09-07; `travel/Seattle Trip 2026-07` 2026-09-06→2026-09-07; `people/_index` 2026-07-22→2026-09-07; `projects/Second Brain Roadmap` 2026-09-05→2026-09-07.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-07]]

## [2026-09-06] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** domain-index → sources bidirectional gap — `sources/_index` links to `[[recipes/_index|Recipes]]`, `[[travel/_index|Travel]]`, `[[resources/_index|Resources]]` (added 2026-09-05) but none of those indexes linked back to Sources; closing the bidirectional loop: `recipes/_index` footer → `[[sources/_index|Sources]]` ("recipes and techniques are often produced by source ingestion"; 1 link); `travel/_index` footer → `[[sources/_index|Sources]]` ("trip itineraries produced via `/brain` research originate in Sources"; 1 link); `resources/_index` footer → `[[sources/_index|Sources]]` ("resource pages can be produced by source ingestion"; 1 link). Operations-manifest gap — `log.md` header → `[[meta/conventions]]` ("operations follow the format and mandate in meta/conventions"; the log IS the record the conventions mandate but never linked back to the rulebook; 1 link).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning callout header "(2026-09-04)" → "(as of 2026-09-06)"; body "(42 days post-return)" → "(43 days post-return)"; `Seattle Trip 2026-07` warning callout header "(as of 2026-09-04)" → "(as of 2026-09-06)"; body "(42 days post-return)" → "(43 days post-return)". Bake still `untested`.
- **DATE FIXES (3 files):** `recipes/_index` 2026-07-19→2026-09-06; `travel/_index` 2026-08-25→2026-09-06; `resources/_index` 2026-07-19→2026-09-06 (all modified today by new links).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-06]]

## [2026-09-05] librarian | Nightly maintenance pass

- **LINK (5 files, 7 new wikilinks):** lint-loop closure — `concepts/Ingest Query Lint` Lint section → `[[meta/maintenance/_index|Maintenance archive]]` (concept page now points from the operation definition to its running record; 1 link); `sources/Karpathy - LLM Wiki` "Relevance to this vault" → `[[meta/maintenance/_index|Maintenance archive]]` (blueprint → implementation; 1 link); `meta/conventions` preamble → `[[meta/maintenance/_index|Maintenance archive]]` (schema file now links to where its maintenance passes are recorded; 1 link); `projects/Second Brain Roadmap` footer → `[[meta/maintenance/_index|Maintenance archive]]` (roadmap ↔ health record; 1 link). Domain-output gap — `sources/_index` footer extended: "sources produce Concepts and Entities" was incomplete — ingest also produces domain pages; added `[[recipes/_index|Recipes]]`, `[[travel/_index|Travel]]`, `[[resources/_index|Resources]]` (3 links; 1 file).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "2026-09-04 (41 days)" → "2026-09-05 (42 days)"; `Seattle Trip 2026-07` warning same; bake still `untested`.
- **DATE FIXES (5 files):** five `_index` files had 2026-09-03 content edits with no date bump — corrected: `areas/_index` 2026-07-21→2026-09-03; `concepts/_index` 2026-07-18→2026-09-03; `entities/_index` 2026-07-18→2026-09-03; `ideas/_index` 2026-07-22→2026-09-03; `sources/_index` 2026-07-22→2026-09-05.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-05]]

## [2026-09-04] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** system-layer navigation completion — `overview.md` → `[[meta/maintenance/_index|Maintenance archive]]` (front page listed index/hot/log/conventions as system entry points but never the maintenance archive, which now has 37+ structured daily reports; all major system pages now reachable from the front page; 1 link); `projects/_index` → `[[learning/_index|Learning]]` (footer now disambiguates: "active skill-building without a finish line belongs in Learning — not Projects"; 1 link); `learning/_index` → `[[projects/_index|project]]` (disambiguation now reads: "a mastered skill can evolve into a project when there's a clear outcome and finish line"; closes the last missing domain-index bidirectional pair in the vault; 1 link); `hot.md` → `[[meta/maintenance/_index|Maintenance archive]]` (hot linked to individual daily reports and the log but not the archive index; added to the counts footer line; 1 link).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "2026-09-03 (40 days)" → "2026-09-04 (41 days)"; `Seattle Trip 2026-07` warning same; bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-04]]

## [2026-09-03] librarian | Nightly maintenance pass

- **LINK (6 files, 6 new wikilinks):** knowledge-layer cross-nav — `log.md` header → `[[meta/maintenance/_index|Maintenance archive]]` (log now cross-links to its structured counterpart); `areas/_index` → `[[travel/_index|Travel]]` (travel carved from areas/projects, now noted in areas footer); `ideas/_index` → `[[resources/_index|Resources]]` (ideas that turn actionable often produce a resource pointer); `sources/_index` → `[[learning/_index|Learning]]` (a source can trigger active skill acquisition beyond concept extraction); `concepts/_index` → `[[ideas/_index|Ideas]]` (concepts can spark half-formed applications worth developing); `entities/_index` → `[[travel/_index|Travel]]` (place entities connect to travel when visited on trips — as [[Mount Rainier National Park]], [[Olympic National Park]], and [[Pike Place Market]] do).
- **FLAG — stale date bump (2 files):** `Raspberry Chocolate Cake` warning "2026-09-02 (39 days)" → "2026-09-03 (40 days)"; `Seattle Trip 2026-07` warning same; bake still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-09-03]]

## [2026-09-02] librarian | Nightly maintenance pass

- **LINK (32 files, 32 new wikilinks):** footer navigation sweep — all 32 maintenance report files from 2026-06-28 through 2026-08-30 lacked the standard footer `_← [[log]] · [[meta/maintenance/_index|Maintenance archive]]_`; every report now links back to the archive and the log. Closes the last navigation gap in the maintenance layer: historical reports were orphaned from the archive once you opened them.
- **STRUCTURE (1 file, 26 entries annotated):** `meta/maintenance/_index.md` — 23 bare-link entries in the 2026-07 section and 3 in the 2026-06 section now have one-line summaries matching the 2026-08 format (theme, link count, key flag); archive is a scannable changelog from day 1 onward.
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning bumped 2026-09-01 → 2026-09-02 (39 days post-return, bake still `untested`); `Seattle Trip 2026-07` warning bumped same.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **DATE FIXES:** `wiki/overview.md` 2026-07-21 → 2026-09-02 (cosmetically stale; content accurate).
- **Report:** [[meta/maintenance/2026-09-02]]

## [2026-09-01] librarian | Nightly maintenance pass

- **STRUCTURE (1 new file):** `meta/maintenance/_index.md` created — 30+ daily librarian reports had no catalog; now listed grouped by month with one-line summaries for recent passes; linked from `index.md` System section.
- **LINK (4 files, 8 new wikilinks):** hot.md — Telegram bot/Phase 2 and media parsing → `[[Second Brain Roadmap]]` (2 links); "Pike Place city day" and "at Pike Place (Jul 21)" → `[[Pike Place Market]]` (2 links); Phase 4 note → `[[Second Brain Roadmap]]` (1 link). index.md — `[[meta/maintenance/_index|Maintenance]]` added to System section (1 link). meta/maintenance/2026-08-31 — footer `← [[log]] · [[meta/maintenance/_index|Maintenance archive]]` (2 links). Bonus: `Seattle Trip 2026-07` bake warning "Pike Place" → `[[Pike Place Market]]` (1 link, folded into the date-bump).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning bumped 2026-08-31 → 2026-09-01 (38 days post-return, bake still `untested`); `Seattle Trip 2026-07` warning bumped same.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **Report:** [[meta/maintenance/2026-09-01]]

## [2026-08-31] librarian | Nightly maintenance pass

- **LINK (20 files, 22 new wikilinks):** domain _index back-link sweep — the structural gap where every `_index` links *to* its content pages but no content page linked *back* to its domain index; adds a direct "go up" back-link to every content page: concepts (6 pages → `[[concepts/_index|Concepts]]`); PKM entities — `Andrej Karpathy`, `Obsidian`, `Memex`, `qmd` → `[[entities/_index|Entities]]`; travel entities — `Mount Rainier National Park`, `Olympic National Park`, `Pike Place Market` → `[[entities/_index|Entities]]` + `[[travel/_index|Travel]]` (2 links each); source — `Karpathy - LLM Wiki` → `[[sources/_index|Sources]]`; recipes — all 3 pages → `[[recipes/_index|Recipes]]`; `Running Shoes - Flat Feet` → `[[resources/_index|Resources]]`; `Second Brain Roadmap` → `[[projects/_index|Projects]]`; `Seattle Trip 2026-07` → `[[travel/_index|Travel]]` (22 links; 20 files).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning bumped 2026-08-30 → 2026-08-31 (37 days post-return, bake still `untested`); `Seattle Trip 2026-07` warning bumped same.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **DATE FIXES (20 files):** all modified content files stamped 2026-08-31.
- **Report:** [[meta/maintenance/2026-08-31]]

## [2026-08-30] librarian | Nightly maintenance pass

- **LINK (1 file, 5 new wikilinks):** conventions folder-list completion — the 2026-08-29 pass linked 6 folder names (`areas/`, `projects/`, `recipes/`, `people/`, `ideas/`, `resources/`) and claimed "the conventions folder list is fully navigable for the first time"; audit reveals the claim was premature — `travel/`, `learning/`, `sources/`, `concepts/`, `entities/` still had bare bold folder names; the 2026-07-17 pass had only added links WITHIN those descriptions (e.g., `travel/` description → `[[entities/_index|entities/]]`; `learning/` description → `[[concepts/_index|concepts/]]`; the three ingestion-layer descriptions → `[[Ingest Query Lint|ingestion]]`) but the folder NAME itself was never linked; all 5 corrected: `**[[travel/_index|travel/]]**`, `**[[learning/_index|learning/]]**`, `**[[sources/_index|sources/]]**`, `**[[concepts/_index|concepts/]]**`, `**[[entities/_index|entities/]]**` — conventions Folders section now genuinely fully navigable (5 links; 1 file).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning bumped 2026-08-29 → 2026-08-30 (36 days post-return, bake still `untested`); `Seattle Trip 2026-07` warning bumped same.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **DATE FIXES (5 files):** `meta/conventions` 2026-08-29→2026-08-30; `recipes/Raspberry Chocolate Cake` 2026-08-29→2026-08-30; `travel/Seattle Trip 2026-07` 2026-08-29→2026-08-30; `wiki/index.md` 2026-08-28→2026-08-30; `wiki/log.md` 2026-08-29→2026-08-30.
- **Report:** [[meta/maintenance/2026-08-30]]

## [2026-08-29] librarian | Nightly maintenance pass

- **LINK (1 file, 6 new wikilinks):** conventions folder-list completeness — 6 domain folders (`areas/`, `projects/`, `recipes/`, `people/`, `ideas/`, `resources/`) had bold folder names with no wikilink; prior passes (2026-07-17) linked `travel/`, `learning/`, `sources/`, `concepts/`, `entities/` but left these 6 bare; now each links its `_index` (`[[areas/_index|areas/]]`, `[[projects/_index|projects/]]`, `[[recipes/_index|recipes/]]`, `[[people/_index|people/]]`, `[[ideas/_index|ideas/]]`, `[[resources/_index|resources/]]`) — the conventions folder list is fully navigable for the first time (6 links; 1 file).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning "2026-08-28 (34 days)" → "2026-08-29 (35 days)"; `Seattle Trip 2026-07` warning "as of 2026-08-28 (34 days)" → "as of 2026-08-29 (35 days)"; post-trip bake remains `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **DATE FIXES (3 files):** `meta/conventions` 2026-08-27→2026-08-29; `recipes/Raspberry Chocolate Cake` 2026-08-28→2026-08-29; `travel/Seattle Trip 2026-07` 2026-08-28→2026-08-29.
- **Report:** [[meta/maintenance/2026-08-29]]

## [2026-08-28] librarian | Nightly maintenance pass

- **LINK (2 files, 2 new wikilinks):** hot-cache navigation gap — `wiki/hot.md` → `[[overview]]` (hot cache is the "where were we?" entry point but had no direct link to current vault state; "Current vault state: [[overview]]" added to Key Recent Facts; 1 link); wiki-answer reading interface — `Wiki vs RAG` → `[[Obsidian]]` ("You read it (in [[Obsidian]]); the LLM writes it" — division-of-labor sentence named the LLM's role without naming the human's reading tool; Obsidian is what you use to navigate the compiled synthesis; 1 link).
- **FLAG — stale date bumps (2 files):** `Raspberry Chocolate Cake` warning callout "2026-08-25" → "2026-08-28" (34 days since Jul 25 trip return; bake remains `untested`); `Seattle Trip 2026-07` warning "as of 2026-08-25" → "as of 2026-08-28" (same; post-trip bake still pending).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-08-28]]

## [2026-08-27] librarian | Nightly maintenance pass

- **LINK (3 files, 4 new wikilinks):** bidirectional close for the Baking↔Parks gap — `Baking - Berries and Moisture` → `[[Mount Rainier National Park]]` (parks added links to Baking on 2026-08-26; reverse was absent; Wednesday Rainier visit (Jul 22) is the day after the Pike Place sourcing that determines the fresh-vs-frozen decision; 1 link); `Baking - Berries and Moisture` → `[[Olympic National Park]]` (same gap; Washington raspberries were sourced at Pike Place two days before the Olympic leg; the post-trip bake timing follows the full trip; 1 link). Schema-layer round-trip — `meta/conventions` → `[[overview]]` (conventions is the schema file that governs the entire vault; it named the Three-Layer Architecture, LLM Wiki Pattern, and Karpathy source but never linked to the living vault it describes; "The vault this schema governs is at [[overview]]" added to preamble; 1 link). Operations-log round-trip — `wiki/log.md` → `[[overview]]` (the chronological operations record never linked to the vault state those operations are building; "The vault these operations build is at [[overview]]" added to header; 1 link).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **Report:** [[meta/maintenance/2026-08-27]]

## [2026-08-26] librarian | Nightly maintenance pass

- **LINK (5 files, 5 new wikilinks):** PKM concept→vault closes — `Compounding Knowledge Artifact` → `[[overview]]` (closing sentence named the Memex realization without pointing to the living vault; all 6 PKM concepts now link overview; 1 link); `Ingest Query Lint` → `[[overview]]` (loop that builds the vault never linked the vault; appended to closing paragraph; 1 link); `Index and Log` → `[[overview]]` (navigation pattern for the vault never linked the vault being navigated; inserted before citation; 1 link). Trip-prep cluster completion — `Mount Rainier National Park` → `[[Baking - Berries and Moisture]]` (park linked to 5 of 6 trip-prep items; Baking is the technique page behind the raspberry cake sourced the day before this visit; 1 link); `Olympic National Park` → `[[Baking - Berries and Moisture]]` (same gap; fresh-raspberry technique governs the Pike Place purchase two days before the Olympic leg; 1 link).
- **FLAG — park entities trip-complete:** `Mount Rainier National Park` "Used in" updated to "completed Wed Jul 22, 2026 (Paradise / Skyline Trail)"; stub note updated to "visited Jul 22, 2026 — extend with trail notes and photos." `Olympic National Park` "Used in" updated to "completed Thu–Fri Jul 23–24, 2026"; stub note updated to "visited Jul 23–24, 2026: Hurricane Ridge → Lake Crescent → Sol Duc Falls → Port Angeles → Hoh Rainforest → Ruby Beach — extend with trail notes."
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **DATE FIXES (5 files):** `concepts/Compounding Knowledge Artifact` 2026-07-05→2026-08-26; `concepts/Ingest Query Lint` 2026-07-08→2026-08-26; `concepts/Index and Log` 2026-07-09→2026-08-26; `entities/Mount Rainier National Park` 2026-07-19→2026-08-26; `entities/Olympic National Park` 2026-07-19→2026-08-26.
- **Report:** [[meta/maintenance/2026-08-26]]

## [2026-08-25] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** concept→vault forward links — `LLM Wiki Pattern` → `[[overview]]` ("It is the operating model of this entire vault" now links the vault's front page; 1 link); `Three-Layer Architecture` → `[[overview]]` ("In this vault" section listed Obsidian, qmd, and Second Brain Roadmap but not the current vault state; added to Implementation bullet; 1 link); `Memex` → `[[overview]]` (closing paragraph named Second Brain Roadmap for the build plan but not the living vault state; "and [[overview]] for where it stands today" appended; 1 link); `qmd` → `[[overview]]` ("Status for this vault" noted Phase 4 is next per SBR but never linked the current vault state; 1 link).
- **FLAG — Seattle trip complete:** `Seattle Trip 2026-07` status `active` → `completed`; action items callout updated from "Day 3 of 5: Olympic Peninsula (Thu Jul 23)" to "Trip complete — returned Sat Jul 25, 2026" with full 5-day summary. Added post-trip bake warning callout (fresh raspberries sourced Jul 21; bake planned after return; status unknown as of 2026-08-25). `travel/_index` status `_active_` → `_complete_`.
- **FLAG — post-trip bake pending:** `Raspberry Chocolate Cake` — added `[!warning]` callout: raspberries sourced at Pike Place Jul 21; trip returned Jul 25; bake planned but status unknown as of 2026-08-25; page still `untested`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted.
- **DATE FIXES (8 files):** `concepts/LLM Wiki Pattern` 2026-07-02→2026-08-25; `concepts/Three-Layer Architecture` 2026-07-07→2026-08-25; `entities/Memex` 2026-07-18→2026-08-25; `entities/qmd` 2026-07-07→2026-08-25; `travel/Seattle Trip 2026-07` 2026-07-23→2026-08-25; `travel/_index` 2026-07-22→2026-08-25; `recipes/Raspberry Chocolate Cake` 2026-07-19→2026-08-25; `wiki/index.md` 2026-07-23→2026-08-25; `wiki/log.md` 2026-07-23→2026-08-25.
- **Report:** [[meta/maintenance/2026-08-25]]

## [2026-07-23] librarian | Nightly maintenance pass

- **LINK (2 files, 2 new wikilinks):** `Andrej Karpathy` → `[[overview]]` ("In this vault" section linked [[Second Brain Roadmap]] for the build plan but not the current vault state; overview is the living realization of his pattern; 1 link); `Obsidian` → `[[overview]]` ("In this setup" section is vault-specific and linked the build plan but not the current vault overview; 1 link). Note: `Second Brain Roadmap` Phase 1.5 already had `[[Obsidian]]` — no change needed.
- **FLAG — trip Day 3:** `Seattle Trip 2026-07` callout updated from "Day 2 of 5: Mount Rainier day (Wed Jul 22)" → "Day 3 of 5: Olympic Peninsula (Thu Jul 23)". Olympic day 1 logistics: Hurricane Ridge → Lake Crescent (Marymere Falls) → Sol Duc Falls → overnight Port Angeles.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. No new categories warranted (vault still well within existing domain coverage).
- **DATE FIXES (5 files):** `entities/Andrej Karpathy` 2026-07-05→2026-07-23; `entities/Obsidian` 2026-07-12→2026-07-23; `travel/Seattle Trip 2026-07` 2026-07-22→2026-07-23; `projects/Second Brain Roadmap` 2026-07-20→2026-07-23; `wiki/index.md` 2026-07-22→2026-07-23; `wiki/log.md` 2026-07-22→2026-07-23.
- **Report:** [[meta/maintenance/2026-07-23]]

## [2026-07-22] librarian | Nightly maintenance pass

- **LINK (6 files, 5 new wikilinks):** trip-prep cluster bidirectional close — `Running Shoes - Flat Feet` → `[[Baking - Berries and Moisture]]` (Baking→Running Shoes was added 2026-07-21; reverse was the last missing edge in the 4-node trip-prep quad; all 6 inter-pair edges now bidirectional; 1 link). People↔Travel bidirectional close — `people/_index` → `[[travel/_index|Travel]]` (trip-specific contacts, travel companions, and restaurant reservations are travel context; people/_index linked areas and entities but not travel — added to disambiguation note; 1 link); `travel/_index` → `[[people/_index|People]]` (trip planning involves people; travel index had no pointer to where trip-specific relationship context lands; 1 link). Ideas↔Sources bidirectional close — `ideas/_index` → `[[sources/_index|Sources]]` (ideas are often sparked by ingested sources; ideas/_index had no path back to where raw material lives; added to disambiguation note; 1 link); `sources/_index` → `[[ideas/_index|Ideas]]` (sources produce concepts and entities but can also spark half-formed ideas; reverse of ideas→sources; 1 link).
- **FLAG — trip Day 2:** `Seattle Trip 2026-07` callout updated from "TODAY is departure day (Jul 21, 2026)" → "Day 2 of 5 — Mount Rainier day (Wed Jul 22, 2026)". `travel/_index` Seattle Trip entry status: `_planning_` → `_active_`.
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed.
- **DATE FIXES (8 files):** `resources/Running Shoes - Flat Feet` 2026-07-16→2026-07-22; `ideas/_index` 2026-07-18→2026-07-22; `sources/_index` 2026-07-18→2026-07-22; `people/_index` 2026-07-21→2026-07-22; `travel/_index` 2026-07-20→2026-07-22; `travel/Seattle Trip 2026-07` 2026-07-21→2026-07-22; `wiki/index.md` 2026-07-21→2026-07-22; `wiki/log.md` 2026-07-21→2026-07-22.
- **Report:** [[meta/maintenance/2026-07-22]]

## [2026-07-21] librarian | Nightly maintenance pass

- **LINK (5 files, 5 new wikilinks):** trip-prep quad last edge — `Baking - Berries and Moisture` → `[[Running Shoes - Flat Feet]]` (the trip-prep cluster forms a quad: Thin Ribeye, Running Shoes, Raspberry Cake, Baking - Berries; all 5 inter-pair edges existed except Baking → Running Shoes; both are Tue Jul 21 Pike Place day-1 logistics decisions for the same Seattle trip — 1 link). Front-page knowledge-layer links — `overview.md` "How it works" step 2 described "a source summary, plus any concepts, entities…" as bare text; now `[[sources/_index|source summary]]` + `[[concepts/_index|concepts]]` + `[[entities/_index|entities]]` — the front page describes the knowledge layer without linking to it; 3 links). Domain index bidirectional closes — `areas/_index` → `[[ideas/_index|Ideas]]` (ideas → areas existed: "Ideas that grow into ongoing life domains belong in Areas"; reverse was absent; 1 link); `people/_index` → `[[areas/_index|Areas]]` (areas → people existed: "intersect with People"; reverse was absent; relationships live inside life domains; 1 link).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed.
- **FLAG — trip status:** `Seattle Trip 2026-07` status updated `planning` → `active`; departure callout updated from "1 day to departure (TOMORROW)" to "TODAY is departure day (Jul 21, 2026)". Trip is now underway.
- **DATE FIXES (7 files):** `travel/Seattle Trip 2026-07` 2026-07-20→2026-07-21; `recipes/Baking - Berries and Moisture` 2026-07-18→2026-07-21; `wiki/overview.md` 2026-07-18→2026-07-21; `wiki/areas/_index.md` 2026-07-18→2026-07-21; `wiki/people/_index.md` 2026-07-16→2026-07-21; `wiki/index.md` 2026-07-20→2026-07-21; `wiki/log.md` 2026-07-20→2026-07-21.
- **Report:** [[meta/maintenance/2026-07-21]]

## [2026-07-20] librarian | Nightly maintenance pass

- **LINK (4 files, 3 new wikilinks):** source→vault bidirectional closes — `Second Brain Roadmap` → `[[overview]]` (SBR is the build-out plan; overview is the current vault state; overview→SBR existed since 2026-07-06; SBR→overview was absent — now added to intro: "For the current state of the vault, see [[overview]]"; 1 link); `Karpathy - LLM Wiki` source → `[[overview]]` (source essay is the blueprint; overview is the living realization it produced; overview→source existed since initial ingest; source's "Relevance to this vault" section linked to SBR but not to the current vault state — now added inline: "and [[overview]] for the current state of the vault"; 1 link). Domain index reverse close — `travel/_index` → `[[projects/_index|Projects]]` (projects/_index already noted "(Trips live under [[travel/_index|Travel]])" since the travel carve-out; travel/_index footer linked to recipes and resources but not back to projects despite the lineage; added to footer note; 1 link).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed.
- **FLAG — CRITICAL:** Seattle trip warning updated 1→TOMORROW (today 2026-07-20, departure 2026-07-21). Updated `Seattle Trip 2026-07` warning callout to "1 day to departure (Jul 21 — TOMORROW)" with last-chance urgency. Rental car, Port Angeles lodging, Kashiba/Pink Door reservations remain open — **book tonight**.
- **DATE FIXES (5 files):** `projects/Second Brain Roadmap` 2026-07-13→2026-07-20; `sources/Karpathy - LLM Wiki` 2026-07-04→2026-07-20; `travel/_index` 2026-07-19→2026-07-20; `travel/Seattle Trip 2026-07` 2026-07-19→2026-07-20; `wiki/index.md` 2026-07-19→2026-07-20.
- **Report:** [[meta/maintenance/2026-07-20]]

## [2026-07-19] librarian | Nightly maintenance pass

- **LINK (6 files, 8 new wikilinks):** trip cluster last edges — `Mount Rainier National Park` → `[[Raspberry Chocolate Cake]]` (Rainier is visited Wed Jul 22; raspberries sourced at Pike Place the day before; post-trip bake on return — only park entity in the 8-node trip cluster not yet linked to the cake; 1 link); `Olympic National Park` → `[[Raspberry Chocolate Cake]]` (same logic — Olympic is Thu–Fri Jul 23–24, the later leg; post-trip bake timing follows the full trip including this; 1 link); `Raspberry Chocolate Cake` → `[[Mount Rainier National Park]]` + `[[Olympic National Park]]` (bidirectional close; cake page was missing direct nav to the park destinations of the trip during which raspberries are sourced — navigable via Seattle Trip but not directly; 2 links). Domain index cross-nav — `travel/_index` → `[[recipes/_index|Recipes]]` + `[[resources/_index|Resources]]` (travel index listed trip pages and entity destinations but had no pointer to the domain indexes where trip food prep and trip gear live; trip food prep = Thin Ribeye + Raspberry Cake in recipes; trip gear = Running Shoes in resources; 2 links); `recipes/_index` → `[[travel/_index|Travel]]` (closing the reverse — recipes listed learning but not the travel domain where trip-specific sourcing/prep lives; Pike Place sourcing is the explicit connection; 1 link); `resources/_index` → `[[travel/_index|Travel]]` (Running Shoes - Flat Feet is trip gear; resources index had no pointer to where that trip context lives; 1 link).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 3→2 days (today 2026-07-19, departure 2026-07-21 = 2 days). Rental car, Port Angeles lodging, Kashiba/Pink Door reservations — **book now, these are critical path items 2 days from departure**.
- **DATE FIXES (8 files):** `entities/Mount Rainier National Park` 2026-07-07→2026-07-19; `entities/Olympic National Park` 2026-07-07→2026-07-19; `recipes/Raspberry Chocolate Cake` 2026-07-16→2026-07-19; `travel/_index` 2026-07-09→2026-07-19; `recipes/_index` 2026-07-14→2026-07-19; `resources/_index` 2026-07-15→2026-07-19; `travel/Seattle Trip 2026-07` 2026-07-18→2026-07-19; `wiki/index.md` 2026-07-18→2026-07-19.
- **Report:** [[meta/maintenance/2026-07-19]]

## [2026-07-18] librarian | Nightly maintenance pass

- **LINK (10 files, 15 new wikilinks):** domain overview completeness — `overview.md` opening sentence listed "work, finance" as bare text and omitted three vault folders entirely; now all nine top-level domains linked: `[[areas/_index|areas]]` + `[[people/_index|people]]` + `[[resources/_index|resources]]` (3 links); knowledge-layer triangle bidirectional close — `sources/_index` → `[[concepts/_index|Concepts]]` + `[[entities/_index|Entities]]` (audit trail was one-directional; sources produce these; 2 links); `concepts/_index` ↔ `entities/_index` (co-produced in same ingest pass; neither linked the other; 2 links); Memex → `[[Index and Log]]` (Memex is about navigable associative trails; IaL is the vault's navigation implementation; missing from the "modern realization" paragraph; 1 link); domain cross-navigation — `learning/_index` → `[[areas/_index]]` + `[[ideas/_index]]` (skills serve life areas; ideas become learning; 2 links); `ideas/_index` → `[[learning/_index]]` (bidirectional; 1 link); `areas/_index` → `[[people/_index]]` + `[[resources/_index]]` (relationships and tools live inside life areas; 2 links); baking↔trip cluster last open edge — `Baking - Berries and Moisture` ↔ `Seattle Trip 2026-07` (Tue Jul 21 Pike Place is when fresh-vs-frozen decision is made; technique page governs that purchase; neither linked the other despite sharing the Pike Place moment; 2 links).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 4→3 days (today 2026-07-18, departure 2026-07-21 = 3 days). Rental car, Port Angeles lodging, Kashiba/Pink Door reservations remain open — **book now**.
- **DATE FIXES (11 files):** `wiki/overview.md` 2026-07-17→2026-07-18; `wiki/entities/Memex.md` 2026-07-12→2026-07-18; `wiki/sources/_index.md` 2026-07-10→2026-07-18; `wiki/concepts/_index.md` 2026-07-17→2026-07-18; `wiki/entities/_index.md` 2026-07-17→2026-07-18; `wiki/learning/_index.md` 2026-07-16→2026-07-18; `wiki/ideas/_index.md` 2026-07-17→2026-07-18; `wiki/areas/_index.md` 2026-07-15→2026-07-18; `wiki/recipes/Baking - Berries and Moisture.md` 2026-07-14→2026-07-18; `wiki/travel/Seattle Trip 2026-07.md` 2026-07-17→2026-07-18; `wiki/index.md` 2026-07-17→2026-07-18.
- **Report:** [[meta/maintenance/2026-07-18]]

## [2026-07-17] librarian | Nightly maintenance pass

- **LINK (9 files, 17 new wikilinks):** conventions schema-layer completeness — folder descriptions for `sources/`, `concepts/`, `entities/` all said "Built by ingestion" with bare "ingestion" text; now each links `[[Ingest Query Lint|ingestion]]` (3 links — these are the ingestion-layer folders whose very description names the concept without linking it); `travel/` folder description said "reusable `entities/` pages" with a backtick code span — now `[[entities/_index|entities/]]` (navigable from the canonical folder definition); `learning/` folder description said "distinct from `concepts/`" — now `[[concepts/_index|concepts/]]` (the distinction is only useful if both sides are navigable); Creating new categories example — "(Travel started this way.)" → "([[travel/_index|Travel]] started this way.)" (the paragraph introduces the folder-creation pattern; Travel is the living example — it should be navigable); ingestion contract step 3 — "`sources/` summary + any `concepts/`, `entities/`" → `[[sources/_index|sources/]]` + `[[concepts/_index|concepts/]]`, `[[entities/_index|entities/]]` (the Ingest step specification names all three knowledge-layer folder types with bare backtick spans — the most read part of conventions should link to what it names, 3 links); front-page domain navigation — `overview.md` opening sentence listed "recipes, projects, learning, and ideas" as bare domain names (after `travel` was linked 2026-07-16, the others remained bare) — now each links its `_index` (4 links: `[[recipes/_index|recipes]]`, `[[projects/_index|projects]]`, `[[learning/_index|learning]]`, `[[ideas/_index|ideas]]`); knowledge-layer cross-navigation — `entities/_index` and `concepts/_index` both had no pointer to `[[sources/_index|Sources]]` — entities and concepts are extracted FROM sources; the knowledge-layer triangle (sources→concepts/entities) was one-directional: now both indexes link to sources (2 links); `entities/_index` ↔ `people/_index` — entities/_index listed its pages without noting the curated-relationships distinction; `people/_index` added `[[entities/_index]]` 2026-07-16 but the reverse was absent; disambiguation now bidirectional (1 link); `ideas/_index` → `[[areas/_index|Areas]]` — ideas with no finish line that mature into ongoing domains belong in areas; the distinction between one-off sparks and ongoing life concerns wasn't navigable from ideas/_index (1 link); `projects/_index` — updated SBR description to add "media parsing" (Phase 3 live).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. Empty domain folders retained.
- **FLAG — date counter:** Seattle Trip warning updated 5→4 days (today 2026-07-17, departure 2026-07-21 = 4 days). Rental car, Port Angeles lodging, and restaurant reservations (Kashiba, Pink Door) remain open.
- **DATE FIXES (9 files):** `wiki/overview.md` 2026-07-16→2026-07-17; `wiki/meta/conventions.md` 2026-07-16→2026-07-17; `wiki/entities/_index.md` 2026-07-10→2026-07-17; `wiki/concepts/_index.md` 2026-07-14→2026-07-17; `wiki/ideas/_index.md` 2026-06-24→2026-07-17; `wiki/travel/Seattle Trip 2026-07.md` 2026-07-16→2026-07-17; `wiki/projects/_index.md` 2026-06-30→2026-07-17; `wiki/index.md` 2026-07-16→2026-07-17; `wiki/log.md` 2026-07-16→2026-07-17.
- **Report:** [[meta/maintenance/2026-07-17]]

## [2026-07-16] librarian | Nightly maintenance pass

- **LINK (8 files, 8 new wikilinks):** concept-navigation gaps closed — `meta/conventions` → `[[Index and Log]]` (step 5 of the ingestion contract references `[[index]]` and `[[log]]` as files but never names the concept that defines the pattern; closes the schema ↔ navigation concept gap); `wiki/index.md` → `[[Index and Log]]` (the master index IS the catalog half of the Index and Log pattern — never linked to the concept explaining why it exists; now does); `wiki/log.md` → `[[Index and Log]]` (same gap for the chronological half — preamble now names the concept); trip-prep triangle completed — `Running Shoes - Flat Feet` → `[[Raspberry Chocolate Cake]]` + `Raspberry Chocolate Cake` → `[[Running Shoes - Flat Feet]]` (the trip-prep three-way triangle was missing this edge: Thin Ribeye ↔ Running Shoes ✅ 2026-07-12; Thin Ribeye ↔ Raspberry Cake ✅ already; Running Shoes ↔ Raspberry Cake was the sole remaining gap — both are Tue Jul 21 Pike Place day-1 logistics items for the same Seattle trip); front-page travel gap — `overview.md` → `[[travel/_index|Travel]]` (overview listed "recipes, projects, learning, and ideas" as life domains but omitted travel — currently the vault's most active domain); disambiguation close — `people/_index` → `[[entities/_index]]` (people/ = curated relationships; entities/ = ingestion-derived person facts; Andrej Karpathy is the standing example of the distinction — now navigable from people/); `learning/_index` → `[[resources/_index]]` (bidirectional close: `resources/_index` → `learning/_index` was added 2026-07-15; learning never reciprocated — now both point to each other).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. Empty domain folders (areas, people, ideas, learning) retained — anti-sprawl.
- **FLAG — date counter:** Seattle Trip warning updated 6→5 days (today 2026-07-16, departure 2026-07-21 = 5 days). Action items (rental car, Port Angeles lodging, Kashiba/Pink Door reservations) remain open.
- **DATE FIXES (10 files):** `meta/conventions` 2026-07-13→2026-07-16; `wiki/index.md` 2026-07-15→2026-07-16; `wiki/overview.md` 2026-07-14→2026-07-16; `wiki/people/_index.md` 2026-06-24→2026-07-16; `wiki/learning/_index.md` 2026-06-24→2026-07-16; `Running Shoes - Flat Feet` 2026-07-12→2026-07-16; `Raspberry Chocolate Cake` 2026-07-15→2026-07-16; `Seattle Trip 2026-07` 2026-07-15→2026-07-16; `wiki/log.md` 2026-07-15→2026-07-16; `wiki/hot.md` 2026-07-15→2026-07-16.
- **Report:** [[meta/maintenance/2026-07-16]]

## [2026-07-15] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** trip↔recipe bidirectional close — `Seattle Trip 2026-07` → `[[Raspberry Chocolate Cake]]` (Logistics section: Tue Jul 21 city day at Pike Place is the natural window to source fresh Washington raspberries for the cake filling — closes the last missing edge between the trip cluster and the recipe cluster); `Raspberry Chocolate Cake` → `[[Seattle Trip 2026-07]]` (bidirectional close — the cake's Pike Place note already implied the trip context; making the trip directly navigable from the cake page). Disambiguation triad completed — `resources/_index` → `[[learning/_index]]` (reference material/gear vs. skills being mastered — the last domain-adjacent index that didn't point to learning; `concepts/_index` and `recipes/_index` already did); `areas/_index` → `[[learning/_index]]` (life domains vs. active skills mastery; areas already pointed to projects, now also to learning).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. Empty domain folders retained.
- **FLAG — date counter:** Seattle Trip warning updated 7→6 days (2026-07-15 departure count, Jul 21).
- **DATE FIXES (7 files):** `Seattle Trip 2026-07` 2026-07-14→2026-07-15; `Raspberry Chocolate Cake` 2026-07-14→2026-07-15; `resources/_index` 2026-06-29→2026-07-15; `areas/_index` 2026-06-24→2026-07-15; `index` 2026-07-14→2026-07-15; `log` 2026-07-14→2026-07-15; `hot` 2026-07-14→2026-07-15.
- **Report:** [[meta/maintenance/2026-07-15]]

## [2026-07-14] librarian | Nightly maintenance pass

- **LINK (7 files, 8 new wikilinks):** Recipe ↔ travel cluster densified — `Raspberry Chocolate Cake` → `[[Pike Place Market]]` (Pike Place produce stalls are the natural source for fresh Washington raspberries — the cake filling calls for 12 oz fresh; closes the last unlinked pair between the recipe cluster and the travel cluster); `Pike Place Market` → `[[Raspberry Chocolate Cake]]` (bidirectional close); `Baking - Berries and Moisture` → `[[Pike Place Market]]` (the fresh-vs-frozen berry section maps directly to Pike Place produce sourcing — "fresh → fillings, décor: best appearance" aligns with market-stall raspberries); `Pike Place Market` → `[[Baking - Berries and Moisture]]` (bidirectional close — completes the recipe ↔ travel triangle for all three recipe pages). Front-page navigation — `overview` → `[[hot]]` + `[[log]]` (CLAUDE.md defines 4 entry-point files: overview, index, conventions, hot — overview linked to index and conventions but never to hot or log; now all 4 cross-referenced from the front page). Disambiguating cross-links — `recipes/_index` → `[[learning/_index]]` (cooking techniques live in recipes/, non-cooking skills live in learning/; learning said so but recipes never reciprocated — now bidirectional); `concepts/_index` → `[[learning/_index]]` (concepts are extracted automatically; learning is what you're actively mastering — important distinction; no prior pointer from concepts to learning).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. Empty domain folders retained.
- **FLAG — date counter:** Seattle Trip warning updated 8→7 days (2026-07-14 departure count, Jul 21).
- **DATE FIXES (10 files):** `Raspberry Chocolate Cake` 2026-06-30→2026-07-14; `Baking - Berries and Moisture` 2026-07-11→2026-07-14; `Pike Place Market` 2026-07-08→2026-07-14; `overview` 2026-07-11→2026-07-14; `recipes/_index` 2026-06-30→2026-07-14; `concepts/_index` 2026-07-10→2026-07-14; `Seattle Trip 2026-07` 2026-07-13→2026-07-14; `index` 2026-07-13→2026-07-14; `log` 2026-07-13→2026-07-14; `hot` 2026-07-13→2026-07-14.
- **Report:** [[meta/maintenance/2026-07-14]]

## [2026-07-13] librarian | Nightly maintenance pass

- **LINK (2 files, 2 new wikilinks):** PKM source-link gaps closed — `meta/conventions` → `[[Karpathy - LLM Wiki]]` (conventions is the schema layer built from the source essay; Karpathy-LLM-Wiki already linked back to conventions, but conventions never linked to the source — last outbound gap from the schema file); `Second Brain Roadmap` → `[[Karpathy - LLM Wiki]]` (SBR is the staged implementation of the source essay; source already linked to SBR via "see [[Second Brain Roadmap]] for how the implementation is staged"; SBR linked to [[LLM Wiki Pattern]] and [[Andrej Karpathy]] but not the source document — last reverse link gap in the PKM cluster).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. Empty domain folders retained.
- **FLAG — date counter:** Seattle Trip warning updated 9→8 days (2026-07-13 departure count, Jul 21).
- **DATE FIXES (6 files):** `meta/conventions` 2026-07-09→2026-07-13; `Second Brain Roadmap` 2026-07-10→2026-07-13; `Seattle Trip 2026-07` 2026-07-12→2026-07-13; `index` 2026-07-12→2026-07-13; `log` 2026-07-12→2026-07-13; `hot` 2026-07-12→2026-07-13.
- **Report:** [[meta/maintenance/2026-07-13]]

## [2026-07-12] librarian | Nightly maintenance pass

- **LINK (5 files, 5 new wikilinks):** PKM cluster last gaps — `Wiki vs RAG` → `[[Ingest Query Lint]]` (the "compile-once, at ingest" body text described the Ingest operation without naming it; IQL was the only core concept not linked from Wiki vs RAG — all 5 others now complete); `Obsidian` → `[[Ingest Query Lint]]` (Web Clipper feeds the ingest loop — the first step of Ingest is getting sources into `.raw/`; Obsidian's feature that does exactly that had no pointer to the concept); `Memex` → `[[Ingest Query Lint]]` (Bush's "who does the maintenance" open problem is answered specifically by the Ingest/Lint loops; the maintenance sentence now names the workflow). Travel cluster last gap — `Running Shoes - Flat Feet` → `[[Thin Ribeye Recipes]]` + `Thin Ribeye Recipes` → `[[Running Shoes - Flat Feet]]` (bidirectional close; every other pair in the 5-node travel cluster was already connected; Running Shoes ↔ Thin Ribeye was the sole remaining missing edge — both are primary logistics prep for the same Seattle trip park days).
- **ORPHANS:** none; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all correctly filed. Empty domain folders retained.
- **FLAG — date counter:** Seattle Trip warning updated 10→9 days (2026-07-12 departure count).
- **DATE FIXES (6 files):** `Wiki vs RAG` 2026-07-09→2026-07-12; `Obsidian` 2026-07-09→2026-07-12; `Memex` 2026-07-08→2026-07-12; `Running Shoes - Flat Feet` 2026-07-02→2026-07-12; `Thin Ribeye Recipes` 2026-07-08→2026-07-12; `Seattle Trip 2026-07` 2026-07-11→2026-07-12.
- **Report:** [[meta/maintenance/2026-07-12]]

## [2026-07-11] librarian | Nightly maintenance pass

- **LINK (1 file, 1 new wikilink):** front-page gap — `overview` → `[[meta/conventions]]` (the vault front page described how the vault works and pointed to `[[index]]` but never linked to the schema/rules document; `meta/conventions` is the operational contract every note follows — reachable from `index` in 1 hop but not from `overview` directly; now 1-hop from the front page).
- **STRUCTURE — frontmatter fix (1 file):** `Baking - Berries and Moisture` — `type: technique` → `type: recipe` (`technique` is not a valid type per [[meta/conventions]]); removed vestigial `area: creative` field (leftover from when the page lived in `learning/` before the 2026-06-28 move to `recipes/`); `tags: [learning, baking, technique]` → `tags: [recipe, baking, technique]`.
- **ORPHANS:** no orphans; all pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE (folders):** no moves; all correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 11→10 days (2026-07-11 departure count).
- **DATE FIXES (6 files):** `overview` 2026-07-09→2026-07-11; `Baking - Berries and Moisture` 2026-06-30→2026-07-11; `Seattle Trip 2026-07` 2026-07-10→2026-07-11; `index` 2026-07-10→2026-07-11; `hot` 2026-07-10→2026-07-11; `log` 2026-07-10→2026-07-11.
- **Report:** [[meta/maintenance/2026-07-11]]

## [2026-07-10] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** knowledge-layer ingest gaps — `sources/_index` → `[[Ingest Query Lint]]` (description said "built automatically by ingestion" without linking the concept that names the Ingest operation; the most direct gap remaining in the knowledge-layer folder descriptions); `concepts/_index` → `[[Ingest Query Lint]]` (same — "extracted from sources" is precisely the Ingest step; all 3 knowledge-layer folders now link to Ingest Query Lint); `entities/_index` → `[[Ingest Query Lint]]` (same — "accreting facts from every source via ingestion" completes the triangle); schema-link gap — `Second Brain Roadmap` Phase 1 bullet → `[[meta/conventions]]` (meta/conventions is the schema artifact created in Phase 1; already reachable via SBR→Three-Layer Architecture→meta/conventions but now 1 hop direct; Phase 1 "plugin installed" step produced conventions).
- **ORPHANS:** no orphans; all content pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed. Empty domain folders (areas, people, ideas, learning) retained — anti-sprawl.
- **FLAG — date counter:** Seattle Trip warning updated 12→11 days (2026-07-10 departure count).
- **DATE FIXES (6 files):** `sources/_index` 2026-06-24→2026-07-10 (stale since setup — first edit); `concepts/_index` 2026-06-28→2026-07-10; `entities/_index` 2026-06-28→2026-07-10; `projects/Second Brain Roadmap` 2026-07-05→2026-07-10; `travel/Seattle Trip 2026-07` 2026-07-09→2026-07-10; `index` 2026-07-08→2026-07-10.
- **Report:** [[meta/maintenance/2026-07-10]]

## [2026-07-09] librarian | Nightly maintenance pass

- **LINK (6 files, 8 new wikilinks):** schema-layer gap closed — `meta/conventions` → `[[LLM Wiki Pattern]]` + `[[Three-Layer Architecture]]` (preamble now identifies conventions as the schema layer that encodes these patterns; largest single gap in the vault — the schema file never linked to what it implements) + `[[Ingest Query Lint]]` (Ingestion contract heading now names the Ingest operation); travel hub gap — `travel/_index` → `[[Mount Rainier National Park]]` + `[[Olympic National Park]]` + `[[Pike Place Market]]` (travel index said "places become entity pages" but listed none; added Destination entities subsection); bidirectional gap closed — `Index and Log` → `[[Obsidian]]` (Dataview extends the index layer at scale; Obsidian→IaL added same pass); `Obsidian` → `[[Index and Log]]` (Dataview bullet now names the concept it extends); `Wiki vs RAG` → `[[overview]]` ("This vault" in examples column was bare text; now links to the vault front page); `overview` → `[[Index and Log]]` (added concept pointer alongside the [[index]] file link).
- **ORPHANS:** no orphans; all content pages maintain ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 13→12 days (2026-07-09 departure count).
- **DATE FIXES (7 files):** `meta/conventions` 2026-06-24→2026-07-09; `travel/_index` 2026-07-01→2026-07-09; `concepts/Index and Log` 2026-07-06→2026-07-09; `entities/Obsidian` 2026-07-05→2026-07-09; `concepts/Wiki vs RAG` 2026-07-07→2026-07-09; `overview` 2026-07-06→2026-07-09; `travel/Seattle Trip 2026-07` 2026-07-08→2026-07-09.
- **Report:** [[meta/maintenance/2026-07-09]]

## [2026-07-08] librarian | Nightly maintenance pass

- **LINK (4 files, 6 new wikilinks):** travel food-prep cluster completed — `Thin Ribeye Recipes` → `[[Mount Rainier National Park]]` + `[[Olympic National Park]]` (parks→Thin Ribeye was added 2026-07-07; reverse used only bare text "Rainier/Olympic" without wikilinks — bidirectional triangle now fully navigable); `Thin Ribeye Recipes` → `[[Pike Place Market]]` (day-1 food market as source of ingredients for park-day meal prep; closing the market→recipe→parks planning chain); `Pike Place Market` → `[[Thin Ribeye Recipes]]` (bidirectional close — day-1 market day is when you shop for the park-day bowls); PKM cluster tightened — `Ingest Query Lint` → `[[meta/conventions]]` (conventions file has the explicit Ingestion contract; concept page had no pointer to the vault-specific implementation); `Memex` → `[[Three-Layer Architecture]]` (the Three-Layer Architecture is the structural realization of Bush's vision; Memex linked to Obsidian and LLM Wiki Pattern without naming the organizing architecture).
- **ORPHANS:** no new orphans; all pages have ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 14→13 days (2026-07-08 departure count).
- **DATE FIXES (5 files):** `recipes/Thin Ribeye Recipes` 2026-07-05→2026-07-08; `entities/Pike Place Market` 2026-07-03→2026-07-08; `concepts/Ingest Query Lint` 2026-07-07→2026-07-08; `entities/Memex` 2026-07-07→2026-07-08; `travel/Seattle Trip 2026-07` 2026-07-07→2026-07-08.
- **Report:** [[meta/maintenance/2026-07-08]]

## [2026-07-07] librarian | Nightly maintenance pass

- **LINK (7 files, 7 new wikilinks):** bidirectional gap closed — `Memex` → `[[Second Brain Roadmap]]` (SBR already links to Memex as "modern realization"; Memex's closing sentence described the realization without linking to the roadmap); bidirectional gap closed — `qmd` → `[[Ingest Query Lint]]` (IQL→qmd existed for the Query-at-scale note; qmd never linked back to the specific operation it extends); PKM cluster tightened — `Ingest Query Lint` → `[[Wiki vs RAG]]` (Ingest = compile-once = the wiki-not-RAG operation; contrast was described but unlinked in the Ingest section); `Three-Layer Architecture` → `[[Wiki vs RAG]]` (architecture makes wiki-not-RAG structurally possible; unlinked in the opening description); `Wiki vs RAG` → `[[Three-Layer Architecture]]` (the wiki answer is "built by the Three-Layer Architecture"; CKA was named without its producing architecture); travel cluster — `Mount Rainier National Park` → `[[Thin Ribeye Recipes]]` (park days = meal prep days; Thin Ribeye→Seattle Trip→Rainier existed but Rainier→Thin Ribeye missing); `Olympic National Park` → `[[Thin Ribeye Recipes]]` (same; multi-day Olympic leg makes portable meal prep even more relevant).
- **ORPHANS:** no new orphans; all pages have ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 15→14 days (2026-07-07 departure count).
- **DATE FIXES (8 files):** `entities/Memex` 2026-07-04→2026-07-07; `entities/qmd` 2026-07-05→2026-07-07; `concepts/Ingest Query Lint` 2026-07-06→2026-07-07; `concepts/Three-Layer Architecture` 2026-07-05→2026-07-07; `concepts/Wiki vs RAG` 2026-07-04→2026-07-07; `entities/Mount Rainier` 2026-07-02→2026-07-07; `entities/Olympic` 2026-07-02→2026-07-07; `travel/Seattle Trip 2026-07` 2026-07-06→2026-07-07.
- **Report:** [[meta/maintenance/2026-07-07]]

## [2026-07-06] librarian | Nightly maintenance pass

- **LINK (4 files, 4 new wikilinks):** source-gap closed — `overview` → `[[Karpathy - LLM Wiki]]` (the vault front page linked to the concept and the author but never to the foundational source document itself; added inline at first mention of the pattern); system-nav gap — `index` → `[[Second Brain Roadmap]]` (System section listed Conventions/Log/Hot/Overview but not the build-out roadmap, which is equally foundational); concept-compounding gap — `Ingest Query Lint` → `[[Compounding Knowledge Artifact]]` in Query section (the Ingest section already linked it; the Query section says "explorations **compound**" without linking the concept that names that property); RAG contrast unlinked — `Index and Log` → `[[Wiki vs RAG]]` ("no embedding RAG needed at that scale" names the exact contrast the Wiki vs RAG concept documents; the word RAG was bare).
- **ORPHANS:** no new orphans; all 42 pages have ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 16→15 days (2026-07-06 departure count).
- **DATE FIXES (5 files):** `wiki/overview` 2026-07-04→2026-07-06; `wiki/index` 2026-07-05→2026-07-06; `concepts/Ingest Query Lint` 2026-07-05→2026-07-06; `concepts/Index and Log` 2026-07-05→2026-07-06; `travel/Seattle Trip 2026-07` 2026-07-05→2026-07-06.
- **Report:** [[meta/maintenance/2026-07-06]]

## [2026-07-05] librarian | Nightly maintenance pass

- **LINK (10 files, 12 new wikilinks):** bidirectional gap — `Obsidian` → `[[Memex]]` (Memex→Obsidian added 2026-07-04 but reverse absent; added paragraph connecting Obsidian graph view to Bush's "associative trails"); bidirectional gap — `qmd` → `[[Compounding Knowledge Artifact]]` (CKA→qmd added 2026-07-04 but reverse absent) + `[[Wiki vs RAG]]` (qmd keeps the system on the wiki side at scale); `Andrej Karpathy` → `[[Index and Log]]` (he originated all 5 core patterns; Facts list had only 4); `Three-Layer Architecture` → `[[Index and Log]]` (index+log live in the wiki layer; omitted from the layer description); `Compounding Knowledge Artifact` → `[[Obsidian]]` (how you read the artifact) + `[[Index and Log]]` (how you navigate it); `Index and Log` → `[[Compounding Knowledge Artifact]]` (the index is the navigation layer of the CKA); `Ingest Query Lint` → `[[qmd]]` (Query step at scale); `Second Brain Roadmap` → `[[Wiki vs RAG]]` + `[[Memex]]` (the roadmap *is* a wiki-not-RAG Memex realization — both missing from the intro); `Seattle Trip 2026-07` → `[[Thin Ribeye Recipes]]` (meal prep for national park days — 4-day shelf life, portable); `Thin Ribeye Recipes` → `[[Seattle Trip 2026-07]]` (bidirectional close for the portability cluster).
- **ORPHANS:** no new orphans; Thin Ribeye Recipes strengthened (already reachable via sibling recipes; now also from Seattle Trip).
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 17→16 days (2026-07-05 departure count).
- **DATE FIXES (10 files):** `entities/Andrej Karpathy` 2026-07-03→2026-07-05; `entities/Obsidian` 2026-07-03→2026-07-05; `entities/qmd` 2026-07-02→2026-07-05; `concepts/Three-Layer Architecture` 2026-07-02→2026-07-05; `concepts/Compounding Knowledge Artifact` 2026-07-04→2026-07-05; `concepts/Index and Log` 2026-07-02→2026-07-05; `concepts/Ingest Query Lint` 2026-07-03→2026-07-05; `projects/Second Brain Roadmap` 2026-07-02→2026-07-05; `travel/Seattle Trip 2026-07` 2026-07-04→2026-07-05; `recipes/Thin Ribeye Recipes` 2026-06-29→2026-07-05.
- **Report:** [[meta/maintenance/2026-07-05]]

## [2026-07-04] librarian | Nightly maintenance pass

- **LINK (5 files, 7 new wikilinks):** author-linking gap closed — `Karpathy - LLM Wiki` source body had 3 bare "Karpathy" references with no `[[Andrej Karpathy]]` link (intro, "Why it works," "Contradictions" section); bidirectional gap closed — `Wiki vs RAG` → `[[Memex]]` (Memex page already linked to Wiki vs RAG; reverse was absent since initial ingest); overview densified — `overview` → `[[Wiki vs RAG]]` (inline "unlike RAG" was unlinked) + `[[Obsidian]]` (browsing layer never named on the vault front page); scale-out gap — `Compounding Knowledge Artifact` → `[[qmd]]` (retrieval layer that extends the artifact was unmentioned on the concept page); modern-realization gap — `Memex` → `[[Obsidian]]` (concrete closing sentence naming the tool that realizes Bush's vision).
- **ORPHANS:** no new orphans; all 5 affected nodes were already reachable.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 18→17 days (2026-07-04 departure count).
- **DATE FIXES (6 files):** `sources/Karpathy - LLM Wiki` 2026-06-28→2026-07-04 (longest-stale source page, stuck since initial librarian pass); `concepts/Wiki vs RAG` 2026-07-02→2026-07-04; `wiki/overview` 2026-07-02→2026-07-04; `concepts/Compounding Knowledge Artifact` 2026-07-02→2026-07-04; `entities/Memex` 2026-07-02→2026-07-04; `travel/Seattle Trip 2026-07` 2026-07-03→2026-07-04.
- **Report:** [[meta/maintenance/2026-07-04]]

## [2026-07-03] librarian | Nightly maintenance pass

- **LINK (4 files, 5 new wikilinks):** attribution gap closed — `Ingest Query Lint` → `[[Andrej Karpathy]]` (2 places: intro + closing citation); `Andrej Karpathy` → `[[Ingest Query Lint]]` (Facts list now covers all 4 concepts he originated); bidirectional gaps restored — `Pike Place Market` → `[[Running Shoes - Flat Feet]]` (Running Shoes→Pike Place was added 2026-07-02 but reverse was absent); `Obsidian` → `[[qmd]]` (qmd→Obsidian existed since 2026-07-02 but Obsidian→qmd was absent).
- **ORPHANS:** no new orphans; all 4 affected nodes were already reachable.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 19→18 days (2026-07-03 departure count).
- **DATE FIXES (5 files):** `concepts/Ingest Query Lint` 2026-06-28→2026-07-03 (oldest stale file in the vault; untouched since initial ingest); `entities/Pike Place Market` 2026-07-01→2026-07-03; `entities/Obsidian` 2026-07-02→2026-07-03; `entities/Andrej Karpathy` 2026-07-02→2026-07-03; `travel/Seattle Trip 2026-07` 2026-07-02→2026-07-03.
- **Report:** [[meta/maintenance/2026-07-03]]

## [2026-07-02] librarian | Nightly maintenance pass

- **LINK (14 files, 19 new wikilinks):** PKM cluster — closed the last remaining gaps: `Three-Layer Architecture` → `[[Compounding Knowledge Artifact]]`; `Index and Log` → `[[LLM Wiki Pattern]]` + `[[Three-Layer Architecture]]`; `Compounding Knowledge Artifact` → `[[Ingest Query Lint]]`; `Wiki vs RAG` → `[[Index and Log]]`; `LLM Wiki Pattern` → `[[Second Brain Roadmap]]`; `Second Brain Roadmap` → `[[Three-Layer Architecture]]` + `[[Compounding Knowledge Artifact]]`; `overview` → `[[Compounding Knowledge Artifact]]`. Entity enrichment: `Andrej Karpathy` → `[[Three-Layer Architecture]]` + `[[Compounding Knowledge Artifact]]` + `[[Wiki vs RAG]]`; `Memex` → `[[Wiki vs RAG]]`; `qmd` → `[[Andrej Karpathy]]` + `[[Obsidian]]`; `Obsidian` → `[[Compounding Knowledge Artifact]]`. Travel+city triangulation: both national parks → `[[Pike Place Market]]`; `Running Shoes` → `[[Pike Place Market]]`.
- **ORPHANS:** no new orphans; `[[Pike Place Market]]` strengthened (was weakest node, only 1 inbound content link; now 4).
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; all folders correctly filed.
- **FLAG — date counter:** Seattle Trip warning updated 20→19 days (2026-07-02 departure count).
- **DATE FIXES (16 files):** all edited files stamped 2026-07-02; plus `index.md` and 5 concept entities carrying stale 2026-06-28 dates.
- **Report:** [[meta/maintenance/2026-07-02]]

## [2026-07-01] librarian | Nightly maintenance pass

- **LINK (8 files, 12 new wikilinks):** densified travel + fitness cluster — added `[[Running Shoes - Flat Feet]]` to both national park entities (and reverse); added `[[Olympic National Park]]` + `[[Mount Rainier National Park]]` to Pike Place Market See also; densified PKM cluster — `Three-Layer Architecture` → `[[Andrej Karpathy]]` + `[[Second Brain Roadmap]]`; `qmd` → `[[Second Brain Roadmap]]`; `overview` → `[[Three-Layer Architecture]]` + `[[Ingest Query Lint]]`; `Second Brain Roadmap` → `[[Obsidian]]`.
- **ORPHANS:** no new orphans — all content pages have ≥1 inbound content link.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves; fitness/Running Shoes stays in resources/ (anti-sprawl: single note).
- **FLAG — Skyline Trail footwear:** Skyline Trail at Rainier is ~5.5 mi (Metcon 6's stated upper limit). Added `[!warning]` callout in [[Running Shoes - Flat Feet]] Buying Decision section with specific route advice.
- **FLAG — Seattle trip urgency:** 20 days to Jul 21 departure. Added `[!warning]` callout to [[Seattle Trip 2026-07]] action items flagging rental car + Port Angeles as critical path.
- **DATE FIXES (10 files):** qmd, Mount Rainier, Olympic, Pike Place Market, Three-Layer Architecture, overview, Second Brain Roadmap, Running Shoes, Seattle Trip, travel/_index — all stamped 2026-07-01.
- **Report:** [[meta/maintenance/maintenance-2026-07-01]]

## [2026-06-30] librarian | Nightly maintenance pass

- **LINK (3 files, 5 new wikilinks):** triangulated the recipes cluster — added [[Thin Ribeye Recipes]] to `Raspberry Chocolate Cake` and `Baking - Berries and Moisture` See Also sections; added [[Andrej Karpathy]] to `concepts/Index and Log.md` (ghost link from 2026-06-28 pass).
- **ORPHANS:** [[Thin Ribeye Recipes]] had no content-page inbound links; now linked from both sibling recipe pages.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves. Anti-sprawl check: 4 empty domain folders retained (areas, people, ideas, learning) — no category warranted yet.
- **FLAG — stale claims corrected (2 files):** `overview.md` said "scheduled routines come next" but Phase 3 is live since 2026-06-28 — corrected to Phase 4 next; `projects/_index.md` description two phases behind reality — updated to reflect Phases 2+3 live.
- **DATE FIXES (3 files):** `concepts/Index and Log.md` 2026-06-24→2026-06-30; `concepts/_index.md` 2026-06-24→2026-06-28; `recipes/_index.md` 2026-06-24→2026-06-30.
- **GHOST LINK:** 2026-06-28 log claimed [[Andrej Karpathy]] added to Index and Log concept, but link was absent from file. Added now.
- Report: [[meta/maintenance/maintenance-2026-06-30]]

## [2026-06-29] telegram | Thin ribeye recipes — healthy & portable

- Source: `.raw/tg-20260629-161204-022142-note.md` (Telegram capture).
- Request: healthy thin ribeye recipes that pack well; summary requested for Tuesday 2026-07-01 at 7pm.
- Created: [[Thin Ribeye Recipes]] (recipes) — 4 recipes: Korean bulgogi bowl, chimichurri farro bowl, Thai steak salad bowl, steak stir-fry. Includes universal technique section (pat dry, cast iron, rest + slice against the grain) and "what not to pack" guide.
- Reminder scheduled: Tuesday 2026-07-01 at 7:00 PM.

## [2026-06-29] librarian | Nightly maintenance pass

- **DATE FIXES (17 files):** corrected stale `updated` frontmatter dates the 2026-06-28 pass edited but did not stamp. Files: concepts/ (LLM Wiki Pattern, Compounding Knowledge Artifact, Wiki vs RAG, Three-Layer Architecture, Ingest Query Lint), entities/ (Andrej Karpathy, Obsidian, qmd, Memex, Mount Rainier, Olympic, `_index`), sources/ (Karpathy - LLM Wiki — also added missing `updated:` field), projects/ (Second Brain Roadmap, `_index`), resources/ (`_index`), travel/ (Seattle Trip).
- **LINK (3 files):** [[Running Shoes - Flat Feet]] ↔ [[Seattle Trip 2026-07]] cross-linked (logistics/footwear); [[Second Brain Roadmap]] → [[Andrej Karpathy]] added to intro sentence.
- **ORPHANS:** Running Shoes was reachable only via meta pages; now linked from Seattle Trip content.
- **DEDUP:** no duplicates found.
- **STRUCTURE:** no moves needed.
- **FLAG — stale claim corrected:** hot.md had "Phase 3 — Scheduled routines is next" but [[Second Brain Roadmap]] shows Phase 3 ✅ live 2026-06-28. Corrected in hot.md rewrite; Phase 4 ([[qmd]] retrieval) is the actual next phase.
- Report: [[meta/maintenance/maintenance-2026-06-29]]

## [2026-06-29] telegram | Running shoes research — flat feet

- Source: `.raw/tg-20260629-024833-076953-note.md` (Telegram capture).
- Request: best running/training shoes for super flat feet, under $200, for jogging + boxing (stability priority).
- Created: [[Running Shoes - Flat Feet]] (resources) — top picks: Nike Free Metcon 6, Reebok Nano X5 Edge, NOBULL Outwork Edge; dedicated-runner picks: Brooks Adrenaline GTS 25, Saucony Arahi 7.
- Reminder scheduled: Tuesday 2026-06-30 at 5:30 PM — push summary to Sachet via Telegram.

## [2026-06-28] librarian | Nightly maintenance pass
- **LINK (15 files):** densified the graph — added [[Obsidian]] to LLM Wiki Pattern quote; [[Andrej Karpathy]] to Wiki vs RAG, Compounding Knowledge Artifact, Memex, Index and Log; [[Memex]]+[[Andrej Karpathy]] to Compounding Knowledge Artifact; [[Three-Layer Architecture]]+[[LLM Wiki Pattern]] to Obsidian, qmd; [[Obsidian]]+[[qmd]] to Three-Layer Architecture; [[Compounding Knowledge Artifact]]+[[Three-Layer Architecture]] to Ingest Query Lint; [[Second Brain Roadmap]] to overview, Andrej Karpathy, Karpathy source; [[qmd]] to LLM Wiki Pattern list; [[Olympic National Park]] ↔ [[Mount Rainier National Park]] (sister parks, both directions).
- **STRUCTURE:** no moves needed — reorg was done 2026-06-28 already.
- **DEDUP:** no duplicates found.
- **ORPHANS:** no true orphans (every page had at least one inbound link). Semantic density improved across PKM cluster.
- **FLAG — stale status:** [[Second Brain Roadmap]] Phase 2 was marked 🟡 "needs token"; updated to ✅ live (Telegram bot active per hot.md and log). [[overview]] status section updated to match. [[Obsidian]] entity had "Phase 2" for sync — corrected to "Phase 1.5".
- **FLAG — self-link bug:** `[[Second Brain Roadmap|/brain skill]]` in Roadmap page linked to itself; replaced with plain text reference.
- Report: [[meta/maintenance/maintenance-2026-06-28]]

## [2026-06-28] reorg | New `travel/` category + cooking consolidation
- Created top-level **`travel/`**; moved [[Seattle Trip 2026-07]] there (was `projects/`). Type → `trip`.
- Moved [[Baking - Berries and Moisture]] into **`recipes/`** (was `learning/`) — all cooking lives together. Type → `technique`.
- Encoded the policy in [[meta/conventions]] + the `/brain` skill: **new top-level categories are created on demand** for coherent recurring domains (with anti-sprawl judgment). So this kind of sorting happens automatically from now on.

## [2026-06-28] telegram | Baking tip — oil vs butter
- Source: `.raw/tg-20260628-201312-655215-note.md` (Telegram capture).
- Updated: [[Baking - Berries and Moisture]] — added the WHY behind oil-over-butter (milk solids + ~80% fat content → firmer crumb when cold).
- No new pages created.

## [2026-06-25] brain | Seattle trip Jul 21–25
- Source: [[.raw/seattle-trip-research-2026-06-25.md]] (web research, sha256 27ecf7f9…).
- Created: [[Seattle Trip 2026-07]] (project) + entities [[Mount Rainier National Park]], [[Olympic National Park]], [[Pike Place Market]].
- Key facts: Rainier no timed-entry in 2026; dates hit wildflower-peak start; Tue–Sat = weekday park parking.

## [2026-06-25] brain | Raspberry chocolate cake
- Source: [[.raw/raspberry-chocolate-cake-research-2026-06-25.md]] (web research, sha256 e53dd1bb…).
- Created: [[Raspberry Chocolate Cake]] (recipe) + [[Baking - Berries and Moisture]] (technique).
- First `/brain` skill runs — research → distilled → auto-filed, no review.

## [2026-06-24] ingest | Karpathy — LLM Wiki
- Source: [[Karpathy - LLM Wiki]] (`.raw/karpathy-llm-wiki-2026-06-24.md`, sha256 dc3efe98…).
- Created (11 pages): source summary; concepts [[LLM Wiki Pattern]], [[Wiki vs RAG]], [[Compounding Knowledge Artifact]], [[Three-Layer Architecture]], [[Ingest Query Lint]], [[Index and Log]]; entities [[Andrej Karpathy]], [[Obsidian]], [[qmd]], [[Memex]].
- Updated: [[index]] (counts 1/6/4), sources/concepts/entities `_index`, [[hot]], `.raw/.manifest.json`.
- Contradictions: none (first source).

## 2026-06-24 — setup

- **BOOTSTRAP** — Vault initialized on the Raspberry Pi (`~/claude-obsidian`) as the canonical home. Cloned `AgriciDaniel/claude-obsidian`, ran `setup-vault.sh`. Detached the upstream `origin` remote so this private vault never pushes to the public template.
- **RESTRUCTURE** — Original plugin demo wiki preserved to `.seed-demo/`. Built a clean Personal-mode structure: `areas/`, `projects/`, `recipes/`, `learning/`, `people/`, `ideas/`, `resources/` + the ingestion layer `sources/`, `concepts/`, `entities/`, `meta/`.
- **CONFIG** — Transport detected as `filesystem`. Methodology mode: generic. Created [[index]], [[overview]], [[hot]], [[meta/conventions]], and per-domain `_index.md` pages.
