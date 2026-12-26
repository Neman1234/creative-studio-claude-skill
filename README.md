# Creative Studio

Design, frontend, animation, motion graphics, AI media, SEO, Google Workspace, outreach, lazy-dev/code-review, and developer skills from thirteen open-source collections, in one package — 188 skills behind a single `studio` entry point.

Start with the `studio` skill, or just describe the task; `studio` routes you to the right skill(s).

## Sources

| Collection | Repository | Commit | License | Skills |
|---|---|---|---|---|
| ui-ux-pro-max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | 81926e8 | MIT | 7 |
| emil | https://github.com/emilkowalski/skills | f2a50de | MIT | 21 |
| taste | https://github.com/leonxlnx/taste-skill | 952435f | MIT | 1 |
| garden | https://github.com/ConardLi/garden-skills | f2d7ade | MIT | 6 |
| motion | https://github.com/charlie947/motion-graphics-skills | 229022e | MIT | 15 |
| impeccable | https://github.com/pbakaus/impeccable | fd00b34 | Apache-2.0 | 1 |
| scroll-craft | https://github.com/nateherkai/scroll-craft | 75d81f7 | MIT | 1 |
| open-seo | https://github.com/every-app/open-seo | 0c8af8d | MIT | 12 |
| googleworkspace/cli | https://github.com/googleworkspace/cli | a03c82b | Apache-2.0 | 95 |
| Agent-Reach | https://github.com/Panniantong/Agent-Reach | aa2aaa6 | MIT | 1 |
| anthropics/skills | https://github.com/anthropics/skills | c82f95b | — | 19 |
| website-builder-setup | https://github.com/tenfoldmarc/website-builder-setup | — | none upstream | 1 |
| ponytail | https://github.com/dietrichgebert/ponytail | c018488 | MIT | 7 |

Plus the bundled `studio` router skill (not from any upstream repo) — 188 skills total.

License texts are in `licenses/`, one subfolder or file per collection; some individual skills carry further font or asset licenses in their own folders.

## What each collection covers

- **ui-ux-pro-max, emil, taste, garden, motion, impeccable** — design direction, frontend builds, UI animation/gestures, motion graphics and video, AI image generation, logos/banners/slides, and a local-knowledge-base retriever.
- **scroll-craft** — scroll-driven animation and parallax effects.
- **open-seo** — SEO audits, keyword research/clustering, competitor and competitive-landscape analysis, link prospecting, local SEO, and AI-visibility auditing. Ships an MCP server (`.mcp.json` → `https://app.openseo.so/mcp`).
- **googleworkspace/cli** — Gmail, Calendar, Drive, Docs, Sheets, Slides, Forms, Chat, Meet, Keep, Tasks, People, Classroom, Apps Script and ModelArmor skills, plus multi-step workflows, single-purpose recipes, and role-based persona skills.
- **Agent-Reach** — multi-channel outreach automation: lead discovery, personalized messaging, campaign management.
- **anthropics/skills** — developer and authoring tools: skill-creator, mcp-builder, web-artifacts-builder, webapp-testing, canvas-design, algorithmic-art, frontend-design, brand-guidelines, theme-factory, docx/pdf/pptx/xlsx, and more.
- **website-builder-setup** — one-time guided install of UI/UX Pro Max, Framer Motion and the 21st.dev Magic MCP server.
- **ponytail** — lazy senior dev mode for coding tasks (smallest-diff discipline), plus one-shot code review, repo audit, tech-debt ledger, benchmark display, a help card, and a task-to-PR flow. Not design-related; bundled here because it arrived with this collection. Only the 7 `skills/*/SKILL.md` instruction skills are included — upstream's cross-editor hook/statusline/webhook "task board" system (which can optionally POST task data to an external URL) was left out as out of scope for a skills bundle.

## Changes from upstream

- Automatic hooks removed: impeccable's session/edit/stop hooks and the taste skill's stop hook.
- gpt-image-2: script paths in SKILL.md updated.
- Test folders and caches left out.
- Added the `studio` router skill, which now also covers SEO, Google Workspace, outreach, and the Anthropic developer-tool skills.
- `website-builder-setup` included unmodified from upstream.
- From ponytail: only the `skills/` folder's 7 SKILL.md skills included. Left out: the multi-editor hook/statusline/band tracking system (JS hooks, `.claude.json`/settings wiring, local CSV task ledger, optional webhook POST of task data) and the non-Claude plugin manifests (.codex-plugin, .devin-plugin, .grok-plugin, .kimi-plugin, .qoder-plugin, etc.).

## Needs

- Node 22+ and Chrome/Chromium for the taste skill checkers; Python 3 for ui-ux-pro-max; ffmpeg for video export.
- impeccable downloads a checksum-verified binary from its GitHub releases on first use.
- open-seo's skills call its hosted MCP server at `app.openseo.so`.
- googleworkspace/cli skills need Google Workspace OAuth credentials configured for the relevant APIs (Gmail, Calendar, Drive, etc.).
- website-builder-setup runs `npm install -g`, edits `~/.claude.json` to add an MCP server, and needs a 21st.dev API key — read it before running.
- Paid or optional keys: OPENAI_API_KEY, GEMINI_API_KEY and others, depending on the skill.

## Install

### Claude Code

This repo is both a plugin (`.claude-plugin/plugin.json`) and its own marketplace (`.claude-plugin/marketplace.json`), so there are two ways to install it. Since either installs without a review step, you may want to skim the skills under `skills/` first — see [Plugin security and trust](https://code.claude.com/docs/en/plugins/security.md).

**Option 1 — direct install (requires Claude Code v2.1.337+):**

```text
/plugin install Neman1234/creative-studio-claude-skill
```

This repo holds a single plugin, so Claude Code installs it at user scope with no confirmation step and runs `/reload-plugins` for you.

**Option 2 — add the marketplace, then install (works on older versions too):**

```text
/plugin marketplace add Neman1234/creative-studio-claude-skill
/plugin install creative-studio@creative-studio-claude-skill
```

Or as one line: `/plugin install creative-studio --marketplace Neman1234/creative-studio-claude-skill`

From a shell, without starting a session:

```bash
claude plugin marketplace add Neman1234/creative-studio-claude-skill
claude plugin install creative-studio@creative-studio-claude-skill
```

Once installed, confirm it worked: type `/` in a session and look for skills under `/creative-studio:<skill>`, or run `claude plugin list` in your shell.

### Manual / other hosts

Copy this folder to `~/.claude/plugins/creative-studio` or add it as a local plugin, then ask for `studio`.
