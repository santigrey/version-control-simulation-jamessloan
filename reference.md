# SBA 302 — Version Control Reference

Personal reference for the Version Control SBA. Built from the actual work, Aug 7 2026.
Repo: https://github.com/santigrey/version-control-simulation-jamessloan · PR #1

---

## The three concepts (say these out loud — this is what the KBA tests)

1. Fast-forward vs. three-way merge.
Footer wasn't really a merge — main was behind on the same line, so git just moved the
pointer forward. No new commit, no merge algorithm, no conflict possible. Header had
diverged from main by then (both branched off the same root, neither is an ancestor of the
other), so git had to genuinely combine the two versions. That combining is where a conflict
can surface. Short version: fast-forward = no merging happened; three-way = content had to
be combined.

2. Why a conflict happens.
It's NOT editing the same file. It's both branches changing the same lines since they split
— the same region relative to the common ancestor. The root commit had an empty <body>,
one insertion point, and both branches targeted that exact spot. Git saw base / header /
footer all disagreeing on one hunk, had no rule to pick, and handed it to me.

3. What a merge commit's two parents are.
Where I was standing (main, already fast-forwarded to footer) + what I pulled in (the header
branch). Both trace back to the root commit. The merge commit is the only commit with two
parents — it's the structural proof a merge happened.

---

## The three ps-lms lab bugs (and the fixes)

Bug 1 — no main to return to. Empty clone has no main yet, so checkout main fails.
FIX: make an initial commit on main first. That commit is also the common ancestor the conflict needs.

Bug 2 — conflict never happens as written. Lab has you edit a footer that isn't there and
never commit before switching. FIX: put each new section in the SAME region of the body on
each branch. Same-region edits off the shared base = guaranteed three-way conflict.

Bug 3 — empty PR. review/main cut from current main = "nothing to compare."
FIX: point review/main at the INITIAL commit so main is ahead and the diff is real.

---

## Command sequence

git init                          # verify main, not master
# initial commit on main (empty body) = common ancestor
git checkout -b feature/header    # add header, commit
git checkout main                 # CRITICAL: branch footer from main, not header
git checkout -b feature/footer    # add footer in SAME spot, commit
git checkout main
git merge feature/footer          # fast-forward
git merge feature/header          # CONFLICT — this is success
git diff --check                  # prints nothing = clean
git add index.html && git commit  # merge commit, two parents
git log --oneline --all --graph   # verify the diamond
gh repo create ... --push
git branch review/main <root-hash> && git push origin review/main
# open PR: base review/main, compare main

---

## Habits I'm drilling

- Check the branch before every commit: git branch --show-current
- Read command output against what I expected — don't let "looks right" skip the read
- A CONFLICT is git protecting both changes, not an error

---

## Submission — ONE file upload, ONE attempt

- One PDF: repo link + reflection + peer-review screenshot
- Don't click Start Assignment until the PDF is complete
- Peer-review evidence needs a classmate's PR — hold the upload until it exists
- Ask Kelly: confirm submission format, and how peer repos get shared
