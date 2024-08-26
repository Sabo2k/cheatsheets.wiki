# ✨ Create a Repository

### From Scratch 
```console
$ git init [Projektname]
```

### Existing Repository
```console
$ git clone [Projekt-URL]
```

# 🔎 Observe your Repository

### git status
lists new changes to files not yet committed
```console
$ git status
```
In the following example, a developer commited some changes to a README-file on his machine and didn't push it yet to the main branch:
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
```console
$ git diff
```

You can also show all staged and unstaged file changes
```console
$ git diff HEAD
```

or you can show the changes between two commit-IDs
```console
$ git diff commit1 commit2
```

### git blame
lists the change dates and authors for a file
```console
$ git blame [Datei]
```

### git show
shows the file changes for a commit-ID or file
```console
$ git show [commit-ID oder Datei]
```

### 📄 git log
shows the full change history

```console
$ git log
```

It will give you a list of all the previous commits, which you can scroll through using the arrow keys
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
```console
$ git log -p [Datei oder Verzeichnis]
```

To make the output more readable, include the flags ```--graph```, ```--oneline``` and ```--decorate```.
You can then see a more consise overview and how different branches connect together. 
```console
$ git log --graph ---oneline --decorate
```

# 🌿 Working with branches

### git branch
lists all local branches
```console
$ git branch
```

You can also include the remote branches using the Options ```-av```. 
It will also show you the last commit message of each branch

```console
$ git branch -av
```

The ```git branch``` command can also be used to create new branches
```console
$ git branch [Branch-Name]
```

To delete a branch, use the option ```-d```

```console
$ git branch -d [Branche-Name]
```

### git checkout
switches to a branch and updates the working directory
```console
$ git checkout my_branch
```

### 🔀 git merge
merges one branch into another branch

```
$ git merge [Branch, die in die aktuelle Branch geholt werden soll]
```

In the following example, we merge ```branch_a``` into ```branch_b```:
```console
$ git checkout branch_b
$ git merge branch_a
```

If you get a conflict and want to get everything back to how it was, run:
```console
git merge --abort
```

### 🏷️ git tag
tags the current commit
```console
$ git tag [Tag-Name]
```

# Make a change
### git add 
stages the file(s), ready for commit
```console
$ git add [Datei oder Verzeichnis]
```

To stage all files, use the wildcard ```.```:
```console
$ git add .
```

### git commit

commits all staged files to versioned history

```console
$ git commit -m "Commit-Message""
```

To include the ```git add``` commit, use the options ```-am```:

```console
$ git commit -am "Commit-Message"
```

> 💡 The ```--amend``` tricks only work if you haven't pushed your commit to a remote repository

If you want to change your latest commit-message, you can use the flag ```--amend```. Running this command when there are no added files lets you edit the previous commit’s message. 

```console
$ git commit --amend -m "Commit-Message"
```

If you want to update your latest commit with additional files, simply use ```git add``` and then commit with ```--amend```.   
To keep the same commit message, include the ```--no-edit``` flag

```console
$ git add .
$ git commit --amend --noedit
```

### ➡️ git push
pushes local changes to the origin
```console
$ git push
```

### 🔄 git reset
discards the changes of a file
```console
$ git reset [Datei oder Verzeichnis]
```

If you want to reset everything to the last commit, use the option ```--hard```

```console
$ git reset --hard
```

### ↩️ git revert

lets you go back to a certain commit

> 💡 If you pushed something to the repository and want to undo a commit, simply use this command and go back to a certain commit and work from there. 

```console
$ git revert [Commit-ID]
```

### 💾 git stash

will remove your changes from your working directory and save them for later use without commiting to the repository.

```console
$ git stash save coolstuff
```

To find your saved changes, include ```list```
```console
$ git stash list
stash@{0}: On master: coolstuff
```

To get the saved changes, include ```apply``` with the corresponding index
```console
$ git stash apply 0
```

To delete the last made stash, add ```drop```
```console
$ git stash drop
```

To delete a specific stash, type
```console 
$ git stash drop stash@{n}  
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
```console
$ git fetch
```

### ⤵️ git pull
gets the latest changes from origin and merges
```console
$ git pull
```
