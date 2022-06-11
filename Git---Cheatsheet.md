==> Try git with a pretend book

## .gitignore
Ignored files are usually build artifacts and machine generated files that can be derived from your repository source or should otherwise not be committed.


## git log
displays committed snapshots
for reviewing the history of a Git repository 
displays committed snapshots (only operates on the committed history)

## git config
Configuration & set up: git config
Once you have a remote repo setup, you will need to add a remote repo url to your local git config, and set an upstream branch for your local branches. The git remote command offers such utility.

## git remote add 
git remote add <remote_name> <remote_repo_url>

## Creating a repository

git init

Versioning an existing project with a new git repository
cd /path/to/your/existing/code 
git init

Or just: git init <project directory>

cd /path/to/code \ 
git init \ 
git add . \ 
git commit

Making and committing changes



## Pull requests


When you open a pull request, you're proposing your changes and requesting that someone review and pull in your contribution and merge them into their branch. Pull requests show diffs, or differences, of the content from both branches. The changes, additions, and subtractions are shown in different colors.


Merging your pull request


Create a  template and initialize a new git repository from the template


## Git checkout

When you have found a commit reference to the point in history you want to visit, you can utilize the git checkout command to visit that commit. Git checkout is an easy way to “load” any of these saved snapshots onto your development machine. During the normal course of development, the HEAD usually points to main or some other local branch, but when you check out a previous commit, HEAD no longer points to a branch—it points directly to a commit. This is called a “detached HEAD” state, and it can be visualized as the following:

Checking out an old file does not move the HEAD pointer. It remains on the same branch and same commit, avoiding a 'detached head' state. You can then commit the old version of the file in a new snapshot as you would any other changes. So, in effect, this usage of git checkout on a file, serves as a way to revert back to an old version of an individual file. For more information on these two modes visit the git checkout page

You can use git checkout to view the “Make some import changes to hello.txt” commit as follows:
git checkout a1e8fb5
This makes your working directory match the exact state of the a1e8fb5 commit. 

To continue developing, you need to get back to the “current” state of your project:
git checkout main

Once you’re back in the main branch, you can use either git revert or git reset to undo any undesired changes.


## git push
Repo-to-repo collaboration: git push


## git push

git push -u <remote_name> <local_branch_name>
This command will push the local repo branch under < local_branch_name > to the remote repo at < remote_name >.

The git config command lets you configure your Git installation (or an individual repository)
For example, 
git --global user.name "John Smith" git config --global user.email john@example.com


## Commit
git add <file>
git add <directory
Stage all changes in <directory> for the next commit.
git add -p

git add .
git commit

git commit -a
git commit -m "commit message"
git commit -am "commit message"


## Cloning
Cloning to a specific folder
git clone <repo> <directory>
Cloning an existing repository: git clone


## git status
The git status command displays the state of the working directory and the staging area. It lets you see which changes have been staged, which haven’t, and which files aren’t being tracked by Git. Status output does not show you any information regarding the committed project history. For this, you need to use git log. The git status command lets you see which changes have been staged, which haven’t, and which files aren’t being tracked by Git. 

git status lets you inspect both the working directory and the staging area


## git diff

By default git diff will show you any uncommitted changes since the last commit.

git diff can be passed Git refs to commits to diff. Some example refs are, HEAD, tags, and branch names. Every commit in Git has a commit ID which you can get when you execute GIT LOG. You can also pass this commit ID to git diff.

Comparing files from two branches
git diff main new_branch ./diff_test.txt

##  Opening a pull request

When you open a pull request, you're proposing your changes and requesting that someone review and pull in your contribution and merge them into their branch. 
Pull requests show diffs, or differences, of the content from both branches

Merging your pull request


## git checkout

When you have found a commit reference to the point in history you want to visit, you can utilize the git checkout command to visit that commit. Git checkout is an easy way to “load” any of these saved snapshots onto your development machine.

git checkout a1e8fb5  (This makes your working directory match the exact state of the a1e8fb5 commit.)

git checkout main (To continue developing, you need to get back to the “current” state of your project)

Once you’re back in the main branch, you can use either git revert or git reset to undo any undesired changes.

## HEAD

During the normal course of development, the HEAD usually points to main or some other local branch, but when you check out a previous commit, HEAD no longer points to a branch—it points directly to a commit. This is called a “detached HEAD” state.

Checking out an old file does not move the HEAD pointer. It remains on the same branch and same commit, avoiding a 'detached head' state. You can then commit the old version of the file in a new snapshot as you would any other changes. So, in effect, this usage of git checkout on a file, serves as a way to revert back to an old version of an individual file. 


## reset, revert, checkout, clean


## Switching branches
git checkout [other branch]
git checkout master
or
git switch [other branch]

## Renaming branches
git branch -m <new-name> [if you are currently on the branch you want to rename]

Renaming a remote branch:
git push origin --delete <old-name> [first, delete current/old branch]
git push -u origin <new-name> [then, push new local branch with correct name]

## Undoing your work
git revert [id] (undoes changes made by a particular commit)
git reset [id] --hard (permanently undoes all changes up to the mentioned id)


Rebase
git rebase -- an alternative to git merge
rebase moves a branch on top of the master branch, instead of merging it (helps avoid messy branching/merging when you have many developers)

To avoid file conflicts with your team: just before you merge your branch with the master branch -- 
git checkout master
git pull
git checkout <my-new-branch>
git rebase master
git checkout master
git rebase <my-new-branch>
git push

Comparing branches:
git log main..feature/uploader [compares main branch to feature/uploader branch]

Delete a branch
git branch -d <branch-name> [will only work after the branch is merged]
git branch -D <branch-name> [will work even if the branch hasn't been merged]

---
git checkout -b <new-feature-branch-name> [creates a new branch and automatically checks it out]

---

You don't want to locally merge a branch into your master branch, because you want colleagues to review your changes before they're merged into master. So, you only want to push your local branch to the remote repo for your colleagues to review
git push origin <branch-name>

## Branches

You can use branches to experiment and make edits before committing them to main.
branches --> each branch can be used for an individual developer on the team

git log --branches=*.  (View all commits across all branches)
git branch (view and visit other branches)
git branch -a   (return a list of all known branch names)


## Creating a new branch

git branch my-new-branch [starts a new branch on the currently checked out revision]
git branch my-new-branch 2d678drw [starts a new branch on revision 2d678drw]



## Merging a branch

For example, to merge feature-a branch into master branch:
git checkout master  [make sure you're on the master branch]
git merge <feature-a>



Dealing with file conflicts - example;
git merge <feature-c>
CONFLICT MESSAGE!
Then fix the files where the conflict is occurring, then...
git add .
git commit
[Problem solved !]



Pro tip:
before you make any changes, always pull from the remote repo in case anyone has made any changes:
git checkout master
git pull origin master

Forking and contributing to a github project
Forking -- creates a copy of a repo from someone's account onto your own account
You can then clone the repo onto your desktop
Make your changes locally, them push them into your local repo
Go to your local repo webpage on github, then click 'new pull request,' then click on 'create pull request'
You can't merge changes on a project yourself, only the original creator has that authority


## Undo a Commit
git revert [commit-id] (if a file conflict happens, decide how you want to resolve it, then make another commit)

HEAD always points to the current branch in the repository

## Remove untracked files
git clean

Unstage a file
git restore --staged <file-name.ext>


Changing repo name:
Change remote repo name via Github GUI, then locally type:
git remote -v    # (View existing remotes)
git remote rename origin destination    # (Change remote name from 'old-name' to 'new-name')

## git push origin branchname

'Origin' is used instead of that original repository's URL - and thereby makes referencing much easier. In Git, "origin" is a shorthand name for the remote repository that a project was originally cloned from. 

git push # Shortcut for “git push origin master”

## To push all your branches:
git push REMOTE --all  (REMOTE = the name of the remote, for example "origin")


