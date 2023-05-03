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

#### Push a local branch for the first time
```bash
git push -u origin <MY-BRANCH>
```

#### Merge changes from another local branch into this local branch
```bash
git merge <OTHER-BRANCH>
```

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

