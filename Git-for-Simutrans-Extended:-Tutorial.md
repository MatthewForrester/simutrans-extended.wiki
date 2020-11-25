# Git for Simutrans-Extended: Tutorial

This is a guide for new contributors to the open-source transport simulation Simutrans-Extended.

#### What is Git and why do we use it?

The source code for Simutrans-Extended is edited on a daily basis by people all around the world. So any one time there are slightly different versions of the program circulating on different people's computers. Git is a system that keeps track of all those different versions and of every change that is made to the program. It enables anyone to quickly see who made each change, when they made it, and (if used properly) why they made it. If a change turns out to be a mistake, it can be reverted (cancelled) with the minimum of difficulty. If two people edit the same line of code at the same time, Git will help them to reconcile their different versions.

While Git is a very clever system, it is not easy to use. And because Simutrans is much older than Git, some of the ways that we work are a little different from the way most online tutorials expect. This tutorial aims to introduce you to Git and to the way that Simutrans uses it.

Further down this page, you will find instructions for installing Git. But it may be helpful to understand three key concepts before you do that: commits, branches, and repositories.

#### Git is a system for tracking changes (commits)

Git is a system for making and tracking changes. Each change is called is a **commit**. It could be as small as deleting a single comma or as large as merging two different programs. A commit may affect only one file or it can change many files and directories.

#### Git works on two levels

Sometimes you need to think on two different levels to achieve something. If you are looking for a place on a map, you need to use both the latitude (North/South) *and* the longitude (East/West). If you are booking a flight, you might need to choose one with the right time *and* the right price. For Git, every piece of code is in both a **repository** and a **branch**.

![Illustration of Simustrans-Extended uses Git](images/Git-Overview-Extended-basic.png)

#### Git branches

#### Black Lives Matter to Git

When you create a new Git system, you begin with just one branch; it's the trunk of the tree. Traditionally, this was called the `master` branch. However, many people in the United States think about slavery when they hear the word 'master' and it's hard to concentrate on your coding when you're reminded of that terrible period of history on every page. So Git systems created since October 2020 usually have a `main` branch instead of a `master` branch. Changing `master` to `main` for existing repositories is much more difficult though, because millions of programs expect to see the word `master`. [https://github.com/github/renaming](Tools to make the change possible are due for release later in 2020.) This tutorial will use the word `main` branch: just remember that `main` branch and `master` branch mean the same thing.

[A link](https://github.com/github/renaming)