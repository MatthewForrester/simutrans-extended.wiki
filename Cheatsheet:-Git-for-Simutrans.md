# Git for Simutrans-Extended: Cheatsheet

*This cheatsheet assumes that **your** Github repository is set up as* `origin`

#### Change branch


```bash
git switch <MY-BRANCH>
```

The old way was `git checkout <MY-BRANCH>` but that's confusing terminology and if <MY-BRANCH> shares a name with a file or a commit then unexpected things can happen.

#### Compare two branches

```bash
git diff <A-BRANCH>..<ANOTHER-BRANCH>
```

#### Create a new local branch
```bash
git switch -c <MY-BRANCH>
```
which replaced
```bash
git checkout -b <MY-BRANCH>
```

#### Follow a new remote branch
```bash
git fetch --all
git checkout --track <THEIR-REPO>/<THEIR-BRANCH>
```

#### Follow a new remote pull request as a local branch
```bash
git fetch --all
git fetch <REMOTE> pull/<PR-NUMBER>/head:<MY-NEW-BRANCH>
git checkout <MY-NEW-BRANCH>
```

In my set-up, pull requests to jamespetts/simutrans-extended will need <REMOTE> set as `upstream`.

#### Push a local branch for the first time
```bash
git push -u origin <MY-BRANCH>
```

#### Merge changes from another local branch into this local branch
```bash
git merge <OTHER-BRANCH>
```

#### Merge changes from another local branch into this local branch, squashing the commits


#### Apply changes to a variety of commits (interactive rebase)

If you want to squash or remove several commits from recent history, then you can do this in a process using a text editor. Start by identifying the <BASE-COMMIT>, i.e. the last commit that are happy with before the sequence that you want to alter, and run.

```bash
git rebase -i <BASE-COMMIT>
```

The commits will appear in the in the editor with the oldest at the top (the opposite of the way they appear on the command line). Change the word (let's call it a command) in front of each commit to decide what do to do with it. If you want to write a new commit message for a group of commits, use the command `edit` (I think on the most recent, but the official tutorial has conflicting examples). Exit the editor and Git will process those commits. Run `git commit --amend` to edit the commit message in the text editor, and then use `git rebase --continue` to process any later commits.

To change the order of commits, switch the command lines in the editor. 

To remove a commit (the actual changes, not just the entry in the git log!) from the history, just delete the whole command line, or use the command `drop`.

To squash commits, `reword` the one at the top (in the text editor) and then `fixup` the more recent ones immediately below it.

To cancel the whole operation as though you never started interactively rebasing, run `git rebase --abort`.

If something goes very wrong, `git reflog` is a way to recover but beyond the scope of this cheat.

#### Revert last commit

If you want to retain changes in the present working directory, as though you had edited but not committed them:
```bash
git reset --soft HEAD~1
```

If you want to delete the changes forever:

```bash
git reset --hard HEAD~1
```

#### To find the branch a commit was first added to
```bash
git name-rev <SHA>
```

#### Revert ancient commits
```bash
git revert <SHA1 SHA2 etc.>
```
Git will then prompt you to edit any files that have conflicts. When you have done this:
```bash
git revert --continue
```
If you want to abandon editing while there are still conflicts:
```bash
git revert --abort
```

#### Add a new remote repository

```bash
git remote add <NEW-REPO> <http://THEIR.REPO.URL>
```

#### Make the current branch track a remote branch

```bash
git branch -u <THEIR-REPO>/<THEIR-BRANCH>
```

#### Squash all commits on current branch into one

Make sure that you are on the branch that you want to use

```bash
git switch <MY-BRANCH>`
```
In the following, change `master` to `main` if the repository uses that

```bash
git reset --soft $(git merge-base master HEAD)
git commit -m "<MY-COMMIT-MESSAGE>"
```

There should not be an any need to `git add` with this approach.

If this branch has already been pushed to a remote, you will probably need to use `git push --force-with-lease` to force this push. This is not advised if other people could have already pulled from the remote (e.g. to assess a PR), which you should be warned about with if you use `--force-with-lease` rather than the riskier `-f` or `--force`.

[Source](https://stackoverflow.com/a/25357146/9721173) [CC-BY-SA](https://stackoverflow.com/help/licensing)

#### Rebase forked main branch onto upstream main branch

Change `main` to `master` if the repositories predate that change

If necessary, add the upstream repository as `upstream`
```bash
git remote add upstream https://github.com/<THEIR-USERNAME>/<THEIR-REPO>.git
```

First, critical, step is to make sure that you are on your main branch and have committed any changes!
```bash
git status
git fetch upstream
git rebase upstream/main
```

You now need to push these changes to your own repo on GitHub. Use `--force` because otherwise git prefers the GitHub version
```bash
git push origin main --force
```

If necessary, rebase the branch you are working on
```bash
git checkout <BRANCH-NAME>
git rebase main
```

#### Check the history of a line of code

To get the commit  history of line 15 of `simworld.h` in the present working directory:
```bash
git log -L15,+1:'./simworld.h'
```

To get the history of the 5 following lines
```bash
git log -L15,+5:'./simworld.h'
```

