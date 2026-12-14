# SKILLS — 導入済みスキル一覧（全256件）

常駐17件＋参照ライブラリ239件＝256件（重複なし、実測）。第三者スキルは本文を同梱せず一覧のみ（出典から取得すること）。ローカル作成スキル15件は `skills/` に同梱。導入手順と除外ルール（重複／ライセンス未記載／非商用）は [FOR_MUSE.md](FOR_MUSE.md) を参照。

## 配置の考え方

- **常駐（custom-skills）**: 日常的に使う中核のみ。増えると毎回の文脈を圧迫するため厳選する。
- **参照ライブラリ（reference/skills-library）**: 新規スキルは原則こちらへ入れ、INDEX.mdに1行追加。使うときに一覧から探してSKILL.mdを読む。
- **外部SSD保管**: 大規模コード調査用ツールなど、必要時のみ使う重いものはSSDに置き常駐させない。バックアップもSSDへ。

## 常駐スキル（17件）

| スキル | 説明 | 同梱 |
|---|---|---|
| ai-second-opinion | AI Second Opinion: use another AI model as a reviewer for Muse's work at no cost, instead of the user relaying prompts between AIs by hand. | ○ |
| browser-testing-with-devtools | Tests in real browsers via Chrome DevTools MCP. Use when building or debugging anything that runs in a browser. Use when you need to inspect the DOM, capture co | —（第三者・一覧のみ） |
| code-intelligence-tools | 大規模コードベースを扱うときに、SSD保管のコード理解ツール群（Repomix / Serena / ast-grep / codebase-memory-mcp）を必要時だけ取り出して使う。常駐させない。 | ○ |
| debugging-and-error-recovery | Guides systematic root-cause debugging. Use when tests fail, builds break, something that worked yesterday broke, behavior doesn't match expectations, or you en | —（第三者・一覧のみ） |
| guard_memory_rotation | Verify the agreed daily-note retention value before any memory rotation, retention change, or memory meter audit so a drifted setting cannot archive notes early | ○ |
| household-audit-space | Build and operate a household spending audit Space with a strict numbers-only auditor persona — monthly budget vs actual, transaction records with duplicate det | ○ |
| incremental-implementation | Delivers changes incrementally in thin, verifiable slices. Use when implementing any feature or change that touches more than one file, or when picking up the n | —（第三者・一覧のみ） |
| jina-reader-fallback | 既存のページ取得が失敗したとき、Jina Reader（キーなし無料）で公開URLをMarkdown化して読む第二経路。 | ○ |
| main-chat-orchestrator | メインチャットを統括役（コーディネーター）として、サブチャット・スペース・サブエージェント・スケジュールジョブを振り分け、進捗を集約してユーザーへ報告するための運用スキル。複数スペースへの一括作業、話題の振り分け、夜間バッチ、巡回点検のときに使う。 | ○ |
| muse-info-curator | X等に流れるMuse有益情報を週1回収集し、ユーザーに合うものだけ最大5件提案する。取り込み判断はユーザーが行う。 | ○ |
| muse_memory_rotate | Rotate daily memory notes by retention period: archive old notes, compress summaries, never delete. | —（第三者・一覧のみ） |
| pre-send-verification-gate | 高リスク回答（変動する事実、成果物の完了報告、バグ修正完了報告）を送信前に独立エージェントで検証する。AGENTS.mdスキル呼び出し対応表の送信前ゲート。 | ○ |
| sequential-thinking | Structured step-by-step reasoning for complex, ambiguous, or course-correcting problems. Use when planning or design needs revision, competing hypotheses or bra | ○ |
| space-design-standard | Space（Webアーティファクト）作成時のデザイン標準。bento grid、縦横比による自動レイアウト切替＋手動切替、ライト／ダーク（自動＝端末追従＋手動 自動／ライト／ダーク）、スクロールで消えるヘッダー＋手動開閉、Appleデザイン言語、横はみ出し対策、検証チェックリスト。スペースを新規作成・改修するときは必ず | ○ |
| spec-driven-development | Creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet. Use when drafting a PRD or require | —（第三者・一覧のみ） |
| verify_space_changes | Verify Muse Spaces in rendered form before reporting creation, redesign, or bulk edits complete. | ○ |
| wifi-optimization | Optimize home internet/Wi-Fi by measurement: diagnose bottleneck (line/router/Wi-Fi/PC), change one setting at a time, keep only measured improvements, roll bac | ○ |

## 参照ライブラリ（239件）

| スキル | 説明 |
|---|---|
| 2d-character-rig-animation | Production guidance for reusable layered 2D character rigs in browser-rendered and video media. Use for SVG hierarchies, pivots and constraints, FK/IK planning, |
| accessibility-engineering | Audits existing interfaces for WCAG 2.2 AA conformance and remediates the violations found. Use when auditing a page or component for accessibility, running axe |
| accessible-media-authoring | Use when supplied imagery, footage, or sound needs source-faithful access artifacts authored: write functional alt text, time speaker-labeled captions with non- |
| agent-architecture-patterns | - |
| agent-evaluation-harness | - |
| agent-memory-patterns | Use when designing or reviewing AI agent memory systems — covers memory type taxonomy (short-term, working, long-term), episodic vs semantic vs procedural memor |
| agent-persona | Agent Persona Design |
| agent-task-coordinator | Use when coordinating multiple agents for complex tasks, managing agent teams, or delegating work across specialized agents. Includes patterns for agent communi |
| agentic-actions-auditor | Audits GitHub Actions workflows for security vulnerabilities in AI agent integrations including Claude Code Action, Gemini CLI, OpenAI Codex, and GitHub AI Infe |
| ai-image-prompting | Craft effective AI image prompts with structured syntax, style control, and iterative refinement techniques. |
| ai-video-prompts | Proven prompts behind viral AI-made videos across 4 models — Claude, Muse AI, ChatGPT, Gemini. Browse by model, category, or tech tag, copy a creator's prompt,  |
| algorithmic-art | Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this when users request creating art using code, generati |
| animation-vocabulary | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in |
| anti-fictional-frame | Catches four framing-drift patterns before substantive responses (silent self-check) and provides an on-demand audit via /fictional-frame-check for retrospectiv |
| api-and-interface-design | Guides stable API and interface design. Use when designing APIs, module boundaries, or any public interface. Use when creating REST or GraphQL endpoints, defini |
| app-docs | Generate complete user documentation for a web app with screenshots. Browses the app via browser automation, screenshots every screen, and produces a structured |
| apple-design | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, dr |
| apple_music_playlist_batches | Correction for adding tracks to an Apple Music playlist through the user's iPhone, applied on top of the base Music skill. |
| arabic-content-creator | Arabic Content Creator v2 |
| arduino-maker | Arduino Maker |
| article-writing | Write articles, guides, blog posts, tutorials, newsletter issues, and other long-form content in a distinctive voice derived from supplied examples or brand gui |
| audio-mixing-mastering | Provider-independent audio mixing and mastering direction for AI agents finishing generated videos, ads, trailers, explainers, podcasts, recuts, avatar clips, m |
| audio-pro | Handle professional audio tasks with recording, editing, mixing basics, formats, and loudness standards. |
| audiobook-production | - |
| audit-context-building | Understand a codebase before looking for bugs in it - what each function assumes, what it guarantees, and what it depends on elsewhere. Use when starting an aud |
| autoresearch-genealogy | Structured prompts and methodology references for AI-assisted genealogy research: archive guides by country, confidence tiers, DNA guardrails, and source hierar |
| avoid-ai-writing | Audit and rewrite content to remove AI writing patterns ("AI-isms"). Use this skill when asked to "remove AI-isms," "clean up AI writing," "edit writing for AI  |
| award-application | Write compelling award submissions, grant applications, and competition entries. Maps achievements to selection criteria using evidence-based narratives. Use wh |
| baoyu-infographic | Infographics: 21 layouts x 21 styles (信息图, 可视化). |
| bash | POSIX-conscious Bash scripting patterns (set -euo pipefail, quoting, traps), debugging with shellcheck/set -x, performance, testing with Bats, and a code review |
| bi-measure-builder | Writes, explains, debugs, and optimizes BI calculations - Power BI / Fabric DAX measures and calculated columns, Tableau calculated fields (FIXED/INCLUDE/EXCLUD |
| brand-guidelines | Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having Anthropic's look-and-feel. Use it when brand color |
| brand-voice | Build a source-derived writing style profile from real posts, essays, launch notes, docs, or site copy, then reuse that profile across content, outreach, and so |
| brandkit | Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world presentations. Trained fo |
| candid-photography-direction | Direct candid AI photography through one coherent event, natural reactions, friend or partner POV, and believable camera, light, and material behavior. Use for  |
| canvas-design | Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when the user asks to create a poster, piece of art, d |
| character-design-continuity | Provider-independent character design and continuity direction for generated media. Use when an agent must create, preserve, revise, or QA a recurring character |
| chart-designer | Design effective data visualizations and charts. Generate chart configurations for ECharts, Chart.js, and other libraries. Create dashboards and reports. |
| chatgpt-apps | Build, scaffold, refactor, and troubleshoot ChatGPT Apps SDK applications that combine an MCP server and widget UI. Use when Codex needs to design tools, regist |
| cinematic-shot-direction | Direct cinematic shots and coverage for AI-assisted content production. Use when an agent must translate story intent into framing, shot size, lens and perspect |
| cionejr | - |
| cn-content-matrix | 中文多平台内容矩阵生成器 |
| code-review | Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standa |
| code-simplification | Simplifies code for clarity. Use when refactoring code for clarity without changing behavior. Use when code works but is harder to read, maintain, or extend tha |
| codebase-design | Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a se |
| color-theory | Apply color theory with palette building, harmony, psychology, contrast, and accessibility standards. |
| community-building | When the user wants to build, grow, or improve a developer community on Discord, Slack, or forums. Trigger phrases include "developer community," "Discord serve |
| constant-time-analysis | Detects timing side-channel vulnerabilities in cryptographic code. Use when implementing or reviewing crypto code, encountering division on secrets, secret-depe |
| constraint-driven-development | Establishes a project's quality bar as a written contract and stops agents quietly lowering it. Interviews the user on which dimensions matter, supplies sane de |
| content-engine | Create platform-native content systems for X, LinkedIn, TikTok, YouTube, newsletters, and repurposed multi-platform campaigns. Use when the user wants social po |
| context-engineering | Optimizes agent context setup. Use when starting a new session, when agent output quality degrades, when switching between tasks, or when you need to configure  |
| conversion-tracking | When the user wants to set up, audit, or fix conversion tracking to Google Ads, Meta, GA4, LinkedIn, and TikTok, or asks why conversions are missing or doubled: |
| copy-editing | When the user wants to edit, tighten, proofread, or refresh existing copy, or asks whether to keep, cut, or change a line in it, without rewriting from scratch. |
| copywriting | When the user wants to write or rewrite page copy (homepage, landing, pricing, feature), or asks which headline, promise, or message to lead with. Diagnoses the |
| darwin-skill | 达尔文.skill (Darwin Skill 3.0): evolves and scores SKILL.md files. Use on: 优化skill, skill评分, skill打分, skill体检, 自动优化, 达尔文, darwin, optimize skill. Runs a skill aga |
| debt-payoff | Debt Payoff Plan |
| define-goal | Help the user define a concrete, measurable goal before starting work, especially when they ask to use the goal tool, create a goal, set an objective, clarify s |
| defuddle | Extract clean Markdown from HTML pages with Defuddle CLI. |
| deprecation-and-migration | Manages deprecation and migration. Use when removing old systems, APIs, or features. Use when migrating users from one implementation to another. Use when migra |
| design-critique-partner | Run structured design critiques with frameworks for feedback that is honest, specific, and actionable. |
| design-review | Review a web app or page for visual design quality — layout, typography, spacing, colour, hierarchy, consistency, interaction patterns, and responsive behaviour |
| design-taste-frontend | - |
| diagnosing-bugs | Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/failing/slow. |
| differential-review | Performs security-focused differential review of code changes. Adapts analysis depth to codebase size, uses git blame for context, calculates blast radius by co |
| doc-coauthoring | Guide users through a structured workflow for co-authoring documentation. Use when user wants to write documentation, proposals, technical specs, decision docs, |
| documentation-and-adrs | Records decisions and documentation, and detects when documentation has drifted from the code it describes. Use when you need to document an architecture decisi |
| domain-modeling | Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR. |
| doubt-driven-development | Subjects every non-trivial decision to a fresh-context adversarial review before it stands. Use when you want every assumption cross-examined before proceeding, |
| embedded-project-loop | Use first when Arduino or embedded hardware work spans sessions, parts delivery, wiring, soldering, flashing, measurements, field tests, recovery, or a durable  |
| emil-design-eng | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. Use |
| ffmpeg-pro | Master FFmpeg for video/audio conversion, compression, trimming, subtitles, streaming, and batch processing. |
| free-model-rotation | Keep a fleet of free LLM routes healthy — pinned usage order, a tiny weekly benchmark, failure-driven rotation, and a monthly survey for new free models. Use wh |
| frontend-design | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making ch |
| frontend-ui-engineering | Builds production-quality, accessible, responsive user-facing UIs. Use when building or modifying interfaces and pages, creating components, implementing layout |
| full-output-enforcement | Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits cleanly. Apply to any ta |
| game-studio |  |
| gauntlet-loop | - |
| gemini-api-dev | Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal understanding, image generation, video generation, s |
| git-workflow | Guided git workflows: prepare PRs, clean up branches, resolve merge conflicts, handle monorepo tags, squash-and-merge patterns. Use when asked to prepare a PR,  |
| gpt-taste | Classic skill for GPT and Codex, opt-in: it runs only when called by name. Layout variance, a strict AIDA page structure and GSAP scroll motion. |
| grammar-checker | Use grammar checkers effectively: tool setup, understanding suggestions, style settings, and knowing their limits. Use when polishing writing or helping others  |
| graphic-designer | Create effective visual designs with strong composition, hierarchy, and typography across print and digital. |
| grill-me | A relentless interview to sharpen a plan or design. |
| grilling | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. |
| guardrails-and-safety | - |
| handover-doc-builder | Runs a departing employee's handover as three structured interviews across the notice period and writes the handover document as it goes: recurring work, people |
| hatch-pet | Create, repair, validate, visually QA, and package Codex-compatible animated pets and pet spritesheets from character art, generated images, company or prospect |
| high-end-visual-design | Classic style skill, opt-in: it runs only when called by name. A calm, polished look with soft contrast, generous whitespace and spring motion. |
| humanizer | Make AI-generated text sound human: de-genericizing drafts, restoring voice, and editing for natural flow. Use when AI-assisted writing sounds robotic, verbose, |
| i18n-localization | Use when adding UI text, adding or shipping a language, reviewing translation files, or building i18n into an app. Checks missing keys, placeholders and CLDR pl |
| idea-refine | Refines raw ideas into sharp, actionable concepts through structured divergent and convergent thinking. Use when an idea is still vague, when you need to stress |
| ig-caption | - |
| ig-hook-extractor | Reverse-engineer the hook from a viral Instagram Reel or carousel, given a URL or a pasted caption. Identifies which of the 10 canonical 2026 formulas it uses ( |
| ig-profile | - |
| ig-reel | - |
| ig-story | - |
| ig-viral | - |
| impeccable | Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens, or  |
| improve-animations | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other age |
| infographic-designer | Turn complex data and processes into clear, honest infographics with strong visual storytelling. |
| json-canvas | Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. Use when working with .canvas files, creating visual canvases, mind maps |
| jupyter-notebook | Use when the user asks to create, scaffold, or edit Jupyter notebooks (`.ipynb`) for experiments, explorations, or tutorials; prefer the bundled templates and r |
| karpathy-autoresearch | Set up an autonomous research loop where an agent iterates on experiments, hypotheses, and code on git branches. Use this skill when the user wants to automate  |
| landing-page | Generate a complete, deployable landing page from a brief. Produces a single self-contained HTML file with Tailwind CSS (via CDN), responsive design, dark mode, |
| last30days | Research the last 30 days; doctor diagnoses broken sources. |
| lighting-direction | Provider-independent lighting direction for AI-generated images, video clips, ads, film scenes, avatars, product shots, interviews, beauty work, and social cont |
| linkedin-employee-advocacy | Stand up and run a LinkedIn employee advocacy program for a marketing or sales team. Covers 14-day launch playbook, brand-guideline governance, per-post time bu |
| linkedin-interviewer | Interview the user for the raw material their posts are made of. Builds a lasting Story Bank of roles, numbers, turning points, scars and positions, or runs a f |
| llm-as-judge | - |
| logo-designer | Design distinctive, versatile logos through research, concept exploration, and systematic refinement. |
| longform-script | - |
| mc-counterpoint | Counterpoint and voice writing (对位与声部写作) - writing a second line that is genuinely independent rather than a harmony part. The four complementarity axes that ma |
| mc-form | Song form and section design (曲式与段落) - the terminology, the standard templates, and how to build a setsu backwards from the chorus. The Japanese section vocabul |
| mc-harmony | Functional and colour harmony (和声：功能与色彩) - choosing chords for a melody and then upgrading them without over-cooking. The three functions and three cadence type |
| mc-melody | Melody writing (旋律法) - what a melodic line expresses and how to make it singable. Direction and interval width as expression, the hard limits on leaps and how t |
| mc-orchestration | Orchestration (配器) at the decision level - which instruments carry which line, pure vs mixed timbre, blending (unison, octave coupling, separate registers), bal |
| mc-progressions | Chord progression lookup library (和弦进行速查库) - the eight famous named progressions with their variants and what each one actually does, a mood reverse-lookup, the |
| mc-rhythm-groove | Rhythm and groove as musical material (节奏与律动) - what a rhythm is before anyone plays it. Beat feel versus tempo as independent variables, the weight structure o |
| mc-sound-design | Synth and timbre design as an arrangement decision (音色设计) - deciding what a sound must be before touching a knob. The four-question intent checklist (percussive |
| mc-texture-layering | Texture and spectral layering (织体与频谱分层) - arranging as a space budget rather than an instrument list. Foreground/middle-ground/background depth planning, the pe |
| mcp-builder | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. Use when b |
| memory-design | - |
| memory-meter-space | Build and operate a memory usage meter Space that measures context/memory file sizes with a percentage breakdown and "explosion level", and manages daily-note r |
| minimalist-ui | Classic style skill, opt-in: it runs only when called by name. Editorial product UI with a warm monochrome palette, typographic contrast and flat bento grids. |
| modern-cpp | Guides C++ code toward modern idioms (C++20/23/26). Use when writing new C++ code, modernizing legacy patterns, or working on security-critical C++. Replaces ra |
| modern-python | Configures Python projects with modern tooling (uv, ruff, ty). Use when creating projects, writing standalone scripts, or migrating from pip/Poetry/mypy/black. |
| motion-designer | Design purposeful motion and animation with timing, easing, choreography, and implementation specs. |
| multi-agent-orchestration | - |
| multi-agent-patterns | This skill should be used when the user asks to "design multi-agent system", "implement supervisor pattern", "create swarm architecture", "coordinate multiple a |
| multi-agent-supervisor | Hierarchical multi-agent orchestration supervisor that decomposes tasks, delegates to specialized worker agents, tracks state, and employs triumvirate consensus |
| muse-active-learning | Muse 在任务卡住、结果不符，或准备降低标准、说做不到、请用户付费或补充信息时使用。先判断问题，技术问题先查记忆，缺少适用方法时按需搜索。新方案经用户确认后使用，验收满意后记录。 |
| muse-surgeon | Diagnose and repair Muse memory integrity — stale facts, contradictions, duplicates, zombie derived text — at claim level with ACT-R activation, bitemporal inva |
| muse_install_brain_meter | Installer for the Muse brain explosion meter Space only, from an extracted GitHub repository folder. |
| music-video-production | Provider-independent production workflow for AI agents creating music videos, lyric videos, visualizers, performance/narrative/dance videos, social cutdowns, al |
| newsletter-pro | Run professional newsletters — content strategy, writing, growth, deliverability, and monetization. |
| observability-and-instrumentation | Instruments code so production behavior is visible and diagnosable. Use when adding logging, metrics, tracing, or alerting. Use when shipping any feature that r |
| obsidian-bases | Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when working with .base files, creating database-like views of no |
| obsidian-markdown | Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-specific syntax. Use when working with .md files in  |
| onboarding-ux | Audit and generate in-app user guidance — onboarding flows, empty states, tooltips, feature tours, contextual help, defaults, and inline hints. Browses the app  |
| openai-docs | Use when the user asks how to build with OpenAI products or APIs, asks about Codex itself or choosing Codex surfaces, needs up-to-date official documentation wi |
| orchestration-dashboard-space | Build and operate an orchestration dashboard Space that visualizes a main-chat coordinator system — nodes (coordinator, side chats, Spaces, scheduled jobs), the |
| parallel-orchestration | Orchestrate multiple AI agents in parallel for complex tasks. Decompose work into independent subtasks, delegate to specialized agents, merge results, and handl |
| particle-system | This skill should be used when the user asks to "build a particle system", "make confetti/snow/smoke/sparks", "create a connected-dot/constellation network back |
| performance-optimization | Optimizes application performance across frontend, backend, queries, and databases. Use when performance requirements exist, when you suspect performance regres |
| persona | Generates N distinct synthetic personas, interviews them in character (scales + open answers), and writes a Markdown report with scores, themes, and takeaways.  |
| persona-lvndry | Help users create, manage, and refine custom personas for Jazz agents. Use when the user wants to define a new communication style, character, or identity for a |
| photo-editor | Edit photos professionally with exposure, color grading, retouching workflow, and export best practices. |
| pinterest-growth | - |
| playwright | Use when the task requires automating a real browser from the terminal (navigation, form filling, snapshots, screenshots, data extraction, UI-flow debugging) vi |
| podcast-distribution | Distribute podcasts effectively — directories, RSS feeds, show notes SEO, clips, and cross-promotion. |
| podcast-production | - |
| pretext | Build creative browser demos with DOM-free text layout. |
| prisma-client-api | Prisma Client API reference covering model queries, filters, operators, and client methods. Use when writing database queries, using CRUD operations, filtering  |
| product-marketing | When the user wants to create or update the product marketing context doc (.agents/product-marketing.md), or asks what belongs in it or whether positioning or I |
| product-showcase | Generate a comprehensive marketing website for a web app — multi-page with real screenshots, animated GIF walkthroughs, feature deep-dives, and workflow demonst |
| project-docs | Generate project documentation from codebase analysis — ARCHITECTURE.md, API_ENDPOINTS.md, DATABASE_SCHEMA.md. Reads source code, schema files, routes, and conf |
| project-health | All-in-one project configuration and health management. Sets up new projects (settings.local.json, CLAUDE.md, .gitignore), audits existing projects (permissions |
| prompt-injection-defense | - |
| property-based-testing | Writes, reviews, and debugs property-based tests — Hypothesis, fast-check, proptest, jqwik, rapid, and Echidna or Medusa for Solidity invariants. Use whenever t |
| proposal-writer | Write a client proposal, quote, scope of work, or engagement letter for a service business. Covers project understanding, scope, timeline, pricing presentation, |
| prototype | Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check whether a state model or logic feels right, or explore what a U |
| python-testing-patterns | Implement comprehensive testing strategies with pytest, fixtures, mocking, and test-driven development. Use when writing Python tests, setting up test suites, o |
| quarterly-goals-copilot | Keeps a small business's quarterly goals alive. Holds the quarter's objectives and key results, runs five-minute weekly check-ins, tracks each key result agains |
| red-team | Use when you need adversarial review of any artifact — design docs, implementation plans, code, PRs, or documentation. Iterates until clean or stagnation. |
| red-teaming-analysis | Use after a strategic assessment has been drafted and before it is finalised, especially before high-stakes decisions or when the analysis feels too clean. Trig |
| redesign-existing-projects | Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design standards without bre |
| reflection-and-self-critique-loops | Agent pattern where a generator LLM output is critiqued by a second pass (self or separate model) before being accepted, trading latency and tokens for correctn |
| regex | Build, explain, or debug a regular expression from a plain-English description, with worked examples and test cases. Use when the user says "write a regex", "re |
| rental-property | Rental Property Analysis |
| repomix | Pack a codebase/repository into a single AI-friendly file (XML/Markdown/JSON) with token counts, for handing a whole project to another AI, auditing a repo, or  |
| repurpose-content | Fan out a single piece of content into every derivative format — clips, thread, newsletter, carousel, quotes, cross-platform variants |
| requesting-code-review | Use when completing tasks, implementing major features, or before merging to verify work meets requirements |
| resume-cover-letter | Write a resume / CV or cover letter tailored to a specific role. Handles regional format differences (AU/NZ, US, UK), ATS-friendly formatting, achievement-focus |
| reverse-engineer-marketing | When the user wants to know how another company grew and what to copy, or asks what a competitor did and when: a dated log of their moves against their traffic  |
| review-animations | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval is earned. |
| roadmap | Plan and execute entire application builds. Generates phased delivery roadmaps, then executes them autonomously — phase by phase, committing at milestones, depl |
| roleplay | Create persistent characters, run practice scenarios, and track progress across roleplay sessions with activation control and structured feedback. |
| runbook-authoring-operational-incident | Runbook authoring in operational and incident flavours, blameless postmortem framework, severity definitions, status page playbook, incident comms templates, an |
| screen-recorder | Capture professional screen recordings with setup, narration, editing, and delivery best practices. |
| security-and-hardening | Hardens code against vulnerabilities. Use when auditing an input handler for vulnerabilities, when handling user input, authentication, data storage, or externa |
| security-best-practices | Perform language and framework specific security best-practice reviews and suggest improvements. Trigger only when the user explicitly requests security best pr |
| security-threat-model | Repository-grounded threat modeling that enumerates trust boundaries, assets, attacker capabilities, abuse paths, and mitigations, and writes a concise Markdown |
| self-improving | Self-reflection + Self-criticism + Self-learning + Self-organizing memory. Agent evaluates its own work, catches mistakes, and improves permanently. Use when (1 |
| seo-content-writer | Write search-optimized content that ranks — briefs, outlines, drafts, and on-page optimization for articles and landing pages. |
| shadcn-ui | Install and configure shadcn/ui components for React projects. Guides component selection, installation order, dependency management, customisation with semanti |
| shader-glsl | This skill should be used when the user asks to "write a fragment shader", "make a GLSL gradient/noise/plasma background", "create an image transition (dissolve |
| shipping-and-launch | Prepares production launches. Use when preparing to deploy to production, or when asking what needs to be in place before shipping. Use when you need a pre-laun |
| shopping_purchasability_gate | Correction applied whenever recommending, ranking, or quoting a price for a specific product, on top of the base Shopping skill. |
| sketch-concept | Draw a hand-drawn SVG illustration that explains one technical mechanism or data insight — architecture, concurrency, storage, caching, queues, retries — for a  |
| skill-creator | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an e |
| skill-retro | Use when the user wants their skills graded from real session history, asks which installed skills actually work, or wants evidence-backed skill edits. Collects |
| skill-security-auditor | Use before installing any skill or plugin from an untrusted source, or when asked if a skill is safe. Scans scripts, SKILL.md and dependencies for exfiltration, |
| social | When the user wants organic social content for LinkedIn, X, Instagram, TikTok, or Facebook, or asks what to post, which format to favor, or from which account:  |
| social-captions | /social-captions — Algorithm-Optimized Social Media Captions (v2) |
| social-creative-builder | Use when the user asks to "turn this idea into posts for every platform", "write the X thread / LinkedIn post / 小红书 note", or "spec the carousel slides"; turns  |
| social-media-designer | Design scroll-stopping social content with platform specs, hooks, carousels, and brand consistency. |
| songwriting-and-ai-music | Songwriting craft and Suno AI music prompts. |
| sound-design-foley | Provider-independent sound design and Foley direction for generated media. Use when an agent must plan, prompt, source, generate, edit, mix, hand off, repair, o |
| source-driven-development | Grounds every implementation decision in official documentation. Use when you want to verify an approach against the official docs before implementing it, or wh |
| spreadsheet-model-auditor | Audits business spreadsheet models (.xlsx, .xlsm, or Google Sheets exported to .xlsx) for structural integrity errors and explains each fix -- budgets, forecast |
| storyboard-artist | Visualize scripts and concepts with storyboards covering shot composition, pacing, and camera language. |
| storyboard-previsualization | Provider-independent storyboard and previsualization direction for AI agents turning briefs, scripts, treatments, ads, films, social videos, and generated-media |
| strategy-document | Write structured strategic documents for small and medium businesses: SWOT analyses, lean business plans, OKRs, competitive analyses. Each mode has a defined st |
| studio-script | The scriptwriter of the creator's videos - short-form scripts (YouTube Shorts, TikTok, Instagram Reels, 30 to 60 s) in their own voice from video-agent/voice.md |
| subagent-driven-development | Use when executing implementation plans with independent tasks in the current session |
| subtitle-pro | Create accurate subtitles and captions with timing, formatting standards, SRT/VTT workflows, and QC. |
| supabase-postgres-best-practices | Postgres best practices maintained by Supabase, for Postgres running anywhere. Load this skill BEFORE writing or changing anything that lives in a Postgres data |
| supply-chain-risk-auditor | Audits a project's dependencies for supply-chain risk: version-matched advisories for direct dependencies and the full lockfile tree, abandoned or archived upst |
| systematic-debugging | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| tailwind-theme-builder | Set up Tailwind v4 + shadcn/ui themed UI with dark mode. Install deps, configure CSS variables via @theme inline, wire dark mode toggle, verify. Use whenever th |
| tax-prep | Schedule C Tax Prep |
| teach | Teach the user a new skill or concept, within this workspace. |
| team-update | Post project updates to team chat, gather feedback, triage responses, and plan next steps. Adapts to available tools (chat, git, issues, tasks). First run disco |
| test-driven-development | Use when implementing any feature or bugfix, before writing implementation code |
| theme-factory | Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10 pre-set themes with colors/fo |
| threejs-animation | This skill should be used when the user asks to "build a 3D hero section or WebGL background", "animate a Three.js scene", "play or crossfade GLTF animation cli |
| thumbnail-maker | Design high-CTR video thumbnails with composition, text, emotion, and platform-specific optimization. |
| tiktok-script | Use when the user says 'TikTok script', 'TikTok video', 'Reels script', 'Shorts script', 'short-form video', or wants to create a script for vertical short-form |
| typography-expert | Master typographic craft with type selection, pairing, scale, spacing, and readability best practices. |
| using-agent-skills | Discovers and invokes agent skills. Use when starting a session, or when you need to decide which skill or workflow applies to the piece of work at hand. This i |
| ux-copy | Write or review UX copy — microcopy, error messages, empty states, CTAs. Trigger with "write copy for", "what should this button say?", "review this error messa |
| verification-before-completion | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output be |
| verse-craft | This skill should be used when the user asks to "write a poem", "write a limerick", "write a sonnet", "haiku", "villanelle", "ballad", "song lyrics", "a song fo |
| video-editing | Editorial decisions for talking-head video: what to cut, pacing, filler removal, structure of the final edit. |
| video-editor | Edit compelling videos with narrative structure, pacing, cuts, sound design, and color workflow. |
| video-marketer | Do video marketing — YouTube strategy, short-form video, video ads, and repurposing video into pipeline. |
| video-pro | Handle professional video tasks with codecs, compression, aspect ratios, and delivery specifications. |
| viral-animation-prompting | Write prompts that make AI coding agents produce viral-quality animations as code (HTML, Canvas, SVG, Three.js). Covers persona framing, reference stacking, sce |
| web-artifacts-builder | Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS, shadcn/ui). Use for |
| webapp-testing | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing br |
| writing-assistant | Use AI writing assistants effectively: prompting, drafting, editing, and keeping your voice. Use when writing faster without producing generic AI-sounding text. |
| writing-for-agents | Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md. |
| writing-plans | Use when you have a spec or requirements for a multi-step task, before touching code |
| writing-skills | Use when creating new skills, editing existing skills, or verifying skills work before deployment |
| x_post_fetch | Read X Posts and Threads |
| yara-authoring | YARA-X Rule Authoring |
| youtube-storytelling | Plan, script, localize, and package YouTube long-form videos and Shorts using the Monkey Magic free storytelling course, without inventing facts. Use this skill |
| yt-hook-scripter | Script the spoken opening that decides retention: the first 30 seconds of a long-form YouTube video or the first 3 seconds of a YouTube Short. Uses 2026 pattern |
| zero-based-budget | Zero-Based Budget |

## 同梱ローカル作成スキル（15件）

- [ai-second-opinion](skills/ai-second-opinion/SKILL.md)
- [code-intelligence-tools](skills/code-intelligence-tools/SKILL.md)
- [guard_memory_rotation](skills/guard_memory_rotation/SKILL.md)
- [household-audit-space](skills/household-audit-space/SKILL.md)
- [jina-reader-fallback](skills/jina-reader-fallback/SKILL.md)
- [main-chat-orchestrator](skills/main-chat-orchestrator/SKILL.md)
- [memory-meter-space](skills/memory-meter-space/SKILL.md)
- [muse-info-curator](skills/muse-info-curator/SKILL.md)
- [orchestration-dashboard-space](skills/orchestration-dashboard-space/SKILL.md)
- [pre-send-verification-gate](skills/pre-send-verification-gate/SKILL.md)
- [repomix](skills/repomix/SKILL.md)
- [sequential-thinking](skills/sequential-thinking/SKILL.md)
- [space-design-standard](skills/space-design-standard/SKILL.md)
- [verify_space_changes](skills/verify_space_changes/SKILL.md)
- [wifi-optimization](skills/wifi-optimization/SKILL.md)
