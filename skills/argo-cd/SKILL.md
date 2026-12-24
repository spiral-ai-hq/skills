---
name: argo-cd
description: Deploys and operates Kubernetes workloads with Argo CD (GitOps) - writes Application and ApplicationSet manifests, sets sync policies and sync waves, adds resource hooks and custom health checks, debugs OutOfSync or Degraded apps, and rolls back releases with the argocd CLI. Use when the user mentions Argo CD, ArgoCD, GitOps, app-of-apps, ApplicationSet generators, sync waves, PreSync hooks, selfHeal or prune, or an app stuck Progressing.
---

# Argo CD

Write and run Argo CD Applications so a Git repo is the source of truth for what runs in a cluster, and recover safely when a sync goes wrong.

## When to use

- Creating or reviewing `Application`, `ApplicationSet` or `AppProject` manifests.
- Ordering resources with sync waves and hooks (migrations before deploys).
- Investigating an app that is OutOfSync, Degraded, or stuck Progressing.
- Rolling back a bad release.

## When not to use

- Writing the Helm chart or Kustomize overlay itself: do that first, then point Argo CD at it.
- Clusters the user does not operate or is not authorized to change.

## Before you start

- Argo CD version (`argocd version`) and whether the CLI is logged in (`argocd login <server>`).
- Repo URL, path, and target revision (branch, tag or commit) for the manifests.
- Destination cluster and namespace, and the `AppProject` that must allow them.
- Whether the user wants automated sync or manual sync. Ask before turning on `prune`.

## Workflow

1. **Write the Application.**
   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: web
     namespace: argocd
     finalizers:
       - resources-finalizer.argocd.argoproj.io   # delete child resources with the app
   spec:
     project: default
     source:
       repoURL: https://github.com/org/deploy.git
       targetRevision: main
       path: apps/web/overlays/prod
     destination:
       server: https://kubernetes.default.svc
       namespace: web
     syncPolicy:
       automated:
         prune: true
         selfHeal: true
       syncOptions:
         - CreateNamespace=true
   ```
   For Helm sources add `source.helm.valueFiles` or `source.helm.values`. Pin `targetRevision` to a tag or commit in production.
2. **Many similar apps: use an ApplicationSet.** Generators include `list`, `clusters`, `git` (directories or files), `matrix`, `merge`, `scmProvider` and `pullRequest`.
   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: ApplicationSet
   metadata:
     name: services
     namespace: argocd
   spec:
     goTemplate: true
     generators:
       - git:
           repoURL: https://github.com/org/deploy.git
           revision: main
           directories:
             - path: services/*
     template:
       metadata:
         name: '{{.path.basename}}'
       spec:
         project: default
         source:
           repoURL: https://github.com/org/deploy.git
           targetRevision: main
           path: '{{.path.path}}'
         destination:
           server: https://kubernetes.default.svc
           namespace: '{{.path.basename}}'
   ```
   Check the ApplicationSet generator docs for the exact template variables of each generator.
3. **Order resources with sync waves.** Lower waves apply first; the default is 0. Argo CD waits for each wave to be healthy before the next.
   ```yaml
   metadata:
     annotations:
       argocd.argoproj.io/sync-wave: "-1"
   ```
4. **Run one-off jobs with hooks.** Hook values: `PreSync`, `Sync`, `PostSync`, `SyncFail` (and `Skip`).
   ```yaml
   metadata:
     annotations:
       argocd.argoproj.io/hook: PreSync
       argocd.argoproj.io/hook-delete-policy: BeforeHookCreation,HookSucceeded
   ```
   Typical use: a database migration `Job` as `PreSync`.
5. **Preview and sync.**
   ```bash
   argocd app diff web
   argocd app sync web
   argocd app wait web --health --timeout 300
   argocd app get web
   ```
6. **Custom health checks** for CRDs Argo CD does not understand go in the `argocd-cm` ConfigMap under `resource.customizations.health.<group>_<kind>` as a Lua script. Follow the "Resource Health" page of the Argo CD docs for the exact format.
7. **Roll back.**
   ```bash
   argocd app history web
   argocd app rollback web <history-id>
   ```
   Rollback is refused while automated sync is on. Either disable auto-sync first (`argocd app set web --sync-policy none`) or, better for GitOps, revert the commit in Git and let Argo CD sync it. Re-enable auto-sync after.

## Debugging

- **OutOfSync forever:** a controller or webhook mutates a field. Use `spec.ignoreDifferences` (jsonPointers or jqPathExpressions) for that field only.
- **Progressing forever:** check the workload (`kubectl describe`, events, rollout status). A Deployment waits on readiness probes; an Ingress may wait on a load balancer address.
- **Degraded:** pods crash-looping or failing probes. Read pod logs.
- **Permission denied:** the `AppProject` must list the source repo and destination in `sourceRepos` and `destinations`.
- **Sync stuck on a hook:** the hook Job is failing or hanging. Inspect it, then `argocd app terminate-op web` if needed.

## Checks / Common mistakes

- `prune: true` deletes resources removed from Git. Confirm the repo path is right before enabling it.
- Removing an Application with the resources finalizer deletes its workloads. Remove the finalizer first if the workloads must stay.
- Secrets in plain Git: use Sealed Secrets, SOPS or an external secrets operator instead.
- Sync wave annotations must be strings (`"-1"`, not `-1`).
- Do not mix manual `kubectl apply` with self-heal; Argo CD will revert it.

## Output

Hand back the manifests (Application, ApplicationSet, AppProject changes), the commands to apply and verify them, and for incidents a short note: what was wrong, what was changed, current sync and health status.
