#Datenstrukturen

In diesem Kapitel wird die Strukturierung der Daten ausführlich besprochen, die notwendig sind, um die technische Umsetzung zu realisieren und das Repräsentieren der Daten gerecht realisieren zu können. 

##XML-Schemata

Da eine Android-Applikation entwickelt werden soll, ist die Repräsentation der Daten im Zusammehang mit dem Repräsentationsformat XML die beste Möglichkeit für dieses Projekt, da das Format in der Entwicklung bereits involviert ist und in dem Modul 'Web-basierte Anwendungen 2' praktisch umgesetzt wurde.
Aus diesem Grund soll die Strukturierung der Daten anhand von XML-Schemata dargestellt und erläutert werden.\newline
Als Beispiel wird der Abruf der Wetterdaten als XML-Schema präsentiert, da dies am ausgeprägtesten ist. Die restlichen XML-Schemata haben einen sehr ähnlichen Aufbau, weshalb auf diese nicht weiter eingegangen wird.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML3-1.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML3-2.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML3-3-1.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML3-3-2.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML3-3.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML3-4.png)

Um nicht weiter aus zu schweifen, werden nur die relevanten Zeilen erläutert. 

Die Activity beinhaltet 6 verschiedene Eingabefelder (EditText), 6 TextViews für die Texte, die angezeigt werden müssen und einen Button. Jedes Element erhält eine ID wie z.B **' android: id="@+id/textView1" '** zur Identifikation. Dadurch kann jedes Element eindeutig angesprochen werden. Durch **' android:text="@string/location" '** wird der Variable ein Datentyp zugeordnet. In diesem Beispiel wäre es ein String. Dadurch kann der Text, den das TextView beinhalten soll, in der **'string.xml'** separat erfasst werden.
Durch das betätigen des Buttons werden die Informationen zum Wetter abgerufen und in den jeweiligen EditText gespeichert und angezeigt. Durch die Zeile **' android:onClick="open" '** beim Button wird der OnClickListener aufgerufen, der den Button klickbar macht und durch 'open' wird die Methode 'open' in der** Wetter.java** aufgerufen, der sich um das Parsen der Daten kümmert.\newline

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML2-1.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML2-2-1.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/XML2-2-2.png)

Die XML-Dokumente müssen geparst werden, um die Daten nutzen zu können. Diese Aufgaben übernimmt die Klasse **'HandleXML'**. Die Klasse parst das Dokument mit Hilfe der Schnittstelle **'XMLPullParser'**[(1)](http://developer.android.com/reference/org/xmlpull/v1/XmlPullParser.html), die in die Klasse importiert wird. 'XMLPullParser' stellt notwendige Funktionen zum Parsen zur Verfügung. 

Die Methode 'parseXMLAndStoreIt' ermöglicht das Parsen der XML-Daten. Die Wetterdaten, die in der Anwendung anzeigt werden sollen, werden in der Methode verglichen und die Daten werden mittels der GET-Methode in der Methode 'fetch-XML' abgerufen.\newpage\newpage

Die Tabelle 1 soll eine einfache Strukturierung des XML-Schemas darstellen. Es soll aufweisen, welche Klassen innerhalb des XML-Schemas benutzt werden, welche ID's vorhanden sind. Durch die zum ID zugehörige Bezeichnung sollte klar werden, um welche Daten es sich bei der Repräsentation handelt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Tab1.png)

Die Tabelle 1 soll eine einfache Strukturierung des XML-Schemas darstellen. Es soll aufweisen, welche Klassen innerhalb des XML-Schemas benutzt werden, welche ID's vorhanden sind. Durch die zum ID zugehörige Bezeichnung sollte klar werden, um welche Daten es sich bei der Repräsentation handelt.

##Entity-Relationship-Modellierung

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/ERModell001.png)

Das-Entity-Relationship-Modell dient zur Modellierung von Daten. Dabei werden technische Aspekte nicht berücksichtigt. Das ER-Diagramm besteht hauptsächlich aus den Entitäten, den Attributen und den Beziehungstypen. Bei Attributen handelt es sich um die Eigenschaften von Entitäten. Die Entitäten sind durch Beziehungstypen miteinander verbunden.
Die gesamte Datenmodellierung der Applikation soll durch ein Entity-Relationship-Diagramm verdeutlicht werden. Die Entität 'User' hat beispielsweise die Attribute 'User id', 'Name', 'E-Mail', 'Passwort' und kann die Entität 'Karte' aufrufen, die die Attribute 'Geodaten', 'Umgebene Reiterhöfe' und 'Rastplätze' enthält. Durch die Modellierung soll dargestellt werden, welche Entitäten vorhanden sind und wie diese in Zusammenhang stehen.