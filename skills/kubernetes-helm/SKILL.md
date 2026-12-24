---
name: kubernetes-helm
description: Writes and reviews Kubernetes manifests and Helm charts. Covers Deployments, Services, probes (liveness, readiness, startup), resource requests and limits, pod and container security context, PodDisruptionBudgets, rollout strategy, Helm chart structure, values and templates, linting, dry runs, and safe helm upgrade and rollback. Use when a user shares YAML manifests or a Helm chart, mentions kubectl, helm install, helm upgrade, values.yaml, CrashLoopBackOff, OOMKilled, failing probes, or asks for a Kubernetes security or reliability review.
---

# Kubernetes and Helm

Helps write manifests and charts that start reliably, use resources predictably, run with least privilege, and upgrade without downtime.

## When to use

- Writing a new Deployment, Service, Ingress or Helm chart.
- Reviewing manifests or a chart before production.
- Debugging pods that crash, restart or fail probes.
- Planning a Helm upgrade or rollback.

## When not to use

- Cluster provisioning (EKS, GKE, AKS setup) or network plugin choice.
- Operating clusters the user is not authorized to change. Read-only review is fine.

## Before you start

- Kubernetes version (`kubectl version`) and Helm version (`helm version`). API versions and fields change; check the Kubernetes API reference for the cluster's version.
- Target namespace and which kube context is active (`kubectl config current-context`). Confirm before any write.
- Cluster policies (Pod Security Admission level, OPA Gatekeeper or Kyverno rules) the workload must pass.
- Secrets come from Secret objects or an external secret manager, never inline values in Git.

## Workflow

1. **Deployment baseline:**

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata: {name: web, labels: {app: web}}
   spec:
     replicas: 3
     selector: {matchLabels: {app: web}}
     strategy: {type: RollingUpdate, rollingUpdate: {maxUnavailable: 0, maxSurge: 1}}
     template:
       metadata: {labels: {app: web}}
       spec:
         securityContext:
           runAsNonRoot: true
           seccompProfile: {type: RuntimeDefault}
         containers:
           - name: web
             image: registry.example.com/web:1.4.2
             ports: [{containerPort: 8080}]
             resources:
               requests: {cpu: 100m, memory: 256Mi}
               limits: {memory: 256Mi}
             readinessProbe:
               httpGet: {path: /ready, port: 8080}
               periodSeconds: 5
             livenessProbe:
               httpGet: {path: /healthz, port: 8080}
               periodSeconds: 10
               failureThreshold: 3
             startupProbe:
               httpGet: {path: /healthz, port: 8080}
               failureThreshold: 30
               periodSeconds: 5
             securityContext:
               allowPrivilegeEscalation: false
               readOnlyRootFilesystem: true
               capabilities: {drop: ["ALL"]}
   ```

2. **Probes.** Readiness gates traffic; liveness restarts the container; startup holds off liveness during slow boots. Liveness must not depend on databases or other services, or one outage restarts every pod.

3. **Resources.** Always set requests. Set a memory limit (exceeding it gets the container OOMKilled). CPU limits cause throttling; many teams set only CPU requests. Base numbers on observed usage.

4. **Availability.** Add a PodDisruptionBudget for replicated services, spread pods with `topologySpreadConstraints` or anti-affinity, and handle SIGTERM with graceful shutdown within `terminationGracePeriodSeconds`.

5. **Security.** Non-root, no privilege escalation, drop capabilities, read-only root filesystem with `emptyDir` for scratch paths, a dedicated ServiceAccount with least RBAC, and `automountServiceAccountToken: false` when the pod does not call the API. Pin images by tag or digest, never `latest`.

6. **Helm chart layout:** `Chart.yaml`, `values.yaml`, `templates/` (with `_helpers.tpl`), optional `values.schema.json` to validate values. Keep defaults safe; expose only what users need to change. Use `{{ include "chart.fullname" . }}` style helpers for names and labels, and `toYaml` with `nindent` for blocks.

7. **Validate before applying.**

   ```bash
   helm lint ./chart
   helm template web ./chart -f values-prod.yaml > rendered.yaml
   kubectl apply --dry-run=server -f rendered.yaml
   kubectl diff -f rendered.yaml
   ```

   Optional schema and policy checks: kubeconform, kube-linter or Polaris if installed.

8. **Upgrade and rollback.**

   ```bash
   helm upgrade --install web ./chart -n app -f values-prod.yaml --atomic --timeout 10m
   helm history web -n app
   helm rollback web <REVISION> -n app
   ```

   `--atomic` rolls back on failure. Check `helm upgrade --help` for flag changes in the installed Helm version.

## Debugging

- `kubectl describe pod <pod>` for events (probe failures, image pulls, scheduling).
- `kubectl logs <pod> --previous` for the crashed container's logs.
- `OOMKilled` in last state: raise the memory limit or fix the leak.
- Pending: insufficient resources, taints, or unbound volumes.

## Checks / Common mistakes

- Selector labels are immutable on Deployments; changing them needs a new object.
- Readiness and liveness on the same strict endpoint causes restart loops under load.
- Helm does not upgrade CRDs in `crds/` after first install; handle CRD changes separately.
- Confirm the context and namespace before every apply or upgrade.

## Output

- Manifests or chart files, plus the rendered YAML.
- A review list: object, issue, risk, fix.
- The exact validation, upgrade and rollback commands for the user to run.
