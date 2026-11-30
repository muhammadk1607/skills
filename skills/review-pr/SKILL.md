---
name: review-pr
description: Review a teammate's PR (first pass or re-review) against its issue and the repo's standards, settle each judgement call with me, then post the verdict: request changes with a checklist, or approve.
disable-model-invocation: true
argument-hint: "<PR number>"
---

Review PR `$ARGUMENTS` as its reviewer. The output is a **verdict** posted on the PR: request changes with a **checklist** of agreed edits, or approve when nothing is left to change. Each step ends on its completion criterion; meet it before moving on.

## 1. Gather

- `gh pr view <n> --json number,title,body,author,baseRefName,headRefName,headRefOid,commits,files,closingIssuesReferences,reviewDecision,latestReviews`.
- Fetch the head locally without switching branches: `git fetch -q --force origin pull/<n>/head:pr-<n>`. The diff is `git diff <base>...pr-<n>`.
- Find the **spec**: an issue key in the PR body or commits (a Linear key like `TH-245` → Linear MCP `get_issue` + `list_comments`; a GitHub `#n` → `gh issue view`). If none is found, ask me where the spec is.
- **Re-review**: when I've already reviewed this PR, read my latest review body (`gh api repos/{owner}/{repo}/pulls/<n>/reviews`). Its checklist joins the spec, and the commits since that review are the ones to scrutinise (`git diff <reviewed-sha> pr-<n>`).

Done when: the diff is non-empty, the author's login is known, the spec text (with its comments) is in hand or I've said there is none, and on a re-review the previous checklist is in hand.

## 2. Two-axis review

Invoke `mattpocock-skills:code-review` with fixed point `<base>` and HEAD `pr-<n>`, passing the spec you fetched (plus the previous checklist on a re-review). Brief the sub-agents to read files with `git show pr-<n>:<path>`, since the working tree stays on the base. Brief the Spec sub-agent to search the whole codebase for every place the spec's requirement applies (e.g. "everywhere it is displayed"), not only the files in the diff, to check each claim in the PR body, and on a re-review to confirm each previous checklist item exactly. Tell both sub-agents which calls I already declined, so they stay settled.

In parallel, verify the branch yourself in a temporary worktree under the scratchpad (`git worktree add --detach <scratchpad>/pr<n>-wt pr-<n>`, symlink `node_modules` from the main checkout): run the test command from CLAUDE.md and the type-check, and run the type-check on the base too so you can tell new errors from existing ones. Note the compiler settings (e.g. `strictNullChecks`) that bound what a clean type-check proves. Remove the worktree when done.

When the two axes disagree on a fact, settle it yourself with a direct read of the code or migrations, and say which one was right.

Done when: both axis reports are presented separately, every disagreement between them is resolved with a cited file, your test and type-check results are reported against the base, and the one-line summary per axis is given.

## 3. Settle the judgement calls

A **judgement call** is any finding that is a suggestion rather than a hard violation: baseline smells, optional hardening, test coverage, wording of PR claims, and anything outside the diff the reviewers noticed. Collect every one.

Before asking, ground each option in the real code: read the file, the helper's signature, the generated types, so every preview is code that would actually compile and behave as described in this codebase.

Ask with `AskUserQuestion`, one question per judgement call (batch up to 4 per call; findings outside the diff go in their own question):
- Name the file and finding in the question so it stands alone.
- Put the option you recommend first, labelled "(Recommended)", with the reason in its description.
- Add a `preview` with the concrete code for each option that changes code.

End with a **verdict** question: approve, request changes, or comment only, recommending approve when no hard violation remains and every call so far is "leave", and request changes otherwise.

After my answers, re-check each chosen preview against the surrounding markup and runtime (RTL layout, nullability, alignment, types). If a chosen preview has a flaw, say so and give the corrected version; my choice is of the intent, not of the exact snippet. If the verdict conflicts with the other answers (approve while a change was chosen), point it out and ask which wins.

Done when: every judgement call and the verdict have a recorded decision, and each chosen change has been re-checked.

## 4. Checklist

Present a decisions table (call → decision, verdict last).

**Request changes**: the **checklist**: one `- [ ]` item per concrete edit, grouped by theme, each with `file:line`, the exact before/after or the code to write, and any follow-on edits the change forces (callers, types, tests). End with a **Verify** group: the test command from CLAUDE.md, the manual check that proves the fix, and a PR-description update for any claim the changes alter. List the calls decided as "not doing" separately so they are on record.

**Approve**: a ticked `- [x]` list of what you verified on the head SHA (each previous checklist item, tests, type-check against the base), plus any note I chose to pass on with no change asked. Say what merging deploys, per CLAUDE.md.

Done when: for request changes, someone who hasn't read this conversation could apply every item without asking a question; for approve, every verified item names its evidence.

## 5. Post

Write the review body to `<scratchpad>/pr<n>-review.md` and show it to me. When I say to post it, submit it as the PR's reviewer with the flag matching the verdict:

```
gh pr review <n> --request-changes --body-file <scratchpad>/pr<n>-review.md
gh pr review <n> --approve         --body-file <scratchpad>/pr<n>-review.md
gh pr review <n> --comment         --body-file <scratchpad>/pr<n>-review.md
```

The body opens with one line on whether the PR meets its spec, then the checklist (or the verified list), and leaves out the "not doing" list. Keep the reasoning a reviewer would otherwise ask about beside its item (e.g. why an attribute goes on a `<span>`). This review is addressed to the PR's author, so post it as is and leave their branch untouched.

Done when: `gh pr view <n> --json reviewDecision` shows the state matching the verdict (`CHANGES_REQUESTED` or `APPROVED`; a comment-only review leaves the previous decision), and I have the PR link.
