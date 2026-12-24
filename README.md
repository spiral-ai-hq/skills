# Spiral Skills

A free, open library of **251 Agent Skills** for Claude: ready-made instructions that teach Claude a specific job, from reviewing a Terraform plan to coding an inpatient chart or preparing a Gift Aid claim.

Every skill is one folder with a `SKILL.md` in the open [Agent Skills](https://agentskills.io) format, so it works in Claude Code, the Claude apps and any agent that reads skills. Each one is written to do one job well, with the steps, checks and pitfalls a practitioner would use.

## Install

Every skill is self-contained. With the [skills CLI](https://www.npmjs.com/package/skills):

```bash
# see every skill in this repo
npx skills add Spiral-AI-HQ/skills --list

# install one skill
npx skills add Spiral-AI-HQ/skills -s <skill-name>

# install it for Claude Code only
npx skills add Spiral-AI-HQ/skills -s <skill-name> -a claude-code
```

## Use without the skills CLI

Copy a skill's folder from `skills/<skill-name>/` in this repository by hand:

- **All your projects:** `~/.claude/skills/<skill-name>/`
- **One project:** `.claude/skills/<skill-name>/` in the project's root

Claude loads a skill when your request matches its description. You can also ask for it by name: *"Use the terraform-plan-review skill on this plan."*

## How a skill is built

```text
skill-name/
└── SKILL.md   # name and description front matter, then the instructions
```

Skills that touch legal, medical, tax, immigration or financial work help you prepare and check. They don't replace a qualified professional, and each one says so.

## Skills

- [Software development](#software-development) (65)
- [DevOps, cloud and security](#devops-cloud-and-security) (13)
- [Data, analytics and science](#data-analytics-and-science) (32)
- [Hardware, robotics and embedded](#hardware-robotics-and-embedded) (8)
- [Games and 3D](#games-and-3d) (18)
- [Design and media](#design-and-media) (22)
- [Marketing, SEO and sales](#marketing-seo-and-sales) (24)
- [Writing and documents](#writing-and-documents) (20)
- [Business, finance and operations](#business-finance-and-operations) (29)
- [People, legal and support](#people-legal-and-support) (20)

### Software development

| Skill | What it does | Install |
| --- | --- | --- |
| [abi-compatibility-check](skills/abi-compatibility-check/) | Check that a shared library release keeps its ABI with the previous version. | `npx skills add Spiral-AI-HQ/skills -s abi-compatibility-check` |
| [app-security-checklist](skills/app-security-checklist/) | Check an AI-built app for common security holes before launch: secrets, auth, database rules and uploads. | `npx skills add Spiral-AI-HQ/skills -s app-security-checklist` |
| [app-store-screenshots](skills/app-store-screenshots/) | Make App Store and Google Play screenshots at every required size, with captions, from simulator captures. | `npx skills add Spiral-AI-HQ/skills -s app-store-screenshots` |
| [astro](skills/astro/) | Build Astro sites: content collections, islands, routing, images and deployment. | `npx skills add Spiral-AI-HQ/skills -s astro` |
| [background-jobs](skills/background-jobs/) | Design background jobs on any queue: retries with backoff, idempotency keys, dead-letter queues and scheduling. | `npx skills add Spiral-AI-HQ/skills -s background-jobs` |
| [bevy-ecs-games](skills/bevy-ecs-games/) | Build and review Bevy games with correct ECS patterns for the Bevy version in use. | `npx skills add Spiral-AI-HQ/skills -s bevy-ecs-games` |
| [c4-architecture](skills/c4-architecture/) | Draw and maintain C4 model diagrams (context, container, component) as code with Structurizr DSL or Mermaid. | `npx skills add Spiral-AI-HQ/skills -s c4-architecture` |
| [celery-task-design](skills/celery-task-design/) | Write Celery (or RQ, Dramatiq) tasks that survive retries, duplicates and worker restarts. | `npx skills add Spiral-AI-HQ/skills -s celery-task-design` |
| [ci-pipelines](skills/ci-pipelines/) | Write and review GitLab CI, Jenkins and Azure Pipelines files: stages, caching, secrets and templates. | `npx skills add Spiral-AI-HQ/skills -s ci-pipelines` |
| [clang-tidy-triage](skills/clang-tidy-triage/) | Turn on clang-tidy for a project and fix its findings in safe batches. | `npx skills add Spiral-AI-HQ/skills -s clang-tidy-triage` |
| [cloud-cost-compare](skills/cloud-cost-compare/) | Compare what one architecture would cost on AWS, Azure and Google Cloud, using each vendor's own pricing calculator or price API. | `npx skills add Spiral-AI-HQ/skills -s cloud-cost-compare` |
| [codeigniter-cakephp-yii-conventions](skills/codeigniter-cakephp-yii-conventions/) | Write code in CodeIgniter 4, CakePHP 5 or Yii 3 projects that follows the framework's own conventions. | `npx skills add Spiral-AI-HQ/skills -s codeigniter-cakephp-yii-conventions` |
| [composer-major-upgrade](skills/composer-major-upgrade/) | Upgrade one Composer dependency across a major version without breaking the app. | `npx skills add Spiral-AI-HQ/skills -s composer-major-upgrade` |
| [cost-guardrails](skills/cost-guardrails/) | List every paid service an app calls and set budgets, caps and alerts before launch. | `npx skills add Spiral-AI-HQ/skills -s cost-guardrails` |
| [cpp-unit-testing](skills/cpp-unit-testing/) | Write and fix C++ unit tests with GoogleTest or Catch2 in the project's existing style. | `npx skills add Spiral-AI-HQ/skills -s cpp-unit-testing` |
| [cypress-tests](skills/cypress-tests/) | Write and fix Cypress end-to-end and component tests: selectors, network stubs and flake. | `npx skills add Spiral-AI-HQ/skills -s cypress-tests` |
| [dependency-bump-review](skills/dependency-bump-review/) | Review a Renovate or Dependabot PR by reading what actually changed between the two versions. | `npx skills add Spiral-AI-HQ/skills -s dependency-bump-review` |
| [deploy-anywhere](skills/deploy-anywhere/) | Deploy a web app to any host: build output, environment variables, domains and rollbacks. | `npx skills add Spiral-AI-HQ/skills -s deploy-anywhere` |
| [django-project-conventions](skills/django-project-conventions/) | Write and change Django code the way a long-lived Django project expects: settings, apps, models, migrations and views. | `npx skills add Spiral-AI-HQ/skills -s django-project-conventions` |
| [dockerfile](skills/dockerfile/) | Write and review Dockerfiles and Compose files: multi-stage builds, small images, non-root users and caching. | `npx skills add Spiral-AI-HQ/skills -s dockerfile` |
| [domain-dns](skills/domain-dns/) | Point a domain from any registrar to any host: DNS records, propagation and HTTPS. | `npx skills add Spiral-AI-HQ/skills -s domain-dns` |
| [dotnet-framework-migration](skills/dotnet-framework-migration/) | Port a .NET Framework 4.x app to modern .NET step by step: analysis, project files, APIs and testing. | `npx skills add Spiral-AI-HQ/skills -s dotnet-framework-migration` |
| [embedded-rust-no-std](skills/embedded-rust-no-std/) | Write and review `no_std` firmware with embassy or RTIC and flash it with probe-rs. | `npx skills add Spiral-AI-HQ/skills -s embedded-rust-no-std` |
| [event-storming](skills/event-storming/) | Run an event storming session in text and turn its events, commands and aggregates into bounded contexts. | `npx skills add Spiral-AI-HQ/skills -s event-storming` |
| [express-api](skills/express-api/) | Build and review Node.js HTTP APIs with Express or Hono: routing, validation, errors, middleware and tests. | `npx skills add Spiral-AI-HQ/skills -s express-api` |
| [flutter-native-capabilities-setup](skills/flutter-native-capabilities-setup/) | Set up the native project files that push notifications, background work and permissions need. | `npx skills add Spiral-AI-HQ/skills -s flutter-native-capabilities-setup` |
| [flutter-performance-tracing](skills/flutter-performance-tracing/) | Find and fix jank in a Flutter app from a real performance trace, not by reading code. | `npx skills add Spiral-AI-HQ/skills -s flutter-performance-tracing` |
| [flutter-web-delivery](skills/flutter-web-delivery/) | Build and ship a Flutter web app with the right renderer, load time and SEO expectations. | `npx skills add Spiral-AI-HQ/skills -s flutter-web-delivery` |
| [gin-echo-handlers](skills/gin-echo-handlers/) | Write and review HTTP handlers for Gin and Echo the way each framework intends. | `npx skills add Spiral-AI-HQ/skills -s gin-echo-handlers` |
| [go-official-idioms](skills/go-official-idioms/) | A neutral Go skill built only from Go project sources: Effective Go, Go Code Review Comments, the Go blog and release notes. | `npx skills add Spiral-AI-HQ/skills -s go-official-idioms` |
| [go-pprof-profiling](skills/go-pprof-profiling/) | Make Claude measure Go performance with pprof before changing code. | `npx skills add Spiral-AI-HQ/skills -s go-pprof-profiling` |
| [gradle-builds](skills/gradle-builds/) | Write and fix Gradle builds: Kotlin DSL, version catalogs, convention plugins, caching and dependency conflicts. | `npx skills add Spiral-AI-HQ/skills -s gradle-builds` |
| [in-app-purchases](skills/in-app-purchases/) | Add in-app purchases and subscriptions with StoreKit 2, Google Play Billing or RevenueCat, with server-side receipt checks. | `npx skills add Spiral-AI-HQ/skills -s in-app-purchases` |
| [jvm-profiling](skills/jvm-profiling/) | Profile a running JVM service with JFR, async-profiler and heap dumps, and read the results. | `npx skills add Spiral-AI-HQ/skills -s jvm-profiling` |
| [k8s-operator-reconcile](skills/k8s-operator-reconcile/) | Build Kubernetes operators with controller-runtime that reconcile safely. | `npx skills add Spiral-AI-HQ/skills -s k8s-operator-reconcile` |
| [kmp-ui-testing](skills/kmp-ui-testing/) | Test shared Compose Multiplatform UI on Android and iOS with the common compose UI test APIs. | `npx skills add Spiral-AI-HQ/skills -s kmp-ui-testing` |
| [kubernetes-helm](skills/kubernetes-helm/) | Write and review Kubernetes manifests and Helm charts: probes, resources, security context and upgrades. | `npx skills add Spiral-AI-HQ/skills -s kubernetes-helm` |
| [migration-review](skills/migration-review/) | Review a database migration in a PR for locks, slow backfills and a safe rollback before it ships. | `npx skills add Spiral-AI-HQ/skills -s migration-review` |
| [misra-cpp-compliance](skills/misra-cpp-compliance/) | Check C++ code against MISRA C++:2023 or AUTOSAR C++14 rules the team has adopted. | `npx skills add Spiral-AI-HQ/skills -s misra-cpp-compliance` |
| [mobile-exploratory-qa](skills/mobile-exploratory-qa/) | Explore a mobile app on a simulator or device, find bugs and file them with steps and screenshots. | `npx skills add Spiral-AI-HQ/skills -s mobile-exploratory-qa` |
| [mutation-testing](skills/mutation-testing/) | Run mutation testing with Stryker or PIT and turn surviving mutants into better tests. | `npx skills add Spiral-AI-HQ/skills -s mutation-testing` |
| [mysql](skills/mysql/) | Design MySQL schemas, write and tune queries with EXPLAIN, and plan safe online migrations. | `npx skills add Spiral-AI-HQ/skills -s mysql` |
| [php-characterization-tests](skills/php-characterization-tests/) | Pin the current behavior of legacy PHP code with tests before anyone refactors it. | `npx skills add Spiral-AI-HQ/skills -s php-characterization-tests` |
| [plain-language-tests](skills/plain-language-tests/) | Write simple tests for an app and explain them in plain words to someone who doesn't code. | `npx skills add Spiral-AI-HQ/skills -s plain-language-tests` |
| [play-console-release](skills/play-console-release/) | Ship Android builds to Google Play: signing, tracks, staged rollouts and release notes with Gradle Play Publisher or fastlane supply. | `npx skills add Spiral-AI-HQ/skills -s play-console-release` |
| [pr-review](skills/pr-review/) | Review a change against neutral rules: correctness, tests, security, readability, ranked by severity. | `npx skills add Spiral-AI-HQ/skills -s pr-review` |
| [push-notifications](skills/push-notifications/) | Set up push notifications on iOS and Android together: APNs keys, FCM, permission prompts, payloads and testing. | `npx skills add Spiral-AI-HQ/skills -s push-notifications` |
| [python-profiling](skills/python-profiling/) | Make Claude measure before it optimizes Python code, and prove the speed-up. | `npx skills add Spiral-AI-HQ/skills -s python-profiling` |
| [python-version-upgrade](skills/python-version-upgrade/) | Move a codebase to a newer Python version one step at a time. | `npx skills add Spiral-AI-HQ/skills -s python-version-upgrade` |
| [revit-scripting](skills/revit-scripting/) | Automate Autodesk Revit with pyRevit and the Revit API: schedules, parameters, sheets and batch exports. | `npx skills add Spiral-AI-HQ/skills -s revit-scripting` |
| [rust-project-conventions](skills/rust-project-conventions/) | A neutral Rust skill built only from Rust project sources: the Rust API Guidelines, the Reference, the Edition Guide and Clippy docs. | `npx skills add Spiral-AI-HQ/skills -s rust-project-conventions` |
| [spring-boot](skills/spring-boot/) | Build and review Spring Boot services: configuration, data access, security, testing and observability. | `npx skills add Spiral-AI-HQ/skills -s spring-boot` |
| [sqlite](skills/sqlite/) | Use SQLite well: schema, indexes, WAL mode, migrations and concurrency limits. | `npx skills add Spiral-AI-HQ/skills -s sqlite` |
| [storybook](skills/storybook/) | Write Storybook stories, controls, play functions and interaction tests for a component library. | `npx skills add Spiral-AI-HQ/skills -s storybook` |
| [tailwind-v4](skills/tailwind-v4/) | Configure and use Tailwind CSS v4: CSS-first config, theme tokens, plugins and the v3 to v4 upgrade. | `npx skills add Spiral-AI-HQ/skills -s tailwind-v4` |
| [tauri-desktop-apps](skills/tauri-desktop-apps/) | Build Tauri v2 desktop apps with a safe Rust backend and a minimal permission set. | `npx skills add Spiral-AI-HQ/skills -s tauri-desktop-apps` |
| [teaching-review-comments](skills/teaching-review-comments/) | Write code review comments for a junior author that explain why, not just what to change. | `npx skills add Spiral-AI-HQ/skills -s teaching-review-comments` |
| [terraform-plan-review](skills/terraform-plan-review/) | Review a `terraform plan` (or OpenTofu plan) for destroyed, replaced and widened resources before apply. | `npx skills add Spiral-AI-HQ/skills -s terraform-plan-review` |
| [test-case-management](skills/test-case-management/) | Read and write test cases and runs in Zephyr, Xray and qTest. | `npx skills add Spiral-AI-HQ/skills -s test-case-management` |
| [transactional-email](skills/transactional-email/) | Send transactional email that arrives: provider setup, SPF, DKIM, DMARC, templates and bounces. | `npx skills add Spiral-AI-HQ/skills -s transactional-email` |
| [visionos-watchos](skills/visionos-watchos/) | Build visionOS and watchOS apps with SwiftUI: windows, volumes, immersive spaces, complications and workouts. | `npx skills add Spiral-AI-HQ/skills -s visionos-watchos` |
| [visual-regression](skills/visual-regression/) | Compare page and component screenshots across commits with Playwright, and report what moved. | `npx skills add Spiral-AI-HQ/skills -s visual-regression` |
| [wear-os-and-tv](skills/wear-os-and-tv/) | Build Wear OS and Android TV apps with Compose for Wear OS and Compose for TV: layouts, input, tiles and focus. | `npx skills add Spiral-AI-HQ/skills -s wear-os-and-tv` |
| [woocommerce-extension-development](skills/woocommerce-extension-development/) | Build and review WooCommerce extensions that follow WooCommerce's own APIs. | `npx skills add Spiral-AI-HQ/skills -s woocommerce-extension-development` |
| [wpf](skills/wpf/) | Build and modernize WPF apps: MVVM, bindings, styles, threading and high-DPI. | `npx skills add Spiral-AI-HQ/skills -s wpf` |

### DevOps, cloud and security

| Skill | What it does | Install |
| --- | --- | --- |
| [ansible](skills/ansible/) | Write and review Ansible playbooks and roles: idempotency, variables, vault, check mode and testing with Molecule. | `npx skills add Spiral-AI-HQ/skills -s ansible` |
| [argo-cd](skills/argo-cd/) | Deploy with Argo CD: Applications, ApplicationSets, sync waves, health checks and rollbacks. | `npx skills add Spiral-AI-HQ/skills -s argo-cd` |
| [bgp-policy-review](skills/bgp-policy-review/) | Review BGP route policy changes (route-maps, prefix-lists, communities, AS-path filters) before they go live. | `npx skills add Spiral-AI-HQ/skills -s bgp-policy-review` |
| [cloud-posture-scan](skills/cloud-posture-scan/) | Run Prowler or ScoutSuite against an AWS, Azure or Google Cloud account and turn the findings into a fix list. | `npx skills add Spiral-AI-HQ/skills -s cloud-posture-scan` |
| [eos-junos-config-review](skills/eos-junos-config-review/) | Write and review everyday Arista EOS and Juniper Junos configuration with each OS's own change model. | `npx skills add Spiral-AI-HQ/skills -s eos-junos-config-review` |
| [ghidra-headless](skills/ghidra-headless/) | Analyze binaries with Ghidra's headless analyzer and scripts: imports, strings, function lists and decompiled output. | `npx skills add Spiral-AI-HQ/skills -s ghidra-headless` |
| [incident-runbook](skills/incident-runbook/) | Walk an on-call engineer through an incident: triage, roles, comms updates, mitigation and the postmortem. | `npx skills add Spiral-AI-HQ/skills -s incident-runbook` |
| [pcap-triage](skills/pcap-triage/) | Turn a packet capture into a network engineer's diagnosis. | `npx skills add Spiral-AI-HQ/skills -s pcap-triage` |
| [power-automate-flows](skills/power-automate-flows/) | Design, build and debug Microsoft Power Automate cloud flows: triggers, expressions, error handling and solutions. | `npx skills add Spiral-AI-HQ/skills -s power-automate-flows` |
| [scheduled-workflows](skills/scheduled-workflows/) | Build scheduled and event-driven automations on GitHub Actions: cron jobs, secrets, retries and failure alerts. | `npx skills add Spiral-AI-HQ/skills -s scheduled-workflows` |
| [scraping-compliance](skills/scraping-compliance/) | Check robots.txt, terms of use, rate limits and personal data rules before Claude scrapes a site. | `npx skills add Spiral-AI-HQ/skills -s scraping-compliance` |
| [threat-modeling](skills/threat-modeling/) | Build a threat model with STRIDE and attack trees from a system description or diagram, ending in ranked mitigations. | `npx skills add Spiral-AI-HQ/skills -s threat-modeling` |
| [wifi-design-review](skills/wifi-design-review/) | Plan and review enterprise Wi-Fi designs from floor plans, requirements and controller exports. | `npx skills add Spiral-AI-HQ/skills -s wifi-design-review` |

### Data, analytics and science

| Skill | What it does | Install |
| --- | --- | --- |
| [ab-test-readout](skills/ab-test-readout/) | Write an A/B test readout: sample ratio check, effect sizes with intervals, guardrails and a ship call. | `npx skills add Spiral-AI-HQ/skills -s ab-test-readout` |
| [archive-research](skills/archive-research/) | Find and cite primary sources in humanities archives and JSTOR: search strategy, finding aids and notes. | `npx skills add Spiral-AI-HQ/skills -s archive-research` |
| [bi-dashboard-review](skills/bi-dashboard-review/) | Build and review Tableau workbooks and Looker LookML: calculated fields, joins, filters and dashboard layout. | `npx skills add Spiral-AI-HQ/skills -s bi-dashboard-review` |
| [causal-inference](skills/causal-inference/) | Plan and run causal studies with DoWhy and EconML, difference-in-differences and synthetic control. | `npx skills add Spiral-AI-HQ/skills -s causal-inference` |
| [chart-house-style](skills/chart-house-style/) | Apply a company's chart template to Excel and PowerPoint charts: colors, fonts, labels and sizes. | `npx skills add Spiral-AI-HQ/skills -s chart-house-style` |
| [data-quality-checks](skills/data-quality-checks/) | Write data contracts and quality checks with Great Expectations or Soda, and wire them into a pipeline. | `npx skills add Spiral-AI-HQ/skills -s data-quality-checks` |
| [dsge-dynare](skills/dsge-dynare/) | Sets up, solves and estimates a DSGE model in Dynare, with checks a referee would ask for. | `npx skills add Spiral-AI-HQ/skills -s dsge-dynare` |
| [excel-power-query](skills/excel-power-query/) | Write Power Query (M) inside Excel workbooks: imports, merges, unpivots, parameters and refresh. | `npx skills add Spiral-AI-HQ/skills -s excel-power-query` |
| [feature-store](skills/feature-store/) | Define and serve features with Feast: entities, feature views, point-in-time joins and materialization. | `npx skills add Spiral-AI-HQ/skills -s feature-store` |
| [funnel-retention-analysis](skills/funnel-retention-analysis/) | Analyze funnels and retention cohorts from Amplitude, Mixpanel or raw event exports. | `npx skills add Spiral-AI-HQ/skills -s funnel-retention-analysis` |
| [fuzzy-matching](skills/fuzzy-matching/) | Match near-duplicate names and records (Acme Inc vs ACME, Inc.) with normalization and similarity scores. | `npx skills add Spiral-AI-HQ/skills -s fuzzy-matching` |
| [genome-assembly-annotation](skills/genome-assembly-annotation/) | Assemble and annotate a eukaryotic or microbial genome from long reads, with QC gates at each stage. | `npx skills add Spiral-AI-HQ/skills -s genome-assembly-annotation` |
| [ingestion-connectors](skills/ingestion-connectors/) | Set up and debug Airbyte and Fivetran connectors: sync modes, schemas, cursors and failure triage. | `npx skills add Spiral-AI-HQ/skills -s ingestion-connectors` |
| [isabelle-rocq-proofs](skills/isabelle-rocq-proofs/) | Write and repair proofs in Isabelle/HOL and Rocq (Coq) with the same discipline the Lean skills enforce. | `npx skills add Spiral-AI-HQ/skills -s isabelle-rocq-proofs` |
| [lakehouse-table-maintenance](skills/lakehouse-table-maintenance/) | Maintain Apache Iceberg and Delta Lake tables: compaction, snapshot expiry, vacuum, partition and schema changes. | `npx skills add Spiral-AI-HQ/skills -s lakehouse-table-maintenance` |
| [long-read-methylation](skills/long-read-methylation/) | Call and analyze 5mC/5hmC methylation from Nanopore or PacBio data. | `npx skills add Spiral-AI-HQ/skills -s long-read-methylation` |
| [meta-analysis](skills/meta-analysis/) | Run a meta-analysis end to end: effect sizes, random-effects models, heterogeneity and bias checks. | `npx skills add Spiral-AI-HQ/skills -s meta-analysis` |
| [metagenome-binning](skills/metagenome-binning/) | Go from shotgun metagenomic reads to quality-checked MAGs with taxonomy. | `npx skills add Spiral-AI-HQ/skills -s metagenome-binning` |
| [metric-glossary](skills/metric-glossary/) | Keep a shared data dictionary and metric glossary: definitions, owners, SQL and change history. | `npx skills add Spiral-AI-HQ/skills -s metric-glossary` |
| [model-cards](skills/model-cards/) | Write a model card from a run's logged metrics, data and evaluation slices. | `npx skills add Spiral-AI-HQ/skills -s model-cards` |
| [nsf-economics-proposal](skills/nsf-economics-proposal/) | Drafts an NSF economics grant proposal that follows the current solicitation and page limits. | `npx skills add Spiral-AI-HQ/skills -s nsf-economics-proposal` |
| [numerical-analysis-check](skills/numerical-analysis-check/) | Check a numerical method for stability, conditioning, convergence order and error bounds before its results are trusted. | `npx skills add Spiral-AI-HQ/skills -s numerical-analysis-check` |
| [olympiad-coach](skills/olympiad-coach/) | Coach AMC, AIME and olympiad problems with graded hints and a clean final write-up, without giving the answer away early. | `npx skills add Spiral-AI-HQ/skills -s olympiad-coach` |
| [prefect-flows](skills/prefect-flows/) | Write and deploy Prefect flows: tasks, retries, caching, deployments and schedules. | `npx skills add Spiral-AI-HQ/skills -s prefect-flows` |
| [preregistration](skills/preregistration/) | Draft an OSF preregistration from a study plan: hypotheses, design, sample size and analysis. | `npx skills add Spiral-AI-HQ/skills -s preregistration` |
| [proof-grading-rubric](skills/proof-grading-rubric/) | Grade a student's written proof against a rubric and point to the first gap, for instructors and TAs. | `npx skills add Spiral-AI-HQ/skills -s proof-grading-rubric` |
| [qualitative-coding](skills/qualitative-coding/) | Code interview transcripts: codebook, coding passes, themes and quotes, as NVivo users do. | `npx skills add Spiral-AI-HQ/skills -s qualitative-coding` |
| [r-tidymodels](skills/r-tidymodels/) | Model in R with tidymodels: recipes, workflows, resampling, tuning and yardstick metrics. | `npx skills add Spiral-AI-HQ/skills -s r-tidymodels` |
| [snakemake-workflow-author](skills/snakemake-workflow-author/) | Write, lint and test Snakemake workflows that follow the Snakemake workflow catalog standards. | `npx skills add Spiral-AI-HQ/skills -s snakemake-workflow-author` |
| [sqlmesh-models](skills/sqlmesh-models/) | Build SQLMesh projects: model kinds, plans, virtual environments, audits and tests. | `npx skills add Spiral-AI-HQ/skills -s sqlmesh-models` |
| [structural-estimation](skills/structural-estimation/) | Guides a structural model from specification to estimates and counterfactuals: BLP demand, dynamic discrete choice or GMM. | `npx skills add Spiral-AI-HQ/skills -s structural-estimation` |
| [vba-macros](skills/vba-macros/) | Write and review Excel VBA macros: error handling, speed, safety and moving them to Office Scripts. | `npx skills add Spiral-AI-HQ/skills -s vba-macros` |

### Hardware, robotics and embedded

| Skill | What it does | Install |
| --- | --- | --- |
| [esp-idf-project](skills/esp-idf-project/) | Set up, configure and fix ESP-IDF projects the way Espressif's own docs do it (Espressif's skills repo is still empty). | `npx skills add Spiral-AI-HQ/skills -s esp-idf-project` |
| [isaac-lab-training](skills/isaac-lab-training/) | Set up, run and debug Isaac Lab reinforcement-learning tasks against the installed Isaac Sim version. | `npx skills add Spiral-AI-HQ/skills -s isaac-lab-training` |
| [misra-c-review](skills/misra-c-review/) | Review embedded C against MISRA C:2012/2023 with a real checker and a deviation record. | `npx skills add Spiral-AI-HQ/skills -s misra-c-review` |
| [moveit2-planning](skills/moveit2-planning/) | Set up and debug open-source MoveIt 2 for a robot arm: config package, planning pipelines and execution. | `npx skills add Spiral-AI-HQ/skills -s moveit2-planning` |
| [nrf-connect-sdk](skills/nrf-connect-sdk/) | Build and ship firmware on Nordic's nRF Connect SDK (Zephyr-based) with sysbuild, partitions and DFU. | `npx skills add Spiral-AI-HQ/skills -s nrf-connect-sdk` |
| [px4-ardupilot-sitl](skills/px4-ardupilot-sitl/) | Develop and test drone autopilot changes in SITL for PX4 or ArduPilot before any flight. | `npx skills add Spiral-AI-HQ/skills -s px4-ardupilot-sitl` |
| [stm32cubemx-project](skills/stm32cubemx-project/) | Edit an STM32CubeMX `.ioc` project and regenerate code without losing user code. | `npx skills add Spiral-AI-HQ/skills -s stm32cubemx-project` |
| [urdf-check](skills/urdf-check/) | Validate a URDF or xacro robot description before simulation or hardware use. | `npx skills add Spiral-AI-HQ/skills -s urdf-check` |

### Games and 3D

| Skill | What it does | Install |
| --- | --- | --- |
| [adobe-app-scripting](skills/adobe-app-scripting/) | Automate After Effects, Premiere Pro, Illustrator and InDesign with ExtendScript and UXP scripts and expressions. | `npx skills add Spiral-AI-HQ/skills -s adobe-app-scripting` |
| [cinema4d-scripting](skills/cinema4d-scripting/) | Write Cinema 4D Python scripts and tags: scene edits, MoGraph setup, batch renders and file export. | `npx skills add Spiral-AI-HQ/skills -s cinema4d-scripting` |
| [fusion-api-scripting](skills/fusion-api-scripting/) | Write Autodesk Fusion Python scripts and add-ins for parametric models, user parameters and batch export. | `npx skills add Spiral-AI-HQ/skills -s fusion-api-scripting` |
| [game-audio-middleware](skills/game-audio-middleware/) | Integrate Wwise or FMOD in Unity, Unreal or Godot: events, banks, parameters and mixing. | `npx skills add Spiral-AI-HQ/skills -s game-audio-middleware` |
| [game-localization](skills/game-localization/) | Localize a game: string tables, fonts, pluralization, text expansion and testing across languages. | `npx skills add Spiral-AI-HQ/skills -s game-localization` |
| [gamemaker-gml](skills/gamemaker-gml/) | Write GameMaker Language (GML) code: objects, events, structs, collisions and performance. | `npx skills add Spiral-AI-HQ/skills -s gamemaker-gml` |
| [godot-steam](skills/godot-steam/) | Add Steam features to a Godot game with GodotSteam: achievements, stats, cloud saves and uploads with SteamPipe. | `npx skills add Spiral-AI-HQ/skills -s godot-steam` |
| [godot3-maintenance](skills/godot3-maintenance/) | Keep a Godot 3.x game running: GDScript 1 patterns, export templates and safe fixes without a 4.x port. | `npx skills add Spiral-AI-HQ/skills -s godot3-maintenance` |
| [lottie-animations](skills/lottie-animations/) | Write, edit and slim Lottie JSON animations, and check them against what lottie-web and the mobile players support. | `npx skills add Spiral-AI-HQ/skills -s lottie-animations` |
| [maya-scripting](skills/maya-scripting/) | Script Autodesk Maya scenes with maya.cmds and PyMEL: batch edits, rigs, exports, and a safe undo chunk around every change. | `npx skills add Spiral-AI-HQ/skills -s maya-scripting` |
| [motion-react](skills/motion-react/) | Build React animations with Motion (formerly Framer Motion): variants, layout animations, exit transitions and reduced motion. | `npx skills add Spiral-AI-HQ/skills -s motion-react` |
| [onshape-featurescript](skills/onshape-featurescript/) | Write and debug Onshape FeatureScript custom features and use the Onshape REST API for exports. | `npx skills add Spiral-AI-HQ/skills -s onshape-featurescript` |
| [roblox-player-safety](skills/roblox-player-safety/) | Build Roblox experiences that are safe for young players: text filtering, age-based policy checks and parental controls. | `npx skills add Spiral-AI-HQ/skills -s roblox-player-safety` |
| [substance-texturing](skills/substance-texturing/) | Automate Substance 3D Painter and Designer: texture-set exports, naming, export presets and batch .sbsar cooking. | `npx skills add Spiral-AI-HQ/skills -s substance-texturing` |
| [unity-animator-timeline](skills/unity-animator-timeline/) | Build Unity Animator controllers and Timeline sequences: states, blend trees, signals and tracks. | `npx skills add Spiral-AI-HQ/skills -s unity-animator-timeline` |
| [unity-dots](skills/unity-dots/) | Write Unity DOTS code: Entities, components, systems, Burst and jobs. | `npx skills add Spiral-AI-HQ/skills -s unity-dots` |
| [unreal-multiplayer-testing](skills/unreal-multiplayer-testing/) | Test Unreal multiplayer with a dedicated server and clients: launch, automation and network emulation. | `npx skills add Spiral-AI-HQ/skills -s unreal-multiplayer-testing` |
| [unreal-source-control](skills/unreal-source-control/) | Set up Perforce or Git LFS for Unreal projects: file locking, typemaps and ignore files. | `npx skills add Spiral-AI-HQ/skills -s unreal-source-control` |

### Design and media

| Skill | What it does | Install |
| --- | --- | --- |
| [alt-text](skills/alt-text/) | Write alt text for images in batches: purpose, context and length rules. | `npx skills add Spiral-AI-HQ/skills -s alt-text` |
| [brand-voice-check](skills/brand-voice-check/) | Check visuals and copy together against one brand guide: colors, type, logo use, tone and words. | `npx skills add Spiral-AI-HQ/skills -s brand-voice-check` |
| [card-sort-analysis](skills/card-sort-analysis/) | Analyze card sort and tree test exports: similarity matrices, success rates and paths. | `npx skills add Spiral-AI-HQ/skills -s card-sort-analysis` |
| [cloud-architecture-icons](skills/cloud-architecture-icons/) | Draw Azure and Google Cloud architecture diagrams with each vendor's official icon sets in draw.io or D2. | `npx skills add Spiral-AI-HQ/skills -s cloud-architecture-icons` |
| [color-grading](skills/color-grading/) | Grade video with LUTs and DaVinci Resolve scripting: scopes, conversions and shot matching. | `npx skills add Spiral-AI-HQ/skills -s color-grading` |
| [ear-training-drills](skills/ear-training-drills/) | Run graded ear-training drills for intervals, chords and progressions with generated audio. | `npx skills add Spiral-AI-HQ/skills -s ear-training-drills` |
| [fcpxml-editing](skills/fcpxml-editing/) | Read and write Final Cut Pro XML (FCPXML) timelines: clips, markers, roles and batch edits. | `npx skills add Spiral-AI-HQ/skills -s fcpxml-editing` |
| [film-scoring-spotting](skills/film-scoring-spotting/) | Spot a picture cut and plan the music cues for a film, ad or game cinematic. | `npx skills add Spiral-AI-HQ/skills -s film-scoring-spotting` |
| [google-slides](skills/google-slides/) | Build and edit Google Slides decks through the Slides API: layouts, text, images and charts. | `npx skills add Spiral-AI-HQ/skills -s google-slides` |
| [html-email](skills/html-email/) | Build HTML emails that render in Outlook, Gmail and Apple Mail: tables, inline CSS and testing. | `npx skills add Spiral-AI-HQ/skills -s html-email` |
| [image-model-prompting](skills/image-model-prompting/) | Write prompts for Midjourney, Ideogram, Recraft and Adobe Firefly using each tool's own parameters. | `npx skills add Spiral-AI-HQ/skills -s image-model-prompting` |
| [image-rights-check](skills/image-rights-check/) | Check a generated image for logos, trademarks, real people and lookalikes before it is used. | `npx skills add Spiral-AI-HQ/skills -s image-rights-check` |
| [keynote](skills/keynote/) | Build and edit Apple Keynote decks with AppleScript and JavaScript for Automation on a Mac. | `npx skills add Spiral-AI-HQ/skills -s keynote` |
| [logic-pro-session](skills/logic-pro-session/) | Guide work inside Logic Pro: session setup, track stacks, routing and mix prep. | `npx skills add Spiral-AI-HQ/skills -s logic-pro-session` |
| [org-chart](skills/org-chart/) | Turn a staff list (CSV or spreadsheet) into a clean org chart with Mermaid, Graphviz or draw.io. | `npx skills add Spiral-AI-HQ/skills -s org-chart` |
| [plantuml-d2](skills/plantuml-d2/) | Write PlantUML and D2 diagrams and render them to SVG or PNG. | `npx skills add Spiral-AI-HQ/skills -s plantuml-d2` |
| [print-preflight](skills/print-preflight/) | Check a file before it goes to the printer: bleed, trim, CMYK and spot colors, resolution, fonts and PDF/X. | `npx skills add Spiral-AI-HQ/skills -s print-preflight` |
| [rehearsal-feedback](skills/rehearsal-feedback/) | Review a talk rehearsal from its recording: timing per slide, pace, filler words and clarity. | `npx skills add Spiral-AI-HQ/skills -s rehearsal-feedback` |
| [screen-reader-testing](skills/screen-reader-testing/) | Test a site with VoiceOver and NVDA: scripts, what to listen for and how to file issues. | `npx skills add Spiral-AI-HQ/skills -s screen-reader-testing` |
| [session-replay-review](skills/session-replay-review/) | Review session replays and report where users struggle: rage clicks, dead ends and drop-offs. | `npx skills add Spiral-AI-HQ/skills -s session-replay-review` |
| [site-migration](skills/site-migration/) | Move a site between platforms with design and URLs intact: content export, redirects and checks. | `npx skills add Spiral-AI-HQ/skills -s site-migration` |
| [sync-licensing-cue-sheet](skills/sync-licensing-cue-sheet/) | Prepare the paperwork for a sync pitch or placement: cue sheets, splits and metadata. | `npx skills add Spiral-AI-HQ/skills -s sync-licensing-cue-sheet` |

### Marketing, SEO and sales

| Skill | What it does | Install |
| --- | --- | --- |
| [ads-mcp-playbook](skills/ads-mcp-playbook/) | Teach Claude to use Google's and Meta's official ads MCP servers safely, read-only first, with a gated path to changes. | `npx skills add Spiral-AI-HQ/skills -s ads-mcp-playbook` |
| [ahrefs-seo-research](skills/ahrefs-seo-research/) | Run keyword, backlink and competitor research from Ahrefs data through its API or MCP server, with every number traced to a report. | `npx skills add Spiral-AI-HQ/skills -s ahrefs-seo-research` |
| [call-review](skills/call-review/) | Turn call recordings and transcripts (Gong or others) into deal notes, risks and next steps. | `npx skills add Spiral-AI-HQ/skills -s call-review` |
| [commission-check](skills/commission-check/) | Read a comp plan and check a payout statement line by line. | `npx skills add Spiral-AI-HQ/skills -s commission-check` |
| [cpq-pricing-review](skills/cpq-pricing-review/) | Review and change Salesforce CPQ or Revenue Cloud price rules, product bundles and quote templates safely. | `npx skills add Spiral-AI-HQ/skills -s cpq-pricing-review` |
| [cross-channel-budget-pacing](skills/cross-channel-budget-pacing/) | Pace one monthly budget across Google, Meta, LinkedIn and other platforms and flag over- and under-spend early. | `npx skills add Spiral-AI-HQ/skills -s cross-channel-budget-pacing` |
| [data-cloud-segments](skills/data-cloud-segments/) | Guide a marketer or admin through designing Data Cloud segments and calculated insights that answer a business question. | `npx skills add Spiral-AI-HQ/skills -s data-cloud-segments` |
| [event-marketing](skills/event-marketing/) | Run in-person event marketing: booth plan, invite lists, on-site capture and follow-up. | `npx skills add Spiral-AI-HQ/skills -s event-marketing` |
| [ga4-reporting](skills/ga4-reporting/) | Build Google Analytics 4 reports: explorations, the Data API, key events and attribution. | `npx skills add Spiral-AI-HQ/skills -s ga4-reporting` |
| [hreflang-map](skills/hreflang-map/) | Build and validate a complete hreflang map for a multi-language or multi-country site. | `npx skills add Spiral-AI-HQ/skills -s hreflang-map` |
| [incrementality-test](skills/incrementality-test/) | Design and read a geo holdout or conversion lift test that shows whether a channel drives sales it would not have got anyway. | `npx skills add Spiral-AI-HQ/skills -s incrementality-test` |
| [marketing-cloud-engagement](skills/marketing-cloud-engagement/) | Help build and review Marketing Cloud Engagement journeys, AMPscript and SQL query activities. | `npx skills add Spiral-AI-HQ/skills -s marketing-cloud-engagement` |
| [mutual-action-plan](skills/mutual-action-plan/) | Keep a mutual action plan shared with the buyer up to date: steps, owners, dates and slips. | `npx skills add Spiral-AI-HQ/skills -s mutual-action-plan` |
| [newsletter](skills/newsletter/) | Plan and write a recurring email newsletter: format, sections, subject lines and a send checklist. | `npx skills add Spiral-AI-HQ/skills -s newsletter` |
| [paid-social-campaigns](skills/paid-social-campaigns/) | Build Meta and TikTok ad campaigns: structure, audiences, creatives, naming and tracking. | `npx skills add Spiral-AI-HQ/skills -s paid-social-campaigns` |
| [pinterest](skills/pinterest/) | Plan and write Pinterest pins and boards: titles, descriptions, keywords and image specs. | `npx skills add Spiral-AI-HQ/skills -s pinterest` |
| [podcast-editing](skills/podcast-editing/) | Edit podcast audio from the transcript: cut lists, filler removal, loudness to -16 LUFS and chapters, with ffmpeg. | `npx skills add Spiral-AI-HQ/skills -s podcast-editing` |
| [podcast-webinar-marketing](skills/podcast-webinar-marketing/) | Plan a podcast or webinar end to end: guests, promotion, the live run and repurposing. | `npx skills add Spiral-AI-HQ/skills -s podcast-webinar-marketing` |
| [programmatic-dv360-audit](skills/programmatic-dv360-audit/) | Audit a Display & Video 360 or Trade Desk programmatic account from exports. | `npx skills add Spiral-AI-HQ/skills -s programmatic-dv360-audit` |
| [reddit-posting](skills/reddit-posting/) | Write Reddit posts and comments that follow each subreddit's rules. | `npx skills add Spiral-AI-HQ/skills -s reddit-posting` |
| [salesforce-rep-ops](skills/salesforce-rep-ops/) | Log calls, update opportunities and run pipeline reports in Salesforce as a rep. | `npx skills add Spiral-AI-HQ/skills -s salesforce-rep-ops` |
| [seo-log-analysis](skills/seo-log-analysis/) | Read server access logs to show what Googlebot and AI crawlers actually crawl, and where crawl is wasted. | `npx skills add Spiral-AI-HQ/skills -s seo-log-analysis` |
| [seo-traffic-forecast](skills/seo-traffic-forecast/) | Turn keyword and ranking data into a traffic forecast with honest ranges for an SEO plan. | `npx skills add Spiral-AI-HQ/skills -s seo-traffic-forecast` |
| [sharing-model-review](skills/sharing-model-review/) | Build one picture of who can see and edit what: OWDs, roles, sharing rules, permission sets and manual shares. | `npx skills add Spiral-AI-HQ/skills -s sharing-model-review` |

### Writing and documents

| Skill | What it does | Install |
| --- | --- | --- |
| [accessible-pdf](skills/accessible-pdf/) | Tag PDFs for screen readers and check them against PDF/UA: structure, reading order, alt text and language. | `npx skills add Spiral-AI-HQ/skills -s accessible-pdf` |
| [anki-flashcards](skills/anki-flashcards/) | Make Anki flashcards for spaced repetition and import them as CSV or .apkg files. | `npx skills add Spiral-AI-HQ/skills -s anki-flashcards` |
| [certified-translation-prep](skills/certified-translation-prep/) | Prepare a document for a sworn or certified human translator, without certifying anything itself. | `npx skills add Spiral-AI-HQ/skills -s certified-translation-prep` |
| [docs-site](skills/docs-site/) | Build and maintain Docusaurus and MkDocs documentation sites: structure, navigation, versioning and search. | `npx skills add Spiral-AI-HQ/skills -s docs-site` |
| [google-docs-formatting](skills/google-docs-formatting/) | Edit Google Docs with formatting through the Docs API: styles, tables, lists and comments. | `npx skills add Spiral-AI-HQ/skills -s google-docs-formatting` |
| [humanities-thesis](skills/humanities-thesis/) | Plan, draft and revise an English-language humanities thesis: argument, chapter structure, close reading and historiography. | `npx skills add Spiral-AI-HQ/skills -s humanities-thesis` |
| [language-exam-prep](skills/language-exam-prep/) | Coach a learner for a specific language exam (DELE, JLPT, DELF, TOEFL, HSK) by the exam's own tasks and rubric. | `npx skills add Spiral-AI-HQ/skills -s language-exam-prep` |
| [language-learning](skills/language-learning/) | Practice a language: vocabulary, grammar drills, conversation and corrections at the learner's level. | `npx skills add Spiral-AI-HQ/skills -s language-learning` |
| [legal-citations](skills/legal-citations/) | Write and check Bluebook and OSCOLA citations and footnotes, including short forms and id./ibid. | `npx skills add Spiral-AI-HQ/skills -s legal-citations` |
| [lms-courses](skills/lms-courses/) | Work with Canvas, Moodle and Google Classroom: assignments, rubrics, grades and course content. | `npx skills add Spiral-AI-HQ/skills -s lms-courses` |
| [multilingual-prose](skills/multilingual-prose/) | Edit Spanish, French and German prose so it reads naturally: idiom, register and rhythm. | `npx skills add Spiral-AI-HQ/skills -s multilingual-prose` |
| [pdf-redaction](skills/pdf-redaction/) | Redact PDFs so the text is really gone, then prove it by extracting text and checking metadata. | `npx skills add Spiral-AI-HQ/skills -s pdf-redaction` |
| [poetry-craft](skills/poetry-craft/) | Write and revise poems: meter, form, line breaks and sound. | `npx skills add Spiral-AI-HQ/skills -s poetry-craft` |
| [reference-library-convert](skills/reference-library-convert/) | Move citations between EndNote, Mendeley, Zotero and BibTeX/CSL JSON, and clean duplicates and broken fields. | `npx skills add Spiral-AI-HQ/skills -s reference-library-convert` |
| [rubric-grading](skills/rubric-grading/) | Mark a class set of work against a rubric, with consistent scores, comments and a moderation pass. | `npx skills add Spiral-AI-HQ/skills -s rubric-grading` |
| [story-bible](skills/story-bible/) | Keep a story bible for a long manuscript: names, timelines, facts and a continuity check. | `npx skills add Spiral-AI-HQ/skills -s story-bible` |
| [style-guide-edit](skills/style-guide-edit/) | Edit copy to a house style (AP or Chicago conventions plus the team's own rules). | `npx skills add Spiral-AI-HQ/skills -s style-guide-edit` |
| [thesis-template](skills/thesis-template/) | Set up a thesis to a university's formatting rules in LaTeX or Word: margins, front matter, numbering and the checklist the graduate school applies. | `npx skills add Spiral-AI-HQ/skills -s thesis-template` |
| [tmx-alignment](skills/tmx-alignment/) | Align old source and target documents into a clean, deduplicated TMX translation memory. | `npx skills add Spiral-AI-HQ/skills -s tmx-alignment` |
| [transcreation-brief](skills/transcreation-brief/) | Write a per-market transcreation brief for a campaign before anyone translates the copy. | `npx skills add Spiral-AI-HQ/skills -s transcreation-brief` |

### Business, finance and operations

| Skill | What it does | Install |
| --- | --- | --- |
| [1031-exchange-timeline](skills/1031-exchange-timeline/) | Plans and tracks a US like-kind exchange so an investor never misses the 45-day or 180-day deadline. | `npx skills add Spiral-AI-HQ/skills -s 1031-exchange-timeline` |
| [apple-notes-reminders](skills/apple-notes-reminders/) | Read and write Apple Notes and Reminders on a Mac with AppleScript and Shortcuts. | `npx skills add Spiral-AI-HQ/skills -s apple-notes-reminders` |
| [audit-pbc-list](skills/audit-pbc-list/) | Builds and tracks the prepared-by-client (PBC) request list for a year-end audit or review. | `npx skills add Spiral-AI-HQ/skills -s audit-pbc-list` |
| [audit-substantive-testing](skills/audit-substantive-testing/) | Plans and documents substantive audit procedures for one account under ISA or PCAOB standards, from risk to conclusion. | `npx skills add Spiral-AI-HQ/skills -s audit-substantive-testing` |
| [budget-tracking](skills/budget-tracking/) | Track hours and spend against budget across projects: burn rate, forecast and alerts. | `npx skills add Spiral-AI-HQ/skills -s budget-tracking` |
| [contract-to-close-tracker](skills/contract-to-close-tracker/) | Reads a signed residential purchase agreement and tracks every contingency and deadline from acceptance to closing. | `npx skills add Spiral-AI-HQ/skills -s contract-to-close-tracker` |
| [credit-memo](skills/credit-memo/) | Write a bank-style credit memo: borrower, financial analysis, ratios, risks, structure and the recommendation. | `npx skills add Spiral-AI-HQ/skills -s credit-memo` |
| [driver-based-budget](skills/driver-based-budget/) | Build next year's budget from drivers (volume, price, headcount, rates) with scenarios and checks. | `npx skills add Spiral-AI-HQ/skills -s driver-based-budget` |
| [engineering-metrics](skills/engineering-metrics/) | Measure DORA delivery metrics from git, CI and incident data, and read them without gaming them. | `npx skills add Spiral-AI-HQ/skills -s engineering-metrics` |
| [excel-market-model](skills/excel-market-model/) | Builds a market sizing model in Excel with live formulas, so the client team can change any assumption. | `npx skills add Spiral-AI-HQ/skills -s excel-market-model` |
| [exec-travel-planner](skills/exec-travel-planner/) | Builds a complete executive trip from the travel policy, the principal's preferences and the bookings, ending in a one-page day-of sheet. | `npx skills add Spiral-AI-HQ/skills -s exec-travel-planner` |
| [expert-call-program](skills/expert-call-program/) | Runs a program of expert calls for a diligence or strategy project: guide, per-call notes and a synthesis across calls. | `npx skills add Spiral-AI-HQ/skills -s expert-call-program` |
| [funding-application](skills/funding-application/) | Draft a grant or small-business loan application from a funder's guidelines and the owner's own numbers. | `npx skills add Spiral-AI-HQ/skills -s funding-application` |
| [headcount-planning](skills/headcount-planning/) | Model hiring against budget: roles, start dates, loaded cost, ramp time and scenarios. | `npx skills add Spiral-AI-HQ/skills -s headcount-planning` |
| [hoa-condo-document-review](skills/hoa-condo-document-review/) | Reads a condo or HOA resale packet and pulls out what a buyer or investor needs to know before the review period ends. | `npx skills add Spiral-AI-HQ/skills -s hoa-condo-document-review` |
| [ifrs-reporting](skills/ifrs-reporting/) | Prepare IFRS financial statements and notes, and map them from US GAAP where needed. | `npx skills add Spiral-AI-HQ/skills -s ifrs-reporting` |
| [interview-recruiting](skills/interview-recruiting/) | Recruit and schedule customer interviews: screener, outreach, booking and incentives. | `npx skills add Spiral-AI-HQ/skills -s interview-recruiting` |
| [inventory-reorder-planner](skills/inventory-reorder-planner/) | Sets reorder points and safety stock for a small business from its sales history and supplier lead times. | `npx skills add Spiral-AI-HQ/skills -s inventory-reorder-planner` |
| [microsoft-outlook](skills/microsoft-outlook/) | Read and manage Outlook mail, calendar and Teams messages with the Microsoft Graph API. | `npx skills add Spiral-AI-HQ/skills -s microsoft-outlook` |
| [ms-project-planner](skills/ms-project-planner/) | Read and build Microsoft Project plans and Planner boards: tasks, dependencies and Gantt charts. | `npx skills add Spiral-AI-HQ/skills -s ms-project-planner` |
| [pricing-research](skills/pricing-research/) | Run a pricing study: Van Westendorp and Gabor-Granger surveys, analysis and a recommendation. | `npx skills add Spiral-AI-HQ/skills -s pricing-research` |
| [promotion-packet](skills/promotion-packet/) | Build a promotion case against a career ladder: evidence per criterion, gaps and the manager's summary. | `npx skills add Spiral-AI-HQ/skills -s promotion-packet` |
| [release-notes](skills/release-notes/) | Draft release notes from merged pull requests and closed tickets, grouped for customers. | `npx skills add Spiral-AI-HQ/skills -s release-notes` |
| [steerco-pack](skills/steerco-pack/) | Turns a project workplan and RAID log into a weekly steering committee update. | `npx skills add Spiral-AI-HQ/skills -s steerco-pack` |
| [team-handbook](skills/team-handbook/) | Write an employee handbook for a small team: policies, leave, conduct and onboarding, with the local law points flagged for review. | `npx skills add Spiral-AI-HQ/skills -s team-handbook` |
| [todoist](skills/todoist/) | Manage Todoist tasks, projects and filters through its API and the user's own routines. | `npx skills add Spiral-AI-HQ/skills -s todoist` |
| [vendor-onboarding-tracker](skills/vendor-onboarding-tracker/) | Tracks the paperwork each new or existing supplier owes and warns before anything expires. | `npx skills add Spiral-AI-HQ/skills -s vendor-onboarding-tracker` |
| [work-tracker-ops](skills/work-tracker-ops/) | Manage issues and projects in Linear, Asana and ClickUp through their APIs: triage, bulk updates and reports. | `npx skills add Spiral-AI-HQ/skills -s work-tracker-ops` |
| [xero-month-end-close](skills/xero-month-end-close/) | Runs a month-end close checklist against a live Xero organisation through a Xero connector, then reports what is done and what is open. | `npx skills add Spiral-AI-HQ/skills -s xero-month-end-close` |

### People, legal and support

| Skill | What it does | Install |
| --- | --- | --- |
| [cdi-physician-query](skills/cdi-physician-query/) | Draft compliant clinical documentation improvement (CDI) queries to physicians when a diagnosis is vague, missing or conflicting. | `npx skills add Spiral-AI-HQ/skills -s cdi-physician-query` |
| [freshdesk-helpscout-support](skills/freshdesk-helpscout-support/) | Work a Freshdesk or Help Scout queue: read tickets, find patterns and leave reply drafts for a person to send. | `npx skills add Spiral-AI-HQ/skills -s freshdesk-helpscout-support` |
| [grant-budget-builder](skills/grant-budget-builder/) | Build a grant budget spreadsheet and a budget narrative that agree line for line. | `npx skills add Spiral-AI-HQ/skills -s grant-budget-builder` |
| [hl7v2-interface-mapping](skills/hl7v2-interface-mapping/) | Map and test an HL7 v2 interface feed (ADT, ORU, ORM) between a source system and a target, with a spec and test messages. | `npx skills add Spiral-AI-HQ/skills -s hl7v2-interface-mapping` |
| [inpatient-drg-coding](skills/inpatient-drg-coding/) | Assign the MS-DRG for an inpatient stay from the discharge summary and coded diagnoses, and flag missed CC/MCC capture. | `npx skills add Spiral-AI-HQ/skills -s inpatient-drg-coding` |
| [leave-accommodation-tracker](skills/leave-accommodation-tracker/) | Walks HR through a US leave or disability accommodation case step by step and keeps the dates. | `npx skills add Spiral-AI-HQ/skills -s leave-accommodation-tracker` |
| [legal-time-entries](skills/legal-time-entries/) | Write narrative time entries that follow a client's billing guidelines. | `npx skills add Spiral-AI-HQ/skills -s legal-time-entries` |
| [multilingual-reply-check](skills/multilingual-reply-check/) | Check a translated support reply against the team's glossary and tone before it goes out. | `npx skills add Spiral-AI-HQ/skills -s multilingual-reply-check` |
| [plain-language-discharge](skills/plain-language-discharge/) | Rewrite discharge instructions to a set reading level with teach-back questions, without changing medical content. | `npx skills add Spiral-AI-HQ/skills -s plain-language-discharge` |
| [portfolio-review](skills/portfolio-review/) | Review a design portfolio site: case studies, process, outcomes, accessibility and first impression. | `npx skills add Spiral-AI-HQ/skills -s portfolio-review` |
| [reference-prep](skills/reference-prep/) | Prepare references: who to ask, what to brief them on and a short note for each. | `npx skills add Spiral-AI-HQ/skills -s reference-prep` |
| [refund-credit-decisions](skills/refund-credit-decisions/) | Apply a written refund and goodwill-credit policy to a ticket and show the reasoning before anything is issued. | `npx skills add Spiral-AI-HQ/skills -s refund-credit-decisions` |
| [rif-planner](skills/rif-planner/) | Checks a planned reduction in force for notice rules and adverse impact before it is announced. | `npx skills add Spiral-AI-HQ/skills -s rif-planner` |
| [shift-handoff](skills/shift-handoff/) | Write the next support shift's handoff brief from the live queue. | `npx skills add Spiral-AI-HQ/skills -s shift-handoff` |
| [story-consent-tracker](skills/story-consent-tracker/) | Track consent and releases for beneficiary stories, photos and quotes before they are published. | `npx skills add Spiral-AI-HQ/skills -s story-consent-tracker` |
| [uk-charity-compliance](skills/uk-charity-compliance/) | Prepare UK charity filings: Gift Aid claims and the Charity Commission annual return. | `npx skills add Spiral-AI-HQ/skills -s uk-charity-compliance` |
| [uk-contract-review](skills/uk-contract-review/) | Review a contract under English law: UK terms, statutory points and a negotiation table. | `npx skills add Spiral-AI-HQ/skills -s uk-contract-review` |
| [visa-sponsorship-check](skills/visa-sponsorship-check/) | Check whether a role and employer can sponsor a work visa, for several countries, from public sources. | `npx skills add Spiral-AI-HQ/skills -s visa-sponsorship-check` |
| [volunteer-value-report](skills/volunteer-value-report/) | Turn volunteer hours into reportable in-kind value and program outcomes. | `npx skills add Spiral-AI-HQ/skills -s volunteer-value-report` |
| [workplace-investigation](skills/workplace-investigation/) | Takes an employee complaint from intake to a neutral, documented findings report. | `npx skills add Spiral-AI-HQ/skills -s workplace-investigation` |

## Contributing a new skill

Found a mistake, an outdated API or a job no skill covers yet? Open an issue or a pull request.

- One skill per folder under `skills/`; the folder name matches the `name` in `SKILL.md`.
- Keep the `description` specific: it is what tells Claude when to use the skill.
- Include only commands and APIs you have run or checked against current docs.

## More from Spiral

Looking for the best existing skills for your role? The [Spiral blog](https://spiral.ai/blog) ranks public Claude skills by job, and links the skills here where nothing good existed yet.

## License

MIT. See [LICENSE](LICENSE).
