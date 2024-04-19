
# Grundgerüst einer HTML5-Datei

```html
<!DOCTYPE html>
<htmllang="de">  
  <head>
    <metacharset="UTF-8" />
    <title>Text des Titels</title>
  </head>
  <body>
    <p>Eigentlicher Inhalt</p>
  </body>
</html>
```

# Sonderzeichen und Umlaute

```html
<  &lt;
>  &gt;
ä  &auml;
ö  &ouml;
ü  &uuml;
Ä  &Auml;
Ö  &Ouml;
Ü  &Uuml;
&  &amp;
ß  &szlig;
"  &quot;
€  &euro;
```

## **Tags (Marken) und Attribute**
```html
<h2 id="hallo">Willkommen in unserem Hotel</h2>
```
## **Standalone Tags**
```html
Willkommen <br/> 
auf unserer Homepage
```

oder

```html
<meta charset="UTF-8"/>
```

## Universalattribute
- id
- class
- title
- style
- lang
- dir

```html
<h2 
   id="JB007" 
   class="mycssstyleclass" 
   title="mytooltip" 
   style="color:red" 
   lang="de" 
   dir="ltr"
>
   Hallo
</h2>
```

## **Entwicklerdefinierte Datenattribute**

### Zu jedem Tag können Datenattribute hinzugefügt werden
- mit dem Prefix "data-" zur Kennzeichnung
```html
<ol> <li data-preis="4.99">Pizza Salami</li> ... </ol>
```

## **Logische Formatierung - Markiert die Bedeutung von Textabschnitten**
```html
- <em> emphatisch (betont) 
- <strong> stark betont 
- <samp> Beispiel 
- <dfn> Definition 
- <cite> inline-Zitat (z.B. für Eigennamen; oft kursiv)
- <q cite="URL"> Zitat mit Quellenangabe
```
## **Strukturierung von Text**

- Überschriften 
```html
<h1> Überschrift der höchsten Gliederungsebene 
<h6> Überschrift der niedrigsten Gliederungseben
```
- Abschnitte
```html
<p> Textabsatz 
<div> allgemeiner Block 
<span> Inline-Element 
```
- Aufzählungen (nummeriert oder auch nicht) 
```html
<ol>, <ul>, <li> - ordered list, unordered list, list item
```
- Zeilenumbruch erzwingen und verhindern
```html
<br /> expliziter Zeilenumbruch (standalone tag) 
&nbsp; geschütztes Leerzeichen – verhindert Zeilenumbruch 
&shy; soft hyphen – Bindestrich bei Bedarf
```
  
## **Tabelle**
```html
<table> 
  <caption>Meine Tabelle</caption> 
  <tr> 
    <th>Kopfzelle: 1. Zeile, 1. Spalte</th> 
    <th>Kopfzelle: 1. Zeile, 2. Spalte</th> 
  </tr> 
  <tr> 
    <td>Datenzelle: 2. Zeile, 1. Spalte</td> 
    <td>Datenzelle: 2. Zeile, 2. Spalte</td> 
  </tr> 
  <tr> 
    <td>Datenzelle: 3. Zeile, 1. Spalte</td> 
    <td>Datenzelle: 3. Zeile, 2. Spalte</td> 
  </tr> 
</table> 
```
## **Bilder**
```html
<img> für GIF, PNG, JPG, SVG
```
- **notwendige Attribute:**
  - <span style="color:lightgreen">src</span> - Quelldatei
  - <span style="color:lightgreen">alt</span> - Ersatztext, der ausgegeben wird, wenn die Grafik nicht angezeigt werden kann (Screenreader, Ladeprobleme)
  - Dient die Grafik nur zur Veranschaulichung (z.B. Bild einer Pizza neben Namen einer Pizza) wird alt="" gesetzt
- **optionale Attribute:**
  - width, height - Breite + Höhe in Pixeln (besser in CSS machen)
  - title - Text, der als Tooltip angezeigt wird

## **Verweise (Hyperlinks/Anker)**
```html
<a href="http://www.xyz.de/datei.htm">hier ist ein Link</a>
```

## **Strukturierung von Websiten**

- ```<section>``` fasst zusammengehörige Inhalte zsm.
- ```<article>``` Textabschnitt, der eigenständig Inhalt abdeckt
- ```<body>``` kann mehrere ```<section>```s und ```<article>```s haben
- ```<nav>``` Navigationsbereich
- ```<header>``` und ```<footer>``` Kopf-/Fußzeilenbereich
- ```<aside>``` Blöcke an der Seite

![](websitestruktur.png)

### Strukturguide: 

![](strukturguide.png)


## **section**
- Jeder ```<section>``` Abschnitt sollte identifizierbar sein, üblicherweise durch Einfügen einer Überschrift (h1-h6 Element) 
als Kindelement des <section> Elementes.
- Wenn der Inhalt des ```<section>``` Elementes sinnvoll getrennt zu syndizieren ist, benutzt man stattdessen das ```<article>``` Element
- ```<section>``` soll nicht als allgemeines Containerelement benutzt werden, dafür gibt es ```<div>```. Insbesondere gilt dies, wenn die Einteilung ausschließlich für CSS-Zwecke gedacht ist. Als Faustformel gilt, dass ein mit  <section> ausgezeichneter Abschnitt auch in der Gliederung des Dokumentes erscheinen sollte.

## **Formular**
🡲 Formulare regeln Übermittlung von Eingabedaten  
🡲 Eingabedaten werden an Server übermittelt und dort ausgewertet  
🡲 Eingabeelemente werden einem ```<form>``` zugeordnet

```html
<form 
   action="/cgi-bin/Echo.pl"
   id="form_id" 
   method="get" 
   accept-charset="UTF-8"
>
</form>
```

- ```action```: legt fest, **wohin** die Daten geschickt werden (# steht für sich selbst)
- ```method```: legt fest, **wie** die Daten übertragen werden  
    - ```get```: übermittelt Parameter für Abfrage (z.B. Suchmaschine)
    - ```post```: übermittelt Daten für Speicherung (z.B. Bestellung)
- ```accept-charset```: zur Sicherheit gegen willkürliche Benutzereinstellungen
  
### Formulare zur Datenübertragung an Webserver

- Daten werden für Formularelemente übertragen, wenn sie einem ```<form>``` zugeordnet sind und ein ```name```-Attribut haben
- Inhalt von Formularen: 
    - ein- und mehrzeiliges Textfeld: ```<input type="text" name=... />``` bzw. ```<textarea>...</textarea>```
    - Listbox und Combobox: ```<select name=...><option>...```
    - Radiobuttons und Checkboxen: ```<input type="radio" name="x".../>``` bzw. ```<input type="checkbox" name=.../> ```
    - Schaltflächen und verborgene Felder: ```<input type="button" ... onclick.../>``` bzw. ```<input type="hidden".../>``` (hidden sieht man nicht, wird aber trotzdem mitgeschickt)
    - Abschicken von Formularen: ```<input type="submit".../>```
    - Beschriftung von Formularelementen: ```<label>,<fieldset> und <legend>```
    - Email: ```input type="email" ... />```
    - Datum: ```input type="date" ... />```
    - Zahlen: ```input type="number" ... />```
    - Farben: ```input type="color" ... />```

## **Eingabefelder**
### einzeilige Textbox:
```html
<input 
   type="text" 
   name="zuname" 
   value="Muster" 
   size="30"
   maxlength="40" 
   placeholder="Ihre Eingabe"
   readonly 
/>
```

### mehrzeiliges Textfeld
```html
<textarea 
   name="feedback" 
   cols="50"
   rows="10" 
   placeholder="viiiiel Text"
>
</textarea>
```

### Passwortfeld mit \*-Anzeige
wie einzeilige Textbox, aber mit ```input type="password"```

## **Auswahllisten**

### Listbox:
```html
<select name="top4[]" size="3" multiple>
  <option selected> 1. Möglichkeit</option>
  <option> 2. Möglichkeit</option>
  <option value="3"> 3. Möglichkeit</option>
  <option> 4. Möglichkeit</option>
</select>
```

- ```size``` bestimmt Höhe in Zeilen  
- ```<option selected>``` für Vorauswahl  
- ```<option value="xyz">``` überträgt den ausgewählten Wert als xyz (ohne value, dann den ausgewählten Text)  

### Combobox:
🡲 Listbox mit ```size="1"```

### Mehrfachauswahl:
- Attribut ```multiple```  
- Bei erlaubter Mehrfachauswahl eckige Klammern: ```name="top4[]"```  
- PHP macht dann daraus Array  
 
![](box.png)

## **Schaltflächen und verborgene Felder**

### Allgemeine Schaltfläche für JavaScript-Ereignisse:
```html
<input 
   type="button" 
   name="Start" 
   value="Startseite" 
   onclick="self.location.href='http://www.xyz.de/'" 
/>
```
### Schaltfläche zum Absenden von Formulardaten:
🡲 wie oben, jedoch ```type="submit"``` ; ```onclick``` nicht nötig  

### Schaltfläche zum Löschen von Formulardaten:
➜ wie oben, jedoch ```type="reset"``` ; ```onclick``` nicht nötig   

### verborgenes Datenfeld (z.B. für Sessionverwaltung):
```html
<input 
   type="hidden" 
   name="sessionID" 
   value="4711" 
/>
```

## **Radiobuttons**
```html
<input type="radio" name="OK" value="1" />
<input type="radio" name="OK" value="2" />
<input type="radio" name="OK" value="3" checked/>
```

🡲 Vorauswahl durch Attribut ```checked```  
🡲 Beschriftung durch ```label``` 

## **Checkboxen**
```html
<input 
   type="checkbox" 
   name="zutat" 
   value="salami"
/> <!--"on" wenn value fehlt -->
```
- übermittelt wird ```value``` nur für angekreuzte Checkboxen  
- Vorauswahl durch Attribut ```checked```  
- Beschriftung durch ```label```  

## **Beschriftung von Formularelementen**
![](label.png)

- Formularelemente haben kein Attribut für Text (Der Text "Vorname" im Beispiel haben für den Browser keinen Zusammenhang)   
- Mit ```labels``` wird ein logischer Bezug zw. Formularelement und Beschriftungstext hergestellt  

```html
<label>Zuname:
    <input type="text" id="nachname" name="Zuname"/>
</label>
```
🡲 Alternativ wird der Bezug über eine ```id``` und das Attribut ```for``` hergestellt:  
```html
<label for="nachname"></label>
```

## **Gruppierung von Formularelementen**
- Größere Formulare bestehen oft aus *Gruppen* von Elementen  
  - Bsp Bestellformular: Absender, bestellte Produkte, Formular absenden usw.  
- Umrahmung zusammengehöriger Gruppen mit ```<fieldset>...</fieldset>```  
- Unterhalb des einleitenden ```<fieldset>```-Tags und vor den ersten Formularinhalten der Gruppe sollte eine **Gruppenüberschrift** für die Elementgruppe sein  
- Schließe Gruppenüberschrifttext in die Tags ```<legend>...</legend>``` ein  

## **HTML-Beispiel**
```html
<!DOCTYPE html>
<html lang="de">

<head>
    <meta charset="UTF-8" />
    <!-- für später: CSS include -->
    <!-- <link rel="stylesheet" href="XXX.css"/> -->
    <!-- für später: JavaScript include -->
    <!-- <script src="XXX.js"></script> -->
    <title>Pizza</title>
</head>

<body>
    <section>
        <h1>Bestellung</h1>
        <h1>Speisekarte</h1>
        <img src="pizza.png" alt="">
        <p>Margherita</p>
        <p>4.00 €</p>
        <img src="pizza.png" alt="">
        <p>Salami</p>
        <p>4.50 €</p>
        <img src="pizza.png" alt="">
        <p>Hawaii</p>
        <p>5.50 €</p>
    </section>
    <section>
        <h1>Warenkorb</h1>
        <form action="https://echo.fbi.h-da.de/" method="post" accept-charset="UTF-8">
            <select multiple name="Pizzen" size="6" tabindex="1">
                <option selected>Margherita</option>
                <option>Salami</option>
                <option>Hawaii</option>
            </select>
            <p>14.50 €</p>
            <p>
                <label> Ihre Adresse:
                    <input type="text" name="Adresse" value="Musterstraße 1234" size="30" maxlength="40"
                        placeholder="Ihre Eingabe" />
                </label>
            </p>
            <input type="reset" name="Löschen" value="Alle löschen"><br>
            <input type="button" name="Auswahl Löschen" value="Auswahl Löschen"
                onclick="self.location.href='https://echo.fbi.h-da.de/'" />
            <input type="submit" name="Bestellen" value="Bestellen" />
        </form>
    </section>
</body>

</html>
```
![](pizza.png)