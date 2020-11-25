# Git for Simutrans-Extended: Tutorial

This is a guide for new contributors to the open-source transport simulation Simutrans-Extended.

#### What is Git and why do we use it?

The source code for Simutrans-Extended is edited on a daily basis by people all around the world. So any one time there are slightly different versions of the program circulating on different people's computers. Git is a system that keeps track of all those different versions and of every change that is made to the program. It enables anyone to quickly see who made each change, when they made it, and (if used properly) why they made it. If a change turns out to be a mistake, it can be reverted (cancelled) with the minimum of difficulty. If two people edit the same line of code at the same time, Git will help them to reconcile their different versions.

While Git is very useful, it is not easy to use. And because Simutrans is much older than Git, some of the ways that we work are a little different from the way most online tutorials expect. This tutorial aims to introduce you to Git and to the way that Simutrans uses it.

Further down this page, you will find instructions for installing Git. But it may be helpful to understand one or two key concepts before you do that.

#### Git works on two levels

Sometimes you need to think on two different levels to achieve something. If you are looking for a place on a map, you need to use both the latitude (North/South) *and* the longitude (East/West). If you are booking a flight, you might need to choose one with the right time *and* the right price. For Git, every piece of code is both in a **branch** and in a **repository**.

#### Git branches

![Illustration of Simustrans-Extended uses Git](images/Git-Overview-Extended-basic.png)