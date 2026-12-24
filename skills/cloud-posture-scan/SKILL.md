---
name: cloud-posture-scan
description: Runs a cloud security posture scan with Prowler or ScoutSuite against an AWS, Microsoft Azure or Google Cloud account the user owns or is authorized to assess, using read-only credentials, then turns the findings into a prioritized fix list with owners. Use when someone asks for a cloud security audit, a CSPM scan, a CIS benchmark check, to run Prowler or ScoutSuite, to review AWS, Azure or GCP misconfigurations, or to make sense of a Prowler or ScoutSuite report.
---

# Cloud Posture Scan with Prowler or ScoutSuite

Scans a cloud account for misconfigurations with read-only access and produces a fix list people can act on.

## When to use / When not to use

- Use for: accounts, subscriptions or projects the user owns or has written permission to assess.
- Do not use against any account without that authorization. Scanning someone else's cloud account is not allowed.
- Not for: penetration testing, exploiting findings, or runtime threat detection.

## Before you start

- Confirm in writing who owns the account and that the user is authorized to scan it. Note the account IDs, subscriptions or projects in scope.
- Pick the tool. Prowler is actively developed and covers AWS, Azure, Google Cloud, Kubernetes and more, with compliance framework mappings. ScoutSuite covers AWS, Azure and Google Cloud with an HTML report but has seen slower development; check its repository's recent activity before choosing it.
- Check the installed version (`prowler --version`). Flags and provider names change between major versions; run `prowler --help` and `prowler <provider> --help`, or read the Prowler docs, before building a command.
- Use read-only credentials:
  - AWS: the AWS managed policies `SecurityAudit` and `ViewOnlyAccess` on a dedicated role. Prowler's docs list any extra read permissions it needs.
  - Azure: `Reader` and `Security Reader` at the scope to scan, plus any Microsoft Entra ID read permissions the tool's docs list.
  - Google Cloud: `Viewer` and `Security Reviewer` on the project, folder or organization.
- Use short-lived credentials (SSO, assumed role, `az login`, `gcloud auth`) rather than long-lived keys. Never paste credentials into chat.

## Workflow

1. **Install in an isolated environment.**
   ```bash
   python3 -m venv .venv && . .venv/bin/activate
   pip install prowler        # or: pip install scoutsuite
   ```
   Prowler also ships a container image; see its docs.
2. **Run the scan.** Typical commands (confirm flags with `--help` for your version):
   ```bash
   # Prowler
   prowler aws --profile audit-readonly --output-formats csv json-ocsf html --output-directory ./prowler-out
   prowler azure --az-cli-auth --output-directory ./prowler-out
   prowler gcp --output-directory ./prowler-out   # uses gcloud application default credentials; limit projects per --help
   # Optional: filter by compliance framework; list them with: prowler aws --list-compliance
   # ScoutSuite
   scout aws --profile audit-readonly
   scout azure --cli
   scout gcp --user-account --project-id my-project
   ```
   Large organizations can take a long time; scope to the regions or subscriptions agreed on.
3. **Protect the output.** Reports name resources, IPs, users and sometimes data from configuration. Keep them local or in an access-controlled place; do not upload them to third-party tools or public links.
4. **Triage.** Load the CSV or JSON. For each failed check record: check ID, severity, service, resource, region, account.
   - Drop or mark false positives with a reason (for example a bucket meant to be public for a website).
   - Group by root cause, not by resource: one missing account-level setting can produce hundreds of findings.
5. **Prioritize.** Rank by exposure and impact, not severity label alone:
   1. Public exposure of data or admin surfaces (public storage, open management ports to 0.0.0.0/0, public database endpoints).
   2. Identity: root or global admin without MFA, unused or old access keys, wildcard admin policies, missing MFA for users.
   3. Logging and detection off: CloudTrail, Azure activity log export, Cloud Audit Logs, threat detection services.
   4. Encryption and backup gaps.
   5. Hygiene and best-practice items.
6. **Write fixes.** For each group: what is wrong, why it matters, the fix (console steps or infrastructure-as-code change), effort, and owner. Prefer fixing in Terraform, CloudFormation, Bicep or the team's IaC so the fix sticks.
7. **Plan the rescan.** After fixes, rerun the same command and compare. Prowler can mute accepted findings with a mutelist; check its docs for the file format.

## Checks / Common mistakes

- Running with admin credentials; use read-only roles.
- Scanning only one region when resources live in several.
- Treating "high" as urgent without checking exposure.
- Fixing in the console while IaC reverts it on the next deploy.
- Making changes to the account during the scan. This skill only reads; the user applies fixes through their change process.
- Results are a configuration review, not a guarantee of security; a qualified security professional should review high-risk findings and the remediation plan.

## Output

- Scope and authorization note (accounts, date, tool and version, credentials type).
- Summary counts by severity and service.
- Prioritized fix list grouped by root cause, with owner, effort and the exact fix.
- Accepted risks and false positives with reasons.
- Rescan command and date.
