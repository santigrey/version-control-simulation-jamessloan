# SBA 302 — Talking Points
### Speaking guide for defending the Version Control SBA
**James Sloan · UCI 3052 Python Essentials · Module 302**
Repo: https://github.com/santigrey/version-control-simulation-jamessloan · PR #1

> Companions: [`SBA-302-version-control-reference.md`](SBA-302-version-control-reference.md) — spec and rubric.
> [`reference.md`](reference.md) — concept notes. [`reflection.md`](reflection.md) — the written deliverable.

---

## 1. The 30-second version

> "I built a repo from empty, made two sibling feature branches off a shared initial commit, and
> merged them both into `main`. The first merge fast-forwarded; the second couldn't, because `main`
> had moved — so Git ran a three-way merge and hit a conflict on the same region of `index.html`.
> I resolved it by hand, kept both sections, verified with `git diff --check`, and committed. That
> produced the merge commit with two parents. Then I pushed and opened a PR against a `review/main`
> branch pinned at the root commit, so the full diff is reviewable."

If you say nothing else, say that. It hits every rubric criterion in one breath.

---

## 2. Walk-through narrative (the order to tell it in)

**Start with the ancestor.** "I made an initial commit on `main` with a bare HTML skeleton first. That
does two jobs: it gives me a `main` to return to, and it becomes the common ancestor that a
three-way merge needs. Without it there's nothing for Git to compare against."

**Then the two branches.** "I cut `feature/header` off `main`, added the header, committed. Then —
this is the part that matters — I switched back to `main` *before* creating `feature/footer`. A new
branch starts from wherever you're standing. If I'd branched footer off header, footer would already
contain the header and there'd be no conflict to resolve."

**Then the two merges, and why they behaved differently.** "Merging `feature/footer` into `main` was a
fast-forward — `main` hadn't moved, so Git just slid the pointer forward. No merge commit, no
algorithm, no conflict possible. Merging `feature/header` after that couldn't fast-forward, because
`main` had advanced and neither branch was an ancestor of the other. That's a genuine three-way
merge, and that's where the conflict surfaced."

**Then the resolution.** "Both branches had edited the same region of the empty `<body>`. Git saw base,
header, and footer all disagreeing about one hunk, had no rule to pick a winner, and handed it to
me. I read the markers to see which side was which, then authored the correct file rather than
clicking 'accept theirs' — kept both sections, ordered them semantically with header above footer.
`git diff --check` confirmed no markers survived, then I committed."

**Then the PR.** "I pushed `main` and opened a PR. I pointed `review/main` at the initial commit so
`main` is genuinely ahead and the diff shows the whole story — header, footer, and the merge. If
you cut the review branch from current `main`, GitHub says there's nothing to compare."

---

## 3. Likely questions, and the answers

**"What's the difference between a fast-forward and a three-way merge?"**
Fast-forward means no merging actually happened — the target branch was strictly behind, so Git
moved the pointer. Three-way means content had to be combined: Git looks at the common ancestor and
both tips, and reconciles them. Only the second kind can conflict, and only the second kind creates a
merge commit.

**"Why did the conflict happen?"**
Not because both branches touched the same file — that alone is fine, Git merges different regions
cleanly. It happened because both branches changed the *same lines relative to the common ancestor*.
The root commit had an empty `<body>` with one insertion point, and both branches targeted that exact
spot.

**"What are the two parents of your merge commit?"**
Where I was standing — `main`, already fast-forwarded to the footer commit — and what I pulled in,
`feature/header`. Both trace back to the root. The merge commit is the only commit in the history with
two parents, which is the structural proof a real merge happened.

**"How did you know the conflict was fully resolved?"**
`git status` showed nothing unmerged, and `git diff --check` printed nothing — that's the check for
leftover conflict markers. Then the commit succeeded.

**"Why not just use a GUI 'accept incoming' button?"**
Because neither side was correct on its own. The right file has both sections. Accepting a side
would have silently deleted the other branch's work — which is exactly the failure a conflict exists
to prevent.

**"What does a conflict actually mean?"**
It's Git protecting both changes, not an error. Git is saying: two people changed the same thing,
I won't guess, you decide.

**"Why the `review/main` branch?"**
The assignment asks for a PR from `main` into `review/main`. If you create `review/main` from current
`main` they're identical and the PR is empty. Pinning it at the root commit makes the diff real.

**"What would you do differently on a real team?"**
Push the feature branches and open a PR per feature into `main`, rather than merging locally and
PR-ing after the fact. Merging locally means the review happens after the decision was already made.

---

## 4. Show, don't just tell

Have these ready on screen. Each one answers a rubric criterion visually.

**The commit graph** — `git log --oneline --all --graph`

```
*   49f82f9  Merged feature/header, resolved conflict between header and footer
|\
| * 2a0e70a  Added header section to index.html
* | 95868ee  Added footer section to index.html
|/
* cee3ebe  Initial commit with basic HTML structure
```

Point at the diamond. "That fork-and-rejoin shape is the whole assignment. `49f82f9` is the only
commit with two parents."

**Two parents, proven** — `git log -1 --pretty=%P 49f82f9` prints two hashes.

**Branches are siblings, not stacked** — `git merge-base feature/header feature/footer` returns
`cee3ebe`, the root. That's the evidence they branched from the same place.

**The PR description** on GitHub — it already narrates the conflict and the resolution.

---

## 5. Vocabulary to use precisely

| Say this | Not this |
|---|---|
| common ancestor / merge base | "the original" |
| fast-forward | "it merged automatically" |
| three-way merge | "a real merge" |
| the same region / hunk | "the same file" |
| merge commit with two parents | "the merge" |
| working directory → staging area → repository | "saved it" |

Getting these right is most of the difference between a "Good" and an "Excellent" verbal answer.

---

## 6. Honest notes — where the lab spec is wrong

Worth raising if asked, because it shows you understood rather than followed.

1. **No `main` to return to.** Part 2 ends with `git checkout main`, but a clone of an uninitialized
   repo has no commits and no `main`. Fixed with an initial commit.
2. **The conflict never fires as written.** Part 3 has you edit a footer that doesn't exist on the
   header branch, and never commit before switching. Fixed by branching both features off `main` and
   editing the same region.
3. **The PR is empty as written.** `review/main` cut from current `main` gives GitHub nothing to
   compare. Fixed by pinning it at the root commit.

Frame it as diagnosis, not complaint: "Following it literally produces zero conflicts, so the lesson
disappears. Here's what I changed and why."

---

## 7. If you get stuck

- Don't guess at a hash or a flag — say "let me check" and run the command.
- If asked something you didn't do, say so, then say what you'd do. "I didn't push the feature
  branches; on a team I would, so the branch structure is visible to reviewers."
- Bring every answer back to the ancestor. Almost every question in this module resolves to
  "what was the common ancestor, and did the branches diverge from it?"
