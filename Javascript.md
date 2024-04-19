# PHP vs Javascript
- PHP-Code interessiert nur den Server  
- Javascript interessiert nur den Browser bzw. den Webclient

# hilfreiche Javascript Funktionen

- ```alert(Text)```: zeigt Text in Popup-Box
- ```console.log(Text)```: schreibt Text in Konsolenfenster d. Browsers (in Debugsicht)
- ```eval(Zkette)```: interpretiert übergebenes Argument als Code; gibt Ergebnis zurück (z.B. Objekt)
- ```isFinite(Wert)```: auf numerischen Wertebereich prüfen
- ```isNaN(Wert)```: auf nicht-numerischen Wertebereich prüfen
- ```parseFloat(Zkette)```: in Kommazahl umwandeln
- ```parseInt(Zkette)```: String(anfang) in Ganzzahl umwandeln
- ```Number(Wert)```: Wert in Zahl umwandeln
- ```String(Wert)```: Wert in Zeichenkette umwandeln
- ```encodeURI(Zkette)```: CGI-Parameter für URL kodieren
- ```decodeURI(Zkette)```: CGI-Parameter für URL dekodieren
- ```Zahl.toFixed(n)```: Zahl als String mit n Nachkommastellen (javascript rechnet viel mit Floats...)

# Zeitsteuerung

### Verzögerte Ausführung
```javascript
window.setTimeout(Funktion, n); // in n msec wird die Funktion aufgerufen
```
### Periodische Ausführung
```javascript
let ID = window.setInterval(Funktion, Periodendauer); // Periodendauer in msec, Rückgabe-Id identifiziert Timer-Objekt
window.clearInterval(ID); // beendet periodische Ausführung
```

# use strict
Schreibe am Anfang jeder Funktion ```"use strict";```
```javascript
function dosomething()
{
  "use strict";
}
```

Wenn nach dem Einbau von "use strict;" seltsame Effekte auftreten
- Browserkonsole (F12) auf Fehlermeldungen prüfen
- Analysetools verwenden (https://www.jslint.com, https://eslint.org/demo)

# Wie platziere ich JS-Code in HTML-Code
### "extern" in eigener JS-Datei
```html
<script src="MyJS.js> </script>"
```
### "eingebettet" in HTML-Code
```html
<script>
 // ... ECMAScript Anweisungen...
</script>
```
### falls Skriptausführtun deaktiviert ist
```html
<noscript>
  <p>Bitte aktivieren Sie Javascript !</p>
</noscript>
```

# Ereignisse & Handler
### vordefinierte HTML-Ereignisse
- **Maus**: onclick, ondblclick, onmousedown, onmouseup, onmouseover, onmousemove, onmouseout
- **Tastatur**: onkeydown, onkeypress, onkeyup
- **Formular**: onchange, onfocus, onblur, onsubmit, onreset
- **Datei**: onload, onunload, onabort

### Beispiel mit Funktion als Event-Handler
```html
<p onclick="Funktionsaufruf(27)"> anklickbarer Text </p>

<input type="radio" onclick="document.forms['f1'].submit();" ... />
```

### Reihenfolge von Maus-Ereignissen
- beim Schieben:
  - **onmouseover**: Cursor geht in den Objektbereich
  - **onmousemove**: wiederholt, solange in Objektbereich

- beim Klicken:
  - **onmousedown**: Maus gedrückt
  - **onmouseup**: Maus loslassen
  - **onclick**
  - **ondblclick**

- beim Verlassen:
  - **onmouseout**: Cursor verlässt Objektbereich

# Formulare
Wenn ein HTML-Formular abgeschickt wird, soll noch geprüft werden, ob die Daten vollständig & sinnvoll sind
ALSO: Definiere eine Funktion mit Boolschen Ergebnis!

```javascript
function formulardatenOK()
{
  if      (!Field1_OK) return false;
  else if (!Field2_OK) return false;
  else                 return true; // liefert true, wenn alles ok ist
}
```

in HTML:
```html
<form ... onsubmit="return formulardatenOK();">
  <input type="submit" value="Abschicken">
</form>
```

# Initialisieren und Aufräumen

## Im ```<body>```:
```html
<body onload="Initialisieren();"
        onunload="Aufraeumen();">
```
## über DOM:
- "Liebes Dokument, gib mir mal die Elemente (Achtung es liefert einen Array zurück) anhand ihres Tagnamens"
- Wir hängen onload an die Funktion ```Initialisieren()```
- ```body.onload``` ruft "Konstruktor" der Seite auf (nachdem die HTML-Datei geladen wurde)
```javascript
document.getElementsByTagName("body")[0].onload = Initialisieren
document.getElementsByTagName("body")[0].onunload = Aufraeumen
```

# DOM (Document Objekt Modell)
![](domidee.png)
- **Idee**: Mache den "internen Baum" durch Standard-Schnittstellen allgemein zugänglich
- Skriptsprachen können browserunabh. HTML-Seiten im Browser verändern
- Websiten können komfortabel wie klassische GUI-Clients implementiert werden

![](domhierarchie.png)

## **Knoten und Kernklassen**
- Ausgangspunkt ist ```document``` oder ein **Element-Knoten**
- Zugriff auf eindeutiges Element per ```id```:
  - ```Knoten = document.getElementById("xyz")```
  - jedes benötigte HTML-Element mit eindeut. ```id``` bezeichnen
- Zugriff auf Elemente aus **Collection** mit demselben Tag:
  - ```Knoten = document.getElementsByTagName("h3")[2]```
- Zugriff auf Elemente aus **Collection** mit demselben ```name```:
  - ```Knoten = document.getElementsByName("abc")[0]```
  - nicht jedes Tag darf ein ```name```-Attribut haben
  - es gibt evtl. mehrere Elemente mit demselben ```name```
- alle Varianten liefern einen **HTML-Element-Knoten** ab

## **HTML-Knoten und HTML-Collections**
- Klassen "HTML..." haben entsprechende **Collections**
  - HTMLDocument: images, forms, anchors, applets, links
  - HTMLFormElement: elements
- Aus diesen Collections kann per ```id``` oder ```name``` ausgewählt werden
  - ```id``` hat Vorrang
  - ```name``` ist nicht bei allen Tags zulässig
 
### Bsp:
```javascript
MeinFormular = document.forms["Anmeldung"]; // Hey Dokument, gibt mir deine forms als Array
MeinFormular.elements["Eingabe"].value = 0;
```

## **name vs id**
- ```name``` ist **NUR BEI MANCHEN** Tags zulässig
  - nicht unbedingt eindeutig!
  - für versch. Zwecke eingesetzt (z.B. ```<input>```)
- ```id``` ist bei **ALLEN** Tags zulässig
  - muss dateiweit eindeutig
- ALSO: Lieber ```id``` für Knotenadressierung benutzen!
- id muss mit Buchstaben beginnen, dann Buchstaben/Ziffern/ - _ : .

## **Weitere Knotenzugriffe**
- Bei Handlerfunktionen:
- ```this``` verweist auf das Element, in dem der Code steht
  - ```<div onclick="Verbergen(this);>...</div>"
  - nur innerhalb eines HTML-Tags gültig

## **Baumoperationen**
Node, Document und Element bieten Methoden zum Durchwandern und Manipulieren d. Baums:
### Methoden zur Erzeugung
```javascript 
Document.createAttribute() // Attributknoten
Document.createElement() // HTML-Elementknoten
Document.createTextNode() // Knoten für TExtinhalt
```
### Attribute zum Durchwandern
```javascript
Node.attributes, 
Node.childNodes, 
Node.parentNode,
Node.firstElementChild, 
Node.lastElementChild, 
Node.nextElementSibling, 
Node.previousElementSibling 
// ACHTUNG: Leerzeichen zw. Tags weden in leere Textknoten abgebildet!
// Wenn man diese Knoten auch erreichen will:
Node.firstChild, 
Node.lastChild, 
Node.nextSibling, 
Node.previousSibling
```
### Methoden zur Strukturänderung
```javascript
Node.appendChild(...)
Node.removeChild(...)
Node.setAttributeNode(...)
Node.removeAttribute(...)
```
## **Zugriff auf Attribute**
- Alle Attribute in DOM2-HTML sind Strings




# AJAX

## **Funktionsprinzip**
− HTML-Seite wird nicht neu geladen
− Daten werden bei Bedarf im Hintergrund vom Server
nachgeladen
− JavaScript behandelt verschiedene Ereignisse
und manipuliert bei Bedarf das DOM

## **Clientseitig - AJAX**

- Es sollen nun Daten eingefügt werden, die der Webserver liefert -> ```XMLHttpRequest```

### Beispiele:

- Beispiel aus Vorlesung
```javascript
let request = new XMLHttpRequest();  // RequestObject anlegen
request.open("GET", "Zeit.php");  // definiert URL für Datenabfrage
request.onreadystatechange = processData; // Callback-Handler zuordnen
request.send(); // Request abschicken
```

- Beispiel aus Praktikum

```javascript
function requestData() { // fordert die Daten asynchron an
    request.open("GET", "KundenStatus.php"); // URL für HTTP-GET
    request.onreadystatechange = processData; //Callback-Handler zuordnen
    request.send(null); // Request abschicken
}
```

#### Damit wir die Anfrage bearbeiten können, benötigen wir immer eine Callback-Funktion ( Siehe Kommentar oben ) , die überprüft, ob die Daten tatsächlich übertragen wurden. 

- Beispiel aus Vorlesung

```javascript
function processData() {
if(request.readyState === 4) { // Uebertragung = DONE
    if (request.status === 200) { // HTTP-Status = OK
      if(request.responseText != null)
          process(request.responseText);// Daten verarbeiten
      else console.error ("Dokument ist leer");
   } else console.error ("Uebertragung fehlgeschlagen");
} else ; // Uebertragung laeuft noch
}

function process (intext) { // Text ins DOM einfuegen
let myText = document.getElementById("myText");
myText.firstChild.nodeValue = intext;
document.getElementById("myb").value="Fertig!";
}
```


- Beispiel aus Praktikum

```javascript

function processData() {
    if(request.readyState == 4) { // Uebertragung = DONE
        if (request.status == 200) {   // HTTP-Status = OK
            if(request.responseText != null)
                process(request.responseText);// Daten verarbeiten
            else console.error ("Dokument ist leer");
        }
        else console.error ("Uebertragung fehlgeschlagen");
    } else ;          // Uebertragung laeuft noch
}

const process = (jsonString) => {
    let counter = 0;
    "use strict";
    let section = document.getElementById("orderSection");
    const customerObj = JSON.parse(jsonString);
    const customerKeys = Object.keys(customerObj);
    if (customerKeys.length === 0){
        return;
    }

    for (let i = 0; i < customerKeys.length ; i++) {
        let orderId = customerKeys[i];
        addParagraph(orderId, section);
        for (let j = 0; j < customerObj[orderId].length; j++) {

            let pizzaKeys = Object.keys(customerObj[orderId][j]);

            for (let k = 0; k < pizzaKeys.length; k++) {
                let pizzaName = pizzaKeys[k];
                let status = customerObj[orderId][j][pizzaKeys];
                addParagraph(pizzaName, section);
                addParagraph(statusHandler(status), section);
                counter++;

            }

        }

    }
};
```

### AJAX - Details

1. Mit einem XMLHttpRequest können auch Daten an den Server geschickt werden
− per GET: request.open("GET", "script.php?name="+encodeURI(value))
− per POST: request.send("key1="+value1+"&key2="+value2)
− das auf dem Webserver aufgerufene Programm
(URL aus request.open) muss die Daten dann entsprechend verarbeiten
2. Ein XMLHttpRequest wird nur einmal ausgeführt
− Damit Daten regelmäßig und zeitnah aktualisiert werden, muss der Request zyklisch abgeschickt werden
- Die Methode requestData wird z.B. sekündlich aufgerufen mit:
```javascript
window.setInterval (requestData, 1000);
```
- Das Aktivieren der zyklischen Abfrage kann z.B. in einer init()-Funktion erfolgen, die über onload aufgerufen wird

### JSON - Hinweise

- JavaScript erkennt bestimmte JSON-Formate und führt automatisch JSON.parse() aus.
  Dann muss man es nicht mehr aufrufen, sonst gibt es einen Fehler! ABER, manchmal müssen wir das selbst aufrufen.


## **Serverseitig (PHP) - AJAX**

### Vorgehensweise:

1. zuerst die gewünschten Daten beschaffen 
2. die Daten in eine leicht auswertbare Datenstruktur "verpacken"
(z.B. in ein assoziatives Array $Array_mit_Daten)
3. die Daten in einen JSON-String umwandeln ( in generateView() )
```php
$JSON_Data = json_encode($Array_mit_Daten);
```
4. den JSON-String in die Ausgabe schreiben ( in generateView() )
```php
echo $JSON_Data; 
```


### Cache - Probleme?

```html
header("Content-Type: application/json; charset=UTF-8");
header("Cache-Control: no-store, no-cache, must-revalidate"); // HTTP/1.1
header("Expires: Sat, 01 Jul 2000 06:00:00 GMT"); // vergangenes Datum
header("Cache-Control: post-check=0, pre-check=0", false); // fuer IE
header("Pragma: no-cache");
session_cache_limiter('nocache'); // VOR session_start()!
session_cache_expire(0);
```