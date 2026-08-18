# SBA 302 — Peer Review Checklist
### For reviewing a classmate's PR (personal reference — not submitted)
**James Sloan · Module 302**

> The rubric's top band for Pull Requests requires **"detailed comments."** A single "Looks good!"
> does not clear it. Aim for 3–5 specific, located comments plus one summary — 10 minutes of work.

---

## 1. Before you comment — read the structure

Open their PR, then the **Files changed** and **Commits** tabs. Four questions answer almost everything:

**Is there a common ancestor?**
Their history should start with an initial commit that both feature branches descend from. If the
first commit already contains the header, the branches weren't siblings.

**Are the branches siblings or stacked?**
On the Commits tab, look for a fork. If `feature/footer` contains the header commit in its history,
it was cut from `feature/header` instead of `main` — the most common mistake in this lab, and the
reason some people never hit a conflict.

**Is there a real merge commit?**
A merge commit has two parents. If the history is a straight line with no fork-and-rejoin, every
merge was a fast-forward and no conflict was ever resolved.

**Did any conflict markers survive?**
Search the diff for `<<<<<<<`, `=======`, `>>>>>>>`. Leftover markers are the single highest-value
thing you can catch — they break the file and are easy to miss.

---

## 2. Then read the content

- **Commit messages** — descriptive and present-tense-ish, or `update`, `fix`, `asdf`?
- **`index.html` validity** — `<!DOCTYPE html>`, `lang` attribute, `<head>` with `<meta charset>`, header and footer both inside `<body>`, tags closed.
- **Semantic ordering** — header at the top of the body, footer at the bottom. If the resolution left
  the footer above the header, the conflict was resolved mechanically rather than thoughtfully.
- **PR description** — does it explain what changed and why, or is it empty?
- **Both sections survived** — resolving by "accept mine" silently deletes the other branch's work.
  If only the header or only the footer is present, that happened.

---

## 3. Leaving the comments

Use **inline comments** on specific lines (click the `+` next to a line in Files changed), not just
one blob at the bottom. Inline comments are what "detailed" looks like to a grader.

Adapt these — don't paste them verbatim:

**Positive and specific** (always include at least one)
> "Good call putting the initial commit on `main` before branching — that's what gives the three-way
> merge a common ancestor to work from."

**Structural observation**
> "Your commit graph shows a clean fork and rejoin at `<hash>`, so this was a genuine three-way merge
> rather than a fast-forward. The two-parent merge commit is the proof."

**A real catch** (if you find one)
> "Line 12 still has a `=======` conflict marker — that'll render as literal text in the browser.
> Worth removing and amending the merge commit."

> "`feature/footer` looks like it was branched from `feature/header` rather than `main` — its history
> already includes the header commit. That's why the merge fast-forwarded instead of conflicting."

**A question, not a demand** (reads as collaboration, which is what the module is about)
> "Curious how you decided the ordering when resolving — did you keep both sections deliberately, or
> take one side?"

**Improvement suggestion**
> "The commit message `update` doesn't say what changed. Something like `Add footer section to
> index.html` makes the history readable without opening the diff."

---

## 4. Submit the review properly

Click **Review changes** (top right of Files changed), write a summary, then pick one:

- **Approve** — work is correct. Still leave the inline comments; approval alone is thin evidence.
- **Request changes** — you found something real, like surviving conflict markers.
- ~~Comment~~ — avoid. Neither approve nor request changes reads as a weaker review.

Summary template:

> "Reviewed the branch structure, merge history, and resolved `index.html`. The fork-and-rejoin at
> `<hash>` confirms a real three-way merge with both sections preserved, and the commit messages are
> descriptive. Left two inline notes: one on `<thing>`, one suggesting `<thing>`. Approving."

---

## 5. Capture the evidence

Deliverable 3 needs a screenshot **or** link plus a brief description.

- **Screenshot** the PR's Conversation tab showing your username, your review state
  ("santigrey approved these changes" / "requested changes"), and your comments visible.
  Make sure your username is legible — that's what proves it was you.
- **Also grab the direct link** to your review: on the review event, click the timestamp → copy URL.
  A link plus a screenshot is stronger than either alone.
- **Write 2–3 sentences** describing what you reviewed and what you concluded. Paste both into the
  submission document.

---

## 6. Quick pass — 10 minutes

1. Open PR → Commits tab → is there a fork? ▢
2. Files changed → search for `<<<<<<<` ▢
3. Both header and footer present in `<body>`? ▢
4. Header above footer? ▢
5. Commit messages descriptive? ▢
6. Leave 3–5 inline comments, at least one positive ▢
7. Review changes → summary → Approve or Request changes ▢
8. Screenshot + copy review link ▢
9. Write the 2–3 sentence description ▢
10. Paste into `SBA-302-SUBMISSION.md` ▢
