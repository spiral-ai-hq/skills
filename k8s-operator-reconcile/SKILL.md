---
name: k8s-operator-reconcile
description: Builds and reviews Kubernetes operators with controller-runtime and kubebuilder that reconcile safely - idempotent Reconcile, metav1.Condition status with observedGeneration, finalizers for external cleanup, backoff requeues, owner references, and envtest tests for create, update, delete and failure paths. Use when the user asks to "write a Kubernetes operator", "add a controller", "fix our Reconcile loop", "add a finalizer" or "review this kubebuilder project".
---

# Kubernetes operator reconcile

Use this for controllers built on `sigs.k8s.io/controller-runtime` (kubebuilder or Operator SDK Go projects).

## 1. Read the project

- `PROJECT` file (kubebuilder layout version, domain, resources), `go.mod` (controller-runtime and k8s.io/* versions), `api/<version>/*_types.go`, `internal/controller/*_controller.go`, `config/rbac`, `Makefile` targets.
- Generated files stay untouched: `zz_generated.deepcopy.go`, `config/crd/bases/*`, `config/rbac/role.yaml`. Change the source (types, `+kubebuilder` markers) and regenerate with `make generate manifests`.
- New API or controller: `kubebuilder create api --group <g> --version v1alpha1 --kind <Kind>`.

## 2. Reconcile rules

1. **Idempotent, level-based.** `Reconcile` reads the current state, computes desired state, applies the difference, updates status, returns. It must produce the same result if called ten times in a row, and must not depend on which event triggered it.
2. **Fetch, tolerate not-found:**
   ```go
   var obj myv1.Widget
   if err := r.Get(ctx, req.NamespacedName, &obj); err != nil {
       return ctrl.Result{}, client.IgnoreNotFound(err)
   }
   ```
3. **Owned resources** get an owner reference: `controllerutil.SetControllerReference(&obj, child, r.Scheme)`, and are applied with `controllerutil.CreateOrUpdate` (mutate function sets only the fields you own) or server-side apply (`r.Patch(ctx, child, client.Apply, client.FieldOwner("widget-controller"), client.ForceOwnership)`). Watch them with `Owns(&appsv1.Deployment{})` in `SetupWithManager`.
4. **Status** uses `[]metav1.Condition` and `observedGeneration`:
   ```go
   meta.SetStatusCondition(&obj.Status.Conditions, metav1.Condition{
       Type: "Ready", Status: metav1.ConditionTrue, Reason: "DeploymentAvailable",
       Message: "all replicas available", ObservedGeneration: obj.Generation,
   })
   obj.Status.ObservedGeneration = obj.Generation
   if err := r.Status().Update(ctx, &obj); err != nil { return ctrl.Result{}, err }
   ```
   Enable the status subresource with `// +kubebuilder:subresource:status`. No free-form status strings like `Phase: "Running-ish"`. Condition `Reason` is CamelCase.
5. **Finalizers** for anything outside the cluster (cloud resources, DNS, external APIs):
   - On create: `controllerutil.AddFinalizer(&obj, finalizerName)` then `r.Update`.
   - On delete (`!obj.DeletionTimestamp.IsZero()`): run cleanup; only when it succeeds, `controllerutil.RemoveFinalizer` and `r.Update`. If cleanup fails, return the error (requeue with backoff) and keep the finalizer.
   - Cleanup must be idempotent ("already deleted" is success).
   - Finalizer name is domain-qualified: `widgets.example.com/cleanup`.
6. **Errors and requeue:**
   - Transient error → `return ctrl.Result{}, err` (workqueue applies exponential backoff).
   - Waiting on something external with no watch → `ctrl.Result{RequeueAfter: 30 * time.Second}` (a sensible interval, never sub-second loops).
   - Permanent error (invalid spec) → set a `Ready=False` condition with a reason, return `nil` (no retry until the spec changes).
   - Conflict on update (`apierrors.IsConflict`) → return the error to requeue; never loop retrying inside Reconcile.
7. **RBAC markers** for every resource accessed: `// +kubebuilder:rbac:groups=apps,resources=deployments,verbs=get;list;watch;create;update;patch;delete`. Least privilege; no `*` verbs.
8. **Predicates**: use `builder.WithPredicates(predicate.GenerationChangedPredicate{})` on the primary resource when status updates should not trigger reconciles.
9. Never call `time.Sleep` in Reconcile; never keep state in controller struct fields between reconciles (the cache is the state).

## 3. Tests with envtest

Kubebuilder scaffolds `internal/controller/suite_test.go` with envtest (a real kube-apiserver and etcd, no kubelet: Pods never run, so set Deployment status yourself if a test needs it).

One test per path, using `Eventually` (Gomega) to wait for the reconciler:

- Create: the CR produces the owned resources and `Ready` condition.
- Update: changing spec updates the children and bumps `observedGeneration`.
- Delete: the finalizer runs cleanup (with a fake external client) and the object disappears.
- Failure: the external client returns an error → condition `Ready=False`, finalizer kept, object not removed.

Run with `make test` (it downloads envtest binaries via `setup-envtest`). Also run `make manifests generate` and check `git diff --exit-code` shows no unexpected generated changes.

## Review checklist

| Check | Bad sign |
|---|---|
| Idempotence | creates without checking existence; appends to lists each run |
| Status | `r.Update` used for status; no `observedGeneration` |
| Finalizer | removed before cleanup succeeds; missing on external resources |
| Requeue | `Requeue: true` with no error on every pass; tiny fixed `RequeueAfter` |
| Ownership | children without owner references (leak on delete) |
| Generated files | hand-edited `zz_generated` or CRD YAML |

## Output

```
controller-runtime <version>, kinds: <list>
| Path | Behaviour | Test | Result |
|---|---|---|---|
| create | Deployment + Service, Ready=True | TestWidgetCreate | pass |
Findings: <file:line — problem — fix>
make test: <result>; generated diff clean: yes/no
```
