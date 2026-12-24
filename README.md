# Spiral skills

Agent Skills that Spiral publishes for jobs where we found no good public skill while writing the
"Claude skills for X" series on the [Spiral blog](https://spiral.ai/blog).

Each folder at the repository root is one skill: a `SKILL.md` with `name` and `description` front matter and the
instructions Claude follows, in the open [Agent Skills](https://agentskills.io) format.

## Install a skill

Copy its folder into `~/.claude/skills/` (every project) or `.claude/skills/` (one project), or:

```bash
npx skills add Spiral-AI-HQ/skills --skill <skill-name>
```

## Skills

The skills below fill gaps the live articles found. Each heading links its article.

### [Claude skills for 3D modeling](https://spiral.ai/blog/claude-skills-for-3d-modeling)

- [maya-scripting](maya-scripting/): Script Autodesk Maya scenes with maya.cmds and PyMEL: batch edits, rigs, exports, and a safe undo chunk around every change.
- [cinema4d-scripting](cinema4d-scripting/): Write Cinema 4D Python scripts and tags: scene edits, MoGraph setup, batch renders and file export.
- [substance-texturing](substance-texturing/): Automate Substance 3D Painter and Designer: texture-set exports, naming, export presets and batch .sbsar cooking.
- [fusion-api-scripting](fusion-api-scripting/): Write Autodesk Fusion Python scripts and add-ins for parametric models, user parameters and batch export.
- [onshape-featurescript](onshape-featurescript/): Write and debug Onshape FeatureScript custom features and use the Onshape REST API for exports.

### [Claude skills for academic writing](https://spiral.ai/blog/claude-skills-for-academic-writing)

- [humanities-thesis](humanities-thesis/): Plan, draft and revise an English-language humanities thesis: argument, chapter structure, close reading and historiography.
- [reference-library-convert](reference-library-convert/): Move citations between EndNote, Mendeley, Zotero and BibTeX/CSL JSON, and clean duplicates and broken fields.
- [thesis-template](thesis-template/): Set up a thesis to a university's formatting rules in LaTeX or Word: margins, front matter, numbering and the checklist the graduate school applies.
- [legal-citations](legal-citations/): Write and check Bluebook and OSCOLA citations and footnotes, including short forms and id./ibid.

### [Claude skills for Android development](https://spiral.ai/blog/claude-skills-for-android-development)

- [play-console-release](play-console-release/): Ship Android builds to Google Play: signing, tracks, staged rollouts and release notes with Gradle Play Publisher or fastlane supply.
- [wear-os-and-tv](wear-os-and-tv/): Build Wear OS and Android TV apps with Compose for Wear OS and Compose for TV: layouts, input, tiles and focus.
- [kmp-ui-testing](kmp-ui-testing/): Test shared Compose Multiplatform UI on Android and iOS with the common compose UI test APIs.
- [gradle-builds](gradle-builds/): Write and fix Gradle builds: Kotlin DSL, version catalogs, convention plugins, caching and dependency conflicts.

### [Claude skills for animation](https://spiral.ai/blog/claude-skills-for-animation)

- [adobe-app-scripting](adobe-app-scripting/): Automate After Effects, Premiere Pro, Illustrator and InDesign with ExtendScript and UXP scripts and expressions.
- [lottie-animations](lottie-animations/): Write, edit and slim Lottie JSON animations, and check them against what lottie-web and the mobile players support.
- [motion-react](motion-react/): Build React animations with Motion (formerly Framer Motion): variants, layout animations, exit transitions and reduced motion.

### [Claude skills for app development](https://spiral.ai/blog/claude-skills-for-app-development)

- [play-console-release](play-console-release/): Ship Android builds to Google Play: signing, tracks, staged rollouts and release notes with Gradle Play Publisher or fastlane supply.
- [in-app-purchases](in-app-purchases/): Add in-app purchases and subscriptions with StoreKit 2, Google Play Billing or RevenueCat, with server-side receipt checks.
- [app-store-screenshots](app-store-screenshots/): Make App Store and Google Play screenshots at every required size, with captions, from simulator captures.
- [push-notifications](push-notifications/): Set up push notifications on iOS and Android together: APNs keys, FCM, permission prompts, payloads and testing.

### [Claude skills for architecture](https://spiral.ai/blog/claude-skills-for-architecture)

- [c4-architecture](c4-architecture/): Draw and maintain C4 model diagrams (context, container, component) as code with Structurizr DSL or Mermaid.
- [event-storming](event-storming/): Run an event storming session in text and turn its events, commands and aggregates into bounded contexts.
- [cloud-cost-compare](cloud-cost-compare/): Compare what one architecture would cost on AWS, Azure and Google Cloud, using each vendor's own pricing calculator or price API.
- [revit-scripting](revit-scripting/): Automate Autodesk Revit with pyRevit and the Revit API: schedules, parameters, sheets and batch exports.

### [Claude skills for automation](https://spiral.ai/blog/claude-skills-for-automation)

- [power-automate-flows](power-automate-flows/): Design, build and debug Microsoft Power Automate cloud flows: triggers, expressions, error handling and solutions.
- [scheduled-workflows](scheduled-workflows/): Build scheduled and event-driven automations on GitHub Actions: cron jobs, secrets, retries and failure alerts.
- [scraping-compliance](scraping-compliance/): Check robots.txt, terms of use, rate limits and personal data rules before Claude scrapes a site.

### [Claude skills for backend](https://spiral.ai/blog/claude-skills-for-backend)

- [express-api](express-api/): Build and review Node.js HTTP APIs with Express or Hono: routing, validation, errors, middleware and tests.
- [mysql](mysql/): Design MySQL schemas, write and tune queries with EXPLAIN, and plan safe online migrations.
- [background-jobs](background-jobs/): Design background jobs on any queue: retries with backoff, idempotency keys, dead-letter queues and scheduling.

### [Claude skills for business](https://spiral.ai/blog/claude-skills-for-business)

- [funding-application](funding-application/): Draft a grant or small-business loan application from a funder's guidelines and the owner's own numbers.
- [team-handbook](team-handbook/): Write an employee handbook for a small team: policies, leave, conduct and onboarding, with the local law points flagged for review.

### [Claude skills for content creation](https://spiral.ai/blog/claude-skills-for-content-creation)

- [newsletter](newsletter/): Plan and write a recurring email newsletter: format, sections, subject lines and a send checklist.
- [podcast-editing](podcast-editing/): Edit podcast audio from the transcript: cut lists, filler removal, loudness to -16 LUFS and chapters, with ffmpeg.

### [Claude skills for cybersecurity](https://spiral.ai/blog/claude-skills-for-cybersecurity)

- [cloud-posture-scan](cloud-posture-scan/): Run Prowler or ScoutSuite against an AWS, Azure or Google Cloud account and turn the findings into a fix list.
- [ghidra-headless](ghidra-headless/): Analyze binaries with Ghidra's headless analyzer and scripts: imports, strings, function lists and decompiled output.
- [threat-modeling](threat-modeling/): Build a threat model with STRIDE and attack trees from a system description or diagram, ending in ranked mitigations.

### [Claude skills for data analysis](https://spiral.ai/blog/claude-skills-for-data-analysis)

- [bi-dashboard-review](bi-dashboard-review/): Build and review Tableau workbooks and Looker LookML: calculated fields, joins, filters and dashboard layout.
- [ab-test-readout](ab-test-readout/): Write an A/B test readout: sample ratio check, effect sizes with intervals, guardrails and a ship call.
- [funnel-retention-analysis](funnel-retention-analysis/): Analyze funnels and retention cohorts from Amplitude, Mixpanel or raw event exports.
- [metric-glossary](metric-glossary/): Keep a shared data dictionary and metric glossary: definitions, owners, SQL and change history.
- [fuzzy-matching](fuzzy-matching/): Match near-duplicate names and records (Acme Inc vs ACME, Inc.) with normalization and similarity scores.

### [Claude skills for data engineering](https://spiral.ai/blog/claude-skills-for-data-engineering)

- [ingestion-connectors](ingestion-connectors/): Set up and debug Airbyte and Fivetran connectors: sync modes, schemas, cursors and failure triage.
- [data-quality-checks](data-quality-checks/): Write data contracts and quality checks with Great Expectations or Soda, and wire them into a pipeline.
- [lakehouse-table-maintenance](lakehouse-table-maintenance/): Maintain Apache Iceberg and Delta Lake tables: compaction, snapshot expiry, vacuum, partition and schema changes.
- [prefect-flows](prefect-flows/): Write and deploy Prefect flows: tasks, retries, caching, deployments and schedules.
- [sqlmesh-models](sqlmesh-models/): Build SQLMesh projects: model kinds, plans, virtual environments, audits and tests.

### [Claude skills for data science](https://spiral.ai/blog/claude-skills-for-data-science)

- [causal-inference](causal-inference/): Plan and run causal studies with DoWhy and EconML, difference-in-differences and synthetic control.
- [r-tidymodels](r-tidymodels/): Model in R with tidymodels: recipes, workflows, resampling, tuning and yardstick metrics.
- [feature-store](feature-store/): Define and serve features with Feast: entities, feature views, point-in-time joins and materialization.
- [model-cards](model-cards/): Write a model card from a run's logged metrics, data and evaluation slices.

### [Claude skills for design](https://spiral.ai/blog/claude-skills-for-design)

- [adobe-app-scripting](adobe-app-scripting/): Automate After Effects, Premiere Pro, Illustrator and InDesign with ExtendScript and UXP scripts and expressions.
- [print-preflight](print-preflight/): Check a file before it goes to the printer: bleed, trim, CMYK and spot colors, resolution, fonts and PDF/X.
- [brand-voice-check](brand-voice-check/): Check visuals and copy together against one brand guide: colors, type, logo use, tone and words.

### [Claude skills for developers](https://spiral.ai/blog/claude-skills-for-developers)

- [mysql](mysql/): Design MySQL schemas, write and tune queries with EXPLAIN, and plan safe online migrations.
- [kubernetes-helm](kubernetes-helm/): Write and review Kubernetes manifests and Helm charts: probes, resources, security context and upgrades.
- [dockerfile](dockerfile/): Write and review Dockerfiles and Compose files: multi-stage builds, small images, non-root users and caching.
- [sqlite](sqlite/): Use SQLite well: schema, indexes, WAL mode, migrations and concurrency limits.
- [pr-review](pr-review/): Review a change against neutral rules: correctness, tests, security, readability, ranked by severity.

### [Claude skills for DevOps](https://spiral.ai/blog/claude-skills-for-devops)

- [kubernetes-helm](kubernetes-helm/): Write and review Kubernetes manifests and Helm charts: probes, resources, security context and upgrades.
- [dockerfile](dockerfile/): Write and review Dockerfiles and Compose files: multi-stage builds, small images, non-root users and caching.
- [argo-cd](argo-cd/): Deploy with Argo CD: Applications, ApplicationSets, sync waves, health checks and rollbacks.
- [ci-pipelines](ci-pipelines/): Write and review GitLab CI, Jenkins and Azure Pipelines files: stages, caching, secrets and templates.
- [ansible](ansible/): Write and review Ansible playbooks and roles: idempotency, variables, vault, check mode and testing with Molecule.
- [incident-runbook](incident-runbook/): Walk an on-call engineer through an incident: triage, roles, comms updates, mitigation and the postmortem.

### [Claude skills for diagrams](https://spiral.ai/blog/claude-skills-for-diagrams)

- [c4-architecture](c4-architecture/): Draw and maintain C4 model diagrams (context, container, component) as code with Structurizr DSL or Mermaid.
- [plantuml-d2](plantuml-d2/): Write PlantUML and D2 diagrams and render them to SVG or PNG.
- [cloud-architecture-icons](cloud-architecture-icons/): Draw Azure and Google Cloud architecture diagrams with each vendor's official icon sets in draw.io or D2.
- [org-chart](org-chart/): Turn a staff list (CSV or spreadsheet) into a clean org chart with Mermaid, Graphviz or draw.io.

### [Claude skills for documents](https://spiral.ai/blog/claude-skills-for-documents)

- [google-docs-formatting](google-docs-formatting/): Edit Google Docs with formatting through the Docs API: styles, tables, lists and comments.
- [docs-site](docs-site/): Build and maintain Docusaurus and MkDocs documentation sites: structure, navigation, versioning and search.
- [pdf-redaction](pdf-redaction/): Redact PDFs so the text is really gone, then prove it by extracting text and checking metadata.
- [accessible-pdf](accessible-pdf/): Tag PDFs for screen readers and check them against PDF/UA: structure, reading order, alt text and language.

### [Claude skills for .NET](https://spiral.ai/blog/claude-skills-for-dotnet)

- [ci-pipelines](ci-pipelines/): Write and review GitLab CI, Jenkins and Azure Pipelines files: stages, caching, secrets and templates.
- [dotnet-framework-migration](dotnet-framework-migration/): Port a .NET Framework 4.x app to modern .NET step by step: analysis, project files, APIs and testing.
- [wpf](wpf/): Build and modernize WPF apps: MVVM, bindings, styles, threading and high-DPI.

### [Claude skills for engineering managers](https://spiral.ai/blog/claude-skills-for-engineering-managers)

- [engineering-metrics](engineering-metrics/): Measure DORA delivery metrics from git, CI and incident data, and read them without gaming them.
- [promotion-packet](promotion-packet/): Build a promotion case against a career ladder: evidence per criterion, gaps and the manager's summary.
- [headcount-planning](headcount-planning/): Model hiring against budget: roles, start dates, loaded cost, ramp time and scenarios.

### [Claude skills for Excel](https://spiral.ai/blog/claude-skills-for-excel)

- [excel-power-query](excel-power-query/): Write Power Query (M) inside Excel workbooks: imports, merges, unpivots, parameters and refresh.
- [vba-macros](vba-macros/): Write and review Excel VBA macros: error handling, speed, safety and moving them to Office Scripts.
- [fuzzy-matching](fuzzy-matching/): Match near-duplicate names and records (Acme Inc vs ACME, Inc.) with normalization and similarity scores.
- [chart-house-style](chart-house-style/): Apply a company's chart template to Excel and PowerPoint charts: colors, fonts, labels and sizes.

### [Claude skills for finance](https://spiral.ai/blog/claude-skills-for-finance)

- [driver-based-budget](driver-based-budget/): Build next year's budget from drivers (volume, price, headcount, rates) with scenarios and checks.
- [credit-memo](credit-memo/): Write a bank-style credit memo: borrower, financial analysis, ratios, risks, structure and the recommendation.
- [ifrs-reporting](ifrs-reporting/): Prepare IFRS financial statements and notes, and map them from US GAAP where needed.

### [Claude skills for frontend](https://spiral.ai/blog/claude-skills-for-frontend)

- [motion-react](motion-react/): Build React animations with Motion (formerly Framer Motion): variants, layout animations, exit transitions and reduced motion.
- [tailwind-v4](tailwind-v4/): Configure and use Tailwind CSS v4: CSS-first config, theme tokens, plugins and the v3 to v4 upgrade.
- [storybook](storybook/): Write Storybook stories, controls, play functions and interaction tests for a component library.
- [visual-regression](visual-regression/): Compare page and component screenshots across commits with Playwright, and report what moved.

### [Claude skills for game development](https://spiral.ai/blog/claude-skills-for-game-development)

- [gamemaker-gml](gamemaker-gml/): Write GameMaker Language (GML) code: objects, events, structs, collisions and performance.
- [game-audio-middleware](game-audio-middleware/): Integrate Wwise or FMOD in Unity, Unreal or Godot: events, banks, parameters and mixing.
- [game-localization](game-localization/): Localize a game: string tables, fonts, pluralization, text expansion and testing across languages.

### [Claude skills for Godot](https://spiral.ai/blog/claude-skills-for-godot)

- [godot-steam](godot-steam/): Add Steam features to a Godot game with GodotSteam: achievements, stats, cloud saves and uploads with SteamPipe.
- [godot3-maintenance](godot3-maintenance/): Keep a Godot 3.x game running: GDScript 1 patterns, export templates and safe fixes without a 4.x port.

### [Claude skills for image generation](https://spiral.ai/blog/claude-skills-for-image-generation)

- [image-model-prompting](image-model-prompting/): Write prompts for Midjourney, Ideogram, Recraft and Adobe Firefly using each tool's own parameters.
- [image-rights-check](image-rights-check/): Check a generated image for logos, trademarks, real people and lookalikes before it is used.
- [alt-text](alt-text/): Write alt text for images in batches: purpose, context and length rules.

### [Claude skills for iOS development](https://spiral.ai/blog/claude-skills-for-ios-development)

- [in-app-purchases](in-app-purchases/): Add in-app purchases and subscriptions with StoreKit 2, Google Play Billing or RevenueCat, with server-side receipt checks.
- [visionos-watchos](visionos-watchos/): Build visionOS and watchOS apps with SwiftUI: windows, volumes, immersive spaces, complications and workouts.

### [Claude skills for Java](https://spiral.ai/blog/claude-skills-for-java)

- [spring-boot](spring-boot/): Build and review Spring Boot services: configuration, data access, security, testing and observability.
- [gradle-builds](gradle-builds/): Write and fix Gradle builds: Kotlin DSL, version catalogs, convention plugins, caching and dependency conflicts.
- [jvm-profiling](jvm-profiling/): Profile a running JVM service with JFR, async-profiler and heap dumps, and read the results.

### [Claude skills for job hunting](https://spiral.ai/blog/claude-skills-for-job-hunting)

- [visa-sponsorship-check](visa-sponsorship-check/): Check whether a role and employer can sponsor a work visa, for several countries, from public sources.
- [portfolio-review](portfolio-review/): Review a design portfolio site: case studies, process, outcomes, accessibility and first impression.
- [reference-prep](reference-prep/): Prepare references: who to ask, what to brief them on and a short note for each.

### [Claude skills for legal](https://spiral.ai/blog/claude-skills-for-legal)

- [legal-citations](legal-citations/): Write and check Bluebook and OSCOLA citations and footnotes, including short forms and id./ibid.
- [pdf-redaction](pdf-redaction/): Redact PDFs so the text is really gone, then prove it by extracting text and checking metadata.
- [legal-time-entries](legal-time-entries/): Write narrative time entries that follow a client's billing guidelines.
- [uk-contract-review](uk-contract-review/): Review a contract under English law: UK terms, statutory points and a negotiation table.

### [Claude skills for marketing](https://spiral.ai/blog/claude-skills-for-marketing)

- [ga4-reporting](ga4-reporting/): Build Google Analytics 4 reports: explorations, the Data API, key events and attribution.
- [paid-social-campaigns](paid-social-campaigns/): Build Meta and TikTok ad campaigns: structure, audiences, creatives, naming and tracking.
- [podcast-webinar-marketing](podcast-webinar-marketing/): Plan a podcast or webinar end to end: guests, promotion, the live run and repurposing.
- [event-marketing](event-marketing/): Run in-person event marketing: booth plan, invite lists, on-site capture and follow-up.

### [Claude skills for presentations](https://spiral.ai/blog/claude-skills-for-presentations)

- [chart-house-style](chart-house-style/): Apply a company's chart template to Excel and PowerPoint charts: colors, fonts, labels and sizes.
- [google-slides](google-slides/): Build and edit Google Slides decks through the Slides API: layouts, text, images and charts.
- [keynote](keynote/): Build and edit Apple Keynote decks with AppleScript and JavaScript for Automation on a Mac.
- [rehearsal-feedback](rehearsal-feedback/): Review a talk rehearsal from its recording: timing per slide, pace, filler words and clarity.

### [Claude skills for product managers](https://spiral.ai/blog/claude-skills-for-product-managers)

- [ab-test-readout](ab-test-readout/): Write an A/B test readout: sample ratio check, effect sizes with intervals, guardrails and a ship call.
- [work-tracker-ops](work-tracker-ops/): Manage issues and projects in Linear, Asana and ClickUp through their APIs: triage, bulk updates and reports.
- [interview-recruiting](interview-recruiting/): Recruit and schedule customer interviews: screener, outreach, booking and incentives.
- [pricing-research](pricing-research/): Run a pricing study: Van Westendorp and Gabor-Granger surveys, analysis and a recommendation.
- [release-notes](release-notes/): Draft release notes from merged pull requests and closed tickets, grouped for customers.

### [Claude skills for productivity](https://spiral.ai/blog/claude-skills-for-productivity)

- [power-automate-flows](power-automate-flows/): Design, build and debug Microsoft Power Automate cloud flows: triggers, expressions, error handling and solutions.
- [microsoft-outlook](microsoft-outlook/): Read and manage Outlook mail, calendar and Teams messages with the Microsoft Graph API.
- [todoist](todoist/): Manage Todoist tasks, projects and filters through its API and the user's own routines.
- [apple-notes-reminders](apple-notes-reminders/): Read and write Apple Notes and Reminders on a Mac with AppleScript and Shortcuts.

### [Claude skills for project management](https://spiral.ai/blog/claude-skills-for-project-management)

- [work-tracker-ops](work-tracker-ops/): Manage issues and projects in Linear, Asana and ClickUp through their APIs: triage, bulk updates and reports.
- [ms-project-planner](ms-project-planner/): Read and build Microsoft Project plans and Planner boards: tasks, dependencies and Gantt charts.
- [budget-tracking](budget-tracking/): Track hours and spend against budget across projects: burn rate, forecast and alerts.

### [Claude skills for QA testing](https://spiral.ai/blog/claude-skills-for-qa-testing)

- [visual-regression](visual-regression/): Compare page and component screenshots across commits with Playwright, and report what moved.
- [cypress-tests](cypress-tests/): Write and fix Cypress end-to-end and component tests: selectors, network stubs and flake.
- [mobile-exploratory-qa](mobile-exploratory-qa/): Explore a mobile app on a simulator or device, find bugs and file them with steps and screenshots.
- [test-case-management](test-case-management/): Read and write test cases and runs in Zephyr, Xray and qTest.
- [mutation-testing](mutation-testing/): Run mutation testing with Stryker or PIT and turn surviving mutants into better tests.

### [Claude skills for research](https://spiral.ai/blog/claude-skills-for-research)

- [qualitative-coding](qualitative-coding/): Code interview transcripts: codebook, coding passes, themes and quotes, as NVivo users do.
- [meta-analysis](meta-analysis/): Run a meta-analysis end to end: effect sizes, random-effects models, heterogeneity and bias checks.
- [archive-research](archive-research/): Find and cite primary sources in humanities archives and JSTOR: search strategy, finding aids and notes.
- [preregistration](preregistration/): Draft an OSF preregistration from a study plan: hypotheses, design, sample size and analysis.

### [Claude skills for Roblox](https://spiral.ai/blog/claude-skills-for-roblox)

- [roblox-player-safety](roblox-player-safety/): Build Roblox experiences that are safe for young players: text filtering, age-based policy checks and parental controls.

### [Claude skills for sales](https://spiral.ai/blog/claude-skills-for-sales)

- [salesforce-rep-ops](salesforce-rep-ops/): Log calls, update opportunities and run pipeline reports in Salesforce as a rep.
- [call-review](call-review/): Turn call recordings and transcripts (Gong or others) into deal notes, risks and next steps.
- [mutual-action-plan](mutual-action-plan/): Keep a mutual action plan shared with the buyer up to date: steps, owners, dates and slips.
- [commission-check](commission-check/): Read a comp plan and check a payout statement line by line.

### [Claude skills for social media](https://spiral.ai/blog/claude-skills-for-social-media)

- [paid-social-campaigns](paid-social-campaigns/): Build Meta and TikTok ad campaigns: structure, audiences, creatives, naming and tracking.
- [pinterest](pinterest/): Plan and write Pinterest pins and boards: titles, descriptions, keywords and image specs.
- [reddit-posting](reddit-posting/): Write Reddit posts and comments that follow each subreddit's rules.

### [Claude skills for students](https://spiral.ai/blog/claude-skills-for-students)

- [humanities-thesis](humanities-thesis/): Plan, draft and revise an English-language humanities thesis: argument, chapter structure, close reading and historiography.
- [archive-research](archive-research/): Find and cite primary sources in humanities archives and JSTOR: search strategy, finding aids and notes.
- [anki-flashcards](anki-flashcards/): Make Anki flashcards for spaced repetition and import them as CSV or .apkg files.
- [language-learning](language-learning/): Practice a language: vocabulary, grammar drills, conversation and corrections at the learner's level.
- [lms-courses](lms-courses/): Work with Canvas, Moodle and Google Classroom: assignments, rubrics, grades and course content.
- [rubric-grading](rubric-grading/): Mark a class set of work against a rubric, with consistent scores, comments and a moderation pass.

### [Claude skills for UI/UX design](https://spiral.ai/blog/claude-skills-for-ui-ux-design)

- [qualitative-coding](qualitative-coding/): Code interview transcripts: codebook, coding passes, themes and quotes, as NVivo users do.
- [card-sort-analysis](card-sort-analysis/): Analyze card sort and tree test exports: similarity matrices, success rates and paths.
- [screen-reader-testing](screen-reader-testing/): Test a site with VoiceOver and NVDA: scripts, what to listen for and how to file issues.
- [session-replay-review](session-replay-review/): Review session replays and report where users struggle: rage clicks, dead ends and drop-offs.

### [Claude skills for Unity](https://spiral.ai/blog/claude-skills-for-unity)

- [game-audio-middleware](game-audio-middleware/): Integrate Wwise or FMOD in Unity, Unreal or Godot: events, banks, parameters and mixing.
- [unity-animator-timeline](unity-animator-timeline/): Build Unity Animator controllers and Timeline sequences: states, blend trees, signals and tracks.
- [unity-dots](unity-dots/): Write Unity DOTS code: Entities, components, systems, Burst and jobs.

### [Claude skills for Unreal Engine](https://spiral.ai/blog/claude-skills-for-unreal-engine)

- [game-audio-middleware](game-audio-middleware/): Integrate Wwise or FMOD in Unity, Unreal or Godot: events, banks, parameters and mixing.
- [unreal-source-control](unreal-source-control/): Set up Perforce or Git LFS for Unreal projects: file locking, typemaps and ignore files.
- [unreal-multiplayer-testing](unreal-multiplayer-testing/): Test Unreal multiplayer with a dedicated server and clients: launch, automation and network emulation.

### [Claude skills for vibe coding](https://spiral.ai/blog/claude-skills-for-vibe-coding)

- [app-security-checklist](app-security-checklist/): Check an AI-built app for common security holes before launch: secrets, auth, database rules and uploads.
- [plain-language-tests](plain-language-tests/): Write simple tests for an app and explain them in plain words to someone who doesn't code.
- [cost-guardrails](cost-guardrails/): List every paid service an app calls and set budgets, caps and alerts before launch.

### [Claude skills for video editing](https://spiral.ai/blog/claude-skills-for-video-editing)

- [adobe-app-scripting](adobe-app-scripting/): Automate After Effects, Premiere Pro, Illustrator and InDesign with ExtendScript and UXP scripts and expressions.
- [fcpxml-editing](fcpxml-editing/): Read and write Final Cut Pro XML (FCPXML) timelines: clips, markers, roles and batch edits.
- [color-grading](color-grading/): Grade video with LUTs and DaVinci Resolve scripting: scopes, conversions and shot matching.

### [Claude skills for web design](https://spiral.ai/blog/claude-skills-for-web-design)

- [tailwind-v4](tailwind-v4/): Configure and use Tailwind CSS v4: CSS-first config, theme tokens, plugins and the v3 to v4 upgrade.
- [visual-regression](visual-regression/): Compare page and component screenshots across commits with Playwright, and report what moved.
- [alt-text](alt-text/): Write alt text for images in batches: purpose, context and length rules.
- [html-email](html-email/): Build HTML emails that render in Outlook, Gmail and Apple Mail: tables, inline CSS and testing.
- [site-migration](site-migration/): Move a site between platforms with design and URLs intact: content export, redirects and checks.

### [Claude skills for web development](https://spiral.ai/blog/claude-skills-for-web-development)

- [astro](astro/): Build Astro sites: content collections, islands, routing, images and deployment.
- [domain-dns](domain-dns/): Point a domain from any registrar to any host: DNS records, propagation and HTTPS.
- [deploy-anywhere](deploy-anywhere/): Deploy a web app to any host: build output, environment variables, domains and rollbacks.
- [transactional-email](transactional-email/): Send transactional email that arrives: provider setup, SPF, DKIM, DMARC, templates and bounces.

### [Claude skills for writing](https://spiral.ai/blog/claude-skills-for-writing)

- [poetry-craft](poetry-craft/): Write and revise poems: meter, form, line breaks and sound.
- [style-guide-edit](style-guide-edit/): Edit copy to a house style (AP or Chicago conventions plus the team's own rules).
- [story-bible](story-bible/): Keep a story bible for a long manuscript: names, timelines, facts and a continuity check.
- [multilingual-prose](multilingual-prose/): Edit Spanish, French and German prose so it reads naturally: idiom, register and rhythm.
