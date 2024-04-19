# globale assoziative Arrays

- **$GLOBALS**: Liste aller glibalen Variablen
- **$_COOKIE**: Liste aller Cookies für diesen Server
- **$_GET**: alle per GET übermittelten Formulardaten
- **$_POST**: alle per POST übermittelten Formulardaten
- **$_FILES**: Infos über mit POST hochgeladene Dateien
- **$_ENV**: alle Umgebungsvariablen 
- **$_SERVER**: Umgebungsvariablen vom Server
- **$_REQUEST**: $_COOKIE, $_GET und $_POST (d.h. potenziell gefährliche Daten vom Client)
- **$_SESSION**: Muss man selbst anlegen (in dem Moment wo php fertig ist, wird der Inhalt dieses Arrays gespeichert → Beim nächsten Mal wird dieses Array "restauriert" nachdem man ```session_start()``` aufruft)

# PHP Seitenklassen
![Klassendiagramm](https://github.com/Sabo2k/cheatsheets/blob/master/images/php/klassendiagramm.png)

## **Page**
- verwaltet Datenbankanbindung
- beinhaltet Hilfsfunktionen zur Erzeugung einer HTML-Seite
- Vorverarbeitung in Methode ```processReceivedData()```

## **Select**
- erzeugt HTML-Seite mit einem Auswahlfeld und sendet Auswahl an Result
- beinhaltet Hilfsfunktion ```insert_option``` zum Einfügen von Elementen in eine Select-Box
- implementiert Methoden ```getViewData()```, ```generateView()```, ```main()```
- ```processReceivedData()``` bleibt leer, da keine Daten empfangen werden

## **Result** (analog zu Add)
- erhält beim Aufruf ausgewählte Daten und erzeugt entsprechende HTML-Seite
- beinhaltet Methoden ```getViewData()```, ```generateView()```, ```main()```, ```processREceivedData()```
- beinhaltet Attribut zur Übergabe der Daten zwischen ```getViewData()``` und ```generateView()```

# PHP-Methoden für HTML-Seiten

## **getViewData():array**
- beschafft Daten aus Datenbank & stellt sie zur Verfügung (in Form eines Arrays)

## **generateView():void**
- Generierung und Ausgabe einer HTML-Seite mit Hilfe der Daten aus ```getViewData()```   
- D.h. wir können diese Daten hier mit HTML-Code anzeigen   

## **processReceivedData():void**
- Auswertung der  - über GET/POST - übermittelten Daten   
- Schreiben dieser Daten in die Datenbank   

## **Wie reagiert PHP auf isset()?**
>💡Tipp: Immer mit ```isset()``` Variablen auf null prüfen (v.a. bei POST und GET)   

Die Variable ```$NotExisting``` existiert nicht:

```php
if(!isset($NotExisting)) // funktioniert
{
   ...
} 
```

```php
if($NotExisting) // wirft eine Warnung in Form eines Notice in HTML-Output
{
   // führt then-Zweig NICHT aus
   ...
} 

```

```php
try
{
     if($NotExisting) {...} // Wirft eine Warnung (auch in try/catch)
}
catch(...) {...}
// führt then-Zweig NICHT aus
// und macht weiter
```

```php
if(!$NotExisting) {...} // wirft eine Warnung
// führt then-Zweig aus
// und macht weiter
```

```php
if(@NotExisting) {...} // mit Fehlerunterdrückungsoperator @ vor der Bedingung
// wird Fehler unterdrückt und FALSE geliefert
// und macht weiter
```

## **Sicherheit**
- Angriffe bei Datenbankzugriffen (SQL-Injection) verhindern:
```php
$Wert = $myDBConnection->real_escape_string($Wert); // escaped gefährliche Zeichen für Queries (/ oder . )
// Der Browser zeigt dann auch '<' auf der HTML-Seite an!
```

- Angriffe auf den Browser (Cross-Site-Scripting) verhindern:
```php
$myHTML = htmlspecialchars($myHTML); // ersetzt alle Zeichen durch nicht ausführbare Zeichen (< durch &lt; ersetzt)
```


# Sessionverwaltung

## **Was ist eine Session?**
- zeitweise bestehende Verbindung zw. Server & Client (wie ein Telefongespräch)
- erlaubt zusammenhängende Ausführung mehrerer Aktionen
	- z.B. Ausfüllen mehrerer Formulare mit jeweils zugehöriger Rückantwort
	- involvierte Anwendungen müssen auf Sessiondaten zugreifen können
- Eröffnung durch "Login"
- Beenden durch "Logout"
- Mehrere Sessions gleichzeitig möglich

## **Session-ID**
- wird vom Server beim Login generiert und beim Logout gelöscht
	- eindeutig: soll verschiedene User unterscheiden
	- zufällig: soll nicht eraten werden können
	- kryptisch: verdeckt das Bildungsgesetz
	- Erstellungs-/Verfallszeitpunkt: falls ein User sich nicht abmeldet
- wird zw. Server & Client hin- und hergereicht
- wird benutzt um Benutzer wiederzuerkennen

Ohne Cookies: 
```html
<input 
  type="hidden" 
  name="SessionID" 
  value="081512345678"
/>
```

## **Cookies**
- vom Webclient gespeicherte Daten
	- einer best. Website zugeordnet
	- können von Client & Server gelesen + geschrieben werden
	- Webclient sendet Daten bei Zugriffen auf Website an zugehörigen Webserver

Cookies in PHP:
```php
// Cookie setzen:
setcookie("SessionID", $wert, time() + 3600); // verfällt nach 3600 Sekunden (1 h)

// Cookie löschen:
setcookie("SessionID", "", time() - 3600);

// Cookie-Wert auslesen:
if(isset($_COOKIE["SessionID"]))
{
     $wert = $_COOKIE["SessionID"];
}
```

## **Sessions und Login**

### session_start()
- Beim ersten Mal aufrufen: ID wird gewürfelt und als Cookie versteckt zurückgeliefert
	- Wenn wir in PHP Variablen haben, die wir uns merken wollen für diesen User (z.B.Warenkorb mit 3 Artikeln), können wir uns einen Array ```$_SESSION``` anlegen, wo wir uns alles merken
	- PHP speichert alles, was in diesem Session-Array drinn steht
- Beim nächsten Aufruf von ```session_start()``` schaut PHP nach, ob es schon eine ID gibt: Wenn ja, dann restauriert dieses ```$_SESSION Array```
- ```session_id()``` liefert aktuelle SessionID als String
- Cookies löschen mit ```$_SESSION = array()``` oder mit ```set_cookie()```

### beim (erfolgreichen) Login
```php
session_start();
if(isset($_POST['Username']) && preg_match(...))
{
     $_SESSION["User"] = $_POST['Username'];
     $_SESSION['LastAccess'] = time();
}
```

### beim Zugriff
```php
session_start();
if(isset($_SESSION['LastAccess']) && time() - $_SESSION['LastAccess'] < SessionTimeoutSec)
{
     $user = $_SESSION["User"];
     $_SESSION['LastAccess'] = time(); // Inaktivitätsdauer = 0
     $sqlAbfrage = ... WHERE User = "$user";
}
```

# **Seitenklassen Beispiel**

```php
class Baecker extends Page
{
    /**
     * Instantiates members (to be defined above).
     * Calls the constructor of the parent i.e. page class.
     * So, the database connection is established.
     * @throws Exception
     */
    protected function __construct()
    {
        parent::__construct();
    }

    /**
     * Cleans up whatever is needed.
     * Calls the destructor of the parent i.e. page class.
     * So, the database connection is closed.
     */
    public function __destruct()
    {
        parent::__destruct();
    }

    /**
     * Fetch all data that is necessary for later output.
     * Data is returned in an array e.g. as associative array.
     * @return array An array containing the requested data. 
     * This may be a normal array, an empty array or an associative array.
     */
    protected function getViewData():array
    {
        $SQLabfrage = "SELECT status, name, ordered_article_id FROM pizzaservice.ordered_article INNER JOIN pizzaservice.article USING(article_id)
        where status < 2";
        $Recordset = $this->_database->query($SQLabfrage); // SQL-Query durchführen
        if(!$Recordset) // Wenn Datensatz leer 
        {
            throw new Exception("Kein bestellter Artikel in der Datenbank"); // Fehler
        }

        $pizzen = array(); // Array mit all unseren Datensätzen

        $Record = $Recordset->fetch_assoc(); // hole einen Datensatz
        while($Record) // Solange es einen Datensatz gibt
        {
	    // Datensatzattribute können mit $Record["attribut"] abgerufen werden
            $pizzaname = $Record["name"];
            $pizzastatus = $Record["status"];
            $orderedArticleId = $Record["ordered_article_id"];

            if(!isset($pizzen[$orderedArticleId])) // Wenn unser Array noch nicht genau diese Pizza gespeichert hat
            {
                $subarray = [];
                $pizzen[$orderedArticleId] = $subarray; // Array als value für $pizzen festlegen
            }

            array_push($pizzen[$orderedArticleId], $pizzaname); // Pizzaname in subarray reinmachen
            array_push($pizzen[$orderedArticleId], $pizzastatus); // Pizzastatus in subarray reinmachen

            $Record = $Recordset->fetch_assoc(); // hole nächsten Datensatz aus $Recordset
        }

        /*foreach($pizzen as $key=>$array)
        {
            print("KEY: $key<br />");
            echo "Pizza: $array[0] <br />";
            echo "Status: $array[1] <br />";
        }*/
        $Recordset->free();
        return $pizzen; // Alle gespeicherten Pizzen zurückgeben
    }

    /**
     * First the required data is fetched and then the HTML is
     * assembled for output. i.e. the header is generated, the content
     * of the page ("view") is inserted and -if available- the content of
     * all views contained is generated.
     * Finally, the footer is added.
     * @return void
     */
    protected function generateView():void
    {
	$pizzen = $this->getViewData(); 
        $this->generatePageHeader('Baecker', 5);
	
	/* Die Radiobuttons sowie der Submitbutton stellen eine Formular dar, welches Daten zur
	 * Datenbank schicken soll, sobald eine Änderung vorgenommen wird. Folglich müssen wir 
	 * etwas mit POST versenden. 
	 */
        echo<<<HERE
        <form action="#" method="POST">
HERE;
        // $oaid ist orderedarticleid
        // pizza[0] ist Pizzaname
        // pizza[1] ist Pizzastatus

        if (count($pizzen) === 0) // Wenn Array leer ist
	{
            echo<<<HERE
            <h2>There are currently no orders</h2>
HERE;
        }


        foreach($pizzen as $oaid=>$pizza) // Für alle Pizzen 
        {
            if($pizza[1] == 0) // wenn bestellt
            {
                echo <<<HERE
                <fieldset data-role="controlgroup">
                <legend>$pizza[0]</legend> 
                    <input type="radio" name="$oaid" value="0" checked/>bestellt
                    <input type="radio" name="$oaid" value="1"/>im Ofen
                    <input type="radio" name="$oaid" value="2"/>fertig
                </fieldset>
                <br /> 
HERE;
            }
            elseif($pizza[1] == 1) // wenn im Ofen
            {
                echo <<<HERE
                <fieldset data-role="controlgroup">
                <legend>$pizza[0]</legend>
                    <input type="radio" name="$oaid" value="0"/>bestellt
                    <input type="radio" name="$oaid" value="1" checked/>im Ofen
                    <input type="radio" name="$oaid" value="2"/>fertig
                </fieldset>
                <br /> 
HERE;
            }
            elseif($pizza[1] == 2) // wenn fertig
            {
                echo <<<HERE
                <fieldset data-role="controlgroup">
                <legend>$pizza[0]</legend>
                    <input type="radio" name="$oaid" value="0"/>bestellt
                    <input type="radio" name="$oaid" value="1"/>im Ofen
                    <input type="radio" name="$oaid" value="2" checked/>fertig
                </fieldset>
                <br /> 
HERE;
            }
            else 
	    {
                echo <<<HERE
                <fieldset data-role="controlgroup">
                <legend>$pizza[0]</legend>
                    <input type="radio" name="$oaid" value="0"/>bestellt
                    <input type="radio" name="$oaid" value="1"/>im Ofen
                    <input type="radio" name="$oaid" value="2"/>fertig
                </fieldset>
                <br /> 
HERE;
            }
        }
        echo<<<HERE
        <input type="submit" value="Submit"/>
        <form/>
HERE;
        $this->generatePageFooter();
    }

    /**
     * Processes the data that comes via GET or POST.
     * If this page is supposed to do something with submitted
     * data do it here.
     * @return void
     */
    protected function processReceivedData():void
    {
        if(!empty($_POST)) // Wenn etwas in $_POST ist
        {
            header('Location: baecker.php');
            foreach($_POST as $id =>$status) // Für alle Pizzen aus $_POST:
            {
                $this->updatePizzaStatus($id, $status); // Statusänderungen in Datenbank vornehmen
            }
        }
        parent::processReceivedData();
    }

    function updatePizzaStatus($id, $status) 
    {
        $SQLstatement = "UPDATE `ordered_article` SET `status`= $status WHERE `ordered_article_id` = $id";
        if($this->_database->query($SQLstatement) === true)
        {
            echo("<script>console.log('PHP: record updated successfully');</script>");
        }
        else
        {
            throw new Exception($this->_database->error);
        }
    }

    /**
     * This main-function has the only purpose to create an instance
     * of the class and to get all the things going.
     * I.e. the operations of the class are called to produce
     * the output of the HTML-file.
     * The name "main" is no keyword for php. It is just used to
     * indicate that function as the central starting point.
     * To make it simpler this is a static function. That is you can simply
     * call it without first creating an instance of the class.
     * @return void
     */
    public static function main():void
    {
        try 
	{
            $page = new Baecker();
            $page->processReceivedData();
            $page->generateView();
        } 
	catch (Exception $e) 
	{
            //header("Content-type: text/plain; charset=UTF-8");
            header("Content-type: text/html; charset=UTF-8");
            echo $e->getMessage();
        }
    }
}
```