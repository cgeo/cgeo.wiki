This describes the development setup and workflow for c:geo for a git beginner audience. Git experts may choose different settings at one point or another of course.

Note: The following examples in this guide assume that you have a GitHub user called **bruno**, your local c:geo repository is stored in a folder called **d:\dev\cgeo** and you want to develop something new for c:geo called **coolfeature**.

## c:geo Standard development Workflow
The standard workflow for working on c:geo uses a couple of assumptions / prerequisites:
- You have forked the original c:geo repository (eg. in my case from `cgeo/cgeo` to `moving-bits/cgeo`) - see below in "Initial Setup of environment" section
- Every work is done on a local copy of your fork.
- You do not commit changes directly to the c:geo repo, but to your fork.
- And then create a PR in c:geo using GitHub web page.

The following tries to guide you through the different steps and names a couple of useful git commands. It assumes you are using a git command line tool, but most steps can be done using some sort of GUI (e.g. Android Studio) as well.

## Fundamentals: what is git, what is GitHub
**git** is a version-control system. When installed locally, it manages the content of a root folder with all its files and (sub)folders as a so-called repository. Git is distributed, meaning that each installation manages its own repositories, but those repositories can be synced with each other. Basic concepts are:
* A **commit** is a set of changes to files (adding, modifying or deleting files) which moves the underlying repository from one version to the next. It can be seen like a transaction to the repository
* A **branch** is a way to isolate different units of work in one repository from each other. A central branch called `master` contains the most up-to-date integrated state of the software. When you work on an issue, you will usually create a dedicated branch for it, work on it and at a later point merge it back to the `master`. By creating (`branch`) and switching (`checkout`) between branches you can also work in parallel on multiple issues within the same repository.
* Repositories and branches are synchronized with each other using commands like `push`, `pull` and `rebase`. Since git is a distributed VCS this is very important.

**GitHub** is a free cloud service to host remote git repositories. It is specifically designed to aid distributed software development projects like c:geo. It adds to git a lot of very cool features:
* **Git Management GUI**: since GitHub is in the cloud, you cannot use command line arguments like your local repositories. Thus a GUI is provided
* **User Management**: GitHub adds the possibility to manage users for repositories, assigning roles and give permissions (e.g. to merge) only to specific people.
* **Pull Requests**: instead of directly merging stuff into repositories, using PR a user can request that a change is merged. Around the PR concept, things like permission control, automated code checks and peer code reviews are taking place
* **Lots of other project development tools** like issue tracker or a project wiki are provided as well

## Initial Setup of environment 
You have to do this one time only to set up your development environment

* On GitHub
  * create an account at GitHub
  * If you want to use `ssh` later instead of `https` (optional but recommended): set up or check your ssh settings. See [here](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh) for details  
  * **Fork** the cgeo repository:
    * Go to the cgeo project (https://github.com/cgeo/cgeo) and click `Fork` in the upper right.
    * For details see [fork a repo](http://help.github.com/fork-a-repo/). Just do the fork online!
* On your local machine
  * make sure `git` is installed. See [github set up](http://help.github.com/win-set-up-git/) for details.
  * open a `git-bash` and navigate to your root development folder (e.g. `d:\dev`)
  * Clone your forked repo: 
    * If you want to use `ssh`: `git clone git@github.com:bruno/cgeo.git` 
    * If you want to use `https`: `git clone https://github.com/bruno/cgeo.git`
  * (the last step automatically created the standard alias `origin` for this remote repository)
  * Create alias `upstream` for the cgeo main repo: 
    * If you want to use `ssh`: `git remote add upstream git@github.com:cgeo/cgeo.git`
    * If you want to use `https`: `git remote add upstream https://github.com/cgeo/cgeo.git`

You have now created a development environment consisting of three git repositories (one local, two in GitHub) which looks as follows:


## Refreshing your local environment
Do this regularly to stay up-to-date with the server's code.
* change to the directory your local copy of your fork is in (eg.: `cd /cgeo`)
* fetch the most recent changes from the upstream repo to the local copy of your fork:
  * `git fetch upstream`
* rebase your local master branch to have the same contents as the upstream master branch:
  * `git checkout master`
  * `git pull --rebase upstream master`
* If you're working with `release` branch as well, repeat the last steps for release branch:
  * `git checkout release`
  * `git pull --rebase upstream release`

If you have local changes not yet committed, this will prevent refreshing your local environment. There are mainly two options to resolve this:
* Either: Commit your changes (normally it is sufficient to do a `git commit -a`) and merge again  
* Or: Stash away your changes (`git stash`) merge again and then re-apply the changes (`git stash --apply`)

## Starting to work on an issue:
* Checkout the branch you want to use as a base for your development. Normally this is the `master` branch.
  * `git checkout master`
* create a branch for your development:
  * `git checkout -b <branchname>`
  * A typical naming convention for `<branchname>` is to use `issue_xxxx` with `xxxx` being the issue number of the related GitHub issue your are working on. But that's optional, and you're free to use a different naming.
* make your changes
* commit your changes locally
  * `git commit -a` - give a comment in the opened file
  * or `git commit -a -m <commit comment>`
  * If you want to have more control over what files should be included into your commit, have a look at the `git add <file>` and `git add -i` commands.
* upload your development into your fork on GitHub (origin) - the branch will be created there automatically
  * `git push -u origin <branchname>` - for the first push in this branch
  * `git push` - for following pushes in this branch
* Pull Request: request that your commit will be merged into the master branch. Easiest way would be:
  * open https://github.com/cgeo/cgeo
  * click "Pull Request"
  * left side (base repo): choose cgeo/cgeo, master
  * right side (head repo): choose your fork repo, <branchname>
  * fill out form and submit pull request

## Rebasing a branch
The base of your branch is the branch you have been on when you created your new branch, and with the state it then had. Sometimes it is necessary to update that base, eg. when you have conflicting changes signalled by GitHub. To resolve this, you need to do a so called "rebase" to your base branch.
* refresh your local environment as described above
* change to the branch you want to rebase:
  * `git checkout <issue_xxxx>`
* rebase the branch (in this case to `master`):
  * `git rebase upstream/master`

Sometimes there may be conflicting changes which prevent an automatic merging by git. Look for lines having the word `CONFLICT` in the git message.
* _If_ you have changes which conflict with changes made online, `git rebase` will not succeed.
* git will name the the conflicting files, and you will have to resort the conflicts in the editor.
* Conflicting parts are marked in the file with `>>>>>` and `<<<<<`.
* After having resolved the conflicts, you will have to add the files again (using `git add` command), and when all conflicting files are resolved, you can continue the rebase:
  * `git rebase --continue`.

Finally, when everything's ready, you can re-push to the server. As you have changed an existing commit, a regular `git push` will fail. You will have to add the `--force` parameter to overwrite the existing commit:
  * `git push --force`

## Other useful commands
* Show differences:
  * check what a `git commit` would upload / what did you do since your last commit:
    * `git diff`
  * check what a `git merge upstream/master` would do with the code on your computer:
    * `git diff ...upstream/master` _(taken from http://stackoverflow.com/questions/5817579/how-can-i-preview-a-merge-in-git)_
  * Visual comparison (if you have configured a diff tool like `WinDiff` or `Beyond Compare`)
    * `git difftool`
* Working with branches
  * List branches:
    * `git branch`
  * Delete local branch:
    * `git branch -d <branchname>
    * `git branch -D <branchname>
  * Delete remote branch:
    * `git push -d origin <branchname>`
  * Undelete a deleted branch:
    * `git checkout -b <branchname> <sha>` (`<sha>` being the checksum determined by `git reflog`)
