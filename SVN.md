# Differences to Git
See this <a href="https://entwickler.de/programmierung/git-vs-subversion-svn-welches-versionskontrollsystem-sollten-sie-nutzen">article</a>

# svn update
To update your local repository, run:
```
svn up
```

# svn status
First 6 rows contain information about status of files
| abbrivation | meaning                         |
|-------------|---------------------------------|
| ''          | no change                       |
| A           | file was scheduled for addition |
| D           | file was scheduled for deletion |
| M           | file was modified               |
| ?           | not under version control       |
| C           | file has conflict               |

# svn revert
To drop local changes of a file, run:
```
svn revert [file]
```

# svn add
To add a new file, run:
```
svn add [file]
```

# svn commit
To "push" the change, run
```
svn commit [file] -m "Commit Message"
```

# svn diff
To show differences between your local repository and the remote one, run:
```
svn diff
```

# svn log
To list the change history of your repository, run:
```
svn log
```