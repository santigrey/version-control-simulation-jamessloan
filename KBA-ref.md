Git & GitHub — Reference Guide
1. Core Concepts

Git is a distributed version control system. Every clone is a complete repository — full history, all branches. You can commit, branch, diff, and read history with no network. GitHub feels central, but that's convention: it's just the clone everyone agreed to treat as canonical.

.git/ holds the entire repository:

Path	Contents
objects/	every commit, tree, and blob — the object database
refs/	branch and tag pointers
HEAD	pointer to the current branch reference
index	the staging area
config	repo-local configuration

Delete .git/ and you have a plain folder with no history. Your source code lives in the working tree, alongside .git/, not inside it.

The Three Trees

Nearly every Git command moves data between these three:

working directory  --git add-->  staging area (index)  --git commit-->  local repo (HEAD)

Then git push sends local repo → remote. Understanding which pair a command touches explains add, commit, reset, and diff all at once.

HEAD

.git/HEAD is normally a symbolic ref — a text file containing ref: refs/heads/main. It points at a branch, and the branch points at a commit. One level of indirection.

That indirection is why branches advance automatically: when you commit, HEAD doesn't change — the branch it points to moves forward.

Detached HEAD: check out a raw SHA or tag and HEAD holds a commit hash directly, with no branch in between. Commits made there belong to no branch and become unreachable when you switch away. Recoverable via git reflog.

2. Setup & Configuration
bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

Config scopes, in increasing precedence:

Scope	File	Applies to
--system	/etc/gitconfig	all users on the machine
--global	~/.gitconfig	your user account
--local	.git/config	that repo only (default)

Local beats global beats system. Set a personal email globally, then override inside work repos:

bash
git config user.email work@company.com

Debug attribution problems with:

bash
git config --list --show-origin

Prints every setting and the file it came from.

These values are not authentication. Nothing verifies them — you can set user.email to anyone's address. Real identity verification requires GPG or SSH commit signing. Commit authorship is a label, not a credential.

Useful defaults
bash
git config --global pull.rebase true
git config --global alias.lg "log --graph --oneline --decorate --all"
3. Everyday Workflow
Command	Does	Direction
git add	stages changes	working dir → index
git commit	records a snapshot + message	index → local repo
git push	publishes commits	local → remote
git pull	fetch + integrate	remote → local
git status	which files changed, what state	—
git diff	what changed inside files	—
git log	commit history	—

git commit is entirely local. Nothing leaves your machine until you push. Commit on a plane with no wifi — works fine.

Commit only captures what's staged. Modify five files, git add two, commit — the other three stay uncommitted. git commit -am "msg" stages all tracked modified files, but skips untracked files. New files always need explicit git add.

git push -u origin feature creates the remote branch if absent and sets up tracking. After that, bare push/pull know where to go.

Push fails if the remote has commits you don't. That's a guardrail, not a bug — pull, integrate, push again. Do not reach for --force.

status vs. diff
git status — which files changed. File-level summary.
git diff — what changed. Line-level content.

git status -s gives short format, one line per file.

diff variants (the three-tree axis)
Command	Compares
git diff	working directory vs. index (unstaged)
git diff --staged or --cached	index vs. HEAD (about to be committed)
git diff HEAD	working directory vs. HEAD (everything)
git diff branchA branchB	tip of one branch vs. another

--staged and --cached are exact synonyms.

log variants
Flag	Output
--oneline	abbreviated SHA + subject, one line per commit
--graph	ASCII branch/merge topology
--decorate	shows branch and tag names
--all	every branch, not just current
--stat	files changed + insertion/deletion counts
--name-only	just the file paths
-n 5	limit to 5 commits
--author= / --since=	filters

Combined form worth aliasing:

bash
git log --graph --oneline --decorate --all

Find when a function appeared or vanished:

bash
git log -S "functionName"

git log vs. git show: log walks history; show displays a single object with its diff, defaulting to HEAD.

4. Commit Messages

Convention:

Subject line under ~50 characters
Imperative mood — "Fix null check in auth handler," not "Fixed" or "Fixes"
Blank line
Body wrapped at 72 columns explaining why

The diff already shows what changed. The body's job is the reasoning that isn't recoverable from the code.

This pays off directly in git log --oneline, which shows only the subject. A repo full of one-word messages produces a useless log at exactly the moment you're bisecting a regression.

5. Branching
bash
git branch feature          # create, stay put
git checkout -b feature     # create AND switch
git switch -c feature       # modern equivalent of checkout -b
Command	Lists
git branch	local branches
git branch -r	remote-tracking branches
git branch -a or --all	both

Remote-tracking branches are only as fresh as your last git fetch. A stale origin/main is a snapshot, not a lie.

checkout is overloaded

git checkout does two unrelated jobs:

bash
git checkout main            # switch branches
git checkout -- file.py      # discard changes to a file
git checkout <sha>           # detached HEAD
git checkout -b feature      # create and switch

Git 2.23 split these:

git switch — branches only (switch main, switch -c feature)
git restore — files only (restore file.py, restore --staged file.py)

The split happened because git checkout file.py silently destroys uncommitted edits with no confirmation. Same verb that harmlessly moves between branches also permanently deletes work.

6. Remotes, Forks & Pull Requests
bash
git clone [url]              # full history + working tree, sets up origin
git clone --depth 1 [url]    # shallow, latest commit only (CI)
git clone --bare [url]       # no working tree — what server repos look like
git remote
Command	Does
git remote -v	list remotes with fetch/push URLs
git remote add <name> <url>	register a remote
git remote remove <name>	drop one
git remote set-url origin <url>	repoint
git remote show origin	branches, tracking, staleness

origin is just the conventional name assigned at clone time. Nothing magic — a label on a URL.

fetch vs. pull
git fetch — downloads objects, updates origin/main. Working tree untouched. Always safe.
git pull — fetch + merge (or rebase with --rebase). Can conflict, can create merge commits.

See what landed before absorbing it:

bash
git fetch
git log HEAD..origin/main --oneline
Fork vs. clone vs. branch
Term	What it is
Fork	server-side copy under your GitHub account
Clone	local copy on your machine
Branch	parallel line of development inside one repo

Contribution loop: fork → clone your fork → branch → commit → push to your fork → open PR against the original.

After forking, origin is your fork. Add the source repo as upstream to stay current:

bash
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git merge upstream/main
Pull requests

A PR proposes merging one branch into another, and acts as the container for review — inline comments, CI checks, required approvals. GitLab calls the same thing a merge request.

Three merge strategies:

Strategy	Result
Merge commit	preserves every commit + adds a merge commit
Squash and merge	collapses branch into one commit; clean, loses granularity
Rebase and merge	replays commits, no merge commit; linear, rewrites SHAs
7. Merging & Rebasing
git merge

Combines changes from different branches. Check out the target first:

bash
git checkout main
git merge feature      # brings feature INTO main

Two outcomes:

Fast-forward — target hasn't moved since divergence; pointer just slides forward. No merge commit.
Three-way merge — both branches have new commits; Git finds the common ancestor and records a merge commit with two parents.

That two-parent structure is why reverting a merge needs -m 1.

git rebase

Sets your branch's commits aside, moves the base to the target's tip, replays them on top. Result looks as though you'd branched from the current tip.

Replayed commits get new SHAs. Same content, different parent, different hash. New objects, not moved ones. This single fact drives everything else.

	Merge	Rebase
History	preserves real topology	linear, rewritten
Merge commit	yes (unless FF)	no
SHAs	unchanged	all rewritten
Safe on shared branches	yes	no

Rule: rebase your own unpushed work to clean it up. Merge when integrating shared branches.

Interactive rebase — squash, reword, reorder, or drop commits before pushing:

bash
git rebase -i HEAD~5

This is how "wip / fix / actually fix" becomes one clean commit with a proper message.

git cherry-pick

Applies the diff from one specific commit onto your current branch. Produces a new commit — same content, new SHA, new parent. Original untouched.

bash
git checkout release/2.4
git cherry-pick <sha>

Use when a fix landed on main and you need only that fix on a release branch. Merge brings all divergent commits; cherry-pick is surgical.

Pitfall: cherry-picking into two branches and later merging them can conflict, since Git sees two different SHAs making the same edit.

8. Undoing Things
Command	Effect	Safe on shared branches?
git stash	shelve working-tree changes onto a stack	yes
git revert <sha>	new commit applying the inverse diff	yes
git reset --soft	move HEAD; changes stay staged	local only
git reset --mixed (default)	move HEAD + reset index; changes stay unstaged	local only
git reset --hard	move HEAD + reset index + overwrite working tree	local only
git clean -fd	delete untracked files and directories	local only
git commit --amend	replace last commit with a new SHA	local only
git push --force	overwrite remote branch	never on shared
The rule

Don't rewrite published history. Rebase, amend, and reset are fine before you push. Once a commit is public, use revert.

git revert moves history forward — everyone gets a clean fast-forward, the bad change is undone, and the record that it happened survives.

stash
bash
git stash          # shelve dirty working tree, leave clean tree at HEAD
git stash pop      # restore and remove from stack
git stash apply    # restore, keep on stack
git stash list

Classic use: mid-feature, prod breaks. Stash → switch → fix → switch back → pop.

reset --hard vs. clean

Different sets — neither covers the other:

git reset --hard → discards changes to tracked files
git clean -fd → deletes untracked files

Pristine tree = both.

What's recoverable
Committed work: almost always. git reflog tracks where HEAD has been for ~90 days. Reset is a pointer move — orphaned commits still exist as objects until garbage collection.
Uncommitted work destroyed by reset --hard: gone. It never entered the object database.
force-push harm reduction
bash
git push --force-with-lease

Refuses the push if the remote moved since your last fetch, so you can't silently clobber a teammate's work. Still not appropriate for main.

9. Merge Conflicts

Git auto-merges non-overlapping changes. When two branches modify the same lines, it stops — there's no algorithmic answer.

Resolution:

Merge halts; git status lists files under "Unmerged paths"
Git writes markers into each file:
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature-branch
Edit to the correct final state — remove the markers entirely, don't just pick a side
git add <file> to mark resolved
git commit to finish

Step 3 is where people get burned. A stray ======= commits fine — Git doesn't validate content — then breaks at runtime. Grep for markers before committing.

Escape hatches:

bash
git merge --abort                 # back out entirely
git checkout --ours <file>        # take your side wholesale
git checkout --theirs <file>      # take their side wholesale

During a rebase, ours/theirs invert — rebase replays your commits onto the target, so "ours" becomes the branch you're rebasing onto. Check git status rather than assuming.

10. .gitignore

Plain text, one pattern per line. Usually at repo root; can live in any subdirectory and applies from there down.

Pattern	Matches
*.log	any file with that extension
build/	directory only (trailing slash)
!important.log	negates an earlier pattern
/config.json	anchored to this .gitignore's directory

.gitignore only affects untracked files. If a file is already tracked, adding it changes nothing. Use git rm --cached <file> to stop tracking while keeping it on disk, then commit that removal.

This is how secrets leak. Ignore first, commit later. Once a secret is in history, .gitignore doesn't remove it from past commits — and the credential must be rotated regardless of whether you rewrite history.

Standard entries: .env, *.key, *.pem, credential JSON files.

Pre-push check:

bash
git diff --staged | grep -iE "key|token|secret|password|api"

Staged vs. HEAD — precisely what's about to leave your machine.

Not the same file: .gitattributes controls line endings, diff drivers, and merge strategies — not exclusion.

11. Exam Traps & Distinctions

Fake commands that appear as distractors: git hold, git save, git pause, git download, git copy, git replicate, git undo, git setup, git conflict, git fix, git graph, git visual, git tree, git check, git review, git sync, git update, git commits, git history, git list branches, git show branches, git new branch, git compare.

When you recognize only one of four options, that's usually the answer.

Synonym pairs — both correct, watch for broken questions:

git branch -a = git branch --all
git diff --cached = git diff --staged

If both appear as separate options with no "both of the above," the question is defective.

Pairs that get confused:

These	Not these
git status (which files)	git diff (what changed)
git log (history)	git show (one commit)
git fetch (download only)	git pull (download + integrate)
git reset --hard (tracked)	git clean (untracked)
git revert (new commit)	git reset (moves pointer)
Fork (server copy)	Clone (local copy)
Merge (all commits)	Cherry-pick (one commit)

HEAD: "a pointer to the current branch reference" is more precise than "the latest commit." When both options appear, the exam wants the precise one.

12. Quick Command Index
bash
# setup
git config --global user.name "Name"
git config --global user.email "email"
git config --list --show-origin

# start
git clone [url]
git init

# everyday
git status
git status -s
git add <file>
git commit -m "message"
git commit -am "message"        # tracked files only
git push
git push -u origin <branch>
git pull
git fetch

# inspect
git diff                        # unstaged
git diff --staged               # staged
git log --oneline
git log --graph --oneline --decorate --all
git log -S "string"
git show <sha>

# branches
git branch                      # local
git branch -a                   # all
git switch <branch>
git switch -c <branch>
git merge <branch>
git rebase <branch>
git rebase -i HEAD~5
git cherry-pick <sha>

# undo
git stash / git stash pop
git restore <file>
git restore --staged <file>
git revert <sha>                # safe on shared
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1         # destructive
git clean -fd                   # destructive
git reflog                      # recover orphaned commits

# remotes
git remote -v
git remote add upstream [url]
git remote show origin

Two rules that prevent most real damage:

Don't rewrite published history. Once it's pushed to a shared branch, use revert.
Commit early. git reflog can rescue committed work for ~90 days. It can't rescue anything that never became a commit.