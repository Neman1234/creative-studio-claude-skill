# Changelog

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
