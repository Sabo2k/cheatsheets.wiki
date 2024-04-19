# CSS

https://jigsaw.w3.org/css-validator/#validate_by_input

1. [Beispiel1](#beispiel1)
2. [Syntax](#syntax)
3. [Was kann CSS?](#waskanncss)
4. [Einbindung von CSS in HTML](#einbindung)
5. [Ausgabemedien](#ausgabemedien)
6. [Maßeinheiten - Druckausgabe](#druckausgabe)
7. [Absolute Maßeinheiten für Bildschirmausgabe](#absoluteeinheiten)
8. [Relative Maßeinheiten](#relativeeinheiten)
9. [Standardformate modifizieren](#standardformatemodifizieren)
10. [Standardformate kontextabhängig](#standardformatekontextabhängig)
11. [Klassenzugriff mit .<class_name>](#klassenzugriff)
12. [Zugriff per id](#idzugriff)
13. [Eigenschaften, die keine Attribute von HTML-Blöcken sind](#eigenschaften)
14. [Weitere Selektoren](#selektoren)
15. [Mehrfachdefiniton von Formaten](#mehrfachdefinitionformate)
16. [Farben](#farben)
17. [Hintergrundgrafik](#hintergrundgrafik)
18. [float, clear, overflow](#layoutattribute)
19. [Flexbox](#flexbox)


## **Beispiel**
```css
/* example.css */
* {
    margin: 0.2em;
    padding: 0.2em;
    color: blue;
    background-color: lightgrey
}

body {
    font: 1em Calibri;
    width: 50%
}

h1 {
    font-size: 1.5em;
}

.myclass {
    text-align: center;
}

#inhalt_ID {
    border: 0.1em solid white;
}
```

## **Syntax**
 
<img src="anatomie.png" alt="basics" width="550"/>

## **Was kann CSS? <a name="waskanncss"></a>**

- Definition physischer Attributsätze für
  - vordefinierte logische Formate (Überschrift 2, Aufzählung, ...)
  - selbstdefinierte Format-Klassen
  - einzelne (Text-)Blöcke

- vielfältige physische Attribute
  - Schriftart, -größe, -stil, Zeichen- und Zeilenabstand, Einrückung
  - Text- und Hintergrundfarbe, Rahmen

- freie Platzierung und Überlappung von Objekten
  - Animation von Objekten / Ein- und Auszoomen

- Erkennung und Anpassung an vielfältige Ausgabemedien
  - (z.B. Druck, Handy oder Screenreader)

## **Einbindung von CSS in HTML <a name="einbindung"></a>** 

#### "extern" in eigener CSS-Datei
```html
<link 
    rel="stylesheet" 
    type="text/css"
    href="datei.css"
/>
```

## **Ausgabemedien <a name="ausgabemedien"></a>**

```css
@media screen {
   /*Style-Sheet-Definitionen für den Bildschirm*/
}
@media print {
   /*Style-Sheet-Definitionen zum Drucken*/
}
```

## **Maßeinheiten - Druckausgabe <a name="druckausgabe"></a>** ( NUR DRUCKAUSGABE!!!!!! )

- **pt (point):** pt traditionell üblich für Schriften
- **cm, mm, in (inch):** cm, mm, in (für Positionen und Abstände)

- Umrechnung
   - 1 inch = 1 Zoll = 2.54 cm
   - 1 pt = 1/72 inch = 0.0352778 cm; 

## **Absolute Maßeinheiten für Bildschirmausgabe <a name="absoluteeinheiten"></a>**

1. px (Pixel) werden traditionell 1:1 dargestellt
2. Maßeinheiten (pt, cm etc.) werden umgerechnet
3. px wurde umdefiniert:  die Einheit ist jetzt "relativ" (zum Display)!

## **Relative Maßeinheiten <a name="relativeeinheiten"></a>**

#### % prozentualer Anteil bezogen auf 
- **font-size:** die font-size des umschließenden Blocks
- **width und height:** die Breite bzw. Höhe des umschließenden Blocks
- **margin und padding:** die Breite bzw. Höhe des eigenen Blocks

### em, ex Höhe des Buchstaben M bzw. x der elementeigenen Schrifthöhe (näher am User 😊)
- font-size: die font-size des umschließenden Blocks
- andere Attribute: Wert von font-size des selben Elements
- ermöglicht z.B. Abstände (padding / margin) abhängig von der Schriftgröße

### rem Höhe von M im root-Element
- idR. das body-Tag mit Schriftgröße 16pt
- ermöglicht relative Größenfestlegung unabh. von Verschachtelungstiefe


## **Standart-Formate modifizieren <a name="standardformatemodifizieren"></a>**

```css
p {
     border: 0.1em solid black;
     font-family: Calibri, Helvetica;
}

h3 {
     text-align: center;
     color: #AABBCC;
}

/* Wildcard gilt für alle Tags */
* {
     color: green;
}

/* verbirgt die Aufzählungspunkte */
ul {
     list-style: none;
}
```

## **Standart-Formate kontextabhängig <a name="standardformatekontextabhängig"></a>**

```css
h1 {
     color: red;
}

h1 em {
     color: blue;
     font-weight: normal;
}

/*h1 em = verschachtelt (Überschrift wird plötzlich blau und kursiv*/
```

```html
<h1>Eine Überschrift mit <em>Style-Sheets</em></h1>
```

## **Klassenzugriff mit .<class_name> <a name="klassenzugriff"></a>**

```css
.Warnung {
     color: #DC0081
}

.Zitat {
     color: #00DFCA
}
```

```html
<p class="Hinweis">beachten Sie bitte</p>
<p class="Fussnote">das nur am Rande</p>
<p class="Warnung">Achtung! Aufpassen!</p>
<blockquote class="Zitat">
   des Pudels Kern
</blockquote>
````
## **Zugriff per id mit ```#``` <a name="idzugriff"></a>**

### Definition in CSS:
```css
#Block1 {
     font-weight: bold;
     font-style: italic;
}

#Hotw3 {
     text-decoration: underline;
}
```

### Anwendung in HTML:
```html
<p id="Block1">Extra-Formatierung</p>
<p>Einfacher Text mit <em id="Hotw3">Hotword</em></p>
```

## **Eigenschaften, die keine Attribute von HTML-Blöcken sind <a name="eigenschaften"></a>**

Beispie: Ein Link hat üblicherweise versch. Farben (blau, dann nach draufklicken dann lila). 

```css
a:link {
     color: blue;
}

/* normaler Link */
a:visited {
     color: green;
}

/* bereits besucht */
a:active {
     color: red;
}

/* gerade angeklickt */
a:hover {
     color: yellow;
}

/* unter dem Mauszeiger */
a:focus {
     color: black;
}

/* mit Tastatur angewählt */
```

```css
p:first-line {
     font-weight: bold;
}

p:first-letter {
     font-size: large;
     color: red;
}

/*macht 1. Buchstaben riesig*/
```

## **Weitere Selektoren <a name="selektoren"></a>**

In den eckigen Klammern ist irgendein HTML-Attribut. Wir können es z.B. spezifizieren, wenn 
wir alle Bilder suchen, die ein src-Attribut mit nem best. Bild haben. 

- ```[target]``` - Wählt alle Tags mit einem Attribut target
- ```[target=xyz]``` - Wählt alle Tags mit einem Attribut target, das den Wert xyz hat
- ```p:nth-child(2)``` - Wählt alle p-Tags, die das 2-te Kind von irgendeinem Tag sind

## **Mehrfachdefiniton von Formaten <a name="mehrfachdefinitionformate"></a>**

- Wenn Browser ein HTML-Element anzeigen soll, muss er die zugehörigen Style-Definitionen umsetzen
   - aber es gibt oft **mehrere** zutreffende Definitionen für ein CSS-Attribut eines best. HTML-Elements


#### z.B. CSS-Attribut ```color```:

- Browser-Default definiert schwarz
- Wir können viele Definitionen für die Formatierung machen: 
   - ```* {color: red}```
   - ```body {color: blue}```
   - ```p {color: aquamarine}```
   - ```class cl:.cl {color: green}```
   - ...
- es "gewinnt" die inline-Definition
- **Spezifizität:** die spezifischste Definition für das zu formatierende Objekt gewinnt
- AUßER: ```!important``` (zw. Semicolon und Anweisung) übertrifft alle Ränge

1. Important
2. HTMLInline
3. ID Selector
4. Class Selector
5. Tag - Name


## **Farben <a name="farben"></a>**

#### Farbattribute
```css
background-color /*Hintergrundfarbe*/
color            /*Textfarbe*/
border-color     /*Rahmenfarbe*/
text-shadow      /*schattierterText*/
```

#### Notationen für Farbwerte
```css
rgb(255,140,0)      /*Farbanteile für rot, grün, blau im Bereich 0..255*/
rgb(100%,55%,0%)    /*Farbanteile im Bereich 0%..100%*/
#FF8C00 Farbanteile /*hexadezimal*/
Darkorange          /*diverse Farben mit Namen*/
```

## **Hintergrundgrafik <a name="hintergrundgrafik"></a>**

#### Auswahl des Bildes durch
```css
background-image:url(mein_bild.jpg)
```

#### Wiederholung (Kacheln eines Bildes)
```css
/*background-repeat:*/
repeat   /*Wiederholung horizontal und vertikal)*/
repeat-x /*Wiederholung nur horizontal)*/
repeat-y /*Wiederholung nur vertikal)*/
no-repeat
````

#### Position 
- background-position: **x y;**
- mit x aus **left**, **center** oder **right** und
- mit y aus **top**, **center** oder **bottom**

Beispiel:

```css
.content2 {
     background-image: url(mein_bild.jpg);
     background-position: center center;
}
```

### **Platzierung und Tiefenstaffelung**

- **position:**
  - **static** (normaler Elementfluss; Normaleinstellung)
  - **relative** (zu ursprünglicher Position im Elementfluss)
  - **absolute** (bezogen auf positioniertes Elternelement bzw. ```<body>```)
  - **fixed** (bezogen auf Browserfenster; scrollt nicht mit)
  - **top**, (bzw. **bottom**), **left**, (bzw. **right**), **width**, **height**


Beispiel:

```css
position:absolute;
top:3.5rem;
left:24rem;
width:15rem;
height:15rem;
z-index:1 /*spezifiziert die Überlagerung: Je größer die Zahl, umso weiter vorne */
```

## **Transparenz**
```css
opacity: 0.5;
```

- Einstellung über Zahl zw. 0 und 1 
- macht gesamtes Element mit Rahmen, Hintergrund transparent

### Transparent als "Farbe"
```css
background-color: transparent;
```

- macht nur das jeweilige Element transparent

## **Schrift**

- **font-family**:
  - Arial, Helvetica, "Times New Roman"
  - serif, sans-serif, cursive, fantasy, monospace
- **font-style**:
  - italic, normal
- **font-size**:
  - 12pt, 35px, 3em, 1.5cm, large
- **font-weight:**
  - bold, bolder, lighter, 100 .. 900
- Kombination
  - ```font: Calibri italic 3em;```

## **Außen- & Innenabstand**
```css
/*Außenabstand in Längenmaß:*/
margin
margin-top
margin-bottom
margin-left
margin-right

/*Innenabstand in Längenmaß:*/
padding
padding-top
padding-bottom
padding-left
padding-right

/*Achtung: width und height meinen den Inhalt!*/
```

## **Ausrichtung**
```css
line-height         /*Zeilenhöhe in Längenmaß*/
text-indent         /*Texteinrückung in Längenmaß*/
text-align: left,   /*center, right, justify*/
vertical-align: top /*middle, bottom, text-stop, text-bottom*/
```

## **Rand**
```css
/*
 * statt left geht auch: top, right, bottom
 */
border-left-width

/* statt left geht auch: top, left, right, bottom
 * statt hidden geht auch; dotted, dashed, solid, double, groove, ridge, inset, outset
 */
border-left-style: hidden
```

## **Anzeigen & Verbergen**
```css
display: /*eines der folgenen:*/
/*
 * inline:       Element wird im laufenden Textfluss angezeigt
 *               Text fließt in Lücken, welche die anderen Elemente bieten
 * block:        Rechteckig begrenztes Element steht alleine in einer Zeile
 * inline-block: Rechteckig begrenztes Element, das als Block im 
 *               Textfluss bleibt
 * none:         Element wird nicht angezeigt, folgende Blöcke verschieben sich 
 */
 
visibility: /*visible oder hidden*/
/*
 * visible: Element wird angezeigt
 * hidden:  Element wird versteckt (folgende Blöcke bleiben stehen)
 */
```

## **Beispiel2**

```css
* {
    padding: 0em;
    margin: 0em;
}

/* keine Default Abstände */

body {
    color: black;
    background-color: WhiteSmoke;
    font: 1em Verdana;
}

footer,
header {
    text-align: center;
    color: white;
    background-color: grey;
}

article {
    display: inline-block;
    width: 15em;
    border: 0.1em solid black;
    margin: 0.5em;
}

nav {
    display: block;
    margin: 0.5em;
    border: 0.2em solid grey;
    text-align: center;
}

nav li {
    font-size: 1em;
    margin: 0.1em;
    background-color: Lavender;
}

ul {
    list-style: none;
    border: 0.1em solid white;
    text-align: left;
}
```

Output:

![](output.png)

## **Navigationsmenü**
```html
<nav class="barrierefrei"><ul>
  <li><a href="#nav" title="Link zur Navigationsleiste">
      Zur Navigationsleiste</a></li>
  </ul></nav>
```

```css
.barrierefrei {
     display: none
}
/*normalerweise versteckt*/

@media braille, speech {

     /*für speech, braille*/
     .barrierefrei {
          display: block;
     }

     /*sichtbar*/
}
```

## **Media Queries <a name="mediaqueries"></a>**
Mit **Media Queries** können Eigenschaften d. Ausgabegeräts abgefragt werden:
- ermöglicht spez. CSS-Einstellungen je nach Art d. Ausgabegeräts, Fenstergröße, Displaygröße, Farbtiefe, Orientierung etc.
- Eine Website kann sich Infos abfragen und unterschiedlich reagieren

#### Beispiel Smartphones:

```html
<!--
Wenn wir ein Medium mit nem Bildschirm haben
UND die Breite ist mind. 30 und max. 480 Pixel,
DANN nimm diese .css-Datei (smartphone.css)
-->

<link rel="stylesheet" href="smartphone.css"
      media="only screen and (min-width : 320px)
             and (max-width : 480px)" />
```

## **Default-Layout im Browser <a name="default-layout-browser"></a>**
- Browser liest HTML-Datei ein und ordnet Elemente im Fenster an
- Falls Layout nicht (durch CSS) verändert wird, gilt:
  - Ausgabe erfolgt in Reihenfolge in der Reihenfolge, in der die Inhalte der HTML-Datei stehen (on the fly)
  - Fast alle HTMl-Tags werden als Rechteck ("Block"), das die gesamte Breite ausnutzt, angeordnet und erzeugen einen Zeilenumbruch
  - Lediglich die inline-Tags (z.B. ```<span>, <button>, <img/>, <a>```) erzeugen keinen Zeilenumbruch und werden innerhalb von Text ausgegeben
  - Mit CSS-Befehl: ```display: inline-block;``` bzw. ```display: block;``` kann gesteuert werden, ob ein Element als Inline-Element innerhalb eines Texts oder als Block ausgegeben wird (ideal für z.B. Smileys in Texten, siehe Whatsapp)
  - Ausgabe erfolgt überlappungsfrei

## **Layout-Vorbereitung für CSS-Formatierung**

#### Beispiel:

```html
<header>
    <h1>Kopfzeile</h1>
</header>

<nav>
    <ul>
        <li>Menu1</li>
        <li>Menu2</li>
    </ul>
</nav>

<section>
    <h2>1. Section</h2>
    <article>
        <h2>1. Artikel</h2>
        Inhalt1
    </article>
    <article>
        <h2>2. Artikel</h2>
        Inhalt2
    </article>
</section>

<footer>Fußzeile</footer>
```

#### Output:

![](lyoutoutput.png)

## **Attribute für das Layout <a name="layoutattribute"></a>**

Der Browser hat eine Website vor sich. Stellen wir uns nun vor, wir "knabbern" etwas an verschiedenen Stellen der Website etwas ab. Im folgenden Bild gibt es (in blau) ein float:left und ein float:right zu sehen:

![](knabbern.png)

```css
/* Block aus Textfluss herausnehmen */
float: left, right, none

/* Fortsetzung unterhalb eines float-Blocks */
clear: 
  left  /*unterhalb d. letzten links ausgerückten Blocks*/
  right /*unterhalb d. letzten rechts ausgerückten Blocks*/
  both  /*unterhalb d. letzten ausgerückten Blocks*/

/* wenn der Inhalt größer als der Block ist */
overflow:
  visible /*Blockgröße passt sich an*/
  hidden  /*Inhalt abschneiden*/
  scroll  /*Inhalt verschiebbar mit Scroll-Balken*/
  auto    /*Scroll-Balken nur bei Bedarf*/
  
/*Breitenangaben - Vorteil bei textbasierter Seite*/
width: 15%;      /*relativ zur Umgebungsgröße*/
min-width: 30em; /*z.B. falls body-Tag best. Mindestgröße haben soll*/
max-width: 50em; /*z.B. 50 Buchstaben breit*/

/*Höhenangaben - Vorteil bei textbasierter Seite*/
heigth: 40em;
min-height: 30em;
max-height: 50em;
```

### Was macht float?
- nimmt ein Element aus dem Textfluss raus und klebt es irgendwo an (z.B. am Rand rechts oder links oben in die Ecke)
- Wenn wir nun das Fenster verkleinern, dann bleiben die Element da wo sie sollen (z.B. am Rand links)
- Bsp: ```float: left``` bedeutet: Nimm dieses Element aus dem Textfluss raus und klebe es links an Bildschirmrand
- ACHTUNG: Bei float unbedingt die Breite des Fensters (width) angeben!!!

```html
<span style="display:block;
             float:right;
             width:40%">
```

### Was macht clear?
- "vergiss alles, was ich bisher mit float gesagt habe, mache die Anordnung wieder rückgängig"

### Was macht overflow
- Wenn der gesamte Text nicht reinpasst, macht overflow entweder den Block groß (visible), schneidet ihn ab (hidden), fügt einen Scrollbalken ein (scroll) oder Scrollbalken on-demand ein (auto)

### Überblick:

- Hier: Zuerst kommt der header (1)
- Dann: Bereiche 2 - 6 werden "abgeknabbert", sodass dort der Platz für die jeweiligen Elemente (z.B. Navigationsleiste etc.) "reserviert" ist
- Erst bei 7 kommt der Fließtext

![](knabbern2.png)


## **Layout mit Flexbox <a name="flexbox"></a>**
- Mehrere Kind-Elemente (flex items) werden in einen "Flex-Container" gepackt
- Platzierung der Kind-Elemente erfolgt über **2 Achsen**:
   - **Hauptachse (main axis)**
   - **Kreuzachse (cross axis)**

### Eigenschaften d. flex-containers:

Die verschiedenen flex items sollen flexibel ausgerichtet/angeordnet werden:
- **flex-direction:** Ausrichtung der Achsen
- **justify-content:** steuert Platzierung der flex items entlang Hauptachse
- **flex-wrap:** gibt an, ob überstehende Elemente in neue Zeile/Spalte rutschen 
- **align-items:** steuert Platzierung der flex items entlang Kreuzachse
- **align-content:** Platzierung bei mehrzeiliger / mehr-spaltiger Darstellung

Wir sagen also dem Container, wie er die Elemente im Container geschickt anordnen soll

https://demos.scotch.io/visual-guide-to-css3-flexbox-flexbox-playground/demos/

#### **flex-direction**
- Der Browser würde die flex items zeilenorientiert, zeilen-rückwärts, spaltenweise, spalten-rückwärts anordnen

![](flexboxdirection.png)

#### **justify-content**
- Wir können dem Browser auch sagen, wie er mit Inhalten im Sinne von Ausrichtung umgehen soll (wie wird der Platz um den Inhalt wo aufgeteilt)

![](justifycontent.png)

#### **flex-wrap**
- Wie soll der Browser mit Umbrüchen umgehen?
- Darf das Ding am Zeilenende umbrechen und dafür sorgen, dass wir eine neue Container-Zeile aufmachen (wrap)? Oder erzwingen wir,dass alles in einer Zeile bleibt (nowrap)? 

![](flexwrap.png)

#### **align-content & align-items**

- Wie sollen diese Container untereinander angeordnet werden (zentriert, oben, unten)?

![](align.png)

### Eigenschaften d. flex-items:

- **flex-grow:** legt als Zahl fest, wie stark ein Element relativ zu anderen Elementen im selben Container wächst, falls der Container mehr Platz bietet, als die Flex-Items eigentlich brauchen (0 = Element soll nicht automatisch wachsen) (alle Elemente gleicher Wert = alle gleich groß) (eins mit Wert 2 und alle anderen mit Wert 1, ist es doppelt so groß wie die anderen)
- **flex-shrink:** legt fest, wie stark ein Element relativ zu anderen Elementen im selben Container schrumpft (Wenn die Summe der Größenvorgaben der einzelnen Elemente größer ist als der Container, dann wird geschrumpft)
- **flex-basis:** legt "hypothetische Standardgröße" eines Flex-Items fest (Größenangaben sind prozentuale Werte in Bezug auf den Flex Container oder absolute Werte wie pxoder rem)