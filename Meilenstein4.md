#Datenstrukturen

In diesem Kapitel wird die Strukturierung der Daten ausführlich besprochen, die notwendig sind, um die technische Umsetzung zu realisieren und das Repräsentieren der Daten gerecht realisieren zu können. 

Ein Benutzer gibt verschiedene Daten von sich preis. Ausserdem enthalten die Karten und Routen Informationen und Daten, genauso wie die Wetterfunktion. Um welche Daten es sich hierbei handelt soll die folgende Tabelle darstellen:

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/datenstruktur.png)

##XML-Dateien

Da eine Android-Applikation entwickelt werden soll, ist die Repräsentation der Daten im Zusammenhang mit dem Repräsentationsformat XML die beste Möglichkeit für dieses Projekt, da das Format in der Entwicklung bereits involviert ist und in dem Modul 'Web-basierte Anwendungen 2' praktisch umgesetzt wurde.
Aus diesem Grund soll die Strukturierung der Daten anhand von XML-Schemata dargestellt und erläutert werden. Hierfür werden zunächst die XML-Dateien präsentiert werden. Im weiteren Verlauf werden zu den XML-Dateien zugehörigen XML-Schemata dargestellt und erläutert werden. \newline

Die Sprache XML wurde entwickelt, um Daten zu beschreiben. Bevor die erstellten XML-Dateien dargestellt und erläutert werden, soll kurz auf die Wetterfunktion eingegangen werden. Die XML-Datei, die für die Wetterrepräsentation benötigt und entnommen wird kann unter der Referenz \cite{lit2} aufgerufen werden. Bei der vorgegebenen URL handelt es sich dabei um die Wetterdaten für die Stadt Frechen. Da die XML-Datei bereits vorgegeben ist und abgerufen werden kann, wird nicht mehr weiter darauf eingegangen.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/routexml.png)

Die XML-Datei der Route ist am umfangreichsten, weshalb diese beschrieben und erläutert werden soll. Die XML-Datei zur Nachricht und zu Profil wird nicht weiter erläutert, da es einen ähnlichen einfacherern Aufbau enthält.

Die Route enthält eine Menge von Daten. Aus der Abbildung 1 kann entnommen werden, dass das root-Element 'Routen' ist. Die Route hat ein Kindelemente undzwar 'Route'. Das Element 'Route' hat weitere Kindelemente wie 'ID', 'Geodaten', 'Streckenlänge', 'Dauer' und 'Bericht'. Die ID soll die Route eindeutig identifizieren. Die 'Geodaten' unterteilen sich in weitere Elemente: 'Startposition' und 'Zielposition'. Diese beiden enthalten die Attribute 'Längengrad' und 'Breitengrad' für die Positionierung auf der Karte. Da der aktuelle Standort beim Öffnen der Karte automatisch angezeigt wird, sind diese Angaben Pflicht. 'Bericht' unterteilt sich nochmal in weitere Kindelemente. Diese soll Auskunft über die Route geben. Das heisst, es werden Informationen zum 'Startpunkt' und 'Endpunkt' der Route und Gefahren erfasst. Der Bericht muss einen Datum enthalten, damit die Benutzer sehen, ob es sich um einen aktuellen Bericht handelt. 

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/nachrichtxml.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/XMLPROFIL.png)


##XML-Schemata

Anhand der XML-Schemata ist die Strukturierung der Daten nochmals deutlich zu erkennen. Hier kann man die einzelnen Elemente und die zugehörigen Attribute entnehmen. So sind die Attribute Längengrad und Breitengrad beispielsweise vom Typ float. Wichtig ist auch, dass z.B die Anzahl der Routen durch maxOccurs und minOccurs festgelegt sind. Das Element 'Route' kann garnicht oder mehrmals auftreten.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/routexsd.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/routexsd2.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/nachrichtxsd.png)

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/XSDPROFIL.png)

##Entity-Relationship-Modellierung

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/ERModell001.png)
Die gesamte Datenmodellierung der Applikation soll durch ein Entity-Relationship-Diagramm verdeutlicht werden. Die Entität 'User' hat die Attribute 'User id', 'Name', 'E-Mail', 'Passwort' und kann die Entität 'Karte' aufrufen, die die Attribute 'Geodaten', 'Umgebene Reiterhöfe' und 'Rastplätze' enthält.

Über die Karte können Routen erstellt werden. Die erstellten Routen enthalten wiederum Berichte und ein Verlauf zur jeder Route. 

Der Benutzer kann bereits erstellte Routen in 'Meine Routen' aufrufen, die ebenfalls die Berichte enthalten. 'Meine Routen'.

Jeder registrierte User enthält ein eigenes Profil. Um den Nachrichtenaustausch darstellen zu können, mussten zwei Entitäten zu den User-Profilen erstellt werden: 'Profil' und 'Profil anderer Nutzer'.


Der Nachrichtenaustausch zweier Benutzer folgt über die Entität 'Unterhaltung', welches den Profilen zugeordnet ist. Jede Unterhaltung besitzt eine 'Routen id'. Über diese kann der User eine Unterhaltung eindeutig einer Route zuordnen. Jede Unterhaltung wird über ein Thema beschrieben. Des weiteren beinhaltet die Entität 'Unterhaltung', die User id von beiden Teilnehmern und eine 'Nachrichten id'. Über diese werden die ausgetauschten Nachrichten zugeordnet. Außerdem wird die Thematik einer Unterhaltung unter dem Attribut 'Thema' kurz beschrieben.

#WBA-Modellierung

##Ressourcen

###Profil

Die Profil Ressource enthält alle Profil angaben eines Users. Dabei kann jeder Nutzer das eigene Profil erstellen, ändern, erweitern und löschen. Das Profil beinhaltet Texte, ein Profilbild und veröffentlichte Routen.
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

**URI:** UserID/ProfilID

###Karte

Die Ressource Karte erlaubt das anzeigen und aufrufen von Standorten auf einer Karte. Der Nutzer hat dabei die Möglichkeit über diese Anzeige Routen zu erstellen. Auf der Karte erkennt der Nutzer die Umgebung und kann sich anhand dieser orientieren. die auf der Karte angezeigten Icons sind beinhalten Informationen und können übers Display  an getippten werden. Sie erhalten damit Texte oder die Nutzer können sich an den Punkt navigieren lassen.

**Methoden:** GET,

**Attribute:**

* Geodaten
* Umgebungsinformationen
* Straßennamen 
* Wege
* Rastplätze


**Einsatz:** Anzeige der aktuellen Position auf einer Karte,navigieren zu einem bestimmten Punkt, abrufen von Informationen zur Umgebung, Umgebung auf einer Karte anzeigen lassen\newline
**URI:** Karte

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

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Ressourcentabelle.png)

#Prototyp UI

##Gestaltungslösung

In Meilenstein 2 wurde festgelegt, dass das Paperbased-Prototyping-Verfahren zum Ermitteln der Gestaltungslösung verwendet werden soll. Die Gründe beruhen auf der Vielfältigkeit des Verfahrens. Es erfordert keinerlei Kosten und ist für allgemeine Änderungen und für Änderungen des Interfaces sehr geeignet, da es sich nur um Zeichnungen auf Papier handelt. Dadurch sind mögliche Iterationen schneller und einfacher umsetzbar.

###Paperbased-Prototyping

Der Prototyp baut zum größten Teil auf den Resultaten der Anforderungsanalyse. Es wurde versucht die funktionalen, organisatorischen und qualitativen Funktionen bestmöglich umzusetzen.
Im Folgenden werden die erstellten papierbasierten Prototypen in Reihenfolge dargestellt und erläutert. Zudem sollte durch eine kurze und knappe Beschreibung klar werden, welche Abbildung welche Anforderungen erfüllt. Um die Begründung nachvollziehen zu können, sollten die Anforderungen aus Meilenstein 3 vorliegen.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_login1.jpg)

Ist der Benutzer bereits registriert, kann er durch die Eingabe von Benutzername und Passwort in das System gelangen und sich somit einloggen. Ist der Benutzer nicht registriert, so muss er zunächst eine Registrierung vollziehen. Das Ziel hierbei ist es eine schnelle Registrierung bzw. Login zu gewährleisten. In kurzen Schritten kann der Benutzer erfolgreich mit der Nutzung des Systems beginnen.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_login2.jpg)

Die Registrierung erfolgt durch die Eingabe von Benutzername, Passwort und E-Mail. Über den Benutzernamen kann der User von anderen User angesprochen werden.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_hauptmenu.jpg)

Das Hauptmenü besteht aus 6 Buttons: Karte, Route erstellen, Wetter, Nachrichten, Meine Routen, Profil-Einstellungen. Diese Button stehen für die einzelne Funktionen. Über diese soll der Benutzer zu seinem Nutzungsziel kommen. Q30 erfordert eine einfache und ersichtliche Benutzeroberfläche. Aus dem Grund wurde das User-Interface recht simpel gehalten. Q50 wiederum erfordert die einfache Darstellung der Informationen. Die Buttons sollten deswegen recht einfache und aussagekräftige Titel haben. Eine schnelle und effektive Bedienung (Q70) soll durch die einfache Struktur und der Größe der Buttons gewährleistet werden.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_karte.jpg)

Sobald der Benutzer den Button 'Karte' tätigt, öffnet sich die Karte mit den Umgebungsinformationen und dem aktuellen Standort. Zusätzlich kann er andere Orte erforschen, indem er den erwünschten Ort in das Eingabefeld eingibt. Die funktionale Anforderung F10 erfordert die Darstellung der Umgebungsinformationen auf der Karte. Dies wird in diesem Prototyp erfolgreich dargestellt. Das Erfassen des Standorts wird ermgölicht, welches die Anforderung O20 erfordert. 

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen1.jpg)

Tätigt der Benutzer den Button 'Route erstellen', gelangt er ebenfalls auf die Karte. Dort kann er die erwünschte Reitzeit angeben und den Reitstil. Muss der Benutzer eine Route erstellen werden ihm dabei mehrere Kriterien angeboten um die Route dem Bedürfnissen anzupassen. Durch diesen Prototyp wird die funktionale Anforderung F10 (Route erstellen) umgesetzt. Ausserdem können werden Umgebungsinformationen dargestellt (F20). 

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen2.jpg)

Durch Tätigen des Reitstils öffnen sich Optionen, die sich in 'Schritt' und 'Gallopp' unterscheiden. Jeder Reitstil enthält konstante Mittel-Geschwindigkeiten \cite{lit3}, die als Kriterien zur Suche der Routen genutzt werden. Durch den Button 'Suche' wird nach der Besten Alternativ-Route gesucht. Der Benutzer kann eine Strecke öfter geritten sein dabei sollte ihm eine Alternative zur Verfügung stehen um neue Strecken zu entdecken.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen3.jpg)

Die Route wird gefunden und angezeigt. Durch den Button 'Starten' kann die Route gestartet werden. Hier sollten dem Benutzer auch Alternativ-Routen angeboten werden, welches ein Erfordernis der funktionalen Anforderung F80 ist.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen4.jpg)

Die Route wird schriftlich navigiert und gleichzeitig auditiv wiedergegeben. Durch den Button 'Beenden' wird die Route beendet.Während des Reitens hat der Reiter nicht die Möglichkeit sein Smartphone in der Hand zu halten und ständig aufs Display zu schauen. Aus diesem Grund müssen auditive Navigation zu Verfügung stehen, um dem Reiter ständig zu begleiten und zu warnen. Dadurch wäre die funktionale Anforderung F60 ermöglicht. Durch die Navigation wird dem Benutzer keinerlei Vorkenntnisse zur Ortschaft vorausgesetzt, welches die Anforderung O70 erfordert. Q40 beinhaltet eine einfache und deutliche Sprachführung. Sowohl das textuelle, als auch das auditive Navigieren sollte dementsprechend angepasst werden.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_routeerstellen5.jpg)

Nach Beenden der Route erscheint ein Fenster zum Erfassen eines Berichts. Dies ist für die Benutzer optional. Das bedeutet, dass der Benutzer nicht verpflichtet ist eine Eingabe durchzuführen. Handelt es sich um keine neue Route, sondern um eine, die ein anderer Benutzer erstellt und geteilt hat, wird der Benutzer, der die Route erstellt hat über neue Berichte benachrichtigt. Dies umfasst die Realisierung und Umsetzung der Anforderung F100.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_wetter1.jpg)

Tätigt der Benutzer im Hauptmenü den Button 'Wetter', so erscheint dieses Fenster. Durch Eingabe des Ortes und anschließend durch das Tätigen des 'Wetter'-Buttons werden die Werte für den erwünschten Ort angezeigt. Die Wetter-Anzeige (F40) muss für den Benutzer unter geeigneten Kriterien angezeigt werden um vorausschauende Planung zu erstellen. Dadurch gelingt es dem Benutzer die Routenplanung unabhängig vom Wetter zu ermöglichen, welches die Anforderung O50 erfordert.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_wetter2.jpg)

Hier wird die Temperatur und der Niederschlag im 3-Stunden Takt angezeigt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_nachricht1.jpg)

Tätigt der Benutzer den 'Nachrichten'-Button, so erscheint das Nachrichten-Fenster. Hier kann der Benutzer auf seine Nachrichten zugreifen und die neuesten Nachrichten lesen. Die Benutzer können sich hier untereinander über die Domäne und Routen spezifische Themen austauschen (F30) .

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_nachricht2.jpg)

Abbildung 16 stellt die Kommunikation durch Nachrichtenaustausch zwischen zwei unterschiedlichen Benutzern dar. Dadurch wird die Anforderung F30 die Kommunikation zu anderen Nutzern erfüllt.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Bilder_eis_prototyp/prototyp_meinerouten.jpg)

Durch den 'Meine Routen'-Button im Hauptmenü, werden dem Benutzer die bereits erstellten Routen angezeigt. Der Benutzer kann seine Routen abspeichern und sie für eigene Performance-Zwecke oder gar zur Erinnerung festhalten. Hier kann der Benutzer seine eigenen Routen auch abändern, indem er die Route öffnet, so wie es die Anforderung F50 erfordert. 

###Fazit zu der Gestaltungslösung

Die Gestaltungslösung erfüllt die Anforderungen, die in der Anforderungsanalyse festgelegt wurden. Jedoch sind einige funktionalen User-Interfaces entstanden, die zwingend notwendig sind, aber keine Anforderungen aufweisen. Um die Anforderungsanalyse zu vervollständigen und die fehlenden Anforderungen zu identifizieren wurde der gesamte Meilenstein 3 iteriert. Zur Ermittlung der Anforderungen wurde ein neues präskriptives Szenario erfasst, woraus die fehlenden Funktionalitäten ermittelt wurden.

**Szenario 6: Anke möchte neue Leute kennenlernen**

Anke hatte letzte Woche ihre ersten Reitstunden und möchte heute neue Leute kennenlernen, die sie eventuell begleiten möchten.
Anke ist begeistert vom Reitsport und hatte einen tollen Einstieg in die Reitwelt. Das einzige was ihr fehlt sind neue Bekannschaften mit Reit-Anfängern wie sie selbst. Jedoch ist es für sie wichtig, dass es sich hierbei ausschließlich um Mädchen/Frauen handelt, da sie einen Freund hat, der sehr eifersüchtig ist. Um diese Situation zu ändern ladet sich Tina die Anwendung auf ihrem Smartphone runter, die sie von einer Freundin letzte Woche erfahren hat. Sie öffnet die Anwendung und es erscheint prompt ein Eingabefeld zum Einloggen und falls noch nicht registriert wurde, ein Button der die Benutzer zur Registrierung weiterleitet. Anke registriert sich und beginnt direkt mit dem Suchen nach neuen Freunden. Sie sucht nach Benutzern, die das selbe Interesse teilen. Es ist sehr wichtig für sie, dass die Benutzer, die sie kennenlernen möchte, auch Reit-Anfänger sind. Sie erforscht einige Benutzerprofile und wird sehr schnell fündig, da der Status den Benutzer kategorisiert. Sie landet aus Zufall auf Zeyneps Profil und bemerkt, dass sie weiblich ist, da sie ein Profilfoto hochgeladen hat. Anke freut sich sehr, da sie bemerkt, dass viele Reit-Anfänger vorhanden sind. Einigen dieser Benutzer, die in der Nähe wohnen, schreibt Anke eine Nachricht, um einen Kontakt zu knüpfen. Als sie die Nachricht versendet und auf das Profil eines Benutzers genauer hinschaut, entdeckt sie, dass ein Reit-Anfänger bereits eine Route geteilt hat. Sie öffnet die Route und liest sich den Bericht zu der Route durch. Anke ist begeistert und motiviert sich umso mehr, sehr bald auch eine eigene Route zu erstellen und diese mit weiteren Benutzern zu teilen, da die Benutzer sich damit gegenseitig informieren können.

**Analyse des Szenarios:**

Der Reiter möchte neue Leute kennenlernen und dabei unter gewissen Voraussetzungen in Kontakt treten. Der Reiter möchte eigene Routen erstellen und die gesammelten Informationen in Form von Feedback mit anderen Benutzern teilen. Der Reiter möchte den Erfahrungsgrad eines anderen Reiters erkennen.

**Claim Analyse:**
+Erhalt von Informationen zu Personen
+Kategorisierung der Personen über den Erfahrungsgrad
+Orientierung an den Erfahrungsberichten von anderen Benutzer
+geschlossenes System durch Registrierung



![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Bilder%20für%20das%20WIKI/Gloss.png)

##Funktionale Anforderung

**F110 Identifikation der Nutzer**

Das System muss jedem Nutzer eine möglich reale Repräsentation einer Person bereitstellen.

**F120 Entdecken neuer Routen**

Das System muss dem Nutzer die Möglichkeit bieten neue Routen zu entdecken.

**F130 Speicherung der Routen**

Das System muss dem Nutzer die Speicherung und das abrufen von eigenen Routen gewährleisten.

**F140 Feedback zu Routen**

Das System muss dem Nutzer eine Möglichkeit anbieten sich zu Routen zu äußern und diese  innerhalb der Anwendung sichtbar für andere Nutzer ist die die selbe Route reiten.

**F150 Kategorisierung der Reiter**

Das System muss dem Nutzer ein "Status" bereitstellen anhand der Nutzer sich  in die Domäne kategorisieren lassen kann.

**F160 Wettervorhersage**

Das System muss dem Nutzer eine Wettervorhersage anbieten.


##Organisatorische Anforderung

**O80 Registrierung**

Das System darf nur über eine Registrierung den Zugriff in das System gewährleisten.  

**O90 Teilen von Informationen**

 Das System darf Informationen von Nutzer innerhalb des System  anderen Nutzern zu Verfügung stellen.

**O90 Teilen von Benutzerinformationen**

 Das System soll dem Benutzer die Möglichkeit bieten, eigene Benutzerinformationen mit anderen Benutzern zu teilen. 


##Qualitative Anforderung

**Q80 persistente Speicherung**

Das System darf keine Daten mehrfach abspeichern.

**Q90 Speicherung**

Das System soll die Daten der Benutzer speichern.

**Q70 Zugriffsrechte**

Das System darf keine Ansichten oder Veränderungen an den Informationen unbefugten dritten Personen gestatten.



Nun soll der Prototyp vorgestellt werden, der die Anforderungen, die während der Iteration entstanden sind, erfüllt und mit der die Evaluierung in Meilenstein 5 fortgesetzt werden soll. Die Prototypen, die sich nicht geändert haben, werden nicht nochmal dargestellt. Es werden lediglich die Prototypen gezeigt, an denen eine Veränderung erkennbar ist und die aufgrund der neuen Anforderungen neu entstanden sind.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/BerichtVers2.jpg)

Durch die Berichterstattung seitens der Benutzer, soll ein Feedback über die Route entstehen, wovon andere Benutzer profitieren sollen. Hierbei ist es von großer Bedeutung, dass die Routen veröffentlicht werden können. 

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/MeineRoutenVers2.jpg)

Hier bietet sich die Möglichkeit für die Benutzer, einen unkomplizierten Zugriff auf die eigenen Routen zu haben. Optional kann die Route, die noch nicht geteilt wurde, veröffentlicht werden, so dass andere Benutzer die Route sehen.

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/prototyp_profil1.jpg)

Durch das Tätigen des 'Profil-Einstellungen'- Buttons gelangt der Benutzer in die Einstellungen und kann dort sein Profil-Foto, Benutzername, Passwort und sein Status ändern und speichern. Die angegebenen Daten werden dabei vertraulich und vor Missbrauch geschützt (O10). Der Benutzer selbst hat das alleinige Zugriffsrecht auf sein Profil. 

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/prototyp_profil2.jpg)

Dies ist die Sicht eines Benutzers, der das Profil eines anderen Benutzers aufruft. Durch den Button 'Nachricht senden' kann der Benutzer eine Nachricht senden (siehe Abbildung 16). Zusätzlich sieht er erstellten Routen des Benutzers, die er auf der Karte abrufen kann.

##Pseudocode zur Ermittlung von Routen


![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%204/Meilenstein%204%20Artefakte/Bilder/prototyp_profil1.jpg)


Bei dem in Abbildung 8 dargestellten Pseudocode, handelt es sich um den Pseudocode des Dijkstra Algorithmus. Der Pseudocode wurde um einige Zeilen ergänzt und kann in zwei Abschnitte unterteilt werden. Der erste Teil kümmert sich um die Initialisierung und der zweite Teil um die Schleife, die die Route ermittelt.

Zunächst werden alle Knoten ermittelt. 

Durch die vom Benutzer eingegeben Kriterien, Reitstil und Zeit wird die Länge der Strecke  ermittelt, die der Reiter erreichen kann unter diesen Kriterien. Die Geschwindigkeit wird anhand dem vom Benutzer ausgewähltem Reitstil erfasst. Dabei werden Geschwindigkeitsangaben für den jeweiligen Reitstil übermittelt. Der Reiter gibt an, wie lange er reiten möchten. Diese Angabe wird bei der Berechnung der Entfernung genutzt.
Die Entfernung ist das Produkt von Zeit und Geschwindigkeit. Dabei sagt die Entfernung aus, wie weit der Reiter eine Route ausführen kann. Die Route wird dann anhand dieser Entfernung ermittelt. 

Die Main-Schleife ist zuständig für die Ermittlung der Route. Die Schleife prüft alle Knoten, bis Q leer ist oder die Abbruchbedingung am Ende der Schleife erfüllt ist. 
Die Distanz des Startknotens wird als permanent markiert und die restlichen Distanzen als temporär. Anschließend werden die Distanzen von den Nachbarknoten des Starknotens durch die Addition von dessen Distanzen mit den Kantengewichten ermittelt. Die Distanz wird aktualisiert (der Vorgänger wird ersetzt), wenn die Distanz eines anderen Knotens kleiner ist, als die des aktuellen Knotens. Zu Letzt wird geprüft, ob die ermittelte Distanz die Entfernung überschreitet. Wenn ja, wird die Schleife abgebrochen und die Route wird erstellt oder die Schleife wird ein weiteres Mal durchgelaufen.
