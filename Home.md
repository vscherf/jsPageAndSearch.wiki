## Welcome to the jsPageAndSearch wiki!
_written by vs_<br />
<p>benötigt html5, jQuery, optional: Bootstrap, jQueryUI</p>
<p>Fügt in eine HTML-Tabelle einen Pager und/oder ein Suchfeld ein.<br />
Der Pager kann wahlweise in der Kopf- oder Fusszeile angezeigt werden.<br />
Das Suchfeld wird immer als erste Zeile angezeigt. Wenn eine Ausgabe der Trefferanzahl (nur gefundene Zeilen) gewünscht ist, dann wird diese immer in der Fußzeile angezeigt.<br />
Sämtliche Elemente innerhalb des Pagingelements werden per CSS-Selektoren gestylt.<br />
</p>
Folgende Events sind aktiv:<br />
Tabellenzeile des Bodys:

* Mausklick: markiert eine Zeile
* <CTRL+Mausklick: markiert mehrere Zeilen

Pagebuttons:
* CTRL+Mausklick: zeigt alle Zeilen der Tabelle an


Dieses Script-Datei und die CSS-Datei im Header der Seite einbinden.
Standardmäßig muss nur der Tabellenname übergeben werden: 
  `fnPageAndSearch([`<br />
    `{ tableName: "#myTable" }`<br />
  `]`


Die Defaults und deren Standardwerte:
* tableName: '' //der Name der Tabelle (im jQuery-Format: '#tableName')
* tableStyle: true            //soll die Tabelle zusätzlich gestylt werden | Standard: true
* withBootstrap: false        //soll Bootstrap benutzt werden (nur aktiv, wenn 'tableStyle: true') | Standard: false
* showPager: true             //soll das Paging-Element angezeigt werden | Standard: true
* showSearcher: true         //soll die Tabellensuche angezeigt werden | Standard: true
* showInFooter: false         //das Paginelement in Kopf- oder Fußzeile | Standard: false
* outputRows: 10             //die Anzahl der darzustellenden Zeilen | Standard: 10
* showNavButtons: true        //wenn true, dann werden Vor- und Zurück-Schaltflächen anstatt der einzelnen Seiten angezeigt | Standard: true
* buttonSize: null            //die Größe der Schaltflächen, gemäß Bootstrap (xs, sm, lg, kein Wert=default) | Standard: null
* startWithPage: 1            //mit welcher Seite soll gestartet werden ('last' = letzte Seite, 'middle' = mittendrin, ansonsten die Seitenzahl) | Standard: 1
* effect: null                //weicher Übergang beim Seitenwechsel (für andere Effekte wird ggf. jQueryUI benöigt) - kein Effekt: null | Standard: null
* showPageInput: true         //Eingabefeld für Seitenzahl anzeigen (wird nur ausgewertet, wenn 'showNavButtons = true') | Standard: true
* pageInputClass: null        //die CSS-Klassen für das Eingabefeld der Seitenzahl (nur aktiv, wenn 'withBootstrap = false') | Standard: null
* searchOuput: true           //soll eine Ausgabe der gefundenen Zeilen angezeigt werden (wird immer in Fußzeile angezeigt) | Standard: true
* searchInCols: -1 },           //in welchen Spalten soll gesucht werden (-1 für alle, sonst als String mit Komma getrennt (Bsp: '1,4,6', nicht 0-basierend)) | Standard: -1
* searcherClass: "tblPageAndSearch-searchfield"             //die CSS-Klassen für das Filterfeld | Standard: 
* matchClass: "tblPageAndSearch-match"         //die Klasse für die Markierung der gefundenen Felder | Standard: 
* searchPlaceholder: "type text to search in table"       //der Placeholder-Text für das Suchfeld | Standard:  "type text to search in table"

