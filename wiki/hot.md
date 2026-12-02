---
type: meta
title: "Hot Cache"
updated: 2026-12-02T00:00:00
tags: [meta, hot-cache]
---

# Recent Context

## Last Updated
2026-12-02. Nightly librarian pass #120 — **2 new links in 1 file.** Obsidian body+footer → [[people/_index|People]]: body enumerates domains Obsidian surfaces (areas, recipes, travel, projects) but omitted people; [[qmd]] (the retrieval partner) already has people since pass #118; Obsidian is the symmetric browsing-layer partner; people is a first-class domain in overview/index at the same level as the others. Body-to-footer gap closed in both. IaL 119+→**120+**. Bake: 130 days, still `untested`.

## Key Recent Facts
- The **`/brain` skill** exists (`~/.claude/skills/brain/`): "research X and file it into the second brain, auto-sorted, cross-linked, no review." Works as `/brain <topic>` or natural language.
- **Telegram bot is live** (`brain-bot.service` running) — notes via Telegram → `.raw/` → auto-ingested. Phase 2 of [[Second Brain Roadmap]] complete.
- **Phase 3 — Scheduled routines is live** (✅ 2026-06-28, see [[Second Brain Roadmap]]): morning brief (Raleigh weather + markets + sports for all six teams + politics) at 7am → daily note + Telegram. Reminders via the bot (5-min cron). Email → action items built (needs Gmail app password to activate).
- **Media parsing ✅ live** (see [[Second Brain Roadmap]]) — TikTok / Reddit / X / Instagram / YouTube links auto-extracted before filing.
- **Phase 1.5 (sync)** still needs Sachet's GitHub steps (see [[Second Brain Roadmap]] → `~/brain-infra/README.md` → `activate-sync.sh`).
- Vault on the Pi at `~/claude-obsidian`, transport `filesystem`. Standing rule: **full automation, never review, never touch Obsidian manually.** Current vault state: [[overview]].

## Recent Changes
- 2026-12-02: Librarian pass #120 — LINK: 2 new wikilinks (Obsidian body+footer→[[people/_index|People]]; browsing-layer people gap; qmd had people since pass #118; Obsidian is the symmetric pair; 2 links, 1 file). FLAG: IaL 119+→120+; bake warning → 130 days. See [[log]] and [[meta/maintenance/2026-12-02]].
- 2026-12-01: Librarian pass #119 — LINK: 3 new wikilinks (Obsidian footer→[[qmd]]; qmd footer→[[Obsidian]]; Memex footer→[[Andrej Karpathy]]; tool-pair bidirectional + Karpathy lineage gap; 3 links, 3 files). FLAG: IaL 118+→119+; bake warning → 129 days. See [[log]] and [[meta/maintenance/2026-12-01]].
- 2026-11-30: Librarian pass #118 — LINK: 3 new wikilinks (qmd body+footer → [[travel/_index|Travel]] + [[recipes/_index|Recipes]] + [[people/_index|People]]; body-level gap: Obsidian enumerates domains individually; qmd used collective areas language; at Phase 4 qmd retrieves from all pages including travel/recipe/people; 3 links, 1 file). FLAG: IaL 117+→118+; bake warning → 128 days. See [[log]] and [[meta/maintenance/2026-11-30]].
- See [[index]] for counts (1 [[sources/_index|source]] · 6 [[concepts/_index|concepts]] · 8 [[entities/_index|entities]] · 6 domain pages). Full maintenance history in [[meta/maintenance/_index|Maintenance archive]].

## Active Threads
- **✅ Seattle trip — complete** (Jul 21–25, 2026, returned Sat Jul 25). All 5 days done: [[Pike Place Market]] city day → Rainier (Paradise/Skyline) → Olympic (Hurricane Ridge + Lake Crescent + Sol Duc Falls + Port Angeles) → Olympic (Hoh Rainforest + Ruby Beach) → Seattle depart. See [[Seattle Trip 2026-07]] + [[Olympic National Park]] + [[Mount Rainier National Park]].
- **🍰 Post-trip bake — pending:** Fresh Washington raspberries sourced at [[Pike Place Market]] (Tue Jul 21). [[Raspberry Chocolate Cake]] status: `untested` as of 2026-12-02 (**130 days** post-return). Update the recipe page when done.
- **Phase 4 — Retrieval** ([[qmd]]) is the next infrastructure phase (see [[Second Brain Roadmap]]), once the wiki outgrows the index (~100 sources).
- **Phase 1.5 — Sync** (GitHub auth) is still pending; see [[Second Brain Roadmap]] → `~/brain-infra/README.md` → `activate-sync.sh`.
