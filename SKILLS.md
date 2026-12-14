# SKILLS — 導入済みスキル一覧（全294件）

常駐18件＋参照ライブラリ276件＝294件（重複なし、実測）。第三者スキルは本文を同梱せず一覧のみ（出典から取得すること）。ローカル作成スキル17件は `skills/` に同梱。導入手順と除外ルール（重複／ライセンス未記載／非商用／回避系／承認回避系）は [FOR_MUSE.md](FOR_MUSE.md) を参照。

## 配置の考え方

- **常駐（custom-skills）**: 日常的に使う中核のみ。増えると毎回の文脈を圧迫するため厳選する。昇格は実タスク5回以上使用・2回以上改良が基準。
- **参照ライブラリ（reference/skills-library）**: 新規スキルは原則こちらへ入れ、INDEX.mdにカテゴリ付きで1行追加。使うときに一覧から探してSKILL.mdを読む。
- **外部保管**: 大規模コード調査用ツールなど、必要時のみ使う重いものは外部ストレージに置き常駐させない。バックアップも外部へ二重化する。

## 常駐スキル（18件）

| スキル | 説明 | 同梱 |
|---|---|---|
| ai-second-opinion | AI Second Opinion: use another AI model as a reviewer for Muse's work at no cost, instead of the user relaying prompts between AIs by hand. | ○ |
| browser-testing-with-devtools | Tests in real browsers via Chrome DevTools MCP. Use when building or debugging anything that runs in a browser. Use when you need to inspect the DOM, capture console errors, analyz | —（第三者・一覧のみ） |
| code-intelligence-tools | 大規模コードベースを扱うときに、SSD保管のコード理解ツール群（Repomix / Serena / ast-grep / codebase-memory-mcp）を必要時だけ取り出して使う。常駐させない。 | ○ |
| debugging-and-error-recovery | Guides systematic root-cause debugging. Use when tests fail, builds break, something that worked yesterday broke, behavior doesn't match expectations, or you encounter any unexpect | —（第三者・一覧のみ） |
| guard_memory_rotation | Verify the agreed daily-note retention value before any memory rotation, retention change, or memory meter audit so a drifted setting cannot archive notes early. | ○ |
| household-audit-space | Build and operate a household spending audit Space with a strict numbers-only auditor persona — monthly budget vs actual, transaction records with duplicate detection, debts and sa | ○ |
| incremental-implementation | Delivers changes incrementally in thin, verifiable slices. Use when implementing any feature or change that touches more than one file, or when picking up the next task from a plan | —（第三者・一覧のみ） |
| jina-reader-fallback | 既存のページ取得が失敗したとき、Jina Reader（キーなし無料）で公開URLをMarkdown化して読む第二経路。 | ○ |
| mac-remote-operation | ペアリング済みMacの遠隔操作（computer.control）を滑らかに・速く行う標準手順。バッチ実行、観測の削減、承認の一括化、キーボード優先。Mac操作の前に必ず読む（2026-12-14 ユーザー依頼で構築）。 | ○ |
| main-chat-orchestrator | メインチャットを統括役（コーディネーター）として、サブチャット・スペース・サブエージェント・スケジュールジョブを振り分け、進捗を集約してユーザーへ報告するための運用スキル。複数スペースへの一括作業、話題の振り分け、夜間バッチ、巡回点検のときに使う。 | ○ |
| muse-info-curator | X等に流れるMuse有益情報を週1回収集し、ユーザーに合うものだけ最大5件提案する。取り込み判断はユーザーが行う。 | ○ |
| muse_memory_rotate | Rotate daily memory notes by retention period: archive old notes, compress summaries, never delete. | —（第三者・一覧のみ） |
| pre-send-verification-gate | 高リスク回答（変動する事実、成果物の完了報告、バグ修正完了報告）を送信前に独立エージェントで検証する。AGENTS.mdスキル呼び出し対応表の送信前ゲート。 | ○ |
| sequential-thinking | Structured step-by-step reasoning for complex, ambiguous, or course-correcting problems. Use when planning or design needs revision, competing hypotheses or branches must be compar | ○ |
| space-design-standard | Space（Webアーティファクト）作成時のデザイン標準。bento grid、縦横比による自動レイアウト切替＋手動切替、ライト／ダーク（自動＝端末追従＋手動 自動／ライト／ダーク）、スクロールで消えるヘッダー＋手動開閉、Appleデザイン言語、横はみ出し対策、検証チェックリスト。スペースを新規作成・改修するときは必ず適用する。 | ○ |
| spec-driven-development | Creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet. Use when drafting a PRD or requirements document with  | —（第三者・一覧のみ） |
| verify_space_changes | Verify Muse Spaces in rendered form before reporting creation, redesign, or bulk edits complete. | ○ |
| wifi-optimization | Optimize home internet/Wi-Fi by measurement: diagnose bottleneck (line/router/Wi-Fi/PC), change one setting at a time, keep only measured improvements, roll back regressions. Use w | ○ |

## 参照ライブラリ（276件）

| スキル | 説明 |
|---|---|
| 2d-character-rig-animation | Production guidance for reusable layered 2D character rigs in browser-rendered and video media. Use for SVG hierarchies, pivots and constraints, FK/IK planning, pose and facial lib |
| accessibility-engineering | Audits existing interfaces for WCAG 2.2 AA conformance and remediates the violations found. Use when auditing a page or component for accessibility, running axe-core or pa11y, tria |
| accessible-media-authoring | Use when supplied imagery, footage, or sound needs source-faithful access artifacts authored: write functional alt text, time speaker-labeled captions with non-speech cues, and pro |
| affectui | AffectUI 利用メモ（アニメーション/UI）。該当カテゴリの作業時に呼び出す。 |
| agent-architecture-patterns | Choose the right architecture for an LLM agent or multi-agent system. Use when the user is designing, comparing, or debugging agentic workflows and mentions ReAct, Reflexion, Plan- |
| agent-evaluation-harness | Design an evaluation harness for an LLM agent before shipping it. Use when the user is building or rewriting an agent, deciding ship/no-ship, debugging regressions, or mentions gol |
| agent-memory-patterns | Use when designing or reviewing AI agent memory systems — covers memory type taxonomy (short-term, working, long-term), episodic vs semantic vs procedural memory, embedding-based r |
| agent-persona | Designs AI agent personas — identity, voice, tone, behavioral style — as standalone persona documents. Fast input-to-sample-dialog loop: accepts brand guides, URLs, prior personas, |
| agent-task-coordinator | Use when coordinating multiple agents for complex tasks, managing agent teams, or delegating work across specialized agents. Includes patterns for agent communication, task delegat |
| agentic-actions-auditor | Audits GitHub Actions workflows for security vulnerabilities in AI agent integrations including Claude Code Action, Gemini CLI, OpenAI Codex, and GitHub AI Inference. Detects attac |
| ai-image-prompting | Craft effective AI image prompts with structured syntax, style control, and iterative refinement techniques. |
| ai-video-prompts | Proven prompts behind viral AI-made videos across 4 models — Claude, Muse AI, ChatGPT, Gemini. Browse by model, category, or tech tag, copy a creator's prompt, adapt it to your own |
| algorithmic-art | Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this when users request creating art using code, generative art, algorithmic  |
| animation-vocabulary | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-ba |
| animejs | anime.js 利用メモ（アニメーション/UI）。該当カテゴリの作業時に呼び出す。 |
| anthropic-always-on-agents | Anthropic公式「Building always-on agents」の要点メモ。常時稼働エージェントの設計・点検時に参照する。本文の転載はしない。 |
| anti-fictional-frame | Catches four framing-drift patterns before substantive responses (silent self-check) and provides an on-demand audit via /fictional-frame-check for retrospective review. Use whenev |
| api-and-interface-design | Guides stable API and interface design. Use when designing APIs, module boundaries, or any public interface. Use when creating REST or GraphQL endpoints, defining type contracts be |
| app-docs | Generate complete user documentation for a web app with screenshots. Browses the app via browser automation, screenshots every screen, and produces a structured user guide with ste |
| apple-design | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, drag/swipe/sheet inter |
| apple_music_playlist_batches | Correction for adding tracks to an Apple Music playlist through the user's iPhone, applied on top of the base Music skill. |
| arabic-content-creator | The definitive Arabic content skill for AI agents. 22 Arab countries, 10+ major dialects, platform-by-platform strategy, and deep cultural intelligence. Write Gulf, Egyptian, Levan |
| arduino-maker | Guide to Arduino microcontroller projects from first blink to advanced builds, covering board selection, circuit design, programming fundamentals, and progressive project ideas. Us |
| article-writing | Write articles, guides, blog posts, tutorials, newsletter issues, and other long-form content in a distinctive voice derived from supplied examples or brand guidance. Use when the  |
| audio-mixing-mastering | Provider-independent audio mixing and mastering direction for AI agents finishing generated videos, ads, trailers, explainers, podcasts, recuts, avatar clips, music videos, documen |
| audio-pro | Handle professional audio tasks with recording, editing, mixing basics, formats, and loudness standards. |
| audiobook-production | Produce full-length audiobooks and long-form narration with generative voice tools. Use when the task is to turn a manuscript or long text into hours of spoken audio: preparing the |
| audit-context-building | Understand a codebase before looking for bugs in it - what each function assumes, what it guarantees, and what it depends on elsewhere. Use when starting an audit, threat model, or |
| autoresearch-genealogy | Structured prompts and methodology references for AI-assisted genealogy research: archive guides by country, confidence tiers, DNA guardrails, and source hierarchy. |
| avatar-motion-polllo | 待機モーションが滑らかに切り替わるアバターの制作手順と、Pollo AI（Pollo MCP 2.0）連携の利用メモ。アバター制作・漫画のアニメ化・動画生成の作業時に参照する。 |
| avoid-ai-writing | Audit and rewrite content to remove AI writing patterns ("AI-isms"). Use this skill when asked to "remove AI-isms," "clean up AI writing," "edit writing for AI patterns," "audit wr |
| award-application | Write compelling award submissions, grant applications, and competition entries. Maps achievements to selection criteria using evidence-based narratives. Use whenever the user is a |
| awesome-free-ai-apis | 無料AI API一覧・カード不要含む（RitOnchain/awesome-free-ai-apis, MIT+CC BY 4.0, 無料AI/API, 2026-12-14追加） |
| baoyu-infographic | Infographics: 21 layouts x 21 styles (信息图, 可视化). |
| bash | POSIX-conscious Bash scripting patterns (set -euo pipefail, quoting, traps), debugging with shellcheck/set -x, performance, testing with Bats, and a code review checklist for relia |
| better-colors | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. |
| better-layout | Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mirrored. |
| better-motion | Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shared layout animation and drag. |
| better-typography | Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and punctuation. |
| better-ui | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. |
| better-writing | Writes and reviews interface copy, from labels and errors to empty states and confirmations, so it matches the product's voice and tells people what to do next. |
| bi-measure-builder | Writes, explains, debugs, and optimizes BI calculations - Power BI / Fabric DAX measures and calculated columns, Tableau calculated fields (FIXED/INCLUDE/EXCLUDE LOD expressions, t |
| brand-guidelines | Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having Anthropic's look-and-feel. Use it when brand colors or style guideline |
| brand-voice | Build a source-derived writing style profile from real posts, essays, launch notes, docs, or site copy, then reuse that profile across content, outreach, and social workflows. Use  |
| brandkit | Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world presentations. Trained for minimalist, cinema |
| candid-photography-direction | Direct candid AI photography through one coherent event, natural reactions, friend or partner POV, and believable camera, light, and material behavior. Use for lifestyle and travel |
| canvas-design | Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when the user asks to create a poster, piece of art, design, or other stat |
| character-design-continuity | Provider-independent character design and continuity direction for generated media. Use when an agent must create, preserve, revise, or QA a recurring character across AI-generated |
| chart-designer | Design effective data visualizations and charts. Generate chart configurations for ECharts, Chart.js, and other libraries. Create dashboards and reports. |
| chatgpt-apps | Build, scaffold, refactor, and troubleshoot ChatGPT Apps SDK applications that combine an MCP server and widget UI. Use when Codex needs to design tools, register UI resources, wir |
| cinematic-shot-direction | Direct cinematic shots and coverage for AI-assisted content production. Use when an agent must translate story intent into framing, shot size, lens and perspective, camera position |
| cionejr | Construct and critique drawings, illustrations, characters, and graphic compositions from basic shapes across scales. Use for reference drawing, sketching, geometric illustration,  |
| claude-agent-patterns-8 | Claude Agents 8パターン（画像8枚）の再構成カタログ。エージェント構成の選択・点検時に参照する。原文転載はしない。 |
| cn-content-matrix | Chinese multi-platform content matrix generator — given a topic, auto-generate content adapted for Xiaohongshu, WeChat Official Account, Douyin, and Bilibili with true style transf |
| code-review | Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does |
| code-simplification | Simplifies code for clarity. Use when refactoring code for clarity without changing behavior. Use when code works but is harder to read, maintain, or extend than it should be. Use  |
| codebase-design | Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a seam goes, make code m |
| color-theory | Apply color theory with palette building, harmony, psychology, contrast, and accessibility standards. |
| community-building | When the user wants to build, grow, or improve a developer community on Discord, Slack, or forums. Trigger phrases include "developer community," "Discord server," "Slack community |
| concat | Concat（jub0t/Concat）の利用メモ。ローカル動画編集・自動字幕・MCP経由の編集が必要なときに参照する。インストールは行わない。 |
| constant-time-analysis | Detects timing side-channel vulnerabilities in cryptographic code. Use when implementing or reviewing crypto code, encountering division on secrets, secret-dependent branches, or c |
| constraint-driven-development | Establishes a project's quality bar as a written contract and stops agents quietly lowering it. Interviews the user on which dimensions matter, supplies sane default thresholds whe |
| content-engine | Create platform-native content systems for X, LinkedIn, TikTok, YouTube, newsletters, and repurposed multi-platform campaigns. Use when the user wants social posts, threads, script |
| context-engineering | Optimizes agent context setup. Use when starting a new session, when agent output quality degrades, when switching between tasks, or when you need to configure rules files and cont |
| conversion-tracking | When the user wants to set up, audit, or fix conversion tracking to Google Ads, Meta, GA4, LinkedIn, and TikTok, or asks why conversions are missing or doubled: GTM, pixels, CAPI,  |
| copy-editing | When the user wants to edit, tighten, proofread, or refresh existing copy, or asks whether to keep, cut, or change a line in it, without rewriting from scratch. Every edit removes  |
| copywriting | When the user wants to write or rewrite page copy (homepage, landing, pricing, feature), or asks which headline, promise, or message to lead with. Diagnoses the input first (blank  |
| darwin-skill | 达尔文.skill (Darwin Skill 3.0): evolves and scores SKILL.md files. Use on: 优化skill, skill评分, skill打分, skill体检, 自动优化, 达尔文, darwin, optimize skill. Runs a skill against a bare-model ba |
| debt-payoff | Build avalanche or snowball debt payoff plans with payment schedules. |
| define-goal | Help the user define a concrete, measurable goal before starting work, especially when they ask to use the goal tool, create a goal, set an objective, clarify success criteria, or  |
| defuddle | Extract clean Markdown from HTML pages with Defuddle CLI. |
| deprecation-and-migration | Manages deprecation and migration. Use when removing old systems, APIs, or features. Use when migrating users from one implementation to another. Use when migrating a database sche |
| design-critique-partner | Run structured design critiques with frameworks for feedback that is honest, specific, and actionable. |
| design-review | Review a web app or page for visual design quality — layout, typography, spacing, colour, hierarchy, consistency, interaction patterns, and responsive behaviour. Not a UX audit (th |
| design-taste-frontend | tasteskill 2.5.1, the anti-slop frontend skill. Builds professional company websites at the level of figma.com and x.ai: plain copy in a voice of its own, one system, one section p |
| diagnosing-bugs | Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/failing/slow. |
| differential-review | Performs security-focused differential review of code changes. Adapts analysis depth to codebase size, uses git blame for context, calculates blast radius by counting callers, chec |
| doc-coauthoring | Guide users through a structured workflow for co-authoring documentation. Use when user wants to write documentation, proposals, technical specs, decision docs, or similar structur |
| documentation-and-adrs | Records decisions and documentation, and detects when documentation has drifted from the code it describes. Use when you need to document an architecture decision (ADR) or the reas |
| domain-modeling | Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR. |
| doubt-driven-development | Subjects every non-trivial decision to a fresh-context adversarial review before it stands. Use when you want every assumption cross-examined before proceeding, when stress-testing |
| embedded-project-loop | Use first when Arduino or embedded hardware work spans sessions, parts delivery, wiring, soldering, flashing, measurements, field tests, recovery, or a durable next-todo is needed. |
| emil-design-eng | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. Use when building or re |
| ffmpeg-pro | Master FFmpeg for video/audio conversion, compression, trimming, subtitles, streaming, and batch processing. |
| find-skills | 必要な能力に対応する既存のエージェントスキルを探し、安全性確認ゲートを通ったものだけをSSDとGoogle Driveへ保存してから参照ライブラリへ取り込む。スキル探索、能力拡張、既存スキルの有無確認に使う。 |
| free-model-rotation | Keep a fleet of free LLM routes healthy — pinned usage order, a tiny weekly benchmark, failure-driven rotation, and a monthly survey for new free models. Use when choosing which fr |
| frontend-design | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't rea |
| frontend-ui-engineering | Builds production-quality, accessible, responsive user-facing UIs. Use when building or modifying interfaces and pages, creating components, implementing layouts, meeting WCAG acce |
| full-output-enforcement | Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits cleanly. Apply to any task requiring exhaust |
| game-studio | ブラウザゲーム開発プラグイン一式（openai/plugins, 2026-12-14追加） |
| gauntlet-loop | Domain-agnostic method for producing top-tier work with the Gauntlet Loop — split → build → blind-critic → repeat — against a hard "bar" the agent cannot argue its way around. A le |
| gemini-api-dev | Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal understanding, image generation, video generation, speech generation (TT |
| git-workflow | Guided git workflows: prepare PRs, clean up branches, resolve merge conflicts, handle monorepo tags, squash-and-merge patterns. Use when asked to prepare a PR, clean branches, reso |
| gpt-taste | Classic skill for GPT and Codex, opt-in: it runs only when called by name. Layout variance, a strict AIDA page structure and GSAP scroll motion. |
| grammar-checker | Use grammar checkers effectively: tool setup, understanding suggestions, style settings, and knowing their limits. Use when polishing writing or helping others write more cleanly. |
| graphic-designer | Create effective visual designs with strong composition, hierarchy, and typography across print and digital. |
| grill-me | A relentless interview to sharpen a plan or design. |
| grilling | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. |
| guardrails-and-safety | Design guardrails for an LLM agent that handles user input, calls real tools, or operates in a regulated domain. Use when the user is building a user-facing agent and mentions guar |
| handover-doc-builder | Runs a departing employee's handover as three structured interviews across the notice period and writes the handover document as it goes: recurring work, people, systems, judgment  |
| hatch-pet | Create, repair, validate, visually QA, and package Codex-compatible animated pets and pet spritesheets from character art, generated images, company or prospect brand cues, or visu |
| high-end-visual-design | Classic style skill, opt-in: it runs only when called by name. A calm, polished look with soft contrast, generous whitespace and spring motion. |
| humanizer | Make AI-generated text sound human: de-genericizing drafts, restoring voice, and editing for natural flow. Use when AI-assisted writing sounds robotic, verbose, or obviously genera |
| i18n-localization | Use when adding UI text, adding or shipping a language, reviewing translation files, or building i18n into an app. Checks missing keys, placeholders and CLDR plural forms with loca |
| idea-refine | Refines raw ideas into sharp, actionable concepts through structured divergent and convergent thinking. Use when an idea is still vague, when you need to stress-test assumptions be |
| ig-caption | Write the Instagram caption - the line that survives the "... more" cut, the body, the single ask, the search terms and the three hashtags - and lint it before it goes out. Use whe |
| ig-hook-extractor | Reverse-engineer the hook from a viral Instagram Reel or carousel, given a URL or a pasted caption. Identifies which of the 10 canonical 2026 formulas it uses (number-first, contra |
| ig-profile | Score an Instagram profile out of 100 against a 12-part rubric and rewrite the parts that lose points - name field, bio, link, highlights, pinned three, grid. Use when the user say |
| ig-reel | Write an Instagram Reel from a raw idea - hook options off 26 formulas, the spoken script, the on-screen text, and a timed beat sheet - in the user's own voice and scored before th |
| ig-story | Write the day's Instagram Stories - the frame-by-frame sequence, which stickers to use where, and the one that moves people into the DMs. Use when the user says "stories", "what do |
| ig-viral | Go and find the reels that are actually working right now in the user's niche, rank them by how far each beat its own account, name the hook formula each one used, and turn that in |
| imogui | imozuru が集めた原文（sources/）や手元の一次資料を食べて血肉にし、検証済みの論・判断材料・知識の地図へ統合する相棒スキル。 単一トピックでは台帳・数値接地・対立説明・nonce 監査・4問盲検を経て紙面風の view.html を生成し（急ぎの依頼は軽量 --gear 2 モードも可）、複数トピックでは shelf.json の階層棚と横断洞 |
| imozuru | 知らない分野を用語・中心人物・媒体から引用・著者をたどる芋づる式で掘り、原文を要約せず ~/research/{話題}/sources/ に保存する探索スキル。 軽い調べは Gear 1、現行版・条件比較・網羅は Gear 2（深い探索）へ自動昇格し、探索収束後に反証・複数測定・統合依頼が揃えば相棒スキル imogui と共通の洞察手順（Gear 3）へ進む |
| impeccable | Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens, or a design system (DES |
| improve-animations | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents (or cheaper mode |
| infographic-designer | Turn complex data and processes into clear, honest infographics with strong visual storytelling. |
| internal-tool-ui-patterns | 社内ツール・管理画面の画面の型12選カタログ。スペースや管理画面を作るとき、データの性質に合う型（カンバン、ガント、カレンダー、タイムライン、マスターディテール、インライン編集表、承認受信箱、ウィザード、ダッシュボード、ファセット検索、一括操作、変更履歴）を選ぶための参照。 |
| japanese-hiragana-style | 日本語文章で漢字をひらがなに「ひらく」表記ルール。メール・日常文・AIっぽさ除去に使う。 |
| json-canvas | Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. Use when working with .canvas files, creating visual canvases, mind maps, flowcharts, or whe |
| jupyter-notebook | Use when the user asks to create, scaffold, or edit Jupyter notebooks (`.ipynb`) for experiments, explorations, or tutorials; prefer the bundled templates and run the helper script |
| karpathy-autoresearch | Set up an autonomous research loop where an agent iterates on experiments, hypotheses, and code on git branches. Use this skill when the user wants to automate ML experiments, set  |
| konva | Konva 利用メモ（アニメーション/UI）。該当カテゴリの作業時に呼び出す。 |
| landing-page | Generate a complete, deployable landing page from a brief. Produces a single self-contained HTML file with Tailwind CSS (via CDN), responsive design, dark mode, semantic HTML, and  |
| last30days | Research the last 30 days; doctor diagnoses broken sources. |
| lighting-direction | Provider-independent lighting direction for AI-generated images, video clips, ads, film scenes, avatars, product shots, interviews, beauty work, and social content. Use when an age |
| linkedin-employee-advocacy | Stand up and run a LinkedIn employee advocacy program for a marketing or sales team. Covers 14-day launch playbook, brand-guideline governance, per-post time budget, cadence benchm |
| linkedin-interviewer | Interview the user for the raw material their posts are made of. Builds a lasting Story Bank of roles, numbers, turning points, scars and positions, or runs a focused interview tha |
| llm-as-judge | Design and validate LLM-as-judge scoring — pairwise vs pointwise, bias correction, anchor calibration, and the cases where a judge is the wrong tool. Use when the user is building  |
| logo-designer | Design distinctive, versatile logos through research, concept exploration, and systematic refinement. |
| longform-script | Write attention-grabbing, high-retention scripts for LONG-FORM (roughly 5–15 minute) talking-head YouTube videos. Detects the video type — explainer, tutorial/walkthrough, video es |
| lottie-web | lottie-web 利用メモ（アニメーション/UI）。該当カテゴリの作業時に呼び出す。 |
| manim | Manim Community 利用メモ（動画/数学）。該当カテゴリの作業時に呼び出す。 |
| mc-counterpoint | Counterpoint and voice writing (对位与声部写作) - writing a second line that is genuinely independent rather than a harmony part. The four complementarity axes that make two lines combine |
| mc-form | Song form and section design (曲式与段落) - the terminology, the standard templates, and how to build a setsu backwards from the chorus. The Japanese section vocabulary mapped onto Angl |
| mc-harmony | Functional and colour harmony (和声：功能与色彩) - choosing chords for a melody and then upgrading them without over-cooking. The three functions and three cadence types, the measure-by-me |
| mc-melody | Melody writing (旋律法) - what a melodic line expresses and how to make it singable. Direction and interval width as expression, the hard limits on leaps and how to prepare and land t |
| mc-orchestration | Orchestration (配器) at the decision level - which instruments carry which line, pure vs mixed timbre, blending (unison, octave coupling, separate registers), balance, technique's ef |
| mc-progressions | Chord progression lookup library (和弦进行速查库) - the eight famous named progressions with their variants and what each one actually does, a mood reverse-lookup, the eight variation tec |
| mc-rhythm-groove | Rhythm and groove as musical material (节奏与律动) - what a rhythm is before anyone plays it. Beat feel versus tempo as independent variables, the weight structure of the bar, syncopati |
| mc-sound-design | Synth and timbre design as an arrangement decision (音色设计) - deciding what a sound must be before touching a knob. The four-question intent checklist (percussive or pitched / regist |
| mc-texture-layering | Texture and spectral layering (织体与频谱分层) - arranging as a space budget rather than an instrument list. Foreground/middle-ground/background depth planning, the perceptual cues that d |
| mcp-builder | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. Use when building MCP servers  |
| mem0 | 記憶レイヤー基盤（mem0ai/mem0, Apache-2.0, メモのみ未接続, 記憶, 2026-12-14追加） |
| memory-curator | 整理 AI 助手的长期记忆：把杂乱记忆统一成「时间戳 + 信息」格式，按判断机制打标，归入大类文件，并维护总入口文件的详细路由表与流水账。当用户说「整理记忆」「记忆太乱了」「把记忆归类一下」「新增一个记忆大类」「清理一下过时记忆」，或抱怨找不到某条记忆、记忆重复或过时时，必须使用本 skill。本 skill 自带完整的文件夹架构、默认大类（允许自定义）、书 |
| memory-design | Design memory for an LLM agent — what to keep, where to keep it, and when memory hurts more than it helps. Use when the user is adding memory to an agent and mentions short-term me |
| memory-meter-space | Build and operate a memory usage meter Space that measures context/memory file sizes with a percentage breakdown and "explosion level", and manages daily-note retention rotation (a |
| minimalist-ui | Classic style skill, opt-in: it runs only when called by name. Editorial product UI with a warm monochrome palette, typographic contrast and flat bento grids. |
| modern-cpp | Guides C++ code toward modern idioms (C++20/23/26). Use when writing new C++ code, modernizing legacy patterns, or working on security-critical C++. Replaces raw pointers with smar |
| modern-python | Configures Python projects with modern tooling (uv, ruff, ty). Use when creating projects, writing standalone scripts, or migrating from pip/Poetry/mypy/black. |
| motion | Motion 利用メモ（アニメーション/UI）。該当カテゴリの作業時に呼び出す。 |
| motion-canvas | Motion Canvas 利用メモ（動画）。該当カテゴリの作業時に呼び出す。 |
| motion-designer | Design purposeful motion and animation with timing, easing, choreography, and implementation specs. |
| multi-agent-orchestration | Decide when to split work across multiple agents vs one agent with tools, and design the handoffs when you do. Use when the user is sketching a multi-agent system or debugging one, |
| multi-agent-patterns | This skill should be used when the user asks to "design multi-agent system", "implement supervisor pattern", "create swarm architecture", "coordinate multiple agents", or mentions  |
| multi-agent-supervisor | Hierarchical multi-agent orchestration supervisor that decomposes tasks, delegates to specialized worker agents, tracks state, and employs triumvirate consensus for high-stakes ope |
| muse-active-learning | Muse 在任务卡住、结果不符，或准备降低标准、说做不到、请用户付费或补充信息时使用。先判断问题，技术问题先查记忆，缺少适用方法时按需搜索。新方案经用户确认后使用，验收满意后记录。 |
| muse-agent-operations-kit | エージェント運用・欠陥発見/修正検証（Chisiki1/muse-agent-operations-kit, MIT, 運用/検証, 2026-12-14追加） |
| muse-skill-scout | スキル候補の真偽確認・危険スキャン補助（スキル導入/安全性、HUANG-J-J/muse-skill-scout, MIT, 2026-12-14追加） |
| muse-surgeon | Diagnose and repair Muse memory integrity — stale facts, contradictions, duplicates, zombie derived text — at claim level with ACT-R activation, bitemporal invalidation, approval g |
| muse_install_brain_meter | Installer for the Muse brain explosion meter Space only, from an extracted GitHub repository folder. |
| music-video-production | Provider-independent production workflow for AI agents creating music videos, lyric videos, visualizers, performance/narrative/dance videos, social cutdowns, album or single launch |
| newsletter-pro | Run professional newsletters — content strategy, writing, growth, deliverability, and monetization. |
| observability-and-instrumentation | Instruments code so production behavior is visible and diagnosable. Use when adding logging, metrics, tracing, or alerting. Use when shipping any feature that runs in production an |
| obsidian-bases | Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when working with .base files, creating database-like views of notes, or when the use |
| obsidian-markdown | Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-specific syntax. Use when working with .md files in Obsidian, or when th |
| ollama | ローカルLLM実行基盤（ollama/ollama, MIT, ローカルAI/オフライン, 2026-12-14追加） |
| onboarding-ux | Audit and generate in-app user guidance — onboarding flows, empty states, tooltips, feature tours, contextual help, defaults, and inline hints. Browses the app to find where new us |
| openai-docs | Use when the user asks how to build with OpenAI products or APIs, asks about Codex itself or choosing Codex surfaces, needs up-to-date official documentation with citations, help c |
| openai-official-repos | OpenAI公式リポジトリ11件カタログ（AI開発/OpenAI, 2026-12-14追加） |
| orchestration-dashboard-space | Build and operate an orchestration dashboard Space that visualizes a main-chat coordinator system — nodes (coordinator, side chats, Spaces, scheduled jobs), their status, and an ac |
| p-accept | P-Accept（mikutyan4/P-Accept）の利用メモ。論文の模擬ブラインド査読・投稿先との位置付け確認が必要なときに参照する。インストールは行わない。 |
| parallel-orchestration | Orchestrate multiple AI agents in parallel for complex tasks. Decompose work into independent subtasks, delegate to specialized agents, merge results, and handle failures gracefull |
| parallel-prototyping | 並列プロトタイピングの進め方。初期案・修正案・最終案を各段階で複数生成し、比較・選別して良い部分を統合する。デザイン・企画・構成など選択肢の質が効く作業で参照する。 |
| particle-system | This skill should be used when the user asks to "build a particle system", "make confetti/snow/smoke/sparks", "create a connected-dot/constellation network background", "add a flow |
| performance-optimization | Optimizes application performance across frontend, backend, queries, and databases. Use when performance requirements exist, when you suspect performance regressions, when Core Web |
| persona | Generates N distinct synthetic personas, interviews them in character (scales + open answers), and writes a Markdown report with scores, themes, and takeaways. Works worldwide for  |
| persona-lvndry | Help users create, manage, and refine custom personas for Jazz agents. Use when the user wants to define a new communication style, character, or identity for an agent. |
| photo-editor | Edit photos professionally with exposure, color grading, retouching workflow, and export best practices. |
| pinterest-growth | The Pinterest growth playbook for 2026. Use when someone wants to "grow on Pinterest," "get traffic from Pinterest," "a Pinterest strategy," a pin cadence/board structure, or to tu |
| playwright | Use when the task requires automating a real browser from the terminal (navigation, form filling, snapshots, screenshots, data extraction, UI-flow debugging) via `playwright-cli` o |
| pm-skills | PM Skills（mohitagw15856/pm-claude-skills）の利用メモ。約1,880点の仕事の型スキル集（PRD、ポストモーテム、契約書解読、給与確認、朝のブリーフ等）。実体はSSDとDriveのzipに保存し、必要な1点だけ取り出して使う。 |
| podcast-distribution | Distribute podcasts effectively — directories, RSS feeds, show notes SEO, clips, and cross-promotion. |
| podcast-production | Produce audio-first podcast episodes with generative tools — design the show and episode format (interview, narrative, news brief, two-host conversational), write scripts for the e |
| pretext | Build creative browser demos with DOM-free text layout. |
| prisma-client-api | Prisma Client API reference covering model queries, filters, operators, and client methods. Use when writing database queries, using CRUD operations, filtering data, or configuring |
| product-marketing | When the user wants to create or update the product marketing context doc (.agents/product-marketing.md), or asks what belongs in it or whether positioning or ICP is clear enough:  |
| product-showcase | Generate a comprehensive marketing website for a web app — multi-page with real screenshots, animated GIF walkthroughs, feature deep-dives, and workflow demonstrations. Browses the |
| project-docs | Generate project documentation from codebase analysis — ARCHITECTURE.md, API_ENDPOINTS.md, DATABASE_SCHEMA.md. Reads source code, schema files, routes, and config to produce accura |
| project-health | All-in-one project configuration and health management. Sets up new projects (settings.local.json, CLAUDE.md, .gitignore), audits existing projects (permissions, context quality, M |
| prompt-injection-defense | Defend an LLM agent against prompt injection — direct, indirect, tool-result, and document-borne. Use when the user is building an agent that reads untrusted content (web pages, em |
| property-based-testing | Writes, reviews, and debugs property-based tests — Hypothesis, fast-check, proptest, jqwik, rapid, and Echidna or Medusa for Solidity invariants. Use whenever tests should cover a  |
| proposal-writer | Write a client proposal, quote, scope of work, or engagement letter for a service business. Covers project understanding, scope, timeline, pricing presentation, and terms. Use when |
| prototype | Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check whether a state model or logic feels right, or explore what a UI should look like. |
| python-testing-patterns | Implement comprehensive testing strategies with pytest, fixtures, mocking, and test-driven development. Use when writing Python tests, setting up test suites, or implementing testi |
| quarterly-goals-copilot | Keeps a small business's quarterly goals alive. Holds the quarter's objectives and key results, runs five-minute weekly check-ins, tracks each key result against its week-by-week t |
| red-team | Use when you need adversarial review of any artifact — design docs, implementation plans, code, PRs, or documentation. Iterates until clean or stagnation. |
| red-teaming-analysis | Use after a strategic assessment has been drafted and before it is finalised, especially before high-stakes decisions or when the analysis feels too clean. Triggers include "challe |
| redesign-existing-projects | Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design standards without breaking functionality. |
| reflection-and-self-critique-loops | Agent pattern where a generator LLM output is critiqued by a second pass (self or separate model) before being accepted, trading latency and tokens for correctness. |
| regex | Build, explain, or debug a regular expression from a plain-English description, with worked examples and test cases. Use when the user says "write a regex", "regex for", "explain t |
| remotion-skills | Remotion Skills 利用メモ（動画）。該当カテゴリの作業時に呼び出す。 |
| rental-property | Track rental income, expenses, ROI, and cap rate per property. |
| repomix | Pack a codebase/repository into a single AI-friendly file (XML/Markdown/JSON) with token counts, for handing a whole project to another AI, auditing a repo, or summarizing structur |
| repurpose-content | Fan out a single piece of content into every derivative format — clips, thread, newsletter, carousel, quotes, cross-platform variants |
| requesting-code-review | Use when completing tasks, implementing major features, or before merging to verify work meets requirements |
| resume-cover-letter | Write a resume / CV or cover letter tailored to a specific role. Handles regional format differences (AU/NZ, US, UK), ATS-friendly formatting, achievement-focused bullets, and cove |
| reverse-engineer-marketing | When the user wants to know how another company grew and what to copy, or asks what a competitor did and when: a dated log of their moves against their traffic from public data, ar |
| review-animations | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval is earned. |
| roadmap | Plan and execute entire application builds. Generates phased delivery roadmaps, then executes them autonomously — phase by phase, committing at milestones, deploying, testing, and  |
| roleplay | Create persistent characters, run practice scenarios, and track progress across roleplay sessions with activation control and structured feedback. |
| runbook-authoring-operational-incident | Runbook authoring in operational and incident flavours, blameless postmortem framework, severity definitions, status page playbook, incident comms templates, and on call hygiene. U |
| screen-recorder | Capture professional screen recordings with setup, narration, editing, and delivery best practices. |
| security-and-hardening | Hardens code against vulnerabilities. Use when auditing an input handler for vulnerabilities, when handling user input, authentication, data storage, or external integrations, or w |
| security-best-practices | Perform language and framework specific security best-practice reviews and suggest improvements. Trigger only when the user explicitly requests security best practices guidance, a  |
| security-threat-model | Repository-grounded threat modeling that enumerates trust boundaries, assets, attacker capabilities, abuse paths, and mitigations, and writes a concise Markdown threat model. Trigg |
| self-evident-explanation | 自明性のある説明の原則。概念説明・技術解説・文書作成で、未説明の専門用語を連鎖させず、その文章だけで理解できる形にする。 |
| self-improving | Self-reflection + Self-criticism + Self-learning + Self-organizing memory. Agent evaluates its own work, catches mistakes, and improves permanently. Use when (1) a command, tool, A |
| seo-content-writer | Write search-optimized content that ranks — briefs, outlines, drafts, and on-page optimization for articles and landing pages. |
| shadcn-ui | Install and configure shadcn/ui components for React projects. Guides component selection, installation order, dependency management, customisation with semantic tokens, and common |
| shader-glsl | This skill should be used when the user asks to "write a fragment shader", "make a GLSL gradient/noise/plasma background", "create an image transition (dissolve, displacement, glit |
| shipping-and-launch | Prepares production launches. Use when preparing to deploy to production, or when asking what needs to be in place before shipping. Use when you need a pre-launch checklist, when s |
| shopping_purchasability_gate | Correction applied whenever recommending, ranking, or quoting a price for a specific product, on top of the base Shopping skill. |
| sketch-concept | Draw a hand-drawn SVG illustration that explains one technical mechanism or data insight — architecture, concurrency, storage, caching, queues, retries — for a blog post, doc, or s |
| skill-creator | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run e |
| skill-retro | Use when the user wants their skills graded from real session history, asks which installed skills actually work, or wants evidence-backed skill edits. Collects local sessions with |
| skill-security-auditor | Use before installing any skill or plugin from an untrusted source, or when asked if a skill is safe. Scans scripts, SKILL.md and dependencies for exfiltration, dangerous calls and |
| social | When the user wants organic social content for LinkedIn, X, Instagram, TikTok, or Facebook, or asks what to post, which format to favor, or from which account: posts, threads, caro |
| social-captions | Write algorithm-optimized captions/descriptions for social media posts and reels. Supports Instagram (Reels, Feed, Carousel), TikTok, Threads, Facebook, and YouTube Shorts. The use |
| social-creative-builder | Use when the user asks to "turn this idea into posts for every platform", "write the X thread / LinkedIn post / 小红书 note", or "spec the carousel slides"; turns one idea into N plat |
| social-media-designer | Design scroll-stopping social content with platform specs, hooks, carousels, and brand consistency. |
| songwriting-and-ai-music | Songwriting craft and Suno AI music prompts. |
| sound-design-foley | Provider-independent sound design and Foley direction for generated media. Use when an agent must plan, prompt, source, generate, edit, mix, hand off, repair, or QA sound effects,  |
| source-driven-development | Grounds every implementation decision in official documentation. Use when you want to verify an approach against the official docs before implementing it, or when you want authorit |
| spreadsheet-model-auditor | Audits business spreadsheet models (.xlsx, .xlsm, or Google Sheets exported to .xlsx) for structural integrity errors and explains each fix -- budgets, forecasts, pricing models, c |
| stable-diffusion-webui | Stable Diffusion WebUI (AUTOMATIC1111) の利用メモ。ローカル画像生成が必要なときに参照する。インストールは行わない。 |
| stitch-skills | Stitch向けUI生成スキル16点、DESIGN.md制作フローの参考（google-labs-code/stitch-skills, Apache-2.0, UI/デザイン制作フロー, 2026-12-14追加） |
| storyboard-artist | Visualize scripts and concepts with storyboards covering shot composition, pacing, and camera language. |
| storyboard-previsualization | Provider-independent storyboard and previsualization direction for AI agents turning briefs, scripts, treatments, ads, films, social videos, and generated-media concepts into shot- |
| strategy-document | Write structured strategic documents for small and medium businesses: SWOT analyses, lean business plans, OKRs, competitive analyses. Each mode has a defined structure and quality  |
| studio-script | The scriptwriter of the creator's videos - short-form scripts (YouTube Shorts, TikTok, Instagram Reels, 30 to 60 s) in their own voice from video-agent/voice.md, each on a concept  |
| subagent-driven-development | Use when executing implementation plans with independent tasks in the current session |
| subtitle-pro | Create accurate subtitles and captions with timing, formatting standards, SRT/VTT workflows, and QC. |
| supabase-postgres-best-practices | Postgres best practices maintained by Supabase, for Postgres running anywhere. Load this skill BEFORE writing or changing anything that lives in a Postgres database: creating or al |
| supply-chain-risk-auditor | Audits a project's dependencies for supply-chain risk: version-matched advisories for direct dependencies and the full lockfile tree, abandoned or archived upstreams, npm publisher |
| systematic-debugging | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| tailwind-theme-builder | Set up Tailwind v4 + shadcn/ui themed UI with dark mode. Install deps, configure CSS variables via @theme inline, wire dark mode toggle, verify. Use whenever the user mentions Tail |
| tax-prep | Organize business expenses by IRS Schedule C categories for tax filing. |
| teach | Teach the user a new skill or concept, within this workspace. |
| team-update | Post project updates to team chat, gather feedback, triage responses, and plan next steps. Adapts to available tools (chat, git, issues, tasks). First run discovers tools and saves |
| test-driven-development | Use when implementing any feature or bugfix, before writing implementation code |
| theme-factory | Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10 pre-set themes with colors/fonts that you can app |
| threejs-animation | This skill should be used when the user asks to "build a 3D hero section or WebGL background", "animate a Three.js scene", "play or crossfade GLTF animation clips", "move/lerp the  |
| thumbnail-maker | Design high-CTR video thumbnails with composition, text, emotion, and platform-specific optimization. |
| tiktok-script | Use when the user says 'TikTok script', 'TikTok video', 'Reels script', 'Shorts script', 'short-form video', or wants to create a script for vertical short-form video content. |
| typography-expert | Master typographic craft with type selection, pairing, scale, spacing, and readability best practices. |
| using-agent-skills | Discovers and invokes agent skills. Use when starting a session, or when you need to decide which skill or workflow applies to the piece of work at hand. This is the meta-skill tha |
| ux-copy | Write or review UX copy — microcopy, error messages, empty states, CTAs. Trigger with "write copy for", "what should this button say?", "review this error message", or when naming  |
| verification-before-completion | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any succ |
| verse-craft | This skill should be used when the user asks to "write a poem", "write a limerick", "write a sonnet", "haiku", "villanelle", "ballad", "song lyrics", "a song for my character", "a  |
| video-editing | Editorial decisions for talking-head video: what to cut, pacing, filler removal, structure of the final edit. |
| video-editor | Edit compelling videos with narrative structure, pacing, cuts, sound design, and color workflow. |
| video-marketer | Do video marketing — YouTube strategy, short-form video, video ads, and repurposing video into pipeline. |
| video-pro | Handle professional video tasks with codecs, compression, aspect ratios, and delivery specifications. |
| viral-animation-prompting | Write prompts that make AI coding agents produce viral-quality animations as code (HTML, Canvas, SVG, Three.js). Covers persona framing, reference stacking, scene blocking, and ite |
| web-artifacts-builder | Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS, shadcn/ui). Use for complex artifacts r |
| web-dev-pipeline | Web開発20プロジェクト一覧の取り込みカタログ。計画・デザイン・実装・検証・デプロイの各段階で、保有済みスキルと本エントリ同梱スキル・ライブラリ利用メモを呼び出すための索引。 |
| webapp-testing | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing browser screenshots, a |
| writing-assistant | Use AI writing assistants effectively: prompting, drafting, editing, and keeping your voice. Use when writing faster without producing generic AI-sounding text. |
| writing-for-agents | Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md. |
| writing-plans | Use when you have a spec or requirements for a multi-step task, before touching code |
| writing-skills | Use when creating new skills, editing existing skills, or verifying skills work before deployment |
| x_post_fetch | （コレクション。詳細は出典を参照） |
| yara-authoring | Guides authoring of high-quality YARA-X detection rules for malware identification. Use when writing, reviewing, or optimizing YARA rules. Covers naming conventions, string selecti |
| youtube-storytelling | Plan, script, localize, and package YouTube long-form videos and Shorts using the Monkey Magic free storytelling course, without inventing facts. Use this skill whenever the user w |
| yt-hook-scripter | Script the spoken opening that decides retention: the first 30 seconds of a long-form YouTube video or the first 3 seconds of a YouTube Short. Uses 2026 patterns (restate-and-raise |
| zero-based-budget | Allocate every dollar of income to a category using zero-based budgeting. |

## 同梱のローカル作成スキル

`skills/` に本文を同梱するのは次のローカル作成スキル。参照ライブラリ側にあるものも含む。

- ai-second-opinion
- code-intelligence-tools
- cue-operator
- guard_memory_rotation
- household-audit-space
- jina-reader-fallback
- mac-remote-operation
- main-chat-orchestrator
- memory-meter-space
- muse-info-curator
- orchestration-dashboard-space
- pre-send-verification-gate
- repomix
- sequential-thinking
- space-design-standard
- verify_space_changes
- wifi-optimization
