# SBA 302 — Version Control
### Assignment reference · assessment spec + as-built record
**UCI 3052 Python Essentials (2026-CAX-192) · Module 302, Lesson 6**
Canvas: `/courses/3581/assignments/680367` · Spec: `ps-lms.vercel.app/curriculum/se/302/sba`
Repo: https://github.com/santigrey/version-control-simulation-jamessloan · PR #1

> Companion docs in this folder: [`reference.md`](reference.md) — the three concepts and why they work.
> [`reflection.md`](reflection.md) — the 300-word deliverable. [`KBA-ref.md`](KBA-ref.md) — full Git/GitHub guide.

---

## 1. What the assessment is

Apply the Version Control module in a real-world Git project simulation: manage branches, handle
merge conflicts, submit pull requests, and collaborate through GitHub. The final deliverable is the
repository link plus a reflection on the steps followed.

| | |
|---|---|
| Time allotment | 2 hours |
| Canvas points | 60 |
| Submission type | File upload |
| Attempts allowed | **1** |
| Due date | No due date set in Canvas |

> ⚠️ **One attempt, one file.** Everything — repo link, reflection, peer-review evidence — goes into a
> single upload. Don't click **Start Assignment** until that file is finished.

> ⚠️ **Points mismatch.** The ps-lms rubric totals 100 (five criteria × 20). Canvas lists the assignment
> at 60 points. Ask Kelly which one governs the grade.

---

## 2. The four parts, as written

### Part 1 — Set up the repository
- Create a new GitHub repo named `version-control-simulation-[yourname]`.
- **Do not** initialize with a README or any other file — that happens locally.
- Clone it: `git clone https://github.com/your-username/version-control-simulation-[yourname].git`

### Part 2 — Create and manage branches
- `git checkout -b feature/header`
- Create `index.html` with a basic HTML structure and a header.
- `git add index.html` → `git commit -m "Added header section to index.html"`
- `git checkout main`

### Part 3 — Simulate a merge conflict
- `git checkout -b feature/footer`
- Add a footer element at the bottom of `index.html`; stage and commit.
- Switch back to `feature/header` and modify the footer section to simulate a conflict.
- `git checkout main` → `git merge feature/footer`
- `git merge feature/header` → conflict.
- Resolve, `git status` to confirm, then `git add index.html` → `git commit`.

### Part 4 — Pull request and peer review
- `git push origin main`
- Open a PR from `main` into a new branch `review/main`, with a description of the changes.
- Find a peer's repo (shared through Canvas), review their PR, comment, and approve or request changes.

---

## 3. Three places the written lab breaks — and the fixes

The spec above does not produce a working result if followed literally. Each fix is what the repo
actually does.

**Bug 1 — there is no `main` to return to.**
A clone of an uninitialized repo has no commits and therefore no `main` branch, so the
`git checkout main` at the end of Part 2 fails.
→ **Fix:** make an initial commit on `main` first. That commit doubles as the common ancestor the
conflict requires (`cee3ebe Initial commit with basic HTML structure`).

**Bug 2 — the conflict never happens as written.**
Part 3 has you edit a footer that doesn't exist on `feature/header`, and never commit before
switching. It also branches `feature/footer` from wherever you're standing.
→ **Fix:** branch `feature/footer` from `main`, not from `feature/header`, and put each new section in
the **same region** of `<body>`. Same-region edits off a shared base is what guarantees a
three-way conflict.

**Bug 3 — the pull request is empty.**
Cutting `review/main` from current `main` gives GitHub nothing to compare — "there isn't anything
to compare."
→ **Fix:** point `review/main` at the **initial** commit so `main` is genuinely ahead and the diff is real.

---

## 4. As-built command sequence

```bash
git init                                  # confirm the default branch is main, not master
# create index.html with an empty <body>, then:
git add index.html && git commit -m "Initial commit with basic HTML structure"

git checkout -b feature/header            # add <header> inside <body>, commit
git checkout main                         # CRITICAL — branch footer from main, not header
git checkout -b feature/footer            # add <footer> in the SAME spot, commit

git checkout main
git merge feature/footer                  # fast-forward — no merge commit
git merge feature/header                  # CONFLICT — this is the success condition

# resolve index.html by hand, then:
git diff --check                          # prints nothing = no leftover markers
git add index.html && git commit          # merge commit, two parents
git log --oneline --all --graph           # verify the diamond

gh repo create version-control-simulation-jamessloan --public --source=. --push
git branch review/main cee3ebe            # point at the ROOT commit
git push origin review/main
# open the PR on GitHub: base review/main, compare main
```

### Resulting history

```
* da3b3e5  Add SBA reflection
* 78fd0e5  Add SBA reference notes
*   49f82f9  Merged feature/header, resolved conflict between header and footer
|\
| * 2a0e70a  Added header section to index.html
* | 95868ee  Added footer section to index.html
|/
* cee3ebe  Initial commit with basic HTML structure
```

`49f82f9` is the only commit with two parents. That is the structural proof a real merge happened —
`95868ee` was a fast-forward and left no commit of its own.

---

## 5. Deliverables

Submitted through Canvas as one file upload:

1. **GitHub repository link** — publicly accessible, or with instructor permissions granted.
2. **Project reflection** — ~300 words covering: the steps taken to create and manage branches, how
   the merge conflict was handled, and how the pull request process supported code quality and
   collaboration.
3. **Peer review evidence** — screenshot or link showing a review of a peer's PR, plus a brief
   description of the review (comments, approval, or requested changes).

> Peer-review evidence depends on a classmate's PR existing. Hold the upload until it does.

---

## 6. Rubric

Five criteria, 20 points each. Bands: Excellent 18–20 · Good 14–17 · Satisfactory 10–13 ·
Needs Improvement 1–9.

| Criterion | Excellent (18–20) |
|---|---|
| **Repository setup** | Correctly set up with appropriate naming conventions and well-organized structure. |
| **Branching and merging** | Correctly creates and manages branches, resolves conflicts effectively, clear descriptive commit messages. |
| **Pull requests** | Created correctly, with clear descriptions, peer review evidence, and detailed comments. |
| **Reflection** | In-depth insight into the workflow — challenges faced, solutions implemented, key takeaways. |
| **Overall project quality** | Well-executed, meets all requirements, demonstrates strong understanding of Git and version control best practices. |

Total: ___ / 100

The gap between bands is mostly *evidence and description*, not mechanics — a correct repo with vague
commit messages and a thin PR description lands in "Good," not "Excellent."

---

## 7. Habits this assessment is drilling

- Check the branch before every commit: `git branch --show-current`
- Read command output against what you expected — don't let "looks right" skip the read
- A `CONFLICT` is Git protecting both changes, not an error
- A new branch starts from wherever you are standing — `git checkout main` first
