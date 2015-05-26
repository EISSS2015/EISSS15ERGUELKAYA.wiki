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

Das-Entity-Relationship-Modell dient zur Modellierung von Daten. Dabei werden technische Aspekte nicht berücksichtigt. Das ER-Diagramm besteht hauptsächlich aus den Entitäten, den Attributen und den Beziehungstypen. Bei Attributen handelt es sich um die Eigenschaften von Entitäten. Die Entitäten sind durch Beziehungstypen miteinander verbunden.[(2)](http://de.wikipedia.org/wiki/Entity-Relationship-Modell)****
Die gesamte Datenmodellierung der Applikation soll durch ein Entity-Relationship-Diagramm verdeutlicht werden. Die Entität 'User' hat beispielsweise die Attribute **'User id', 'Name', 'E-Mail', 'Passwort'** und kann die Entität **'Karte'** aufrufen, die die Attribute 'Geodaten', 'Umgebene Reiterhöfe' und 'Rastplätze' enthält. Durch die Modellierung soll dargestellt werden, welche Entitäten vorhanden sind und wie diese in Zusammenhang stehen.

#WBA-Modellierung

##Ressourcen

###Profil

Die Profil ressource enthält alle Profil angaben eines Users. Dabei kann jeder Nutzer das eigene Profil erstellen, ändern, erweitern und löschen. Das Profil beinhaltet Texte, ein Profilbild und veröffentlichte Routen.
Über das Profil kann jeder User an andere User Nachrichten schreiben und erhalten. Jedes mal wenn der Nutzer eine Route erstellt erhält dieser anliegende Routen von anderen Nutzern. Somit kann er über die Verlinkung auf der Karte die Profile aufrufen und in Kontakt treten um weiter Informationen zu erhalten oder Erfahrungen auszutauschen.

**Methoden: **GET,PUT,POST,DELETE

**Attribute:**

* Name

* Status

* Profilbild

* Veröffentlichte Routen

**Einsatz:** Erstellung eines Profil,ändern von Angaben, löschen des Accounts

**URI:** UserID/ProfilID


###Karte

Die Ressource Karte erlaubt das anzeigen und aufrufen von Standorten auf einer Karte. Der Nutzer hat dabei die Möglichkeit über diese Anzeige Routen zu erstellen. Auf der Karte erkennt der Nutzer die Umgebung und kann sich anhand dieser orientieren. die auf der Karte angezeigten Icons sind beinhalten Informationen und können übers Display  an getippten werden. Sie erhalten damit Texte oder die Nutzer können sich an den Punkt navigier lassen.

**Methoden:** GET,POST

**Attribute:**

* Geodaten

* Umgebungsinformationen

* Straßennamen

* Wege

**Einsatz:** Anzeige der aktuellen Position auf einer Karte,navigieren zu einem bestimmten Punkt, abrufen von Informationen zur Umgebung, Umgebung auf einer Karte anzeigen lassen

**URI:** UserID/KarteId

###Nachricht

Die Nachricht Ressource repräsentiert die einzelne Mitteilung die ein Nutzer von einem Nutzer als Text bekommt. Möchte eine Nutzer einem anderen Nutzer etwas mitteilen kann er die übers Profil des jeweiligen. Eine Nachricht kann abgerufen, erstellt und gelöscht werden. 

**Methoden:** GET,POST,DELETE

**Attribute:**

* Sender

* Absender

* Inhalt

* Uhrzeit

**Einsatz:** Nachricht lesen,schreiben,löschen

**URI:**nachrichtenlisteID/nachrichtID


###Wetter

Die Ressource Wetter beinhaltet den dienst der aktuelle Wetterlage angibt. Dabei werden diese über Query-Parameter gefiltert.Der User hat die Möglichkeit zu jedem Ort sich die Wetterdaten anzeigen zulassen. Weiterhin kann der Nutzer Vorhersage in Stunden anzeigen lassen. 

**Methoden:** GET

**Einsatz:** Abrufen von Wetterdaten, Filterung nach Temperatur,Nierderschlag und Windgeschwindigkeit,Land,Bewölkung

**Query-Parameter:** Temperatur=[Celsius], Niederschlag=[prozent],Windgeschwindigkeit=[km/h], Land=[Land],Bewölkung=[xy]

**URI:** UserID/WetterID

###Ressourcentabelle

In der folgenden Tabelle werden die ermittelten Ressourcen mit der angewendeten Methode und festgelegten URI dargestellt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Tabl2.png)

#Prototyp UI

##Gestaltungslösung

In Meilenstein 2 wurde festgelegt, dass das Paperbased-Prototyping-Verfahren zum Ermitteln der Gestaltungslösung verwendet werden soll. Die Gründe beruhen auf der Vielfältigkeit des Verfahrens. Es erfordert keinerlei Kosten und ist für allgemeine Änderungen und für Änderungen des Interfaces sehr geeignet, da es sich nur um Zeichnungen auf Papier handelt. Dadurch sind mögliche Iterationen schneller und einfacher umsetzbar.

###Paperbased-Prototyping

Im Folgenden werden die erstellten papierbasierten Prototypen in Reihenfolge dargestellt und erläutert:

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_login1.jpg)

Ist der Benutzer bereits registriert, kann er durch die Eingabe von Benutzername und Passwort in das System gelangen und sich somit einloggen. Ist der Benutzer nicht registriert, so muss er zunächst eine Registrierung vollziehen.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_login2.jpg)

Die Registrierung erfolgt durch die Eingabe von Benutzername, Passwort und E-Mail.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_hauptmenu.jpg)

Das Hauptmenü besteht aus 6 Buttons: Karte, Route erstellen, Wetter, Nachrichten, Meine Routen, Profil-Einstellungen

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_karte.jpg)

Sobald der Benutzer den Button 'Karte' tätigt, öffnet sich die Karte mit den Umgebungsinformationen und dem aktuellen Standort. Zusätzlich kann er andere Orte erforschen, indem er den erwünschten Ort in das Eingabefeld eingibt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen1.jpg)

Tätigt der Benutzer den Button 'Route erstellen', gelangt er ebenfalls auf die Karte. Dort kann er die erwünschte Reitzeit angeben und den Reitstil.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen2.jpg)

Durch Tätigen des Reitstils öffnen sich Optionen, die sich in 'Schritt' und 'Gallopp' unterscheiden. Jeder Reitstil enthält konstante Mittel-Geschwindigkeiten [(3)](http://equivetinfo.de/html/eckdaten_pferd.html), die als Kriterien zur Suche der Routen genutzt werden. Durch den Button 'Suche' wird nach der Besten Alternativ-Route gesucht.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen3.jpg)

Die Route wird gefunden und angezeigt. Durch den Button 'Starten' kann die Route gestartet werden.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen4.jpg)

Die Route wird schriftlich navigiert und gleichzeitig auditiv wiedergegeben. Durch den Button 'Beenden' wird die Route beendet.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen5.jpg)

Nach Beenden der Route erscheint ein Fenster zum Erfassen eines Berichts. Dies ist für die Benutzer optional.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_wetter1.jpg)

Tätigt der Benutzer im Hauptmenü den Button 'Wetter', so erscheint dieses Fenster. Durch Eingabe des Ortes und anschließend durch das Tätigen des 'Wetter'-Buttons werden die Werte für den erwünschten Ort angezeigt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_wetter2.jpg)

Hier wird die Temperatur und der Niederschlag im 3-Stunden Takt angezeigt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_nachricht1.jpg)

Tätigt der Benutzer den 'Nachrichten'-Button, so erscheint das Nachrichten-Fenster. Hier kann der Benutzer auf seine Nachrichten zugreifen und die neuesten Nachrichten lesen.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_nachricht2.jpg)

Die obere Abbildung stellt die Kommunikation durch Nachrichtenaustausch zwischen zwei unterschiedlichen Benutzern dar.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_meinerouten.jpg)

Durch den 'Meine Routen'-Button im Hauptmenü, werden dem Benutzer die bereits erstellten Routen angezeigt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_profil1.jpg)

Durch das Tätigen des 'Profil-Einstellungen'- Buttons gelangt der Benutzer in die Einstellungen und kann dort sein Profil-Foto, Benutzername, Passwort und sein Status ändern und speichern.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein4/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_profil2.jpg)

Dies ist die Sicht eines Benutzers, der das Profil eines anderen Benutzers aufruft. Durch den Button 'Nachricht senden' kann der Benutzer eine Nachricht senden (siehe Abbildung 16). Zusätzlich sieht er erstellte Routen des Benutzers, die er auf der Karte abrufen kann.
