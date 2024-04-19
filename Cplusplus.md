# Allgemeines
- 1979 als Erweiterung von C entwickelt
- Ergänzungen:
    - objektorientiertes Programmieren
    - generische Programmierung

C++ Programme sind aufgebaut aus Teilen, die "Funktionen" und "Klassen" genannt werden. Die C++ Standardbibliothek bildet dabei eine reichhaltige Sammlung von existierenden Funktionen und Klassen, die in neuen Anwendungen wiederverwenbar sind.

# Entwicklung von C++ Programmen
6 Phasen:
1. **Editieren:** Programmierer schreibt Quellcode mit Befehlen und speichert ihn in Textform
2. **Präprozessor:** Ergänzung und Ersetzung auf Textebene
3. **Compiler:** Übersetzung d. Quellcodes in Maschinensprache und Erstellung einer Objektdatei
4. **Linker:** verbindet Objektdatei mit Standardbibliothek
5.**Laden:** Programm: wird auf Arbeitsspeicher übertragen
6. **Ausführen:** Das Programm führt die Befehle aus


# Datentypen
- **bool:** true oder false
- **short:** Mindestbereich ist -32.768 bis +32.767
- **long:** Mindestbereich ist zwischen -2.147.483.648 bis +2.147.483.647 
- **long long:** Mindestbereich liegt zwischen
- **int:** wird am meisten verwendet
- **char:** Zeichen, kann auch zur Darstellung kleiner ganzer Zahlen verwendet werden (-128 bis +127)
- **double:** Kommazahl mit vielen Nachkommastellen
- **float:** Kommazahl mit weniger Nachkommastellen als double
- **size_t:** Ganzzahlige Nummer ohne Vorzeichen

# Bedingungen

### if Auswahlanweisung
```c++
if(Bedingung)
{
    Anweisung;
}
```

### if...else Zweifachanweisung
```c++
if(Bedingung)
{
    Anweisung;
}
else
{
    Anweisung;
}
```

### Andere if...else Schreibweise
```c++
int a;
cin >> a;
cout << endl;
cout << (a > 10 ? "Zahl ist größer als 10" : "Zahl ist kleiner als 10");
```

### Geschachtelte Anweisung
```c++
if(studentGrade >= 50)
{
    cout << "Bestanden";
}
else if(studentGrade == 0)
{
    cout << "Durchgefallen";
}
```

### switch case
```c++
int number;
cout << "Bitte geben Sie eine Zahl von 1-3 ein: ";
cin >> number;

switch(number)
{
    case 1:
        cout << "Sie haben eine 1 eingegeben.\n";
        break;

    case 2:
        cout << "Sie haben eine 2 eingegeben.\n";
        break;

    case 3:
        cout << "Sie haben eine 3 eingegeben.\n";
        break;

    default:
        cout << "Ungültige Eingabe!\n";
        break;
}
```

# Schleifen

### while Schleife
```c++
// Eine Aktion wird wiederholt, solange die Bed. wahr ist
int product = 1;

while(product <= 1000)
{
    product = 2 * product;
}
```

### for Schleife
```c++
for(Initialisierung; Schleifenbedingung; Inkrementierung)
{
    Anweisung;
}
```

### Endlosschleifen
```c++
for(;;)
{
    ...
}
```
oder 
```c++
while(true)
{
    ...
}
```

### break und continue
```c++
int a
cin >> a;
for(i = 0; i <= 10; i++)
{
    if(i == 5)
    {
        if(a == 1)
        {
            continue;
        }
        else
        {
            break;
        }
    }
}
```

### do...while
```c++
/** 
 * funktioniert wie while Anweisung, testet jedoch
 * die Bedingung, nachdem der Schleifenkörper 
 * ausgeführt wurde!
 */

do
{
    Anweisung;
}
while(Bedingung)
```

# Zeiger
Ein Zeiger ist eine Variable, die die Adresse einer anderen Variable im Speicher d. Computers enthält. 
Es ist eine Methode, um einen zweiten Namen für eine Variable zu definieren.

### Beispiel

```c++
int a = 5;
int* zeiger;
zeiger = &a;
```

- Die erste Zeile besagt: "Gehe los und finde 1 Byte große Speicherzelle im Speicher, weise ihr den Namen a zu und initialisiere sie mit 5."
- Die nächste Zeile besagt: "Gehe los und finde eine Speicherzelle im Speicher, die groß genug ist, um die Adresse einer Integer-Variable aufzunehmen und weise ihr den Namen zeiger zu."
- Die dritte Zeile besagt: "Weise der Variable zeiger die Adresse von a zu."


### Zugriff auf die Originalvariable
```c++
/**
 * Mit Hilfe von Zeigern können wir auch auf die
 * Originalvariable indirekt zugreifen und sie
 * manipulieren
 */

int a = 5;
int* zeiger = &a;

cout << a << endl; // Ausgabe: 5

cout << zeiger << endl; // Ausgabe: Adresse von a

// "Interpretiere die Adresse, die du gespeichert hast.
// Gib den Wert, auf den du zeigst, aus."
cout << *zeiger << endl;

*zeiger = 42; // Auf a über zeiger zugreifen

cout << a << endl; // Ausgabe: 42
```