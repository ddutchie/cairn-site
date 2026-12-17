# Cairn site ↔ app sync tracker

This file records how far the marketing/docs site (`cairn-site`) has been brought up
to date against the main Cairn app's changelogs (`../cairn/changelogs/`).

**When you update the site for new features:** read every `../cairn/changelogs/vX.Y.Z.md`
*newer* than the "Last synced app version" below, fold the user-facing ones into the site,
then bump the version and date here and append a row to the log. That way you never have
to re-read the whole changelog history — only the delta since the last sync.

> **Note on mobile:** the native mobile app is **not released** (still in testing). The old
> desktop "Mobile Access" browser companion and its `docs/mobile.html` page were removed in v3.1.8.
> Keep mobile claims off the site — no App Store / download language until the app ships.

---

## Last synced app version: **v3.3.9** (pending release; app `package.json` is 3.3.8)

- **Sync date:** 2026-12-17
- **Site pages touched this pass:** `docs/agent.html` (new "The Agent view", "Needs you", worktrees, Architecture sections; context ring breakdown; ⌘6 shortcut fix), `docs/ai-chat.html` (answers from notes, task preview, voice mode, AI privacy, topic grouping and search, titles, approvals mid-turn), `docs/notes-editor.html` (AI writing ⌘J, #no-ai, Turn into tasks, template section, extra markdown), `docs/workspace.html` (project links, archive/delete/rename, workspaces on this computer, S3 and project-scoped sync), `docs/board.html` (Quick capture Auto, images, people assignee), `docs/today.html`, `docs/people.html`, `docs/external-tools.html` (tool groups), `docs/index.html` (Getting Started: "Next release" badges removed, S3), `index.html`, `docs/_tools.json` (+ `codebase_map`, `codebase_annotate`, `propose_tasks`, `get_db_schema`, `query_db`, `calculate`), `docs/_nav.json` anchors.
- **Screenshots:** every standard shot regenerated (light + dark); new `docs/agent-architecture.png` (Parts map + Health) from a seeded codebase map in `tests/fixtures/screenshot-fixture.ts`.
- **Held for app PR 455:** the three SQL/calculator tools. If PR 455 is not released with 3.3.9, revert those rows in `_tools.json` and re-run the sync.
- **Deliberately left out:** arcade games and mobile (everything in 3.3.0 Arcade, 3.3.3 and the arcade lines elsewhere; mobile sync removal); What's New card (not wanted); dependency bumps, release-build fixes, Linux/Windows CLI-launch fixes, Electron/CI items; small MCP bug fixes (`create_task`, `ensure_note`); the `---js` frontmatter security fix and note-write failure handling (no user-facing doc surface); font/image extension fix on Linux; voice speech-formatting details (summarised only); Settings UI polish in 3.3.9 (date/time pickers, popovers). Dropbox sync is mentioned lightly because the sign-in stays disabled until the app is registered.
- **Still missing screenshots:** project Overview with links, Notes Templates section, grouped conversations, Needs you, a populated Agent session (the fixture has no coding-session transcript), the Touched tab.

---

---

## Feature coverage map (what the site documents, and where)

| Feature | Introduced | Site location |
|---|---|---|
| Heartbeat **automations** (schedule builder, recipes, approvals, notification center) | v2.6.0 | `docs/automations.html` (dedicated page) |
| Connector-aware automations | v2.6.1 | `docs/automations.html` |
| **Usage** view (tokens/cost/requests, per-model spend, prompt cache) | v2.6.6–v2.6.7 | `docs/usage.html` (dedicated page) |
| Obsidian vault import (preview, exclude, conflict-safe, undo) | v2.5.16, v2.6.1, v2.6.8 | `docs/workspace.html`, `docs/index.html` |
| Editor Edit/Read modes + Live Preview toggle, inline callouts/code/tables/math/mermaid | v2.6.3 | `docs/notes-editor.html` |
| Accent colour presets | v2.5.15 | `docs/index.html`, `index.html` |
| Custom slash commands + community commands | v2.5.18 | `docs/ai-chat.html` |
| Community **AI providers** (install from catalog) | v2.5.19–v2.5.20 | `docs/ai-chat.html` |
| Model picker search/favourites, cost + logo rows, image/PDF attachments | v2.5.18, v2.5.20 | `docs/ai-chat.html` |
| Board priority filters + search | v2.6.1 | `docs/board.html` |
| Slack MCP + pre-registered-app OAuth fields | v2.6.4 | `docs/external-tools.html` |
| MCP **server** (Cairn → external clients) | early | `docs/mcp.html` |
| MCP **client** / External Tools (Cairn → remote MCP servers + HTTP APIs) | v2.3.4 | `docs/external-tools.html` |
| AI Tool Builder ("Build with AI") | v2.3.4–v2.3.5 | `docs/external-tools.html` |
| OAuth 2.1 sign-in for MCP servers + HTTP services | v2.3.4, v2.5.7 | `docs/external-tools.html` |
| Community tool registry / Browse Community | v2.5.6–v2.5.8 | `docs/external-tools.html` || Multi-operation community services | v2.5.8 | `docs/external-tools.html` |
| Per-project tool attach | v2.3.4 | `docs/external-tools.html` |
| Secure credential storage (OS keychain) | v2.3.4, v2.5.9 | `docs/external-tools.html`, `docs/ai-chat.html` |
| Calendar view (⌘4) | v2.3.4 | `docs/calendar.html` |
| Saved AI providers + per-surface model picker | v2.5.9 | `docs/ai-chat.html` |
| Provider credit-balance badge | v2.5.10 | `docs/ai-chat.html` |
| models.dev auto context-window detection | v2.5.6 | `docs/ai-chat.html` |
| Subagents (dispatch → research/write) | v2.5.4–v2.5.5 | `docs/ai-chat.html`, `docs/agent.html` |
| In-chat gear settings popover | v2.5.5 | `docs/ai-chat.html` |
| Clickable external-tool result chips | v2.5.7 | `docs/ai-chat.html` |
| Knowledge Graph: canvas Force + cluster hulls, sunburst Radial, spotlight | v2.3.5 | `docs/knowledge-graph.html` |
| Live Preview (hide-markers-while-typing) | v2.5.6 | `docs/notes-editor.html` |
| Distraction-free / fullscreen note editing (⌘.) | v2.5.2 | `docs/notes-editor.html` |
| Reusable note templates + placeholders | v2.5.0 | `docs/notes-editor.html` |
| Markdown export (note + whole project) | v2.5.0 | `docs/notes-editor.html` |
| Drag notes / folders / cards between projects & folders | v2.5.4 | `docs/notes-editor.html`, `docs/board.html`, `docs/index.html` |
| Board / Kanban (WIP limits, dependencies, tags, archive, cross-project drag) | core | `docs/board.html` (dedicated page) |
| Merge projects | v2.5.9 | `docs/workspace.html` || New MCP-server tools (tag_note/tag_task, templates, due/overdue, semantic, rename/move) | v2.5.0+ | `docs/mcp.html` |
| **Dashboards removed** (legacy ones converted to markdown notes) | v3.1.3 | `docs/dashboards.html` (removal notice) |
| Project Overview: Shipped this week, At risk, weekly review / daily brief notes | v3.1.0 | `docs/board.html`, `index.html` |
| Board saved views + extra filters, live agent status on cards, shared right-click menus | v3.1.0, v3.1.6 | `docs/board.html`, `docs/calendar.html` |
| Quick capture (⌘⇧Space) | v3.1.0 | `docs/index.html`, `docs/board.html`, `index.html` |
| Find in note (⌘F), search excerpts/phrases, note font, changed-note dots | v3.0.13, v3.1.6, v3.1.7, v2.7.5 | `docs/notes-editor.html`, `index.html` |
| Knowledge Graph: neighbourhood mode, 3D layout, background layout, live refresh, `get_graph` | v3.0.12–v3.1.7 | `docs/knowledge-graph.html`, `index.html` |
| Insights: 8th "Semantic" canvas (was missing from docs) | v2.1.x | `docs/insights.html`, `index.html` |
| Automations: scripts, env vars, Develop agent, live watch, run logs, retries/auto-pause, daily budget | v2.7.4, v3.1.0 | `docs/automations.html`, `index.html` |
| Usage: per-thread grouping, cache-write accounting, suffix-aware estimates | v3.0.19, v3.0.21, v2.6.14 | `docs/usage.html`, `index.html` |
| Bring-your-own local inference (bundled llama.cpp removed), Local servers detection, per-provider API protocol | v3.0.0, v3.0.4, v3.1.4 | `docs/index.html`, `index.html` |
| **Today** daily brief (lanes, decisions, drafts, meetings, carry-over, history rail, `get_today`) | v3.2.0 | `docs/today.html` (dedicated page) |
| **People** layer (people list, person page, 1:1 prep, relationships + org chart, @ mention, migration, privacy, `people` tool) | v3.2.4 (launch 3.3.0) | `docs/people.html` (dedicated page), `index.html` |
| Own agent engine replaces DeepSeek harness; sandboxed shell | v3.1.8 | `index.html`, `docs/index.html` (agent page handled separately) |
| Shorter 5-step onboarding; view shortcuts re-numbered (Board ⌘3 … Agent ⌘6, Graph ⌘8, Insights ⌘9) | v2.7.6, v3.0.0 | `docs/index.html`, `docs/board.html`, `docs/calendar.html`, `docs/knowledge-graph.html`, `docs/insights.html`, `docs/idea-flow.html` |
| **Agent view** (sessions beside editor, Touched, Needs you, Focus mode, git worktrees, folder switch, Chats\|Agent sidebar switch) | v3.3.1, v3.3.7 | `docs/agent.html`, `index.html` |
| **Architecture** codebase map (Parts, Health, descriptions, `codebase_map` / `codebase_annotate`) | v3.3.0–v3.3.2 | `docs/agent.html`, `docs/mcp.html`, `index.html` |
| Project links, delete / archive / rename / merge projects, Tools row | v3.3.0, v3.3.5 | `docs/workspace.html`, `index.html` |
| Templates section, AI writing (⌘J), #no-ai, Turn into tasks, extra markdown | v3.3.3, v3.3.5, v3.3.7 | `docs/notes-editor.html`, `index.html` |
| Chat: note sources, task preview, voice mode, AI privacy, topic grouping, search in messages | v3.3.5, v3.3.7 | `docs/ai-chat.html`, `docs/index.html`, `index.html` |
| Quick capture Auto, board images, people assignee | v3.3.3, v3.3.7, v3.3.8 | `docs/board.html`, `index.html` |
| Sync via S3 bucket / Dropbox, project scope, join from sync folder, workspace switcher | v3.3.7 | `docs/workspace.html`, `docs/index.html` |
| Device Sync (desktop side; needs unreleased mobile app) | v2.4.0–v2.4.14 | Mentioned lightly only — **held back until mobile ships** |

---

## Deliberately NOT surfaced yet

- **Device Sync** as a headline feature — it only does anything paired with the mobile app,
  which is unreleased. Keep to a light mention at most.
- **Mobile** (native app, Device Sync) — no store/download language. The desktop browser companion no longer exists.

---

## Sync log

| Date | Synced to | Notes |
|---|---|---|
| 2026-11-17 | v3.2.0 | Central data, round 2: `<head>` + header generated, prev/next strict order, `export-site-data.js` in app repo, `docs/_views.json` + shortcuts table, mock-parity guard; caught 7 stale prev/next cards, Board-link drift, `&amp;` escaping. |
| 2026-11-17 | v3.2.0 | Central helpers: `sync-site.mjs` + `_nav.json` + `_tools.json` (sidebars, tool tables/counts generated; `--check` gate), `AGENTS.md`. Caught drift: Board link missing from notes-editor sidebar, restored. |
|---|---|---|
| 2026-11-17 | v3.2.0 | Central helpers: `sync-site.mjs` + `_nav.json` + `_tools.json` (sidebars, tool tables/counts generated; `--check` gate), `AGENTS.md`. Caught drift: Board link missing from notes-editor sidebar, restored. |
| 2026-11-17 | v3.2.0 | Today pass: new `docs/today.html`, Today links in all sidebars, homepage row, `get_today` in MCP/chat/agent docs, MCP count 19→20, onboarding + shortcuts refresh, regenerated screenshots (incl. `today.png`, fixed blank `usage.png`). |
| 2026-11-19 | v3.2.4 | People pass: new `docs/people.html`, `people` tool in MCP/chat/agent tables, homepage row, sidebars, four People screenshots (light + dark). Held on `feat/people-docs` until launch. |
| 2026-11-20 | v3.3.0 (partial) | Tool list only: `people` row covers teams, `archive`, `merge`, `team_upsert`/`team_delete` and ended relationships (no longer "only when the People feature is on"); `_tools.json` version v3.3.0. New "Instructions for agents" section on `docs/mcp.html` (the server now sends its workflow at connect). Screenshots regenerated with the teams fixture. Tool set unchanged vs the app exporter. The rest of v3.3.0 (new People pictures, mobile sync removal) still to fold in, so "Last synced" stays v3.2.4. |
| 2026-11-20 | v3.3.0 (partial) | People page expanded: Preview callout replaced (People is in the sidebar, ⌘7); list groupings; Teams, Who manages whom and "Pictures of your people" sections (org chart by team, Relationships, Time zones, Rhythm, Bridges, Map and Globe); merging duplicates; people tool line. Eight new People screenshots (light + dark) from `tests/e2e/screenshots.spec.ts`. `_views.json` refreshed: People takes ⌘7, Graph ⌘8, Insights ⌘9, Automations unnumbered. Mobile sync removal still not covered. |
| 2026-12-17 | v3.3.9 (pending) | Full catch-up v3.2.5 → v3.3.9, see "Last synced" above. Earlier same-day row follows: |
| 2026-12-17 | v3.3.9 (pending, tools only) | Tool list only: `get_db_schema`, `query_db` (with `near`) and `calculate` added in a new "Questions and maths" section of `docs/mcp.html`, one row each in `docs/ai-chat.html`, tool count 21→24 on `mcp.html` and `index.html`. Not yet on the site and still missing from `_tools.json`: `codebase_map`, `codebase_annotate` (coding/MCP) and `propose_tasks` (chat). Held until app PR 455 is released. |
| 2026-12-11 | (no version bump) | Getting Started rewritten as a numbered setup walkthrough (install, folder, project, AI model, tools, views, voice, first day, second computer). Steps from unreleased work (3.3.7 voice; onboarding, iPhone setup and workspace join from open PRs 409–411) carry a "Next release" badge. New `docs/_flags.json`: the iPhone step (Step 10) sits in a `mobile` flag region, off until the app launches. Workspace & Files no longer suggests keeping the workspace folder in iCloud Drive or Dropbox; it points to Device sync. |
|---|---|---|
| 2026-11-17 | v3.2.0 | Today pass: new `docs/today.html`, Today links in all sidebars, homepage row, `get_today` in MCP/chat/agent docs, MCP count 19→20, onboarding + shortcuts refresh, regenerated screenshots (incl. `today.png`, fixed blank `usage.png`). |
|---|---|---|
| 2026-10-30 | v3.1.8 | Catch-up v2.6.10 → v3.1.8 for everything except agent/chat/MCP pages. Dashboards page turned into a removal notice and its sidebar links dropped from the pages owned by this pass; Overview delivery, board filters/saved views, note find/search/font, graph neighbourhood + 3D, Insights Semantic canvas, automation scripts/budget/retries, usage thread grouping, 5-step onboarding, BYO local inference, view shortcuts (Board ⌘3, Calendar ⌘4, Idea Flow ⌘5, Agent ⌘6, Graph ⌘8, Insights ⌘9), MCP tool names consolidated (idea flow / graph sections). Device Sync and the native mobile app intentionally not headlined. |
| 2026-10-31 | v3.1.8 | Mobile Access (LAN browser companion) removed from the app: `docs/mobile.html` deleted and its "Mobile Companion" sidebar links and the PRD Generator "Next" card dropped. |
| 2026-08-07 | v2.6.9 | Catch-up from v2.5.10 → v2.6.9. Added Automations + Usage docs pages (with sidebar links across all docs pages), refreshed Notes editor (Edit/Read + Live Preview toggle + inline blocks), AI Chat (model picker search/favourites/cost, community AI providers, attachments, slash commands, max output tokens), Board (priority filters + search), External Tools (Slack/pre-registered-app OAuth), Workspace (vault import, code directory), Getting Started (vault detection, accent colours), homepage (Automations + Usage rows, community providers, attachments, accent colours). Mobile intentionally left untouched. |
| 2026-07-26 | v2.5.10 | Big catch-up from ~v2.0. Added External Tools (MCP client) page + Calendar page; refreshed MCP tool reference (37→51), AI Chat, Notes editor, Knowledge Graph, homepage. Mobile intentionally left untouched. |
| 2026-07-26 | v2.5.10 | Added a **live community connectors browser** (`assets/community.js` + modal CSS). Fetches `manifest.json` straight from the cairn-community repo (GitHub raw, CORS `*`) client-side and renders searchable/filterable cards with the same inline logos, blurbs, endpoints, and OAuth/API-key badges the app uses. Triggered by `[data-community-trigger]` buttons on `docs/external-tools.html` and the homepage. It's a read-only catalog preview — install still happens in-app (Settings → Tools → Browse). |

---

## Site helpers (see AGENTS.md)

- `node sync-site.mjs` regenerates docs sidebars from `docs/_nav.json` and
  the mcp.html / ai-chat.html tool tables + tool counts from
  `docs/_tools.json`. `node sync-site.mjs --check` is the gate.
  Never hand-edit between the NAV/TABLE/ROWS markers.

## Live community browser (how it works)

- **Source of truth:** `https://raw.githubusercontent.com/ddutchie/cairn-community/main/manifest.json`
  (identical to what the app reads via `electron/lib/community-registry.ts`).
- **Why it works on a static site:** GitHub raw returns `access-control-allow-origin: *`, so
  the browser can `fetch()` it directly — no backend, no proxy, no build step.
- **Files:** `assets/community.js` (fetch + modal + render + minimal SVG sanitiser) and the
  `.cc-*` styles appended to `assets/style.css`. Add a `data-community-trigger` button on any
  page and include `community.js` to enable it. On the homepage the button also carries
  `data-community-docs="root"` so the modal's "External Tools docs" link resolves to `docs/…`.
- **If the registry schema changes:** update `normalise()` / `flatten()` in `community.js` to
  match the new `manifest.json` shape (mirrors `shared/chat/registry-schema.ts` in the app).
