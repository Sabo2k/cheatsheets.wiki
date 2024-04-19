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

# Wichtigste Stringfunktionen

### assign
- weist dem String einen anderen String zu

```c++
string str1 = "Hamster";

string str2;
str2.assign(str1);

string str3("Hamster"); // weitere Möglichkeit zur Zuweisung von Strings
```

### at
```c++
string str = "Hallo";

cout << str.at(3); // Ausgabe: l
```

### length und size
- gibt die Länge des Strings als Anzahl der zeichen zurück

```c++
string str = "1234";
cout << str.length(); // Ausgabe: 4
cout << str.size();   // Ausgabe: 4
```

### substr
- Holt einen bestimmten String aus einem anderen String
- Parameter 1: Startposition
- Parameter 2: Länge d. gewünschten Teilstrings

```c++
string str;

str = "012345WICHTIG";

cout << str.substr(6, 7); // Ausgabe: WICHTIG
```

### swap
- Vertauscht den Inhalt von zwei Strings
```c++
sring str1 = "Apfel";
string str2 = "Birne";

str1.swap(str2);

cout << str1 << endl; // Ausgabe: Birne
cout << str2 << endl; // Ausgabe: Apfel
```

### find
- sucht einen String in einem anderen String 
- gibt Anfangsposition im String zurück 
```c++
string str = "1234HALLO";
cout << str.find("HALLO") << endl; // Ausgabe: 5
```

### rfind
```c++
string str = "012345HALLO012345";
cout << str.rfind("012345", 5); // Ausgabe: 11
```

### find_first_of
```c++
string str = "aeiou xyz lmnop";

cout << str.find_first_of("pl") << endl;    // Ausgabe: 10
cout << str.find_first_of("lmnop") << endl; // Ausgabe: 3 
```

### find_last_of
- sucht nach Position d. letzten Auftritts eines Zeichens aus dem Argumentstring und gibt dessen Position zurück

```c++
string str = "aeiou xyz lmnop";
cout << str.find_last_of("pl") << endl; // Ausgabe: 10
```

### count
- Zählt die Anzahl an Vorkommnisse eines best. Zeichens in einem String

```c++
string str = "Hallooo";

int count = str.count(str.begin(), str.end(), 'o'); // 3
```

### compare
- gibt 0 zurück, falls Strings identisch sind
- gibt positive Zahl zurück, falls String lexikalisch größer als Argument ist
- gibt negative Zahl zurück, falls String lexikalisch kleiner als Argument ist


2 Versionen: 

- Version mit 5 Argumenten:
    - ersten beiden Argumente geben Startindex und Länge im akt. String an
    - drittes Argument enthält Vergleichsstring
    - letzten beiden Argumente geben Startindex und Länge d. Vergleichsstrings an
- Version mit 3 Argumenten:
    - ersten beiden Argumente geben Startindex und Länge im akt. String an
    - drittes Argument legt Vergleichsstring fest
    

```c++
str str1 = "Hallo";
str str2 = "Hallo";

if(str1.compare(str2) == 0)
{
    cout << "str1 und str2 sind gleich";
}
else
{
    cout << "str1 und str2 sind ungleich";
}
```

### erase
```c++
string str = "(Hello)-World.";
char noise = "()-.";

for(int i = 0; i < strlen(noise); ++i)
{
    str.erase(remove(str.begin(), str.end(), noise[i]), str.end());
}

cout << str << endl; // Ausgabe: HelloWorld
```

### replace
- ersetzt einen String oder ein Zeichen durch einen anderen String oder ein Zeichen
```c++
string str = "12345,43";
replace(str.begin(), str.end(), ',', '.'); // Ersetzt alle ',' durch '.'
```

### insert
```c++
string str = "012345";
str.insert(3, "HALLO");

cout << str; // Ausgabe: 012HALLO345
```

### transform
```c++
stirng str = "Hello World";

transform(str.begin(), str.end(), str.begin(), 
[](unsigned char c)
{
    return toupper(c);
});
```

### to_string
Mit ```to_string``` können Integer zu Strings umgewandelt werden.
```c++
string str = to_string(42);
```

### stoi
Mit ```stoi``` können Strings zu Integern umgewandelt werden.
```c++
string str = "42";
int num = stoi(str);
```

### stod
Mit ```stod``` können Strings zu Doubles umgewandelt werden.
```c++
string str = "42.05";
double num = stod(str);
```

### resize
- ändert die Länge des Strings
- zweites Argument kann genutzt werden, um ein bestimmtes Zeichen bis zum Ende des Strings anzuhängen
```c++
string str1 = "Barbecue"; // Länge: 8
string str2 = "Hallo";    // Länge: 5

str1.resize(20, '.'); // Barbecue............
str2.resize(15, 'o'); // Hallooooooooooo
```

# Strings konkatinieren

### Konkatinierung mit + Operator
Mit Hilfe des ```+``` Operators können Strings miteinander kombiniert werden. 
```c++
string str1 = "Hello";
string str2 = "World";

string str3 = str1 + " " + str2;
```

### Konkatinierung mit append
```c++
string str1 = "Hello";
string str2 = "World";

str1.append(" ");
str1.append(str2);

cout << str1 << endl; // Ausgabe: Hello World
```

# Stringstreams

### Integer in String umwandeln
```c++
#include <iostream>
#include <sstream>
#include <string>
using namespace std;

int main()
{
    int num = 23;

    stringstream s;

    s << num;
    string str_num;
    s >> str_num;

    cout << num << endl;     // Ausgabe: 23
    cout << str_num << endl; // Ausgabe: 23
}
```

### String in Integer umwandeln
```c++
#include <iostream>
#include <sstream>
#include <string>
using namespace std;

int main()
{
    string str_num = "23";

    stringstream s; 
    s << str_num;

    int num;
    s >> num;

    cout << num; // Ausgabe: 23
}
```

# Funktionen

## Funktionen
- erlauben es dem Programmierer, eine größere Aufgabe in kleinere Einzelaufgaben aufzuteilen
- Anweisungen werden nur einmal geschrieben und können an mehreren Stellen des Programms wiederverwendet werden
- vermeiden Wiederholung von Code

## Beispiel einer Funktion
```c++
void function()
{
    cout << "function was called!\n";
}

int main()
{
    function(); // Kontrolle wird an "function" übergeben
    // hier weitermachen, wenn die Kontrolle zu main zurückkommt
}
```

## Funtkionen überladen

```c++
/**
 * Funktionen können mehrmals mit verschiedenen
 * Datentypen definiert werden.
 */

void function()
{
    // irgendwas machen...
}

void function(int a)
{
    // irgendwas mit einem Integer machen
}

void function(char b)
{
    // irgendwas mit einem char machen
}
```

# Standardfunktionen

## cmath

## Zufällige Zahlen erzeugen
```c++
#include <cstdlib>

int player_throw = 1 + rand() % 6; // zufällige Zahl zwischen 1 und 6 erzeugen
```

# throw und catch

```c++
int main() try
{
    cout << "Hello World";
}
catch(exception &e)
{
    cout << e.what() << endl;
    return -1;
}
```

# Variablen

## Globale und lokale Variablen

- **global:** Auf die Variable kann von allen Funktionen zugegriffen werden
- **lokal:** sind nur innerhalb der Funktion bekannt, in der sie deklariert wurden

```c++
int global_var = 5;

int function(int param)
{
    param += global_var;
    return param;
}

int main()
{
    int a = 2;

    function(a);
    cout << a << endl;
}
```

## static Keyword
```c++
/**
 * Die Variable a wird mit 1 initialisiert, wenn function zum
 * ersten Mal aufgerufen wird. Die Funktion ändert ihren Wert 
 * danach auf 2. Die Variable behält den Wert 2 in allen nach-
 * folgenden Aufrufen bei: Sie wird nicht neu initialisiert, 
 * nachdem sie erstellt wurde. D.h. der Initialisierungsteil 
 * wird bei jedem nachfolgendem Aufruf von function zukünftig 
 * ignoriert.
 */

void function()
{
    static int a = 1;
    a = 2; // a bleibt von jetzt an bei jedem Aufruf 2
}

```

## enum Keyword
Mehrere ganze Zahlen können durch Bezeichner dargestellt werden.  
Man sollte hierbei immer bei 0 anfangen!
```c++
enum Status { CONTINUE = 0, WON = 1, LOST = 2 };
```
# Arrays
Ein Array ist eine Datenstruktur, die mehrere Datenelemente desselben Typs enthält (z.B. Integer oder Strings).

Die zwei wichtigsten Arten sind:

- **Array:** Behälter, der immer die gleiche Größe hat
- **Vector:** Größe kann während der Programmausführung geändert werden


## Beispiel eines Arrays
Bei Arrays werden die Werte immer ab 0 nummeriert. D.h. bei einem Array mit 10 Werten, muss man auf sie mit dem Index 0-9 zugreifen.
```c++
#include <array>
using namespace std;

int main()
{
    array<int, 10> myArray;

    // Alle Werte in myArray auf 0 setzen:
    for(int i = 0; i <= myArray.size(); i++)
    {
        myArray[i] = 0;
    }
}
```

## Deklarationsmöglichkeiten eines Arrays
```c++
/**
 * Erzeuge einen Array mit 5 Elementen. 
 * Die Indexwerte sind 0, 1, 2, 3, 4.
 * Die einzelnen Werte sind 10, 20 ..., 50
 */ 
array<int, 5> myArray = { 10, 20, 30, 40, 50 };

/**
 * Initialisiert das 1. Element explizit mit 0 und die
 * restlichen 9 Elemente explizit mit 0
 */
array<int, 10> myNullArray = {0}; 
```

## Schleife über ein Array
```c++
array<int, 5> myArray = { 1, 2, 3, 4, 5 };

/**
 * Es wird über jedes Element in myArray durchgegangen.
 * Dabei ist i stets der Index des "aktuellen" Elements 
 */
for(int i : myArray)
{
    cout << myArray[i] << endl;
}
```

## Mehrdimensionale Arrays
```c++
// Erzeuge einen Array bestehend aus 2 Arrays
array<array<int, 2>, 2> multiArray = { 1, 2, 3, 4 };
```

## Mehrdimensionales Array ausgeben
```c++
#include <iostream>
#include <array>
using namespace std;


const int rows = 2; 
const int columns = 3;


int main()
{
    array< array < int, columns >, rows > a = { 1, 2, 3, 4, 5, 6 };
    array< array < int, columns >, rows > b = { 1, 2, 3, 4, 5 };
    array< array < int, columns >, rows > c = { 1, 2, 3 };
    
    cout << "Werte von a:" << endl;
    printArray(a);

    cout << "\nWerte von b:" << endl;
    printArray(b);

    cout << "\nWerte von c:" << endl;
    printArray(c);
}


void printArray(const array< array < int, columns >, rows> & myArray)
{
    // Gehe durch die Zeilen:
    for(auto& row : myArray)
    {
        // Gehe durch die Spaltenwerte der akt. Zeile:
        for(auto& element : row)
        {
            cout << element << " ";
        }
        cout << endl;
    }
}
```

## Manipulation von Mehrdimensionalen Arrays
```c++
// Alle Werte einer Zeile auf 0 setzen:
for(int i = 0; i < 4; i++)
{
    a[2][i] = 0;
}

// Alle Elemente aufsummieren:
int sum = 0;
for(auto& row : a)
{
    for(auto& element : row)
    {
        sum += element;
    }
}
```


# Vektoren

```c++
#include <vector>
using namespace std;

int main()
{
    vector<int> myVector = { 10, 20, 30 };

    myVector.push_back(40); // 40 am Ende von myVector hinzufügen

    cout << "Größe von myVector: " << myVector.size() << endl; // Größe beträgt nun 4
    cout << myVector[3] << endl;

    myVector.pop_back(); // Letztes Element entfernen
}
```

# Map

# Multimap

# Set


