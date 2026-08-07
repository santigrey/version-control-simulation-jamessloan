# SBA 302 — Version Control Reflection

**James Sloan**

This project simulated a real branch-based Git workflow from an empty repository through a resolved merge conflict and a pull request.

**Creating and managing branches.** I began with an initial commit on `main` holding a bare HTML skeleton. That first commit became the common ancestor for everything that followed and guaranteed I always had a `main` to return to. I then created `feature/header` off `main`, and deliberately switched back to `main` before creating `feature/footer`, so the two branches were siblings off the same ancestor rather than one stacked on the other. I confirmed this with `git log --oneline --all --graph`, which showed both branches forking from the root. Checking `git branch --show-current` before each commit became a habit, since committing to the wrong branch is an easy and costly mistake.

**Handling the merge conflict.** Both branches edited the same region of `index.html`, so a conflict was inevitable. Merging `feature/footer` into `main` fast-forwarded cleanly because `main` had not moved. Merging `feature/header` could not fast-forward: `main` had advanced, forcing a three-way merge, and Git reported a conflict. I read the markers to see which side was which, then resolved it by authoring the correct file rather than accepting a side blindly, keeping both sections and ordering them semantically with header above footer. I ran `git diff --check` to confirm no markers survived before committing, producing a merge commit with two parents.

**How the pull request supported quality and collaboration.** I pushed to GitHub and opened a pull request so the changes could be reviewed as a unit. Writing a clear description forced me to articulate what changed and why, which is what a reviewer needs. The PR turns a merge from a private action into a visible checkpoint where a teammate can comment, request changes, or approve, so nothing lands on the target branch without review. That gate is what keeps quality consistent and knowledge shared across a team.
