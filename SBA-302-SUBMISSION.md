# SBA 302 — Version Control

**James Sloan**
UCI 3052 Python Essentials (2026-CAX-192) · Module 302, Lesson 6

---

## 1. GitHub Repository Link

**Repository:** https://github.com/santigrey/version-control-simulation-jamessloan
*(Public — no access request needed.)*

**Pull Request:** https://github.com/santigrey/version-control-simulation-jamessloan/pull/1
*"Add header and footer sections with merge conflict resolution"* — `main` → `review/main`

**Branches:** `main` · `feature/header` · `feature/footer` · `review/main`

---

## 2. Project Reflection

This project simulated a real branch-based Git workflow from an empty repository through a resolved merge conflict and a pull request.

**Creating and managing branches.** I began with an initial commit on `main` holding a bare HTML skeleton. That first commit became the common ancestor for everything that followed and guaranteed I always had a `main` to return to. I then created `feature/header` off `main`, and deliberately switched back to `main` before creating `feature/footer`, so the two branches were siblings off the same ancestor rather than one stacked on the other. I confirmed this with `git log --oneline --all --graph`, which showed both branches forking from the root. Checking `git branch --show-current` before each commit became a habit, since committing to the wrong branch is an easy and costly mistake.

**Handling the merge conflict.** Both branches edited the same region of `index.html`, so a conflict was inevitable. Merging `feature/footer` into `main` fast-forwarded cleanly because `main` had not moved. Merging `feature/header` could not fast-forward: `main` had advanced, forcing a three-way merge, and Git reported a conflict. I read the markers to see which side was which, then resolved it by authoring the correct file rather than accepting a side blindly, keeping both sections and ordering them semantically with header above footer. I ran `git diff --check` to confirm no markers survived before committing, producing a merge commit with two parents.

**How the pull request supported quality and collaboration.** I pushed to GitHub and opened a pull request so the changes could be reviewed as a unit. Writing a clear description forced me to articulate what changed and why, which is what a reviewer needs. The PR turns a merge from a private action into a visible checkpoint where a teammate can comment, request changes, or approve, so nothing lands on the target branch without review. That gate is what keeps quality consistent and knowledge shared across a team.

*(326 words)*

---

## 3. Peer Review Evidence

> ### ⚠️ TO COMPLETE BEFORE SUBMITTING
>
> Replace this block once you have reviewed a classmate's pull request.
> Use `SBA-302-peer-review-checklist.md` for what to look for and how to comment.
> **Delete this warning box before exporting.**

**Peer reviewed:** `[classmate name]`
**Their pull request:** `[PR URL]`
**Link to my review:** `[review permalink — click the timestamp on your review event]`
**Review outcome:** `[Approved / Requested changes]`

**Screenshot:**

`[Insert screenshot of the PR Conversation tab showing your username, review state, and comments]`

**Description of my review:**

`[2–3 sentences: what you examined (branch structure, merge history, resolved index.html), what you found, and what you concluded. Name at least one specific observation you left as an inline comment.]`

---

## Submission Notes

- Canvas: **one file upload, one attempt** — export this document to PDF once Section 3 is filled in.
- Do not click **Start Assignment** until the PDF is complete.
- Verify the repository is still public before submitting.
