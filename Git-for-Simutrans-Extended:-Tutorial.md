# Git for Simutrans-Extended: Tutorial

This is a guide for new contributors to the open-source transport simulation Simutrans-Extended.

#### What is Git and why do we use it?

The source code for Simutrans-Extended is edited on a daily basis by people all around the world. So there are slightly different versions of the program saved on different people's computers. Git is a system that tracks all those different versions and every change that is made to the program. It enables anyone to quickly see who made each change, when they made it, and (if used properly) why they made it. If a change turns out to be a mistake, it can be automatically reverted (cancelled). If two people edit the same line of code at the same time, Git will help them to reconcile their different versions.

***Trivia:** The first version of Git was created in one weekend by Linus Torvalds, the founder of Linux. He needed something to keep track of changes to the Linux kernel, which is one of the world's biggest software projects. 'Git' is a British English insult for an unpleasant person and Torvalds [has explained](https://en.wikipedia.org/wiki/Git#Naming) that "I name all my projects after myself. First 'Linux', now 'git'"!*

#### What is this tutorial for?

While Git is a very clever system, it is not easy to use. And because Simutrans is much older than Git, some of the ways that we work are a little different from the way most online tutorials expect. This tutorial aims to introduce you to Git and to the way that Simutrans uses it. In particular, you will learn about three key concepts: repositories, commits, and branches.

TODO: Add XKCD.

You may have expected that a tutorial would start with installation instructions, but actually there are some steps that we should take before that. The first step is to understand repositories.


## 1 Repositories

A **repository** is a collection of source code and information about it.

Remember, Git is a system for tracking changes. So let us see what repositories are involved in a single change to Simutrans-Extended by James Petts, our project leader.

#### 1.1 A single change to Simutrans-Extended

![1.1 - James changes Simutrans-Extended](images/Git-Tutorial-2-small-bg.png)

| Step| Action                                                                                                                         
| --- | ------------------------------------------------------------------------------------------------------------------------------ |
| Ⓐ   | James changes the Simutrans code in the repository on his PC. |                                                                                                           
| Ⓑ   | James sends the change to the `jamespetts` repository on Github. |                                                                                                

There are two repositories involved here. James has a repository on his PC at home, where he edited the source code. But that change needs to be sent to the rest of the world. Simutrans uses a service called **[GitHub](http://www.github.com)** for this purpose. Like the centre of a hub-and-spoke wheel, GitHub can be used as the centre of a worldwide network of Git repositories.

***Trivia**: Although Git was created by the makers of Linux, many developers at Microsoft also began to use it for their work too. It eventually became so important to the company that in 2018, Microsoft bought GitHub. The fact that these ancient enemies both use Git gives you some idea of how useful it is!*

One person can have many repositories in GitHub. We're interested in James' Simutrans-Extended repository. It's easy to find: [http://www.github.com/jamespetts/simutrans-extended](http://www.github.com/jamespetts/simutrans-extended). We will just call it `jamespetts`.


#### 1.2 The special role of `jamespetts`

To distribute his change across the world, James has sent it to his repository on GitHub.

It's his personal repository, but `jamespetts` also plays a special role in the whole Simutrans-Extended development process:

![1.2 - How jamespetts is used in distribution](images/Git-Tutorial-1-bg.png)

| Step| Action                                                                                                                         |
| --- | ------------------------------------------------------------------------------------------------------------------------------ |
| Ⓒ   | Every night at 0500 London time, the Bridgewater-Brunel server takes the code from `jamespetts` and compiles it. Just afterwards, the code from `jamespetts` is distributed through [Arch Linux's AUR system](https://aur.archlinux.org/packages/simutrans-extended/) to their users.                                                         |
| Ⓓ    | Anyone can download the compiled game from [the Bridgewater-Brunel website](http://bridgewater-brunel.me.uk/downloads/nightly/).                                        |
| Ⓔ    | Anyone can use the *[Nightly Updater](http://bridgewater-brunel.me.uk/downloads/Nightly%20Updater%20V2.zip)* program to update their PC's copy of Simutrans-Extended to the latest version.|

So any change that is made to `jamespetts` will automatically reach most, if not all, players of Simutrans-Extended.

We want your changes to spread around the world too. But you can't use James' personal repository. So instead of sending your changes to `jamespetts`, you will need to send your changes to your own repository on GitHub.

#### 1.3 Creating your own GitHub repository

![1.3 - Creating your own GitHub repository](images/Git-Tutorial-3-bg.png)

| Step| Action |
| ----| ------ |
| Ⓕ  | Create a Github account [on their website](https://github.com/join). If you have a username on the International Simutrans Forum, you might want to use it on Github too. |
| Ⓖ  | Log in using your new account, go to [the `jamespetts/simutrans-extended` repository](https://github.com/jamespetts/simutrans-extended) and click on the 'fork' button:  ![Click on the far right of the Github header](images/Github-jamespetts-fork.png) |
|     | This will copy the repository to your Github account. |

#### 1.3.1 <a name="find-GH-repository"></a> Find your own GitHub repository

Let's check that worked:
  * Open a new tab in your browser.
  * Type in `https://github.com/YOUR-GITHUB-USERNAME/simutrans-extended`
  * You should see a link to your new repository on GitHub.
  * Click on the link and you should see the home page of the repository.

********TODO: Compare personal and repo landing pages**********

Keep that page open, because you wil need it when you transfer the repository from GitHub to your computer (step Ⓗ in the diagram, or section 1.6 of this tutorial). Before that, we need to install Git on your computer.

#### 1.4 Installing Git to your computer

This step will vary depending upon your operating system.

##### 1.4.1 Linux

Many Linux distributions install Git by default. If it's not there already, then it will certainly be available through your package manager.

In Debian, Ubuntu, and related distros:

`$ sudo apt install git-all`

For RHEL, Fedora, CentOS, and friends, try:

`$ sudo dnf install git-all`

Over at OpenSUSE, it's:

`$ zypper in git-core`

What you are actually installing here is a set of command line tools.

There is no official GUI for Linux. If you already use an IDE on Linux (*Visual Studio Code*, *JetBrains*, *KDevelop*, etc.) then it will probably have Git available in the program. You can consult the IDE's manual for specifics, but it is worth following the steps in this tutorial once to understand Simutrans procedures.

##### 1.4.2 MacOS

On MacOS 10.9 and above, run `$ git --version`. If it says you already have Git, great! If not, then instructions for installing it should appear in your terminal.

##### 1.4.3 Windows

Because Git was created by Linus Torvalds, it was naturally designed in a Linux way and so the basic tools use the commmand-line (for typing). A GUI (using the mouse) is an optional extra.

So the more important part is the basic Git tools. You can download the latest version of Git for Windows [here](https://git-scm.com/download/win) and [here](https://gitforwindows.org/). That first link also has `.exe` files that will automatically install Git, which may be easier if you are a complete beginner.

There are several GUI options. The official one is [Git for Windows](https://gitforwindows.org/). If you use *Microsoft Visual Studio*, *Visual Studio Code* or another IDE, then it should have installed Git already and you can adapt these instructions according to your IDE's manual.

<a name="Windows-Git-prompt"></a> 
However, this tutorial will assume you are using the command line, so that we can give the same instructions for Linux, Mac, and Windows. After installing Git, open any folder in Windows Explorer and right-click in a blank space, then you should see a new item,  `Git Bash here`:

![1.4.3 Git for Windows right-click menu](images/Git-for-Windows-menu.png)

If you choose this option, then a new window will open with a command line where you can enter Git commands.                                                                                                                       

#### 1.5 Choose a directory for your repository

Now you have installed Git onto your computer, you must choose a directory for your repository. You can put your repository anywhere on your computer's hard drive or SSD, but there are two restrictions.

Firstly, you will need enough space. At the time of writing, my Simutrans-Extended repository was 158 MB, though repositories do naturally get bigger and smaller as we make changes.

Secondly, the repository should be placed on a filesystem that is native to your operating system. If you don't know what that means, then anywhere on your computer's hard drive should be fine.

##### 1.5.1. Note for dual-boot systems and USB sticks

The most likely time when it is not fine is if you have installed both Linux and Windows to the same computer ("dual boot") and use a shared partition (NTFS or FAT) for data. Putting the repository on the shared partition (or a USB stick) [requires a special set-up](https://askubuntu.com/questions/423072/sharing-git-repo-on-ntfs-partition-between-linux-windows-dualboot/876908#876908) that is beyond the scope of this tutorial. Put the repository on the Linux filesystem if you want to use it on Linux. If you want to use it on Windows, use an NTFS filesystem. If you want both, then it's easy to keep the two in sync through GitHub.

#### 1.6 Cloning your repository to your computer (Ⓗ)

* [Go to the GitHub page for your repository](#find-GH-repository).
* Click on the green 'Code' button and then the 'copy' icon underneath: ![The GitHub clone box](images/GitHub-clone-box.png)  
This will copy the GitHub address of your repository.
* Now open Git in the directory that you want to use
* Enter `git clone ` and then paste the address you just copied.
* You will see Git copy your repository to your PC. This may take a few minutes.
* Open your favourite file manager and open the directory that you chose. There should now be a `simutrans-extended` subdirectory in it. Open the subdirectory and you can see the Simutrans-Extended source code.
* In the rest of this tutorial, we will call this your **local** repository.

#### 1.7 Keeping your repository up to date

Right now your local repository is an exact copy of the `jamespetts` repository on GitHub. Git does *not* update your local repository automatically. But Simutrans is always changing, so your local repository will soon become out of date. We will need to tell Git where to take changes from.

##### 1.7.1 Setting up remotes

From the point of view of your local repository, other Simutrans-Extended repositories are called remote repositories, or **remotes** for short. Remotes can be anywhere on the Internet, but in practice all of yours are likely to be on GitHub.

Your local repository comes with one remote already set up: your own Simutrans-Extended repository on GitHub. This always has the name **origin**. Let's check it's there.

* Open a terminal in your local repository (inside the `simutrans-extended` directory with the source code). Windows users, remember you need to [open Git Bash](#Windows-Git-prompt) there.
* Run `git remote -v`
* You should see something like this:  
![A command line showing the origin repository](images/Git-remote-origin.png)
* You should see that you have a remote called `origin` and the address is the same one that you used for cloning. It's listed twice because changes can be made to and from remote repositories.

However, we want Git to get changes from `jamespetts`, because that repository plays a special role in Simutrans-Extended. We will give that repository the name **upstream**, because most changes will flow from `jamespetts` to your local repository, like water flowing down a river.

* Run `git remote add upstream https://github.com/jamespetts/simutrans-extended.git`
* Run `git fetch upstream`
* Run `git branch -u upstream/master`
* And to check it run `git remote -v` again

##### 1.7.2 Pulling changes from jamespetts/upstream

Now we are ready to take the changes made on `jamespetts` and apply them to your repository. In Git, this is called **pulling** changes (from somewhere else to your PC). From the point of view of your repository, `jamespetts` is `upstream`.

![1.7.2 Pulling changes from jamespetts/upstream](images/Git-Tutorial-4-bg.png)

| Step| Action |
| ----| ------ |
| Ⓙ  | Run `git pull upstream` |


##### 1.7.3 Fetching vs pulling changes

## 2 Commits

#### Git is a system for tracking changes (commits)

Git is a system for making and tracking changes. Each change, or group of changes, is called a **commit**. A commit can be as small as deleting a single comma or as large as merging two different programs. A commit may affect only one file or it may change many files and directories.

#### Git works on two levels

Sometimes you need to think on two different levels to achieve something. If you are looking for a place on a map, you need to use both the latitude (North/South) *and* the longitude (East/West). If you are booking a flight, you might need to choose one with the right time *and* the right price. For Git, every piece of code is in both a **repository** and a **branch**.

#### Git branches

#### Black Lives Matter to Git

When you create a new Git system, you begin with just one branch; it's the trunk of the tree. Traditionally, this was called the `master` branch. However, many people in the United States think about slavery when they hear the word 'master'. When you see slavery on every page, it's hard to concentrate on your coding. So Git systems created since October 2020 usually have a `main` branch instead of a `master` branch. Changing `master` to `main` for existing repositories is much more difficult though. [Tools to make the change possible are due for release later in 2020.](https://github.com/github/renaming) This tutorial will refer to the `main` branch, but if you see `master` branch then it means the same thing as `main`.

TODO: Explain how to register your name and (GitHub-anonymized) e-mail address in ~/.gitconfig [and the Windows equivalent]

TODO: Add XKCD about commits in that section.

TODO: Explain how to add [pretty graph aliases](https://stackoverflow.com/questions/1838873/visualizing-branch-topology-in-git/34467298#34467298) to ~./gitconfig. Remember the code will have CC BY-SA licencce.