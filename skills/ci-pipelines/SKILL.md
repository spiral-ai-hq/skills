---
name: ci-pipelines
description: Writes and reviews CI/CD pipeline files for GitLab CI (.gitlab-ci.yml), Jenkins (Jenkinsfile, declarative pipelines, shared libraries) and Azure Pipelines (azure-pipelines.yml, templates) - stages and jobs, rules and triggers, dependency caching, artifacts, secret handling and reusable templates. Use when the user asks to set up, fix, speed up or review a GitLab pipeline, Jenkinsfile, Azure DevOps pipeline, or a .NET, Node, Python or Java build in one of them.
---

# CI Pipelines (GitLab CI, Jenkins, Azure Pipelines)

Write pipeline files that build and test reliably, cache what is safe to cache, keep secrets out of logs, and share logic through templates.

## When to use

- New or broken `.gitlab-ci.yml`, `Jenkinsfile` or `azure-pipelines.yml`.
- Slow pipelines (caching, parallel jobs) or flaky ones.
- Reviewing pipeline changes for secret leaks and unsafe triggers.

## When not to use

- GitHub Actions workflows: the concepts carry over but the syntax differs.
- Changing protected production deploy settings the user does not own.

## Before you start

- Which system and version (self-managed GitLab, Jenkins with which plugins, Azure DevOps Services or Server).
- Runner or agent type: Linux or Windows, Docker or shell, hosted or self-hosted.
- The build and test commands that work locally.
- Where secrets live: CI/CD variables, Jenkins credentials, Azure variable groups or Key Vault.

## Workflow

1. **Get the local commands right first.** The pipeline should call the same script a developer runs (`make test`, `dotnet test`, `npm ci && npm test`).
2. **Lay out stages:** build, test, package, deploy. Keep deploy jobs separate and gated.
3. **Write the file for the target system.**

   GitLab CI:
   ```yaml
   stages: [build, test, deploy]
   default:
     image: node:20
   variables:
     npm_config_cache: "$CI_PROJECT_DIR/.npm"
   build:
     stage: build
     cache:
       key:
         files: [package-lock.json]
       paths: [.npm/]
     script:
       - npm ci
       - npm run build
     artifacts:
       paths: [dist/]
       expire_in: 1 week
   test:
     stage: test
     needs: [build]
     script: [npm ci, npm test]
   deploy:
     stage: deploy
     script: ./deploy.sh
     environment: production
     rules:
       - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
         when: manual
   ```
   Reuse with `include:` (`local`, `project`, `template`, `remote`) and `extends:`. Validate with the CI Lint tool in the project's pipeline editor.

   Jenkins (declarative):
   ```groovy
   pipeline {
     agent any
     options { timeout(time: 30, unit: 'MINUTES') }
     stages {
       stage('Build') { steps { sh 'make build' } }
       stage('Test')  { steps { sh 'make test' } }
       stage('Deploy') {
         when { branch 'main' }
         steps {
           withCredentials([string(credentialsId: 'deploy-token', variable: 'TOKEN')]) {
             sh './deploy.sh'   // read $TOKEN inside the script, never echo it
           }
         }
       }
     }
     post { always { junit 'reports/**/*.xml' } }
   }
   ```
   Share logic in a shared library loaded with `@Library('name') _`. Prefer declarative over scripted pipelines for review.

   Azure Pipelines (.NET example):
   ```yaml
   trigger:
     branches: { include: [main] }
   pool:
     vmImage: windows-latest
   variables:
     NUGET_PACKAGES: $(Pipeline.Workspace)/.nuget/packages
   steps:
     - task: Cache@2
       inputs:
         key: 'nuget | "$(Agent.OS)" | **/packages.lock.json'
         path: $(NUGET_PACKAGES)
     - script: dotnet restore --locked-mode
     - script: dotnet build --no-restore -c Release
     - script: dotnet test --no-build -c Release --logger trx
     - task: PublishTestResults@2
       inputs: { testResultsFormat: VSTest, testResultsFiles: '**/*.trx' }
   ```
   Reuse with `template:` files that take `parameters:`; extend from a required template where the org enforces one. Secrets come from variable groups linked to Key Vault, marked secret. Check the task reference in Microsoft Learn for current task versions and inputs.

4. **Caching rules.** Key the cache on the lockfile. Cache the package manager's download cache, not build outputs that should be fresh. Never cache secrets or credentials files.
5. **Secrets.** Store in the system's secret store; mark them masked or secret; limit to protected branches or environments. Do not pass secrets to jobs that run code from forks or untrusted merge requests.
6. **Run and read the result.** Push to a branch, open the pipeline, read failing job logs from the top of the first error.

## Checks / Common mistakes

- `cache` is not `artifacts`: cache is best effort between runs; artifacts pass files between jobs in one pipeline.
- GitLab: `rules` and `only/except` cannot be mixed in one job.
- Jenkins: `sh "echo $SECRET"` with double quotes interpolates in Groovy and can leak; use single quotes so the shell expands it.
- Azure: secret variables are not exposed as environment variables automatically; map them in `env:` on the step.
- Pin image tags and task major versions; `latest` breaks builds without a code change.
- Add timeouts so hung jobs do not hold runners.
- Deploy jobs need a manual gate or environment approval for production.

## Output

The pipeline file (or a diff), a list of the secrets and variables it expects with where to define them, and the steps to validate it. For reviews, findings ranked by severity with line references.
