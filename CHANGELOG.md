# Changelog

## 3.0.0

### Changed (breaking)
- Consolidated all 188 skills into **one skill**: `studio`. The other 187 are no longer independently registered or invocable by name — they're reference material under `skills/studio/references/<name>/`, each with its original `SKILL.md` renamed to `INSTRUCTIONS.md` and its own `scripts/`/`assets/`/`references/` carried over unchanged.
- Rewrote `studio`'s frontmatter `description` to be the sole trigger for the entire plugin's functionality (previously it only needed to cover "could this span several skills"; now it has to cover everything, since nothing else is separately discoverable).
- Rewrote `studio`'s top-of-file routing instructions: the old "load with the Skill tool" guidance is gone (nothing left to load that way); it now says to `Read` each `references/<name>/INSTRUCTIONS.md` directly.
- Fixed the one internal path that referenced a skill's old location: `gpt-image-2`'s `${CLAUDE_PLUGIN_ROOT}/skills/gpt-image-2/scripts/...` → `.../skills/studio/references/gpt-image-2/scripts/...`.
- `plugin.json` and `marketplace.json` descriptions updated to describe one skill rather than a bundle of 188.
- No content removed — this is a reorganization, not a trim. Every topic's full instructions, scripts, and assets are still present and still fully usable; they're just reached by `studio` reading a file instead of by name.

### Why
188 separately-listed skills was unwieldy to install and browse. This matches the progressive-disclosure pattern used for any large individual skill (lean entry point, detailed content loaded on demand) — just applied across the whole plugin instead of within one skill.

## 2.2.0

### Added
- 7 skills from https://github.com/dietrichgebert/ponytail (by @DietrichGebert): `ponytail` (lazy senior dev mode), `ponytail-review`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`, `ponytail-task-to-pr`. MIT licensed; license text added under `licenses/`.
- New "Lazy senior dev mode, code review, and repo audits" section in the `studio` router, flagged as a different domain from the rest of the plugin.

### Left out (scope decision)
- Ponytail's cross-editor hook/statusline/band tracking system: JS hooks for Claude Code, Cursor, Codex, Copilot, Qoder, Kimi, Grok and others; a local task-board CSV ledger; and an optional webhook that can POST each turn's task data (tokens, cost, optionally task names) to an external URL. This is an automation/telemetry layer that needs its own install and configuration, not something to fold silently into a skills bundle.
- Non-Claude plugin manifests (`.codex-plugin`, `.devin-plugin`, `.grok-plugin`, `.kimi-plugin`, `.qoder-plugin`, etc.), benchmarks, tests, and examples.

### Changed
- Description and author fields updated to reflect thirteen source collections.

## 2.1.0

### Added
- `website-builder-setup` skill, from https://github.com/tenfoldmarc/website-builder-setup (by @tenfoldmarc), included unmodified. It is a guided install of UI/UX Pro Max, Framer Motion and the 21st.dev Magic MCP. It runs `npm install -g`, edits `~/.claude.json` and needs a 21st.dev API key, so read it before running. The upstream repo has no license file, so none is bundled.

### Changed
- The `studio` router now lists `website-builder-setup` under the website section.
- Description and author fields updated to reflect twelve source collections.

## 2.0.0

### Added
- 128 skills from five more open-source collections:
  - `scroll-craft` (1 skill) from https://github.com/nateherkai/scroll-craft — scroll-driven animation and parallax.
  - `open-seo` (12 skills) from https://github.com/every-app/open-seo — SEO audits, keyword research/clustering, competitor and competitive-landscape analysis, link prospecting, local SEO, AI-visibility auditing. Ships an MCP server pointing at `app.openseo.so`.
  - `googleworkspace/cli` (95 skills) from https://github.com/googleworkspace/cli — Gmail, Calendar, Drive, Docs, Sheets, Slides, Forms, Chat, Meet, Keep, Tasks, People, Classroom, Apps Script and ModelArmor skills, plus workflows, recipes, and persona skills.
  - `Agent-Reach` (1 skill) from https://github.com/Panniantong/Agent-Reach — multi-channel outreach automation.
  - `anthropics/skills` (19 skills) from https://github.com/anthropics/skills — skill-creator, mcp-builder, web-artifacts-builder, webapp-testing, canvas-design, algorithmic-art, frontend-design, brand-guidelines, theme-factory, docx/pdf/pptx/xlsx, and more.
- License texts for all five new collections added under `licenses/`.

### Changed
- The `studio` router rewritten to add sections for scroll/parallax, SEO, Google Workspace, outreach, and developer/authoring tools.
- Plugin description and author fields updated to reflect eleven source collections.
- Version bumped to 2.0.0 to mark the jump from 52 to 180 skills.

## 1.0.0
- Initial release: 52 skills (51 skills + the `studio` router) from six open-source collections: ui-ux-pro-max, emil, taste, garden, motion, impeccable.
