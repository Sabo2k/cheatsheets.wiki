# ✨ Create a Repository

### From Scratch 
```
git init [project name]
```

### Existing Repository
```
git clone [project URL]
```

# 🔎 Observe your Repository

### git status
lists new changes to not yet commieted files

```
git status
```

In the following example, a developer commited some changes to a README file on his machine and didn't push it yet to the main branch.
This is the output of ```git status```:
```
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
```

### git diff
shows the changes to files not yet staged. 
This gives a more detailed output of the actual lines that were added/modified/deleted in the current commit(s).

```
git diff
```

You can also show all staged and unstaged file changes
```
git diff HEAD
```

or you can show the changes between two commit-IDs

```
git diff [commit-ID] [commit-ID]
```

### git blame
lists the change dates and authors for a file

```
git blame [file]
```

### git show
shows the file changes for a file or commit-ID
```
git show [file or commit-ID]
```

### 📄 git log
shows the full change history

```
git log
```

It will give you a list of all the previous commits, which you can scroll through using the arrow keys.
```
commit d680dd179fea4f9c5ae09487e4916100fbac5f09 (origin/main, origin/HEAD)
Author: User <user@mail.com>
Date:   Tue Apr 16 10:33:03 2024 +0200

    refactor(frontend): Added smaller frontend improvements

    extracted code from DropDownButton into its own component, added smaller improvements

    #20, #18

commit f8fb9658e11261597e43b7db54abed5ec9fceeed
Author: User <user@mail.com>
Date:   Wed Apr 10 15:50:31 2024 +0200

    added Message components for ChatPage

    #20

commit 47a4d10e2ea614e013101524261f487d4fb72943
:
```

You can also show the change history for a specific file or directory including diffs
```
git log -p [file or directory]
```

To make the output more readable, include the flags ```--graph```, ```--oneline``` and ```--decorate```.
You can then see a more consise overview and how different branches connect together. 
```
git log --graph ---oneline --decorate
```

# 🌿 Working with branches

### git branch
lists all local branches
```
git branch
```

You can also include the remote branches using the Options ```-av```. 
It will also show you the last commit message of each branch

```
git branch -av
```

The ```git branch``` command can also be used to create new branches
```
git branch [branch name]
```

To delete a branch, use the option ```-d```

```
git branch -d [Branche-Name]
```

### git checkout
switches to a branch and updates the working directory
```
git checkout my_branch
```

### 🔀 git merge
merges one branch into another branch

```
git merge [branch name]
```

In the following example, we get the changes from ```branch_a``` and put them into ```branch_b```:
```
$ git checkout branch_b
$ git merge branch_a
```

If you get a conflict and want to get everything back to how it was, run:
```
git merge --abort
```

### 🏷️ git tag
tags the current commit
```
git tag [tag name]
```

# Make a change

### git add 
stages the file(s), ready for commit
```
git add [file or directory ]
```

To stage all files, use the wildcard ```.```:
```
git add .
```

### git commit

commits all staged files to versioned history

```
git commit -m "feat(gameplay): added new weapon for the player"
```

To include the ```git add``` commit, use the options ```-am```. 
This works only if you haven't pushed your commit to a remote repository

```console
git commit -am "feat(gameplay): added new weapon for the player"
```

If you want to change your latest commit-message, you can use the flag ```--amend```. Running this command when there are no added files lets you edit the previous commit’s message. 

```console
git commit --amend -m "commit message"
```

If you want to update your latest commit with additional files, simply use ```git add``` and then commit with ```--amend```.   
To keep the same commit message, include the ```--no-edit``` flag

```console
$ git add .
$ git commit --amend --noedit
```

### ➡️ git push
pushes local changes to the origin
```
git push
```

### 🔄 git reset
discards the changes of a file
```
git reset [file or directory]
```

If you want to reset everything to the last commit, use the option ```--hard```

```
git reset --hard
```

### ↩️ git revert

lets you go back to a certain commit

> 💡 Tip: If you pushed something to the repository and want to undo a commit, simply use this command and go back to a certain commit and work from there. 

```
git revert [Commit-ID]
```

### 💾 git stash

removes your changes from your working directory and saves them for later use without commiting to the repository.

```
git stash save coolstuff
```

To find your saved changes, include ```list```
```console
$ git stash list
stash@{0}: On master: coolstuff
```

To get the saved changes, include ```apply``` with the corresponding index
```
git stash apply 0
```

To delete the last made stash, add ```drop```
```
git stash drop
```

To delete a specific stash, type:
```
git stash drop stash@{n}  
```

# 📝 Edit Commit Message, which was pushed

Start a git rebase in interactive mode for the last n commits. 
```
git rebase -i HEAD~n
```

It will then show you a file, which you can edit that looks something like this: 
```
pick f7f3f6d updated REAME
pick 310154e updated README
pick a5f4a0d added file.txt

# Rebase 710f0f8..a5f4a0d onto 710f0f8
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified). Use -c <commit> to reword the commit message.
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

Replace the ``pick``` command for the commit you want to edit with ```reword```:
```
reword f7f3f6d updated REAME
```
You will then be prompted to edit your commit. Save the file and continue with the rebase. 

To push your changes, run:
```
git push --force-with-lease origin main
```

To finish your changes, run
```
git rebase --continue
```

If you want to abort, run
```
git rebase --abort
```

# 🗑️ Delete Commit, which has been pushed
Start a git rebase in interactive mode for the last n commits. 
```
git rebase -i HEAD~n
```

It will then show you a file, which you can edit that looks something like this: 
```
pick f7f3f6d updated REAME
pick 310154e updated README
pick a5f4a0d added file.txt

# Rebase 710f0f8..a5f4a0d onto 710f0f8
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified). Use -c <commit> to reword the commit message.
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

To delete a commit, comment it out:
```
# pick f7f3f6d updated REAME
```

Save the file and continue with the rebase.

To push your changes, run:
```
git push --force-with-lease origin main
```

```
git rebase --abort
```

# Synchronize Changes

### ⤵️ git fetch
gets the latest changes from origin (no merge)
```
git fetch
```

### ⤵️ git pull
gets the latest changes from origin and merges
```
git pull
```
