# Uniplexed Information and Computing System (UNIX)

## Einloggen
- Unix: Multiuser- und Multitasking-System
    - mehrere User können auf einer Unix-Maschine gleichzeitig arbeiten
    - jeder User kann mehrere Programme aufrufen, die alle zur gleichen Zeit ausgeführt werden
- Anmeldung: Daten vor dem Zugriff der anderen User schützen

```
login: benutzername
password: passwort
```

Erfolgreiche Anmeldung: Eingabeaufforderung des Systems (**Prompt**) erscheint und man sich automatisch im eigenen ```HOME```-Verzeichnis. 

```console
user@laptop$
```

## Unix-Dateikonzept
- **Datei:** Bereich auf einem Datenträger, der logisch zusammenhängende Daten enthält und mit einem Namen versehen ist
- **Verzeichnis:** Ordner, der Dateien enthält, kann ineinander verschachtelt sein
- **Besitzer:** Jede Datei hat einen Besitzer (owner), kann festlegen, welcher der anderen Benutzer auf welche Weise auf seine Dateien zugreifen darf
- **HOME-Verzeichnis:** Verzeichnis, das mit dem einzelnen Benutzer gehört, welches er beliebieg beschreiben und verändern kann

## whoami
zeigt Benutzernamen an
### Syntax
```console
$ whoami
```
### Beispiel

```console
user@laptop$ whoami
user
```

## passwd
ändert aktuelles Passwort
### Syntax
```console
$ passwd
```

### Beispiel
```console
user@laptop$ passwd
Old password:
New password:
Re-enter new password:
Password changed
user@laptop$
```

## ls
listet Inhalt des aktuellen Verzeichnis auf

- jeder Eintrag ist ein Datei- oder Verzeichnisname
- Dateien, die mit einem ```.``` beginnen, nennt man **versteckte Dateien**
- Ein ```.``` als erstes Zeichen eines Dateinamens entspricht dem ```hidden```-Attribut in DOS
- ```ls``` entspricht ```DIR /w``` in DOS

### Syntax
```console
$ ls [Option] [Datei oder Verzeichnis]
```

### Beispiel
```console
user@laptop$ ls
dir1 dir2 dir3
```

### Optionen

| Option | Beschreibung                                                                                                               |
|--------|----------------------------------------------------------------------------------------------------------------------------|
| -l     | gibt Liste mit Berechtigungen der Dateien, Verzeichnissen, Datei- und Verzeichnisgrößen sowie Änderungsdatum und -zeit aus |
| -a     | gibt versteckte Dateien und Verzeichnisse aus                                                                              |
| -t     | sortiert Ausgabe nach Änderungsdatum                                                                                       |
| -r     | sortiert Ausgabe rückwärts                                                                                                 |

## cd
wechselt das aktuelle Verzeichnis. Das aktuelle Verzeichnis lässt sich jederzeit wechseln, wobei nur ein Verzeichnis zu einem bestimmten Zeitpunkt das aktuelle Verzeichnis ist. 

### Syntax
```console
$ cd [Pfad]
```
### Beispiel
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
erzeugt ein neues Verzeichnis

```console
user@laptop$ mkdir neuerOrdner
user@laptop$ ls
dir1 dir2 dir3 neuerOrdner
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
splits a file into multiple files

into files of size 500 MB each: 
```
split myLargeFile.txt -b 500m
```
into files with 10000 lines each: 
```
split myLargeFile.txt -l 10000
```

![](https://i.sstatic.net/1egGz.png)

## Ausgabe umlenken

## Prozesse

### jobs

```console
jobs
```

### cron

## Shell Programmierung

### Variablen

### Positionsparameter

### Spezialparameter

### Variablen mit Namen

### Kontrollstrukturen

### Here Document

### Return Codes