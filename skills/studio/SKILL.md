---
name: studio
description: >-
  Creative Studio: a single skill covering UI/UX and frontend design, animation and
  motion graphics, AI image generation, logos/banners/slides/articles, scroll and
  parallax effects, SEO and AI-visibility audits, Google Workspace automation (Gmail,
  Calendar, Drive, Docs, Sheets, Slides, Forms, Chat, Meet, Apps Script), multi-channel
  outreach and lead generation, developer and authoring tools (skill and MCP-server
  building, docx/pdf/pptx/xlsx), and lazy-senior-dev-mode coding discipline with code
  review and repo audits. Use for any request to design, build, redesign, critique,
  animate, or polish a UI, app, or website; create a logo, banner, slide deck, or
  image; make a motion graphic or video; audit or improve SEO or AI visibility;
  automate a Google Workspace task; find leads or write outreach; build a skill, MCP
  server, or Office file; or write, review, or audit code with a minimal-diff,
  senior-engineer discipline. Also use when the user asks for "studio" or what is
  available.
---

# Creative Studio

This is the plugin's only skill. Everything below is reference material, not separate
skills — each topic has its own folder under `references/`, with an `INSTRUCTIONS.md`
(and often its own `scripts/`, `assets/`, or `references/` beside it, carried over
unchanged from its original skill folder).

Route the request to the smallest set of topics below, then **read**
`${CLAUDE_PLUGIN_ROOT}/skills/studio/references/<folder>/INSTRUCTIONS.md` for each one
before doing the work. Do not try to load these by name with the Skill tool — only
`studio` itself is a registered skill.

## Rules

- Pick one lead topic. Add others only for a distinct stage: direction, then build, then motion, then review.
- Several topics hold strong, conflicting taste rules. The user's brief wins, then the lead topic. Do not blend the rule sets of `design-taste-frontend`, `impeccable` and `web-design-engineer` in one build.
- Ask before any paid API call or any download or run of a binary.

## Pick a visual direction, palette, fonts, UX rules

- `ui-ux-pro-max`: UI/UX design intelligence for web, mobile, and desktop.
- `design-system`: Token architecture, component specifications, and slide generation.
- `brand`: Brand voice, visual identity, messaging frameworks, asset management, brand consistency.
- `ui-styling`: Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual designs

## Build or redesign a marketing/company website

- `website-builder-setup`: One-time guided install of UI/UX Pro Max, Framer Motion and the 21st.dev Magic MCP. Run it first if those tools are not set up yet; it installs software and asks for a 21st.dev API key, so confirm before running.

- `design-taste-frontend`: tasteskill 2.5.1, the anti-slop frontend skill.
- `web-design-engineer`: Build or redesign polished browser-rendered visual artifacts with HTML/CSS/JavaScript/React: pages, dashboards, prototypes, slide decks, animations, UI mockups, and data 

## Design, critique, audit or polish any frontend

- `impeccable`: Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens, or a design s
- `emil-design-eng`: Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great.
- `apple-design`: Apple's approach to interface design and fluid, physical motion, translated for the web.
- `break-ui`: Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long labels, non-Lat
- `fix-layout-shift`: Find and fix every layout shift in an app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that changes width 
- `mobile-native`: Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed.
- `pick-ui-library`: Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and drop, state, styling
- `prototype`: Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one that feels r
- `learn-taste`: Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check.
- `ask-emil`: Ask which skill or flow fits your situation.
- `ask-sonner`: Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismissing and persisting t
- `write-swift`: How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors, task groups

## UI animation and gestures in code

- `animate`: Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, which prop
- `animate-expo`: Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it runs on, which p
- `animation-performance`: Keep web animations inside the frame budget — animate composite-only properties, keep motion off the main thread when the page is busy, and find the cause when an animati
- `animation-vocabulary`: Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS
- `choreograph`: Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one intentional mo
- `gestures`: Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible.
- `find-animation-opportunities`: Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't.
- `improve-animations`: Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents (or ch
- `review-animations`: Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy.
- `remove-animations`: Find the animations an interface doesn't need and remove them — motion on keyboard actions, high-frequency surfaces, functional data, and decoration with no purpose — the

## Motion graphics and video

- `motion-brief-writer`: Turns a rough idea for an animated graphic into a precise build brief for Claude Code, in your own brand.
- `motion-prompt-writer`: Write a complete 8-part Claude Motion prompt (The bar, Format, The one rule, Look, Motion, Never, Before you finish, The scene) for one short looping motion graphic, in y
- `reference-to-motion`: Turn references you admire into a scene-by-scene Claude Motion prompt for your own topic and brand.
- `brand-intake`: The setup step every other skill in this pack reads.
- `motion-effects`: Build any of 16 premium motion effects from scratch in your own brand, as one 8-second looping HTML file with window.seek(seconds) so it exports frame-exact to MP4 or GIF
- `launch-video`: Make a 30-45 second product launch video in code with Claude Code, the kind SaaS companies post on launch day.
- `apple-launch-film`: Rebuild an Apple-style Mac launch film entirely in code with Claude Code.
- `title-sequence-3d`: Make a cinematic 3D title sequence (8-15 seconds) in code with Claude Code and Three.js.
- `vox-explainer`: Make a short Vox-style documentary explainer (30-60 seconds) entirely in code with Claude Code.
- `animated-chart`: Make a looping animated chart for LinkedIn or a newsletter in code with Claude Code.
- `milestone-reveal`: Make a 12-second looping milestone clip in code with Claude Code.
- `model-showdown`: Give the same motion brief to three AI models, keep each first try, render all three the same way and stack them into one comparison video with model names and logos.
- `newsletter-promo`: Turn a newsletter edition into a 12-20 second promo clip for LinkedIn, Instagram or X that drives people to read and subscribe.
- `loop-cover`: Turn a newsletter or blog cover into a seamless looping GIF at 896 x 640, 180 frames at 20fps.
- `reel-export`: Turn any horizontal or square motion video into a 1080 x 1920 Instagram Reel or TikTok that uploads cleanly.
- `motion-showreel`: 用代码制作图形、文字或界面动画视频，输出 MP4 和可编辑源码，最长 20 分钟。适用于动效作品集、产品片、UI 动效、动态排版、Logo 片头、生成艺术与讲解视频；支持独立选择 BGM/音效来源、用户口播，以及用用户提供的口播稿通过 TTS 合成语音。不用于实拍制作、写实人物生成或一般视频剪辑。
- `web-video-presentation`: 把一篇文章或口播稿，做成"看起来像视频"的点击驱动 16:9 网页演示，可选合成口播音频。流程：原始文章 → **一次产出**口播稿 + outline 开发计划 → 用户**一次对齐** 5 件事（稿子 / outline / 主题 / 素材 / 开发模式）→ 网页开发（逐章 / 顺序 / 并行）→ 可选音频合成（provider-ag

## AI image generation

- `gpt-image-2`: 面向 GPT Image 2 的图像生成 / 编辑技能。可在 3 种环境下使用：(A) Garden 本地模式，通过 OpenAI 兼容接口直接出图并落盘；(B) Host-Native 模式，把本 Skill 当作提示词工程指引，把渲染好的 prompt 交给宿主 Agent 自带的图像工具出图；(C) Advisor 模式，宿主无任何

## Logos, banners, slides, articles

- `design`: Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini, Atlas Cloud, MuAPI, or UberLLM AI), corporate identity program 
- `banner-design`: Design banners for social media, ads, website heroes, creative assets, and print.
- `slides`: Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies.
- `beautiful-article`: 把用户提供的素材（网页 URL / PDF / DOCX / Markdown / 纯文本 / 截图 / 粘贴材料）编辑、设计成一篇美丽的、可离线打开和分享的**单文件 HTML 网页文章**。基于 reacticle 组件协议：不手写裸 HTML/CSS，而用语义组件 + 受主题约束的 Raw 自由层；按 source→规划→双确认→生

## Answering from a local knowledge base

- `kb-retriever`: 面向本地知识库目录的检索和问答助手。核心流程：(1)分层索引导航 (2)遇到PDF/Excel时必须先读取references学习处理方法 (3)处理文件后再检索。按文件类型组合使用 grep、Read、pdfplumber、pandas 进行渐进式检索，避免整文件加载。用户问题涉及"从知识库目录回答问题/检索信息/查资料"时使用。

## Scroll and parallax effects

- `scroll-craft`: Build scroll-driven animations and parallax effects for the web.

## SEO, keyword research, and AI visibility

- `seo-audit`: Full technical and on-page SEO audit.
- `seo-report`: Generate SEO performance reports.
- `seo-coach`: Interactive SEO guidance and best practices.
- `seo-project-setup`: Set up an SEO project with tracking and structure.
- `keyword-research`: Discover and analyze target keywords.
- `keyword-clustering`: Group keywords by topic and intent.
- `competitor-analysis`: Analyze competitor SEO strategies.
- `competitive-landscape`: Map the competitive landscape for a niche.
- `link-prospecting`: Find link-building opportunities.
- `local-seo`: Optimize for local search visibility.
- `ai-visibility-audit`: Audit how visible a site is to AI assistants.
- `ai-prompt-research`: Research how AI models answer prompts in a niche.

## Google Workspace automation

### Core services
- `gws-gmail`: Gmail operations — read, search, label, archive.
- `gws-gmail-send`: Compose and send email.
- `gws-gmail-reply`: Reply to an email thread.
- `gws-gmail-reply-all`: Reply-all to an email thread.
- `gws-gmail-forward`: Forward an email.
- `gws-gmail-read`: Read email content.
- `gws-gmail-triage`: Triage and prioritize inbox.
- `gws-gmail-watch`: Watch for new emails matching criteria.
- `gws-calendar`: Google Calendar operations.
- `gws-calendar-agenda`: View calendar agenda.
- `gws-calendar-insert`: Create calendar events.
- `gws-drive`: Google Drive file operations.
- `gws-drive-upload`: Upload files to Drive.
- `gws-docs`: Google Docs operations.
- `gws-docs-write`: Write to Google Docs.
- `gws-sheets`: Google Sheets operations.
- `gws-sheets-read`: Read from Sheets.
- `gws-sheets-append`: Append data to Sheets.
- `gws-slides`: Google Slides operations.
- `gws-forms`: Google Forms operations.
- `gws-chat`: Google Chat operations.
- `gws-chat-send`: Send Google Chat messages.
- `gws-meet`: Google Meet operations.
- `gws-keep`: Google Keep notes.
- `gws-tasks`: Google Tasks.
- `gws-people`: Google People/Contacts.
- `gws-classroom`: Google Classroom operations.
- `gws-script`: Google Apps Script.
- `gws-script-push`: Push Apps Script code.
- `gws-admin-reports`: Google Workspace admin reports.
- `gws-shared`: Shared utilities for GWS skills.
- `gws-events`: Google Workspace Events API.
- `gws-events-subscribe`: Subscribe to workspace events.
- `gws-events-renew`: Renew event subscriptions.

### ModelArmor
- `gws-modelarmor`: Google ModelArmor content safety.
- `gws-modelarmor-create-template`: Create ModelArmor templates.
- `gws-modelarmor-sanitize-prompt`: Sanitize prompts with ModelArmor.
- `gws-modelarmor-sanitize-response`: Sanitize responses with ModelArmor.

### Workflows (multi-step automations)
- `gws-workflow`: General workflow runner.
- `gws-workflow-email-to-task`: Convert emails to tasks.
- `gws-workflow-file-announce`: Announce new files.
- `gws-workflow-meeting-prep`: Prepare for meetings.
- `gws-workflow-standup-report`: Generate standup reports.
- `gws-workflow-weekly-digest`: Create weekly digests.

### Recipes (single-purpose automations)
- `recipe-create-events-from-sheet`: Create calendar events from spreadsheet data.
- `recipe-send-team-announcement`: Send team announcements.
- `recipe-review-meet-participants`: Review meeting participants.
- `recipe-share-event-materials`: Share event materials.
- `recipe-backup-sheet-as-csv`: Backup a sheet as CSV.
- `recipe-batch-invite-to-event`: Batch invite to events.
- `recipe-block-focus-time`: Block focus time on calendar.
- `recipe-bulk-download-folder`: Bulk download Drive folder.
- `recipe-collect-form-responses`: Collect form responses.
- `recipe-compare-sheet-tabs`: Compare sheet tabs.
- `recipe-copy-sheet-for-new-month`: Copy sheet for new month.
- `recipe-create-classroom-course`: Create a Classroom course.
- `recipe-create-doc-from-template`: Create doc from template.
- `recipe-create-expense-tracker`: Create expense tracker.
- `recipe-create-feedback-form`: Create feedback form.
- `recipe-create-gmail-filter`: Create Gmail filter.
- `recipe-create-meet-space`: Create Meet space.
- `recipe-create-presentation`: Create presentation.
- `recipe-create-shared-drive`: Create shared drive.
- `recipe-create-task-list`: Create task list.
- `recipe-create-vacation-responder`: Set vacation responder.
- `recipe-draft-email-from-doc`: Draft email from doc.
- `recipe-email-drive-link`: Email a Drive link.
- `recipe-find-free-time`: Find free time slots.
- `recipe-find-large-files`: Find large files in Drive.
- `recipe-forward-labeled-emails`: Forward labeled emails.
- `recipe-generate-report-from-sheet`: Generate report from sheet.
- `recipe-label-and-archive-emails`: Label and archive emails.
- `recipe-log-deal-update`: Log deal updates.
- `recipe-organize-drive-folder`: Organize Drive folder.
- `recipe-plan-weekly-schedule`: Plan weekly schedule.
- `recipe-post-mortem-setup`: Set up post-mortem.
- `recipe-reschedule-meeting`: Reschedule a meeting.
- `recipe-review-overdue-tasks`: Review overdue tasks.
- `recipe-save-email-attachments`: Save email attachments.
- `recipe-save-email-to-doc`: Save email to doc.
- `recipe-schedule-recurring-event`: Schedule recurring event.
- `recipe-share-doc-and-notify`: Share doc and notify.
- `recipe-share-folder-with-team`: Share folder with team.
- `recipe-sync-contacts-to-sheet`: Sync contacts to sheet.
- `recipe-watch-drive-changes`: Watch Drive for changes.

### Persona skills (role-based workflows)
- `persona-content-creator`: Content creator workflows.
- `persona-customer-support`: Customer support workflows.
- `persona-event-coordinator`: Event coordinator workflows.
- `persona-exec-assistant`: Executive assistant workflows.
- `persona-hr-coordinator`: HR coordinator workflows.
- `persona-it-admin`: IT admin workflows.
- `persona-project-manager`: Project manager workflows.
- `persona-researcher`: Researcher workflows.
- `persona-sales-ops`: Sales operations workflows.
- `persona-team-lead`: Team lead workflows.

## Outreach and lead generation

- `agent-reach`: Multi-channel outreach automation — find leads, write personalized messages, and manage campaigns.

## Developer and authoring tools (from Anthropic)

- `skill-creator`: Create, edit, and optimize skills with eval benchmarking.
- `mcp-builder`: Build MCP servers.
- `web-artifacts-builder`: Build web artifacts.
- `webapp-testing`: Test web applications.
- `canvas-design`: Canvas-based design.
- `algorithmic-art`: Generate algorithmic art.
- `frontend-design`: Frontend design guidance.
- `brand-guidelines`: Brand guidelines management.
- `theme-factory`: Create UI themes.
- `slack-gif-creator`: Create GIFs for Slack.
- `academy-guide`: Learning guide for Claude capabilities.
- `discernment-nudge`: Discernment and reasoning nudges.
- `doc-coauthoring`: Co-author documents.
- `internal-comms`: Internal communications.
- `claude-api`: Claude API usage guidance.
- `docx`: Create and edit Word documents.
- `pdf`: Create and manipulate PDFs.
- `pptx`: Create PowerPoint presentations.
- `xlsx`: Create and edit Excel spreadsheets.

## Lazy senior dev mode, code review, and repo audits (not design-related)

These are a different domain from the rest of this plugin — general coding discipline rather than design/frontend/content — but are bundled here since they arrived with the collection.

- `ponytail`: Lazy senior dev mode for any coding task — the smallest change that fully solves it. Session-sticky until the user says "stop ponytail"; levels `lite`, `full` (default), `ultra`.
- `ponytail-review`: Quality review of a change — correctness, safety, load, test coverage, and whether every line is needed. Reads connected code, not just the diff.
- `ponytail-audit`: One-shot quality audit of a whole repo — bugs, security holes, untested risky code, slow paths, what to delete/merge/split. Changes nothing.
- `ponytail-debt`: Lists every `shortcut:`/`ponytail:` comment in the codebase as a debt ledger. Changes nothing.
- `ponytail-gain`: Displays ponytail's measured benchmark savings (code, cost, speed).
- `ponytail-help`: Quick reference card for ponytail levels, skills, and commands.
- `ponytail-task-to-pr`: Turns a task into a GitHub PR — worktree, branch, code, tests, PR, then up to 10 review rounds with inline-comment fixes. Pushes and posts to GitHub, so only run it when the user explicitly calls `/ponytail-task-to-pr`, never on your own.
