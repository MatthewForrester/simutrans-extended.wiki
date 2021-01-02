# Git for Simutrans-Extended: Cheatsheet

*This cheatsheet assumes that **your** Github repository is set up as* `origin`

#### Change branch

```bash
$ git checkout <MY-BRANCH>
```

#### Create a new local branch
```bash
$ git checkout -b <MY-BRANCH>
```

#### Follow a new remote branch
```bash
$ git fetch --all
$ git checkout --track <THEIR-REPO>/<THEIR-BRANCH>
```

#### Push a local branch for the first time
```bash
$ git push -u origin <MY-BRANCH>
```

#### Merge changes from another local branch into this local branch
```bash
$ git merge <OTHER-BRANCH>
```

#### Revert last commit

If you want to retain changes in the present working directory, as though you had edited but not committed them:
```bash
$ git reset --soft HEAD~1
```

If you want to delete the changes forever:

```bash
$ git reset --hard HEAD~1
```

#### To find the branch a commit was first added to
```bash
$ git name-rev <SHA>
```

#### Revert ancient commits
```bash
$ git revert <SHA1 SHA2 etc.>
```
Git will then prompt you to edit any files that have conflicts. When you have done this:
```bash
$ git revert --continue
```
If you want to abandon editing while there are still conflicts:
```bash
$ git revert --abort
```

#### Add a new remote repository

```bash
$ git remote add <NEW-REPO> <http://THEIR.REPO.URL>
```

#### Make the current branch track a remote branch

```bash
$ git branch -u <THEIR-REPO>/<THEIR-BRANCH>
```