# Uniplexed Information and Computing System (UNIX)

### About
- Multiuser and Multitasking-System
- multiple users can work on one machine at the same time
- every user can call multiple programs, which all can be executed at the same time
  
### Login
allows user to protect access to files from other users

```
login: username
password: password
```

Successful Login: Input Request of the system (**Prompt**) shows up and the user is automatically located within the ```HOME```-directory. 

```console
user@laptop$
```

### File Concept
- **File:** Area containing logically related data and is given a name
- **Directory:** Folder containing files that can be nested within each other
- **Owner:** determines which of the other users can access files and directories and how; Each file has an owner
- **HOME-Directory:** Folder belonging to the individual user, which can described and changed as wanted

# Commands

## 👤 whoami
displays username

### Syntax
```console
whoami
```
### Example

```console
user@laptop$ whoami
user
```

## 🔐 passwd
changes current password

### Syntax
```console
passwd
```

### Example
```console
user@laptop$ passwd
Old password:
New password:
Re-enter new password:
Password changed
user@laptop$
```

## ls
lists the contents of the current directory

- every entry is a file or directory name
- files beginning with a ```.``` are called **hidden files**

### Syntax
```console
ls [option] [filename or directoryname]
```

### Example
```console
user@laptop$ ls
dir1 dir2 dir3
```

### Options

| Option | Description                                                                                                                |
|--------|----------------------------------------------------------------------------------------------------------------------------|
| -l     | gibt Liste mit Berechtigungen der Dateien, Verzeichnissen, Datei- und Verzeichnisgrößen sowie Änderungsdatum und -zeit aus |
| -a     | gibt versteckte Dateien und Verzeichnisse aus                                                                              |
| -t     | sortiert Ausgabe nach Änderungsdatum                                                                                       |
| -r     | sortiert Ausgabe rückwärts                                                                                                 |

## cd
- changes current directory. 
- current directory can be changed at any time 
- only one directory can be current directory at a certain point in time  

### Syntax
```console
cd [path]
```

### Example
```console
user@laptop$ ls
dir1 dir2 dir3
user@laptop$ cd dir1
```

With ```cd``` or ```cd ~``` you can go directly to your ```HOME```-directory. 

```console
user@laptop$ cd
```
oder
```console
user@laptop$ cd ~
```

## 📂 mkdir
creates a new directory

```console
user@laptop$ mkdir newDirectory
user@laptop$ ls
newDirectory
```

You can create nested directories by adding the option ```-p```

```console
user@laptop$ mkdir -p dir1/dir2/dir3
user@laptop$ ls
dir1
user@laptop$ ls dir1
dir2
```

## 🗑️ rmdir

deletes a directory

### Syntax
```console
```

### Example

```console
```

## 📄 touch
creates an empty file

### Syntax
```console
```

### Example

```console
user@laptop$ touch file.txt
```

## 🗑️ rm
deletes a file

### Syntax
```console
```

### Example

```console
user@laptop$ rm file.txt
```

Mit der den Optionen ```-rf``` lassen sich Verzeichnisse mit samt ihren enthaltenen Dateien löschen.

```console
user@laptop$ rm -rf dir3
```

## mv

moves files or renames them. It takes 2 parameters:

- name of the file to be moved or renamed
- target directory or new name

### Syntax
```console
```

### Example - Move
```console
user@laptop$ ls
dir1 dir2 dir3
user@laptop$ mv dir2 dir1/
user@laptop$ ls
dir1 dir3
```

### Example - Rename
```console
user@laptop$ ls 
dir1 dir2 dir3
user@laptop$ mv dir1 verzeichnis
user@laptop$ ls 
dir2 dir3 verzeichnis
```

## 🗐 cp
copies files. It takes 2 parameters:
- name of the file to be copied 
- name of the new copy (or filepath)

### Syntax
```console
```

### Example

```console
user@laptop$ ls
dir1 dir2 dir3
user@laptop$ cp dir1 dir2/
user@laptop$ ls dir2
dir1
```

## chmod
changes the access rights (change mode)

### Syntax
```console
```

### Example

```console
```

## ln
creates a so-called **link**. Usually, a file consists of its name and the data its containing. 
A link is a raw filename without any data. 
It simply refers to a different file, which contains data. 
Links can help saving space, simplify the care of data and prevent the need to make copies. 
A link always has every access rights.
When specifying a directory as a link name, it creates a link with the same name as the referred file in that directory

```console
user@laptop$ ln file.txt linkedfile
```

## cat
prints content of a file 

```console
user@laptop$ cat file.txt
```

## more

### Syntax
```console
```

### Example

```console
```

## less

### Syntax
```console
```

### Example

```console
```

## head

### Syntax
```console
```

### Example

```console
```

## tail

### Syntax
```console
```

### Example

```console
```

## ✂️ cut

### Syntax
```console
```

### Example

```console
```

## file

identifies the type of a file. 
The system gives only an estimation of what the specified file may be (not always accurate)

### Syntax
```console
```

### Example

```console
user@laptop$ file *
dir1: directory
dir2: directory
```

## lp

### Syntax
```console
```

### Example

```console
```

## nano

### Syntax
```console
```

### Example

```console
```

## vi

### Syntax
```console
```

### Example

```console
```

## 🔎 find

### Syntax
```console
```

### Example

```console
```

## grep

### Syntax
```console
```

### Example

```console
```

## ✂️ split

### Syntax
splits a file into multiple files

### Example

split into files of size 500 MB each: 
```console
user@laptop$ split myLargeFile.txt -b 500m
```

split into files with 10000 lines each: 
```console
user@laptop$ split myLargeFile.txt -l 10000
```

![](https://i.sstatic.net/1egGz.png)

## redirect output

## Processes

### jobs

### Syntax
```console
jobs
```

### Example

### cron

## Shell Programming

### Variables

### Position Parameter

### Special Parameter

### Variables with names

### Control Structures

### Here Document

### Return Codes