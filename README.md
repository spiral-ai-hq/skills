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

### [Claude skills for .NET](https://spiral.ai/blog/claude-skills-for-dotnet)

- [ci-pipelines](ci-pipelines/): Write and review GitLab CI, Jenkins and Azure Pipelines files: stages, caching, secrets and templates.
- [dotnet-framework-migration](dotnet-framework-migration/): Port a .NET Framework 4.x app to modern .NET step by step: analysis, project files, APIs and testing.
- [wpf](wpf/): Build and modernize WPF apps: MVVM, bindings, styles, threading and high-DPI.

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

### [Claude skills for accounting](https://spiral.ai/blog/claude-skills-for-accounting)

- [audit-substantive-testing](audit-substantive-testing/): Plans and documents substantive audit procedures for one account under ISA or PCAOB standards, from risk to conclusion.
- [xero-month-end-close](xero-month-end-close/): Runs a month-end close checklist against a live Xero organisation through a Xero connector, then reports what is done and what is open.
- [audit-pbc-list](audit-pbc-list/): Builds and tracks the prepared-by-client (PBC) request list for a year-end audit or review.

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

### [Claude skills for bioinformatics](https://spiral.ai/blog/claude-skills-for-bioinformatics)

- [genome-assembly-annotation](genome-assembly-annotation/): Assemble and annotate a eukaryotic or microbial genome from long reads, with QC gates at each stage.
- [snakemake-workflow-author](snakemake-workflow-author/): Write, lint and test Snakemake workflows that follow the Snakemake workflow catalog standards.
- [long-read-methylation](long-read-methylation/): Call and analyze 5mC/5hmC methylation from Nanopore or PacBio data.
- [metagenome-binning](metagenome-binning/): Go from shotgun metagenomic reads to quality-checked MAGs with taxonomy.

### [Claude skills for business](https://spiral.ai/blog/claude-skills-for-business)

- [funding-application](funding-application/): Draft a grant or small-business loan application from a funder's guidelines and the owner's own numbers.
- [team-handbook](team-handbook/): Write an employee handbook for a small team: policies, leave, conduct and onboarding, with the local law points flagged for review.

### [Claude skills for C++](https://spiral.ai/blog/claude-skills-for-cpp)

- [cpp-unit-testing](cpp-unit-testing/): Write and fix C++ unit tests with GoogleTest or Catch2 in the project's existing style.
- [clang-tidy-triage](clang-tidy-triage/): Turn on clang-tidy for a project and fix its findings in safe batches.
- [misra-cpp-compliance](misra-cpp-compliance/): Check C++ code against MISRA C++:2023 or AUTOSAR C++14 rules the team has adopted.
- [abi-compatibility-check](abi-compatibility-check/): Check that a shared library release keeps its ABI with the previous version.

### [Claude skills for code review](https://spiral.ai/blog/claude-skills-for-code-review)

- [migration-review](migration-review/): Review a database migration in a PR for locks, slow backfills and a safe rollback before it ships.
- [dependency-bump-review](dependency-bump-review/): Review a Renovate or Dependabot PR by reading what actually changed between the two versions.
- [terraform-plan-review](terraform-plan-review/): Review a `terraform plan` (or OpenTofu plan) for destroyed, replaced and widened resources before apply.
- [teaching-review-comments](teaching-review-comments/): Write code review comments for a junior author that explain why, not just what to change.

### [Claude skills for consulting](https://spiral.ai/blog/claude-skills-for-consulting)

- [expert-call-program](expert-call-program/): Runs a program of expert calls for a diligence or strategy project: guide, per-call notes and a synthesis across calls.
- [excel-market-model](excel-market-model/): Builds a market sizing model in Excel with live formulas, so the client team can change any assumption.
- [steerco-pack](steerco-pack/): Turns a project workplan and RAID log into a weekly steering committee update.

### [Claude skills for content creation](https://spiral.ai/blog/claude-skills-for-content-creation)

- [newsletter](newsletter/): Plan and write a recurring email newsletter: format, sections, subject lines and a send checklist.
- [podcast-editing](podcast-editing/): Edit podcast audio from the transcript: cut lists, filler removal, loudness to -16 LUFS and chapters, with ffmpeg.

### [Claude skills for customer support](https://spiral.ai/blog/claude-skills-for-customer-support)

- [freshdesk-helpscout-support](freshdesk-helpscout-support/): Work a Freshdesk or Help Scout queue: read tickets, find patterns and leave reply drafts for a person to send.
- [refund-credit-decisions](refund-credit-decisions/): Apply a written refund and goodwill-credit policy to a ticket and show the reasoning before anything is issued.
- [multilingual-reply-check](multilingual-reply-check/): Check a translated support reply against the team's glossary and tone before it goes out.
- [shift-handoff](shift-handoff/): Write the next support shift's handoff brief from the live queue.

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

### [Claude skills for economists](https://spiral.ai/blog/claude-skills-for-economists)

- [structural-estimation](structural-estimation/): Guides a structural model from specification to estimates and counterfactuals: BLP demand, dynamic discrete choice or GMM.
- [dsge-dynare](dsge-dynare/): Sets up, solves and estimates a DSGE model in Dynare, with checks a referee would ask for.
- [nsf-economics-proposal](nsf-economics-proposal/): Drafts an NSF economics grant proposal that follows the current solicitation and page limits.

### [Claude skills for embedded systems](https://spiral.ai/blog/claude-skills-for-embedded-systems)

- [esp-idf-project](esp-idf-project/): Set up, configure and fix ESP-IDF projects the way Espressif's own docs do it (Espressif's skills repo is still empty).
- [stm32cubemx-project](stm32cubemx-project/): Edit an STM32CubeMX `.ioc` project and regenerate code without losing user code.
- [misra-c-review](misra-c-review/): Review embedded C against MISRA C:2012/2023 with a real checker and a deviation record.
- [nrf-connect-sdk](nrf-connect-sdk/): Build and ship firmware on Nordic's nRF Connect SDK (Zephyr-based) with sysbuild, partitions and DFU.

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

### [Claude skills for Flutter](https://spiral.ai/blog/claude-skills-for-flutter)

- [flutter-performance-tracing](flutter-performance-tracing/): Find and fix jank in a Flutter app from a real performance trace, not by reading code.
- [flutter-web-delivery](flutter-web-delivery/): Build and ship a Flutter web app with the right renderer, load time and SEO expectations.
- [flutter-native-capabilities-setup](flutter-native-capabilities-setup/): Set up the native project files that push notifications, background work and permissions need.

### [Claude skills for frontend](https://spiral.ai/blog/claude-skills-for-frontend)

- [motion-react](motion-react/): Build React animations with Motion (formerly Framer Motion): variants, layout animations, exit transitions and reduced motion.
- [tailwind-v4](tailwind-v4/): Configure and use Tailwind CSS v4: CSS-first config, theme tokens, plugins and the v3 to v4 upgrade.
- [storybook](storybook/): Write Storybook stories, controls, play functions and interaction tests for a component library.
- [visual-regression](visual-regression/): Compare page and component screenshots across commits with Playwright, and report what moved.

### [Claude skills for game development](https://spiral.ai/blog/claude-skills-for-game-development)

- [gamemaker-gml](gamemaker-gml/): Write GameMaker Language (GML) code: objects, events, structs, collisions and performance.
- [game-audio-middleware](game-audio-middleware/): Integrate Wwise or FMOD in Unity, Unreal or Godot: events, banks, parameters and mixing.
- [game-localization](game-localization/): Localize a game: string tables, fonts, pluralization, text expansion and testing across languages.

### [Claude skills for Go](https://spiral.ai/blog/claude-skills-for-go)

- [go-official-idioms](go-official-idioms/): A neutral Go skill built only from Go project sources: Effective Go, Go Code Review Comments, the Go blog and release notes.
- [gin-echo-handlers](gin-echo-handlers/): Write and review HTTP handlers for Gin and Echo the way each framework intends.
- [go-pprof-profiling](go-pprof-profiling/): Make Claude measure Go performance with pprof before changing code.
- [k8s-operator-reconcile](k8s-operator-reconcile/): Build Kubernetes operators with controller-runtime that reconcile safely.

### [Claude skills for Godot](https://spiral.ai/blog/claude-skills-for-godot)

- [godot-steam](godot-steam/): Add Steam features to a Godot game with GodotSteam: achievements, stats, cloud saves and uploads with SteamPipe.
- [godot3-maintenance](godot3-maintenance/): Keep a Godot 3.x game running: GDScript 1 patterns, export templates and safe fixes without a 4.x port.

### [Claude skills for healthcare](https://spiral.ai/blog/claude-skills-for-healthcare)

- [inpatient-drg-coding](inpatient-drg-coding/): Assign the MS-DRG for an inpatient stay from the discharge summary and coded diagnoses, and flag missed CC/MCC capture.
- [cdi-physician-query](cdi-physician-query/): Draft compliant clinical documentation improvement (CDI) queries to physicians when a diagnosis is vague, missing or conflicting.
- [hl7v2-interface-mapping](hl7v2-interface-mapping/): Map and test an HL7 v2 interface feed (ADT, ORU, ORM) between a source system and a target, with a spec and test messages.
- [plain-language-discharge](plain-language-discharge/): Rewrite discharge instructions to a set reading level with teach-back questions, without changing medical content.

### [Claude skills for HR](https://spiral.ai/blog/claude-skills-for-hr)

- [workplace-investigation](workplace-investigation/): Takes an employee complaint from intake to a neutral, documented findings report.
- [leave-accommodation-tracker](leave-accommodation-tracker/): Walks HR through a US leave or disability accommodation case step by step and keeps the dates.
- [rif-planner](rif-planner/): Checks a planned reduction in force for notice rules and adverse impact before it is announced.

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

### [Claude skills for math](https://spiral.ai/blog/claude-skills-for-math)

- [olympiad-coach](olympiad-coach/): Coach AMC, AIME and olympiad problems with graded hints and a clean final write-up, without giving the answer away early.
- [isabelle-rocq-proofs](isabelle-rocq-proofs/): Write and repair proofs in Isabelle/HOL and Rocq (Coq) with the same discipline the Lean skills enforce.
- [numerical-analysis-check](numerical-analysis-check/): Check a numerical method for stability, conditioning, convergence order and error bounds before its results are trusted.
- [proof-grading-rubric](proof-grading-rubric/): Grade a student's written proof against a rubric and point to the first gap, for instructors and TAs.

### [Claude skills for music](https://spiral.ai/blog/claude-skills-for-music)

- [film-scoring-spotting](film-scoring-spotting/): Spot a picture cut and plan the music cues for a film, ad or game cinematic.
- [sync-licensing-cue-sheet](sync-licensing-cue-sheet/): Prepare the paperwork for a sync pitch or placement: cue sheets, splits and metadata.
- [logic-pro-session](logic-pro-session/): Guide work inside Logic Pro: session setup, track stacks, routing and mix prep.
- [ear-training-drills](ear-training-drills/): Run graded ear-training drills for intervals, chords and progressions with generated audio.

### [Claude skills for network engineering](https://spiral.ai/blog/claude-skills-for-network-engineering)

- [eos-junos-config-review](eos-junos-config-review/): Write and review everyday Arista EOS and Juniper Junos configuration with each OS's own change model.
- [pcap-triage](pcap-triage/): Turn a packet capture into a network engineer's diagnosis.
- [bgp-policy-review](bgp-policy-review/): Review BGP route policy changes (route-maps, prefix-lists, communities, AS-path filters) before they go live.
- [wifi-design-review](wifi-design-review/): Plan and review enterprise Wi-Fi designs from floor plans, requirements and controller exports.

### [Claude skills for nonprofits](https://spiral.ai/blog/claude-skills-for-nonprofits)

- [grant-budget-builder](grant-budget-builder/): Build a grant budget spreadsheet and a budget narrative that agree line for line.
- [uk-charity-compliance](uk-charity-compliance/): Prepare UK charity filings: Gift Aid claims and the Charity Commission annual return.
- [story-consent-tracker](story-consent-tracker/): Track consent and releases for beneficiary stories, photos and quotes before they are published.
- [volunteer-value-report](volunteer-value-report/): Turn volunteer hours into reportable in-kind value and program outcomes.

### [Claude skills for operations](https://spiral.ai/blog/claude-skills-for-operations)

- [exec-travel-planner](exec-travel-planner/): Builds a complete executive trip from the travel policy, the principal's preferences and the bookings, ending in a one-page day-of sheet.
- [inventory-reorder-planner](inventory-reorder-planner/): Sets reorder points and safety stock for a small business from its sales history and supplier lead times.
- [vendor-onboarding-tracker](vendor-onboarding-tracker/): Tracks the paperwork each new or existing supplier owes and warns before anything expires.

### [Claude skills for paid ads](https://spiral.ai/blog/claude-skills-for-paid-ads)

- [ads-mcp-playbook](ads-mcp-playbook/): Teach Claude to use Google's and Meta's official ads MCP servers safely, read-only first, with a gated path to changes.
- [incrementality-test](incrementality-test/): Design and read a geo holdout or conversion lift test that shows whether a channel drives sales it would not have got anyway.
- [cross-channel-budget-pacing](cross-channel-budget-pacing/): Pace one monthly budget across Google, Meta, LinkedIn and other platforms and flag over- and under-spend early.
- [programmatic-dv360-audit](programmatic-dv360-audit/): Audit a Display & Video 360 or Trade Desk programmatic account from exports.

### [Claude skills for PHP](https://spiral.ai/blog/claude-skills-for-php)

- [composer-major-upgrade](composer-major-upgrade/): Upgrade one Composer dependency across a major version without breaking the app.
- [php-characterization-tests](php-characterization-tests/): Pin the current behavior of legacy PHP code with tests before anyone refactors it.
- [woocommerce-extension-development](woocommerce-extension-development/): Build and review WooCommerce extensions that follow WooCommerce's own APIs.
- [codeigniter-cakephp-yii-conventions](codeigniter-cakephp-yii-conventions/): Write code in CodeIgniter 4, CakePHP 5 or Yii 3 projects that follows the framework's own conventions.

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

### [Claude skills for Python](https://spiral.ai/blog/claude-skills-for-python)

- [django-project-conventions](django-project-conventions/): Write and change Django code the way a long-lived Django project expects: settings, apps, models, migrations and views.
- [python-profiling](python-profiling/): Make Claude measure before it optimizes Python code, and prove the speed-up.
- [python-version-upgrade](python-version-upgrade/): Move a codebase to a newer Python version one step at a time.
- [celery-task-design](celery-task-design/): Write Celery (or RQ, Dramatiq) tasks that survive retries, duplicates and worker restarts.

### [Claude skills for QA testing](https://spiral.ai/blog/claude-skills-for-qa-testing)

- [visual-regression](visual-regression/): Compare page and component screenshots across commits with Playwright, and report what moved.
- [cypress-tests](cypress-tests/): Write and fix Cypress end-to-end and component tests: selectors, network stubs and flake.
- [mobile-exploratory-qa](mobile-exploratory-qa/): Explore a mobile app on a simulator or device, find bugs and file them with steps and screenshots.
- [test-case-management](test-case-management/): Read and write test cases and runs in Zephyr, Xray and qTest.
- [mutation-testing](mutation-testing/): Run mutation testing with Stryker or PIT and turn surviving mutants into better tests.

### [Claude skills for real estate](https://spiral.ai/blog/claude-skills-for-real-estate)

- [contract-to-close-tracker](contract-to-close-tracker/): Reads a signed residential purchase agreement and tracks every contingency and deadline from acceptance to closing.
- [1031-exchange-timeline](1031-exchange-timeline/): Plans and tracks a US like-kind exchange so an investor never misses the 45-day or 180-day deadline.
- [hoa-condo-document-review](hoa-condo-document-review/): Reads a condo or HOA resale packet and pulls out what a buyer or investor needs to know before the review period ends.

### [Claude skills for research](https://spiral.ai/blog/claude-skills-for-research)

- [qualitative-coding](qualitative-coding/): Code interview transcripts: codebook, coding passes, themes and quotes, as NVivo users do.
- [meta-analysis](meta-analysis/): Run a meta-analysis end to end: effect sizes, random-effects models, heterogeneity and bias checks.
- [archive-research](archive-research/): Find and cite primary sources in humanities archives and JSTOR: search strategy, finding aids and notes.
- [preregistration](preregistration/): Draft an OSF preregistration from a study plan: hypotheses, design, sample size and analysis.

### [Claude skills for Roblox](https://spiral.ai/blog/claude-skills-for-roblox)

- [roblox-player-safety](roblox-player-safety/): Build Roblox experiences that are safe for young players: text filtering, age-based policy checks and parental controls.

### [Claude skills for robotics](https://spiral.ai/blog/claude-skills-for-robotics)

- [moveit2-planning](moveit2-planning/): Set up and debug open-source MoveIt 2 for a robot arm: config package, planning pipelines and execution.
- [px4-ardupilot-sitl](px4-ardupilot-sitl/): Develop and test drone autopilot changes in SITL for PX4 or ArduPilot before any flight.
- [isaac-lab-training](isaac-lab-training/): Set up, run and debug Isaac Lab reinforcement-learning tasks against the installed Isaac Sim version.
- [urdf-check](urdf-check/): Validate a URDF or xacro robot description before simulation or hardware use.

### [Claude skills for Rust](https://spiral.ai/blog/claude-skills-for-rust)

- [rust-project-conventions](rust-project-conventions/): A neutral Rust skill built only from Rust project sources: the Rust API Guidelines, the Reference, the Edition Guide and Clippy docs.
- [embedded-rust-no-std](embedded-rust-no-std/): Write and review `no_std` firmware with embassy or RTIC and flash it with probe-rs.
- [bevy-ecs-games](bevy-ecs-games/): Build and review Bevy games with correct ECS patterns for the Bevy version in use.
- [tauri-desktop-apps](tauri-desktop-apps/): Build Tauri v2 desktop apps with a safe Rust backend and a minimal permission set.

### [Claude skills for sales](https://spiral.ai/blog/claude-skills-for-sales)

- [salesforce-rep-ops](salesforce-rep-ops/): Log calls, update opportunities and run pipeline reports in Salesforce as a rep.
- [call-review](call-review/): Turn call recordings and transcripts (Gong or others) into deal notes, risks and next steps.
- [mutual-action-plan](mutual-action-plan/): Keep a mutual action plan shared with the buyer up to date: steps, owners, dates and slips.
- [commission-check](commission-check/): Read a comp plan and check a payout statement line by line.

### [Claude skills for Salesforce](https://spiral.ai/blog/claude-skills-for-salesforce)

- [data-cloud-segments](data-cloud-segments/): Guide a marketer or admin through designing Data Cloud segments and calculated insights that answer a business question.
- [cpq-pricing-review](cpq-pricing-review/): Review and change Salesforce CPQ or Revenue Cloud price rules, product bundles and quote templates safely.
- [sharing-model-review](sharing-model-review/): Build one picture of who can see and edit what: OWDs, roles, sharing rules, permission sets and manual shares.
- [marketing-cloud-engagement](marketing-cloud-engagement/): Help build and review Marketing Cloud Engagement journeys, AMPscript and SQL query activities.

### [Claude skills for SEO](https://spiral.ai/blog/claude-skills-for-seo)

- [ahrefs-seo-research](ahrefs-seo-research/): Run keyword, backlink and competitor research from Ahrefs data through its API or MCP server, with every number traced to a report.
- [seo-log-analysis](seo-log-analysis/): Read server access logs to show what Googlebot and AI crawlers actually crawl, and where crawl is wasted.
- [hreflang-map](hreflang-map/): Build and validate a complete hreflang map for a multi-language or multi-country site.
- [seo-traffic-forecast](seo-traffic-forecast/): Turn keyword and ranking data into a traffic forecast with honest ranges for an SEO plan.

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

### [Claude skills for translation](https://spiral.ai/blog/claude-skills-for-translation)

- [tmx-alignment](tmx-alignment/): Align old source and target documents into a clean, deduplicated TMX translation memory.
- [transcreation-brief](transcreation-brief/): Write a per-market transcreation brief for a campaign before anyone translates the copy.
- [certified-translation-prep](certified-translation-prep/): Prepare a document for a sworn or certified human translator, without certifying anything itself.
- [language-exam-prep](language-exam-prep/): Coach a learner for a specific language exam (DELE, JLPT, DELF, TOEFL, HSK) by the exam's own tasks and rubric.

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
