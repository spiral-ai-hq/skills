---
name: teaching-review-comments
description: Writes code review comments for a junior or new author that explain why a change matters, not just what to change, with at most five comments, Blocking or Learning labels, a guiding question and one specific piece of praise. Use when the user says "help me review a junior's PR", "write mentoring review comments", "review this for a new hire", or "explain the feedback so they learn".
---

# Teaching review comments

Use this when the reviewer wants the review to teach the author, not only gate the merge.

## Inputs

- The diff and the PR description: `gh pr view <n> --json title,body,author,files` and `gh pr diff <n>`, or a pasted diff.
- What the author is learning (for example "first PR in the backend", "learning SQL", "our testing conventions"). If not stated, ask the reviewer once: "What is the author working on learning right now?" Proceed without it only if the reviewer says so.
- Optional: the team's style guide or `CONTRIBUTING.md`.

## Steps

1. **Read the description before the diff.** Note what the author meant to do. Judge the code against that intent first.
2. **Read the whole diff and list every issue you see**, privately, with file:line. Include correctness bugs, missing tests, error handling, naming, structure and style.
3. **Sort the list:**
   - **Blocking**: the code is wrong, unsafe, loses data, breaks an API contract, or has no test for new behaviour the team requires tests for.
   - **Learning**: works, but a better pattern exists that the author will reuse.
   - **Nit**: formatting, naming, typos, import order.
4. **Pick at most five comments.** All Blocking issues come first (if there are more than five Blocking issues, the PR needs a conversation, not comments: say so to the reviewer and suggest pairing). Fill the rest with the Learning items that teach the most transferable idea, preferring ones tied to what the author is learning. Drop the rest.
5. **Batch all nits into one line** in the summary (for example "Nits: trailing whitespace in `api.ts`, `getData` → `fetchInvoices` for clarity"). If a formatter or linter would catch them, name the command (`npm run lint -- --fix`, `ruff format`, `gofmt -w`) instead of listing them.
6. **Write each comment in this shape:**
   - **What I saw**: `path/to/file.ext:LINE`, a plain description of the code, no judgment words ("sloppy", "obviously", "just").
   - **Why it matters**: the concrete failure it causes: the input, the result, who notices. For example "If `items` is empty, `items[0].unitAmount` throws and the checkout page returns 500."
   - **Question**: one question that leads the author to the fix without handing it over: "What should this return when the list is empty?"
   - **See**: one link to a file or doc that shows the preferred pattern, from this repo where possible (find it with `rg -n "<pattern>"` or `git log -S "<pattern>" --oneline`). Prefer a permalink with a commit SHA. If nothing in the repo shows it, link the official doc for the language or framework, never a made-up URL.
7. **Label each comment** `Blocking` or `Learning` at its start. A Blocking comment states that it must change before merge; never phrase it as optional ("maybe consider", "if you have time"). A Learning comment says plainly that it does not block.
8. **Find one specific thing done well**, tied to a line in the diff: a clear test name, a careful edge case, a good commit split. Name the line and why it is good. Not "nice work overall".
9. **Check tone.** Read each comment as the author. Use "we" for team conventions, "I" for your opinion. Remove sarcasm, rhetorical questions and "why didn't you". Keep each comment under about 80 words.

## When the reviewer pushes back

- "Just tell them the fix": give the fix in a collapsed `<details>` block under the question, so the author can try first.
- "There are more than five real issues": keep five comments, list the rest as a follow-up checklist for a later PR or a pairing session.

## Output

Give the reviewer the comments ready to paste, one per inline location, then the summary comment.

```
**Blocking** · `src/billing/invoice.ts:42`
What I saw: `items[0].unitAmount` is read without checking `items` has entries.
Why it matters: an order with no line items (possible after a full refund) throws here, and the invoice job retries forever.
Question: what should `totalFor()` return for an empty order, and where would you test that?
See: `src/billing/credit-note.ts:18` handles the same case.
```

```
**Learning** (not blocking) · `src/billing/invoice.ts:77`
...
```

Summary comment:

```
Thanks for this. <one-sentence restatement of what the PR does>.

Must change before merge: <n> Blocking comments (lines 42, 63).
To learn from, not blocking: <n> Learning comments.
Nits: <one line>.

What worked well: `src/billing/invoice.test.ts:12`, the test name `returns zero for a fully refunded order` says exactly what is guaranteed; that is the pattern we want everywhere.
```

If posting through GitHub CLI, the reviewer can submit the summary with `gh pr review <n> --request-changes --body-file summary.md` (or `--comment` when nothing is Blocking). Inline comments are posted in the GitHub UI or with `gh api repos/<owner>/<repo>/pulls/<n>/comments -f body=... -f commit_id=<sha> -f path=<file> -F line=<n> -f side=RIGHT`.
