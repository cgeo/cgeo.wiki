* start with this two pages: [github set up](http://help.github.com/win-set-up-git/) and [fork a repo](http://help.github.com/fork-a-repo/). Just do the fork online!
    * set up: Attention: you don't have to remove your .ssh directory, you can use your existing keys
    * Step 3 is `git remote add upstream git@github.com:c-geo/c-geo-opensource.git`
    * _origin_ is the fork on github (your remote repo on github)
    * _upstream_ is the c-geo main repo
* refresh the code on your computer with the newest developments:
    * `git pull upstream master`
    * If you already have local changes preventing the merge, there are mainly two options:  
    Either: Commit your changes (normally it is sufficient to do a `git commit -a`) and merge again  
    Or: Stash away your changes (`git stash`) merge again and then re-apply the changes (`git stash --apply`)
* create a branch for your development
    * `git branch <branchname>`
    * `git checkout <branchname>`
* make your changes
* upload your development into your fork on github (origin) - the branch will be created there automatically
    * `git commit -a` - give a comment in the opened file
    * `git push origin <branchname>`
* Pull Request: request that your commit will be merged into the master branch. Easiest way would be:
    * open https://github.com/cgeo/c-geo-opensource
    * click "Pull Request"
    * left side (base repo): choose cgeo/c-geo-opensource, master
    * right side (head repo): choose your fork repo, <branchname>
    * fill out form and submit pull request

Show differences:

* check what a `git commit` would upload / what did you do since your last commit: `git diff`
* check what a `git merge upstream/master` would do with the code on your computer: `git diff ...upstream/master` (taken from http://stackoverflow.com/questions/5817579/how-can-i-preview-a-merge-in-git)