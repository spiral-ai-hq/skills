---
name: release-notes
description: Drafts customer-facing release notes and changelogs from merged pull requests, commits and closed tickets, by collecting changes between two tags or dates with git and the GitHub CLI (gh pr list, gh release), filtering out internal work, grouping into New, Improved and Fixed sections, and rewriting engineering titles into plain user benefits. Use when someone asks to "write release notes", "draft the changelog for v2.4", "summarize what shipped this sprint for customers", "turn these PRs into release notes", or set up release.yml categories for GitHub generated notes.
---

# Release Notes

Turn a list of merged changes into release notes customers can read in a minute.

## When to use
- A version, sprint or month of changes needs a customer-facing summary.
- Setting up a repeatable changelog process.

## When not to use
- Internal engineering changelogs only (simpler: generated notes may be enough).
- Security advisories; those follow the security team's disclosure process.

## Before you start
Ask for:
1. The range: two tags (`v2.3.0..v2.4.0`), a date range, or a milestone or sprint.
2. Sources: GitHub or GitLab repo(s), and the ticket tracker (Jira, Linear, Asana) with the done filter.
3. Audience (end users, admins, developers) and channel (in-app, email, docs changelog, app store "What's new").
4. House style: past examples, tone, whether to credit contributors, and how features behind flags are handled.

## Workflow
1. **Collect PRs.**
   ```bash
   gh pr list --state merged --base main \
     --search "merged:2026-11-01..2026-11-30" \
     --json number,title,labels,author,mergedAt,body,url --limit 500 > prs.json
   ```
   Or between tags: `git log v2.3.0..v2.4.0 --merges --pretty='%h %s'` (squash-merge repos: drop `--merges`).
2. **Collect tickets** closed in the same window from the tracker's export or API, with their linked PRs.
3. **Join and de-duplicate.** One customer-facing item can span several PRs and tickets; merge them.
4. **Filter out** refactors, CI, dependency bumps, tests, internal tools, and features still behind a flag that is off for customers. Keep a list of what was excluded and why.
5. **Classify** into New, Improved, Fixed, and (if any) Deprecated or Breaking changes. Use PR labels where they exist; otherwise read the PR description.
6. **Rewrite** each item as a user benefit in one sentence: what the user can now do, where, and for whom. Example: "Filter invoices by due date on the Invoices page." not "Add dueDate filter to InvoiceQuery".
7. **Breaking changes and migrations** get their own section with the exact steps and a date.
8. **Link** to docs or help articles; add screenshots for major features if the channel supports them.
9. **Verify** each item with the PR author or product owner when the impact is unclear, and check the feature is on in production.
10. **Optional automation:** GitHub can generate notes (`gh release create v2.4.0 --generate-notes`) grouped by a `.github/release.yml`:
    ```yaml
    changelog:
      exclude:
        labels: [internal, chore]
      categories:
        - title: New
          labels: [feature]
        - title: Fixed
          labels: [bug]
        - title: Other changes
          labels: ["*"]
    ```
    Use the generated list as raw input, then rewrite for customers.

## Checks / Common mistakes
- Do not list unreleased or flagged-off features.
- Do not leak internal names, customer names, ticket IDs or security details.
- Consistent tense and voice; one sentence per item where possible.
- Version number and date are correct; match the actual tag.
- Follow a format such as Keep a Changelog for a docs changelog file if the team uses one.

## Output
1. Release notes in the requested format (Markdown by default) with sections New, Improved, Fixed, Breaking changes.
2. A short "excluded" list with reasons, for the reviewer.
3. Open questions for PR authors or product owners.
