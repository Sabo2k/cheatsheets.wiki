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

## whoami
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

## passwd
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

Mit ```cd``` oder ```cd ~``` kann man direkt zum ```HOME```-Verzeichnis navigieren. 

```console
user@laptop$ cd
```
oder
```console
user@laptop$ cd ~
```

## mkdir
creates a new directory

```console
user@laptop$ mkdir newDirectory
user@laptop$ ls
newDirectory
```

You can create nested directories by adding the option ```-p```

```
user@laptop$ mkdir dir1/dir2/dir3
user@laptop$ ls
dir1
user@laptop$ ls dir1
dir2
```

## rmdir

## touch
erzeugt eine leere Datei
```console
user@laptop$ touch file.txt
```

## rm
löscht eine Datei

```console
user@laptop$ rm file.txt
```

Mit der den Optionen ```-rf``` lassen sich Verzeichnisse mit samt ihren enthaltenen Dateien löschen.

```console
user@laptop$ rm -rf dir3
```

## mv
kann Dateien verschieben oder umbenennen. Es gibt zwei Parameter:
- Name der zu verschiebenden (oder zu umbenennenden) Datei
- Zielverzeichnis oder neuer Name

### Verschieben
```console
user@laptop$ ls
dir1 dir2 dir3
user@laptop$ mv dir2 dir1/
user@laptop$ ls
dir1 dir3
```

### Umbenennen
```console
user@laptop$ ls 
dir1 dir2 dir3
user@laptop$ mv dir1 verzeichnis
user@laptop$ ls 
dir2 dir3 verzeichnis
```

## cp
kopiert Dateien. Es gibt zwei Parameter:
- Name der zu kopierenden Datei
- Name der Kopie (oder Name eines Verzeichnisses, welches die Kopie enthalten soll)

```console
user@laptop$ ls
dir1 dir2 dir3
user@laptop$ cp dir1 dir2/
user@laptop$ ls dir2
dir1
```

## chmod
ändert Zugriffsrechte (change mode)

## ln
erzeugt einen **Link**. Normalerweise besteht eine Datei aus ihrem Namen und den Daten, die sie enthält. Ein Link ist ein reiner Dateiname ohne dazugehörige Daten. Er verweist also auf eine andere Datei, welche Daten enthält. 

Links helfen dabei, Platz zu sparen, erleichtern die Pflege von Datenbeständen und verhindern die Nötigkeit von Kopien beim Verwalten. 

Ein Link hat immer alle Zugriffsrechte gesetzt.

Wenn als Linkname nur ein Verzeichnis angegeben wird, entsteht in diesem Verzeichnis ein Link mit demselben Namen wie die ursprüngliche Datei, auf die er verweist.

```console
user@laptop$ ln file.txt linkedfile
```

## cat
zeigt Inhalt einer Datei an. 

```console
user@laptop$ cat file.txt
```

## more

## less

## head

## tail

## cut

## file

ermittelt den Typ einer Datei. Das System gibt eine Schätzung aus, was die genannte Datei enthalten könnte (nicht immer zutreffend)

```console
user@laptop$ file *
dir1: directory
dir2: directory
```

## lp

## nano

## vi

## find

## grep

## split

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

## Ausgabe umlenken

## Processes

### jobs

### Syntax
```console
jobs
```

### Example

### cron

## Shell Programmierung

### Variablen

### Positionsparameter

### Spezialparameter

### Variablen mit Namen

### Kontrollstrukturen

### Here Document

### Return Codes