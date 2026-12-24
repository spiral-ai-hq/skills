---
name: terraform-plan-review
description: Reviews a Terraform or OpenTofu plan before apply, reading the JSON plan to count actions, list destroyed and replaced resources, flag security widenings and drift the code did not ask for. Use when the user says "review this terraform plan", "is this plan safe to apply", "what will this destroy", or shares tfplan output or a PR with infrastructure changes.
---

# Terraform plan review

Use this before `terraform apply` / `tofu apply`, on a PR or a local plan.

## Inputs

- A saved plan file, or permission to create one in the working directory. With Terraform: `terraform plan -out=tfplan` then `terraform show -json tfplan > plan.json`. With OpenTofu: `tofu plan -out=tfplan` then `tofu show -json tfplan > plan.json`.
- The HCL diff of the PR (`git diff <base>...HEAD -- '*.tf' '*.tfvars'`).
- If only the human-readable plan text is available (for example a CI comment), use it, but say the review is less exact and ask for the JSON if any High item is unclear.

The plan JSON can hold sensitive values in clear text (the `*_sensitive` fields only mark them). Never paste it into a PR, chat or public place; quote resource addresses and attribute names only.

## Steps

1. **Count actions.** Each `resource_changes[].change.actions` is one of `["no-op"]`, `["create"]`, `["read"]`, `["update"]`, `["delete"]`, `["delete","create"]` (replace, destroy first) or `["create","delete"]` (replace, create first).
   ```sh
   jq -r '.resource_changes[] | .change.actions | join(",")' plan.json | sort | uniq -c
   ```
2. **List every destroy and replace first.**
   ```sh
   jq -r '.resource_changes[] | select(.change.actions | index("delete")) |
     [.address, (.change.actions|join(",")), (.action_reason // ""), ((.change.replace_paths // []) | tostring)] | @tsv' plan.json
   ```
   `replace_paths` names the attribute that forces replacement; `action_reason` says why (for example `replace_because_cannot_update`, `replace_by_request`, `delete_because_no_resource_config`). Mark **High** any destroy or replace of a stateful resource: databases (`aws_db_instance`, `aws_rds_cluster`, `google_sql_database_instance`, `azurerm_*_server`), buckets (`aws_s3_bucket`, `google_storage_bucket`, `azurerm_storage_account`), volumes and disks (`aws_ebs_volume`, `google_compute_disk`), DNS zones (`aws_route53_zone`, `google_dns_managed_zone`), KMS keys, queues and streams with retained messages. `delete_because_no_resource_config` usually means a resource was removed from code or a `for_each` key changed: check whether a `moved` block was intended.
3. **Flag security widenings** in `change.after` (compare with `change.before`):
   - Ingress from `0.0.0.0/0` or `::/0` (`cidr_blocks`, `ipv6_cidr_blocks`, `source_ranges`, `cidr_ipv4`), especially on ports other than 80/443.
   - Public storage: `aws_s3_bucket_public_access_block` with any `block_public_*` / `ignore_public_acls` / `restrict_public_buckets` set to `false`, ACL `public-read`, `allUsers` / `allAuthenticatedUsers` IAM members on GCP.
   - IAM wildcards: `"Action": "*"`, `"Resource": "*"` with write actions, `roles/owner` / `roles/editor` grants, new `Principal: "*"`.
   - Removed protection: `storage_encrypted`, `encrypted`, `kms_key_id` going to false/null; `deletion_protection` → false; `skip_final_snapshot` → true; `force_destroy` → true; backup retention reduced.
   Optional scanners if installed: `checkov -f plan.json` or `trivy config .`. Report their findings as supporting, not as the review.
4. **Check drift and unrequested changes.** For every resource in the plan with a non-`no-op` action, check the HCL diff touches it (its file, module, a variable it reads, or a provider/module version bump). Anything else is unrequested: list it. Also list `resource_drift[]` entries (changes made outside Terraform since the last apply): applying will revert them.
5. **Check lifecycle on every replace.** Grep the HCL for the resource block: `rg -n -A20 'resource "<type>" "<name>"' -g '*.tf'` and look for `lifecycle { prevent_destroy = true }` (plan would fail if it destroys it) and `create_before_destroy = true` (avoids downtime for replaces; needs unique names). Recommend `prevent_destroy` on stateful High items that lack it.
6. **Check providers and modules.** A provider or module version bump in `.terraform.lock.hcl` or a `version =` constraint can change many resources at once; read its changelog for schema changes behind any unrequested update.
7. **Decide.**
   - **Safe to apply**: no High items, no unrequested changes.
   - **Apply after fix**: name the fix (add `moved {}` block, pin the attribute, add `ignore_changes`, restore the protection).
   - **Do not apply**: data-losing destroy or replace, or a security widening without an explicit reason in the PR.

## Output (post as the PR comment)

```
### Terraform plan review: <workspace or directory>
Plan: <c> to add, <u> to change, <r> to replace, <d> to destroy (<n> no-op)

High
- `module.db.aws_db_instance.main`: replace (forced by `engine_version`), stateful, no prevent_destroy
- `aws_security_group_rule.ssh`: ingress 0.0.0.0/0 on 22

Unrequested changes / drift
- `aws_iam_role.ci`: update to `assume_role_policy`, not in this PR's diff (drift: changed outside Terraform)

Verdict: Do not apply / Apply after fix / Safe to apply: <one-line reason>
```

Keep the comment under 30 lines; put long lists in a collapsed `<details>` block.

## When to ask the user

- No plan file and no permission to run `plan` (it needs cloud credentials and state access): ask for `plan.json` or the CI plan output.
- A High replace whose cause is unclear from `replace_paths`: ask the author whether replacement was intended.
- Several workspaces or directories: ask which ones the PR applies to, and review each plan separately.

## Rules

- Never run `apply`, `destroy`, `state rm` or `import` as part of a review.
- Do not call a plan safe because the count of destroys is zero: replaces destroy too.
