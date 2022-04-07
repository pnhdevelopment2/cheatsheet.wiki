Creating a repository

Creating a branch
-- merge it
ou can use branches to experiment and make edits before committing them to main.



Have you ever saved different versions of a file? Something like:

story.txt
story-edit.txt
story-edit-reviewed.txt
Branches accomplish similar goals in GitHub repositories.

==> Try git with a pretend book

Making and committing changes


Opening a pull request


When you open a pull request, you're proposing your changes and requesting that someone review and pull in your contribution and merge them into their branch. Pull requests show diffs, or differences, of the content from both branches. The changes, additions, and subtractions are shown in different colors.


Merging your pull request


Create a git init template and initialize a new git repository from the template
mkdir -p /path/to/template \ 
echo "Hello World" >> /absolute/path/to/template/README \
git init /new/repo/path --template=/absolute/path/to/template \ 
cd /new/repo/path \ 
cat /new/repo/path/README



Versioning an existing project with a new git repository
cd /path/to/your/existing/code 
git init

Pointing git init to an existing project directory will execute the same initialization setup as mentioned above, but scoped to that project directory.
git init <project directory>

Cloning an existing repository: git clone
git clone <repo url>

Saving changes to the repository: git add and git commit
cd /path/to/project 
echo "test content for git tutorial" >> CommitTest.txt 
git add CommitTest.txt 
git commit -m "added CommitTest.txt to the repo"

Repo-to-repo collaboration: git push

Configuration & set up: git config
Once you have a remote repo setup, you will need to add a remote repo url to your local git config, and set an upstream branch for your local branches. The git remote command offers such utility.

git remote add <remote_name> <remote_repo_url>


This command will map remote repository at  to a ref in your local repo under . Once you have mapped the remote repo you can push local branches to it.

git push -u <remote_name> <local_branch_name>
This command will push the local repo branch under < local_branch_name > to the remote repo at < remote_name >.

The git config command lets you configure your Git installation (or an individual repository)
For example, 
git --global user.name "John Smith" git config --global user.email john@example.com

Create a new git repository for an existing code base
cd /path/to/code \ 
git init \ 
git add . \ 
git commit


Cloning to a specific folder
git clone <repo> <directory>

it’s important to create atomic commits so that it’s easy to track down bugs and revert changes with minimal impact on the rest of the project.

git add <file>
git add <directory>
Stage all changes in <directory> for the next commit.
git add -p

git add .
git commit

git commit -a
git commit -m "commit message"
git commit -am "commit message"

By default git diff will show you any uncommitted changes since the last commit.
git diff

HEAD???

git diff can be passed Git refs to commits to diff. Some example refs are, HEAD, tags, and branch names. Every commit in Git has a commit ID which you can get when you execute GIT LOG. You can also pass this commit ID to git diff.

Comparing files from two branches
git diff main new_branch ./diff_test.txt

.gitignore
Ignored files are usually build artifacts and machine generated files that can be derived from your repository source or should otherwise not be committed. Some common examples are:


git status
The git status command displays the state of the working directory and the staging area. It lets you see which changes have been staged, which haven’t, and which files aren’t being tracked by Git. Status output does not show you any information regarding the committed project history. For this, you need to use git log.


The git log command displays committed snapshots. It lets you list the project history, filter it, and search for specific changes. While git status lets you inspect the working directory and the staging area, git log only operates on the committed history.

reset, revert, checkout, clean

One of the best utilities for reviewing the history of a Git repository is the git log command.

You can view all commits across all branches by executing git log --branches=*. The command git branch is used to view and visit other branches. Invoking the command, git branch -a will return a list of all known branch names. One of these branch names can then be logged using git log.

When you have found a commit reference to the point in history you want to visit, you can utilize the git checkout command to visit that commit. Git checkout is an easy way to “load” any of these saved snapshots onto your development machine. During the normal course of development, the HEAD usually points to main or some other local branch, but when you check out a previous commit, HEAD no longer points to a branch—it points directly to a commit. This is called a “detached HEAD” state, and it can be visualized as the following:

Checking out an old file does not move the HEAD pointer. It remains on the same branch and same commit, avoiding a 'detached head' state. You can then commit the old version of the file in a new snapshot as you would any other changes. So, in effect, this usage of git checkout on a file, serves as a way to revert back to an old version of an individual file. For more information on these two modes visit the git checkout page

You can use git checkout to view the “Make some import changes to hello.txt” commit as follows:
git checkout a1e8fb5
This makes your working directory match the exact state of the a1e8fb5 commit. 

To continue developing, you need to get back to the “current” state of your project:
git checkout main

Once you’re back in the main branch, you can use either git revert or git reset to undo any undesired changes.






Creating a repository

Creating a branch
-- merge it
ou can use branches to experiment and make edits before committing them to main.



Have you ever saved different versions of a file? Something like:

story.txt
story-edit.txt
story-edit-reviewed.txt
Branches accomplish similar goals in GitHub repositories.

==> Try git with a pretend book

Making and committing changes


Opening a pull request


When you open a pull request, you're proposing your changes and requesting that someone review and pull in your contribution and merge them into their branch. Pull requests show diffs, or differences, of the content from both branches. The changes, additions, and subtractions are shown in different colors.


Merging your pull request


Create a git init template and initialize a new git repository from the template
mkdir -p /path/to/template \ 
echo "Hello World" >> /absolute/path/to/template/README \
git init /new/repo/path --template=/absolute/path/to/template \ 
cd /new/repo/path \ 
cat /new/repo/path/README



Versioning an existing project with a new git repository
cd /path/to/your/existing/code 
git init

Pointing git init to an existing project directory will execute the same initialization setup as mentioned above, but scoped to that project directory.
git init <project directory>

Cloning an existing repository: git clone
git clone <repo url>

Saving changes to the repository: git add and git commit
cd /path/to/project 
echo "test content for git tutorial" >> CommitTest.txt 
git add CommitTest.txt 
git commit -m "added CommitTest.txt to the repo"

Repo-to-repo collaboration: git push

Configuration & set up: git config
Once you have a remote repo setup, you will need to add a remote repo url to your local git config, and set an upstream branch for your local branches. The git remote command offers such utility.

git remote add <remote_name> <remote_repo_url>


This command will map remote repository at  to a ref in your local repo under . Once you have mapped the remote repo you can push local branches to it.

git push -u <remote_name> <local_branch_name>
This command will push the local repo branch under < local_branch_name > to the remote repo at < remote_name >.

The git config command lets you configure your Git installation (or an individual repository)
For example, 
git --global user.name "John Smith" git config --global user.email john@example.com

Create a new git repository for an existing code base
cd /path/to/code \ 
git init \ 
git add . \ 
git commit


Cloning to a specific folder
git clone <repo> <directory>

it’s important to create atomic commits so that it’s easy to track down bugs and revert changes with minimal impact on the rest of the project.

git add <file>
git add <directory>
Stage all changes in <directory> for the next commit.
git add -p

git add .
git commit

git commit -a
git commit -m "commit message"
git commit -am "commit message"

By default git diff will show you any uncommitted changes since the last commit.
git diff

HEAD???

git diff can be passed Git refs to commits to diff. Some example refs are, HEAD, tags, and branch names. Every commit in Git has a commit ID which you can get when you execute GIT LOG. You can also pass this commit ID to git diff.

Comparing files from two branches
git diff main new_branch ./diff_test.txt

.gitignore
Ignored files are usually build artifacts and machine generated files that can be derived from your repository source or should otherwise not be committed. Some common examples are:


git status
The git status command displays the state of the working directory and the staging area. It lets you see which changes have been staged, which haven’t, and which files aren’t being tracked by Git. Status output does not show you any information regarding the committed project history. For this, you need to use git log.


The git log command displays committed snapshots. It lets you list the project history, filter it, and search for specific changes. While git status lets you inspect the working directory and the staging area, git log only operates on the committed history.

reset, revert, checkout, clean

One of the best utilities for reviewing the history of a Git repository is the git log command.

You can view all commits across all branches by executing git log --branches=*. The command git branch is used to view and visit other branches. Invoking the command, git branch -a will return a list of all known branch names. One of these branch names can then be logged using git log.

When you have found a commit reference to the point in history you want to visit, you can utilize the git checkout command to visit that commit. Git checkout is an easy way to “load” any of these saved snapshots onto your development machine. During the normal course of development, the HEAD usually points to main or some other local branch, but when you check out a previous commit, HEAD no longer points to a branch—it points directly to a commit. This is called a “detached HEAD” state, and it can be visualized as the following:

Checking out an old file does not move the HEAD pointer. It remains on the same branch and same commit, avoiding a 'detached head' state. You can then commit the old version of the file in a new snapshot as you would any other changes. So, in effect, this usage of git checkout on a file, serves as a way to revert back to an old version of an individual file. For more information on these two modes visit the git checkout page

You can use git checkout to view the “Make some import changes to hello.txt” commit as follows:
git checkout a1e8fb5
This makes your working directory match the exact state of the a1e8fb5 commit. 

To continue developing, you need to get back to the “current” state of your project:
git checkout main

Once you’re back in the main branch, you can use either git revert or git reset to undo any undesired changes.
