#Zielhierarchie

Im Folgenden werden die Ziele des Projekts dargelegt. Eine konkrete Formulierung der Ziele ist für die weitere Planung zwingend notwendig und trägt zum Erfolg des Projekts bei.

##Strategische Ziele

Durch die folgenden Ziele sollte den Benutzern der Anwendung eine Möglichkeit gegeben werden das Reiten außerhalb des eigenen Hofs möglichst angenehm zu planen und zu gestalten.
Als primäres Ziel soll auf langfristiger Sicht die individuelle Routenplanung einfach und übersichtlich ermöglicht werden, sodass die Reiter vorausschauend planen können. Automatische Informationen über die Route erhalten und über das Wetter informiert werden. Dem Benutzer soll die Möglichkeit geboten werden ihre Erfahrungen untereinander auszutauschen und somit auch die Möglichkeit haben sich an den Routen von anderen Benutzern zu orientieren.

##Taktische Ziele

Aus den strategischen Zielen werden die taktischen Ziele abgeleitet:
Zunächst sollte eine Benutzermodellierung durchgeführt werden, damit alle Erwartungen und Anforderungen der Stakeholder berücksichtigt werden. Unter anderem müssen Schnittstellen zur Ortung und Wetter API integriert werden. Damit der Nutzer automatisch Informationen über sein aktuellen Standort bekommt. 
Die Gestaltung des User Interfaces soll möglichst unkompliziert gestaltet werden, um den Benutzern der Anwendung eine komfortable Nutzung auch während eines Rittes zu ermöglichen.
Um die Reiter auf dem aktuellsten Stand halten zu können, sollen sie über wichtige Neuigkeiten, wie ein nahender Unwetter informiert werden.

##Operative Ziele

Die operativen Ziele befassen sich mit der Frage, welche Schritte durchgeführt werden müssen, um das Endziel zu erreichen.
Eine Wahl zu den Techniken der Vorgehensmodelle zur Mensch-Computer-Interaktion sollte getroffen werden. 
Die technischen Anforderungen an das System müssen gefunden werden. Dafür ist eine Abwägung zwischen unterschiedlichen Möglichkeiten notwendig. Es soll ein Prototyp erstellt werden, der die benötigten Funktionen technisch durchspielen kann und somit die Proof-Of-Concepts erfüllt.
Der Prototyp soll anschließend von realen Testpersonen getestet werden, welches in der Evaluierungsphase geschehen soll.




#related-works

Eine Marktrecherche ist zwingend notwendig, um das eigene Projekt von den Konkurrenzprodukten unterscheiden zu können. Daraus leitet sich oftmals das Alleinstellungsmerkmal ab, welches im weiteren Verlauf von Meilenstein 2 dargestellt wird. Vor- und Nachteile der folgenden Konkurrenzprodukte werden erörtert und abgewogen:

##ReiterApp

Durch die ReiterApp[(1)](http://www.reiterapp.de) soll es Benutzern der Anwendung gelingen die Momente im Alltag festzuhalten und zu dokumentieren. Dies geschieht in der Form von Aufzeichnungen von Routen oder aber auch durch Fotos, die jeder Benutzer mit anderen Benutzern teilen kann. Es handelt sich bei dieser App um eine Community, die versucht Freunde, die als gemeinsames Interesse das Reiten teilen, zusammen zu bringen. Als zusätzliches Feature werden aktuelle News aus der Pferdewelt angezeigt.

Als positives Feedback ist zu erwähnen, dass verschiedene Kartenansichten genutzt werden können.  
Im Großen und Ganzen ist die Applikation ein gut geeignetes Community-Portal, womit es ermöglicht wird die Momente festzuhalten und mit Freunden zu teilen und neue Routen zu entdecken. Jedoch sind einige wichtige Funktionalitäten, die für den Reiter auswärts von Bedeutung sind nicht mit inbegriffen. Beispielsweise werden die Benutzer nicht über wichtige Wetterinformationen informiert. Umgebungsinformationen sind ebenfalls nicht vorhanden. 

##Cavallo-Reitcoach

Bei der Cavallo-Reitcoach[(2)](http://www.cavallo.de/news/jetzt-fuer-android-besser-reiten-mit-der-cavallo-reitcoach-app-powered-by-leovet.1115306.233219.htm#1) handelt es sich um eine Applikation, die verschiedene Übungseinheiten und Strategien anbietet. Die Übungseinheiten bestehen aus Text und Bild. Informationen zum Schwierigkeitsgrad, Ausrüstung für das Pferd und dem Reiter oder Trainingsorte sind auch vorhanden. 

Im Vergleich zur ReiterApp bietet diese Applikation nur die Möglichkeit das Pferd zu fördern. Dadurch könnte eine potenzielle Verbesserung des Pferdes erreicht werden. Allerdings werden keinerlei Routen zum Planen und Entdecken angeboten, welches unser primäres Ziel des Projekts darstellt.

##sonstige

Alternativ sind verschiedene GPS-Tracker optional verfügbar. Jedoch sind diese allgemein und dementsprechend nicht explizit für die Domäne angepasst. Beispielsweise ist die Aplikation GeoTracker[(3)](https://play.google.com/store/apps/details?id=com.ilyabogdanovich.geotracker&hl=de) eine gute Alternative um eine Route aufzuzeichnen. Es werden zusätzliche Informationen zur Zeit, Höhe, Geschwindigkeit etc. angegeben. Wichtige Aspekte für eine Reitroute werden aber auch hier nicht mit eingebunden, da die Anwendung viel zu allgemein ist und nicht domänenspezifisch.


#Alleinstellungsmerkmale

##Alleinstellungsmerkmale

Das Alleinstellungsmerkmal zeichnet sich dadurch aus, dass dem Benutzer eine Anwendung geschaffen werden soll, die es ermöglicht, sichere und weitestgehend barrierefreie Routen zu planen und aufzuzeichnen. Dabei soll der Nutzer während der ganzen Zeit begleitet werden und automatische Informationen erhalten, die ihm bei seiner Unternehmung mit seinem Pferd erleichtert und von möglichen Gefahren abwendet. Das ganze soll möglichst einfach jedoch ansprechend im Design realisiert werden, um die Benutzer eine komfortable Nutzung des Systems zu ermöglichen. 

##Routenplaner

Der Routenplaner soll dem Benutzer die Möglichkeit für das Erstellen von neuen Routen geben. Die Route soll zusätzliche Informationen zur aktuellen Ortschaft und über eventuelle Gefahren beinhalten. Diese Gefahren können sowohl giftige Pflanzen, als auch gefährliche Straßenschäden sein. Der Benutzer soll durch die vorhandenen Informationen zu den Routen vorausschauend planen können. Der Reiter kann für ihn fremde Landschaften entdecken und bekannte Gefahren vorausschauend umgehen.

##Wetterbenachrichtigungen

Die Wetterbenachrichtigung soll die Benutzer vor Antritt des Unwetters zeitgerecht warnen, sodass die Planung einer Rückkehr zum Reiterhof vorgenommen werden kann. Ist der Reiterhof in unmittelbarer Nähe, kann der Reiter weitere Reiterhöfe in der Umgebung aufsuchen, indem er die Route öffnet.



#Methodischer Rahmen - Mensch Computer Interaktion


##User Centered Design vs. Usage Centered Design

Um eine möglichst hohe Gebrauchstauglichkeit des Systems zu erlangen, soll in den nächsten Kapiteln eine Abwägung der Vorgehensmodelle stattfinden, um eine zielorientierte Auswahl treffen zu können.
Der User Centered Design beschäftigt sich mit der benutzerorientierten Gestaltung von
Produkten bzw. Systemen. Dabei soll eine möglichst hohe User Experience und Usability erzielt werden. Es soll die vielen unterschiedlichen Merkmale, Aufgaben und Bedürfnisse der Benutzer während des Entwicklungsprozesses in einem System berücksichtigen. Der wesentliche
Unterschied zum Usage Centered Design besteht darin, dass der Nutzungskontext variieren kann. Die Nutzungsanforderungen  sind beim Usage Centered Design der Kernpunkt, worauf die Entwicklung des Systems stattfinden muss. Das System soll durch das mit Hilfe des User Centered Design eine nutzerzentrierte Gestaltungslösung bieten können, um den Anforderungen des Benutzer gerecht zu sein. Die Benutzer sollen während des Entwicklungsprozesses in jeder Aktivität miteinbezogen werden, um die Ziele bestmöglich umsetzen zu können.

##MCI-Vorgehensmodelle

Die Norm ISO 9241 Teil 210 ist ein internationaler Standard. Sie enthält Richtlinien der Mensch-Computer-Interaktion. Die Anbindung von realen Benutzern soll eine konkretere Benutzermodellierung ermöglichen. Die Allgemeinheit der Norm im Vergleich zu den anderen Vorgehensmodellen soll als Vorteil gesehen werden. Die Arbeitsweise kann dadurch individuell gestaltet werden. Ein wesentlicher Vorteil ist die Iteration, die so oft stattfinden kann, solange die Gestaltungslösung die Nutzungsanforderungen nicht erfüllt.

Neben der ISO 9241 Teil 210 sind auch andere Vorgehensmodelle wie das Scenariobased usability engineering nach Rosson und Carroll oder das Usability engineering lifecycle nach Mayhew vorhanden. Das Usability engineering lifecycle ermöglicht eine parallele Planungs- und Entwicklungszeit, jedoch wird die Gebrauchstauglichkeit erst zu einem späteren Zeitpunkt sichergestellt. \newline Das Scenariobased uasbility engineering nach Rosson und Carroll ist ein Vorgehensmodell, welches den Benutzer aus kognitiver Sicht mit einbringt. Ein wesentlicher Nachteil hierbei ist der zeitliche Aufwand, der notwendigerweise bei der Wahl dieses Vorgehensmodells mitgebracht werden muss.\newline

Nach einer Abwägung der Vor- und Nachteile der Vorgehensmodelle, fällt die Wahl auf die Norm ISO 9241 Teil 210.
Durch die vielen Vorteile der Norm, kann der Benutzer konkret analysiert werden. Der Benutzer wird in jedem Entwicklungsschritt mit eingebunden. Vielmehr sollte erwähnt werden, dass die Anbindung von realen Benutzern das System um ein vielfaches optimiert.


Im folgenden Abschnitt sollen geeigente Methoden für die Umsetzung der nutzerzentrierten Gestaltunglösung gewählt werden. Um präzisere Entscheidungen treffen zu können, soll der in Abbildung 1 dargestellte benutzerzentrierte Gestaltungsprozess nach der Norm ISO 9241 Teil 210 nochmals in Betracht gezogen werden. 

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%202/Meilenstein%202%20Artefakte/Bilder/ISO.png)

Der erste Schritt besteht darin, dass der menschzentrierte Gestaltungsprozess geplant werden soll. Dies beginnt mit dem Verstehen und Festlegen des Nutzungskontextes. Die Identifizierung und Erstellung von Nutzungskontexten dient zur Ermittlung von Anforderungen der Benutzer. Um die Anforderungen der Benutzer spezifisch erfassen zu können, muss eine detaillierte Benutzermodellierung erstellt werden. Zunächst müssen die Stakeholder identifiziert und anschließend User Profiles erstellt werden. Zur Erstellung der User Profiles werden reale Testpersonen befragt. Anschließend sollen Personae erstellt werden, um die Merkmale der Testpersonen eindeutig darstellen zu können. Nach der Benutzermodellierung kann die Identifizierung des Nutzungskontextes erfasst werden. \newline \newline
Um geeignete Gestaltungs-Lösungen zu finden, sollten in der Entwicklungsphase Papierbasierte-Prototypen erstellt werden. Computerbasierte Prototypen bieten zwar eine von selbst ablaufende Animationsmöglichkeit an, jedoch ist die Umsetzung einer Flash-Animation beispielsweise aus zeitlichen Gründen nicht realisierbar. Ausserdem sollte erwähnt werden, dass mehrere Lösungen zum Prototypen vorhanden sein sollten, um die bestmögliche Design-Lösung zu erhalten. Dieses Argument spricht für das Papierbasierte-Prototyp, da diese aus reinen Skizzen besteht und einen nicht zu großen Arbeitsaufwand, im Vergleich zur Animation, mit sich trägt. \newline \newline
Zu guter Letzt soll die Evaluation durchgeführt werden. Ein analytisches Verfahren zur Evaluation mit Usability-Experten würde mit hohen Kosten zusammen hängen, weshalb ein empirisches Verfahren angewendet werden soll. Des weiteren wird zwischen quantitatives und qualitatives Verfahren unterschieden. Das quantitative Verfahren beruht sich auf der Evaluation von Ergebnissen, die zahlenbasiert vermessen werden sollen. Im Gegensatz dazu geht es beim qualitativen Verfahren um die sprachliche Einschätzung von Testpersonen.

Es bieten sich folgende Evaluationsmethoden an: Heuristische Evaluation, Cognitive Walkthrough, AttrakDiff und Think Aloud. 


Bei AttrakDiff handelt es sich um einen quantitativen Fragebogen, weshalb diese als Möglichkeit weg fällt.


Die Heuristiken bei der heuristischen Evaluation sind stark verallgemeinert, sodass spezielle Anforderungen an die Usability beispielsweise nicht abgedeckt werden können.


Beim Cognitive Walkthrough findet die Evaluation mit Spezialisten der Mensch-Computer-Interaktion statt. Jedoch sollte die Evaluation von Benutzern durchgeführt werden, die Interesse an dem System teilen. Deshalb sollte als Evaluationsmethode Think Aloud bevorzugt werden. Dadurch käme auch die kognitive Sicht der Benutzer zum Vorschein. Die Methode wird von einem Moderator und dem Probanden durchgeführt. Es werden zwei Phasen unterschieden: die Aufwärmphase und die Evaluationsphase. Dabei soll der Proband in der Evaluatonsphase gewisse Funktionalitäten, die er vom Moderator als Anweisung erhält, simulieren können und dabei gleichzeitig laut denken. Es besteht zwar die Gefahr, dass die Probanden nicht genügend laut denken. Um dieses Problem zu vermeiden sollen sie in der Aufwärmphase reichlich ermutigt werden. 

Da das System an sich wenig Funktionalitäten und Komplexität aufweist, ist der Cognitive Walkthrough von Polson, Lewis nicht als Evaluationsmethodik geeignet.

##Identifizierung der Stakeholder

Um eine möglichst präzise Benutzermodellierung zu erlangen, soll die Identifizierung von potentiellen Stakeholdern erfasst werden, welches für die menschen-zentrierte Gestaltung laut ISO 9241 Teil 210[(4)](http://www.iso.org/iso/home/store/catalogue_tc/catalogue_detail.htm?csnumber=52075) notwendig ist.

Stakeholder werden als

> Einzelperson oder Organisation, die ein Anrecht, einen Anteil, einen Anspruch oder ein Interesse auf ein beziehungsweise an einem System oder an dessen Merkmalen hat, die ihren Erfordernissen und Erwartungen entsprechen

definiert. Dementsprechend werden zunächst die potentiellen Stakeholder aufgelistet, die für den Meilenstein 2 notwendigerweise erfasst werden müssen, um das Kommunikationsmodell qualitativ gestalten und erfassen zu können. Die Benutzermodellierung wird anschließend in Meilenstein 3 fortgesetzt.


##Benutzer- und Interessengruppen

![](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%202/Bilder%20für%20das%20WIKI/BenutzerUndInteressengruppen.png)

##Stakeholderanalyse

Anhand in der Tabelle aufgelisteten Benutzer und Interessengruppen, können im weiterem Verlauf die Stakeholder definiert werden. Um eine ordentliche Repräsentationen von Stakeholder zu erhalten ist eine ausführliche Auflistung der Benutzer Merkmale essentiell notwendig.Zu nächst werden die Benutzer in Gruppen eingeteilt die wie folgt aussehen:


**Reiter**: Der Stakeholder Reiter schließt alle Reiter,die seit mehreren Jahren reiten und Trainer die selbst als reiten ein. 
Reiter sollen die primären Benutzer des Systems darstellen. Sie sollen mit dem System direkt interagieren. Die Anwendung soll hauptsächlich zu ihrem Nutzen sein. Sie sollen alle Funktionalitäten des Systems nutzen können, weshalb die Gestaltung besonders zu ihrem Interesse geplant und vorgenommen werden sollte. 


**Reit-Interessierte**: Hierbei handelt es sich um Reit-intressierte, die Interesse an der selben Aktivität teilen und es neu erlernen oder sich vor kurzem zum reiten entschlossen haben. Reit-Interessierte stellen unsere sekundären Benutzer dar. Sie können die Anwendung zu sonstigen Zwecken nutzen, wie z.B interessenbedingt als Informationsquelle und Kommunikationsmittel.

**Sponsoren**: Der Stakeholder Sponseren schließt Reitvereine,Veranstalter, Sponsoren und Höfe ein.
Durch die Anwendung könnten  Sie innerhalb der Domäne Aufmerksamkeit erreichen. Die Anwendung soll nur auf den Reiter spezialisiert sein. Das bedeutet, dass Sponsoren nichts mit den Funktionalitäten der Anwendung anfangen können. Somit gelten sie als tertiäre Benutzer, die kein Interesse an dem System teilen, sondern als Zweckmäßigkeit nutzen können. 


#Kommunikationsmodell


![deskriptive Kommikationsmodellierung](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%202/Bilder%20für%20das%20WIKI/deskriptiv_neu%20-%20New%20Page.png)
In dem deskriptiven Kommunikationsdiagramm sind unter Anderem die Nutzer und die Informationsquellen abgebildet. Der Benutzer wird hierbei in drei Kategorien dargestellt die Reiter, die Reit-interessierten und die Sponsoren. Die Informationsquellen sind Vereine, Broschüren, Reiterhöfe und das Internet. Sicherheitsvorkehrungen und die rechtlichen Richtlinien werden hier als "Richtlinien zur Strecken-Nutzung" dargestellt. Übers Internet hat man die größte Bandbreite an Informationen. Man kann die aktuellen Wettervorhersage abrufen und generelle Informationen zu Landschaften und Routenplanungen vornehmen. Innerhalb eines Vereins kann der Reiter Informationen über Strecken erhalten und über Erfahrungen von anderen profitieren oder seine eigene teilen. Möchte der Reiter sich vorab über Landschaften erkundigen und dabei auch über die Umwelt informiert werden eigenen sich spezielle Broschüren und Handbücher. Über die Kommunikation von Vereine und Reiterhöfe, können sich beide Instanzen auf dem Laufenden halten. Darüber hinaus wird somit die Bedürfnisse der Reiter auf die eigenen Angebote angepasst und Informationen aktuell halten. Die Reiterhöfe bieten den Reitern Rastplätze zum Erholen und Möglichkeiten zum Training an. Des weiteren haben die Reiter über die Reiterhöfe die Möglichkeit direkt über anliegende Strecken-Änderungen, Gefahren-Stellen Informationen zu erhalten. Die Reiter kommunizieren untereinander und teilen ihre persönlichen Erfahrungen über Routen. Die Informationen, die die Reiter untereinander austauschen liegen unter dem gleichen Interesse, sie kennen die Probleme und können somit präzisere Informationen z.B. zur Streckenbeschaffenheit weitergeben. Die "Richtlinien zur Strecken-Nutzung" dienen dazu, dass die Reiter sich vorab über verbotene Straßen informieren, bekannte Gefahrenquellen auf der eigenen Route erkennen und anhand dieser Informationen ihre Routen orientieren. Die Reiter können sich von Sponsoren anwerben lassen und somit ihre Bedürfnisse nach außen tragen und sich  z.B. besseres Equipment leisten. Die Sponsoren können Reiter als Werbeplattform für ihr Unternehmen anwerben und Sponsorleistungen anbieten.


Aus dem deskriptiven Kommunikationsdiagramm ist stark zu erkennen, dass die Nutzer mehrere Informationsquellen nutzen müssen um die benötigten individuellen und präzisen Informationen zu erhalten. Mehrere unterschiedliche Informationsquellen sind nötig um eine Route unter mehreren Aspekten zu planen.

![präskriptive Kommunikationsmodellierung](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%202/Bilder%20für%20das%20WIKI/präskriptiv.png)

Das Abgebildete präskriptive Kommunikationsdiagramm zeigt die einzelnen Kommunikationspartner und Informationsquellen. 
Wie im vorherigen deskripitiven Kommunikationsdiagramm sind die Nutzer in drei Kategorien abgebildet die Reiter, die Reit-Interessierten und die Sponsoren. Aus dem deskripitiven Kommunikationsdiagramm resultierte, dass die Nutzer mehrere Wege gehen müssen um die geeigneten Informationen für ihre Route ausfindig zumachen. Um die Vielfalt von Informationsquellen zu minimieren und eine individuelle Routenplanung zu gewährleisten, die unter Berücksichtigung von mehreren Aspekten dem Nutzer zu Verfügung stehen.
Dient das präskriptive Kommunikationsdiagramm zu Veranschaulichung des gezielten Soll-Zustandes und der Verbesserung des Ist-Zustandes.

Die Reiter die eine Route erstellen, erhalten außerhalb der Routenplanung Informationen zur gewünschten Strecke, zur umliegenden Landschaft, zum aktuellen Wetter und zu Gefahrenquellen für Mensch und Tier. Außerdem erhält der Reiter Informationen über erlaubte und verbotene Strecken, ob das Betreten und überqueren erlaubt ist mit dem Pferd.Der Sponsor kann Informationen von Reitern erhalten.Die Reiter tauschen sich untereinander über Routen aus und können darüber berichten wie deren eigene Erfahrung war. 
 



#Risiken

##Implementierung der Schnittstellen

Das Projekt weist viele unterschiedliche technische Funktionalitäten auf, die umgesetzt werden müssen. Es besteht die Gefahr, dass die Umsetzung scheitert, da mehrere Schnittstellen implementiert werden müssen um die Funktionalitäten zu gewährleisten. Scheitert eine Abfrage kann der Dienst nicht erfolgreich ablaufen. Um dieses Risiko zu minimieren, sollten zunächst nur die als wichtig erachteten technischen Funktionalitäten des Systems realisiert werden. Ausserdem kann beispielsweise die OpenStreet API die Google Maps API ersetzt werden. 

##Zeitliches Nicht-Erreichen des Ziels

Aufgrund der Tatsache, dass das Projekt im Gegensatz zur verfügbaren Zeit sehr umfangreich ist, könnte das Risiko eintreten, dass das Ziel nicht erreicht werden kann. Um dieses Risiko zu vermeiden, sollten die wichtigsten Kernpunkte zur Realisierung der Anwendung möglichst genau besprochen werden. Ist das Risiko eingetreten, sollte das Projekt so weit wie möglich komprimiert werden.

##geringe Nachfrage

Ist die Anwendung auf dem Markt, besteht die Gefahr, dass eine zu geringe Nachfrage besteht. Damit dieses Risiko nicht eintritt, muss reichlich genug geworben werden. Das Geschäftsmodell soll dafür sorgen, dass Angebot und Nachfrage durchgehend steigen. 


##Keine genau Lokalisierung des Anwenders

Es kann passieren das das GPS Ortungsdienst keine genaue Ortung vornimmt und dem Benutzer falsche Informationen leitet. Um dieses Problem frühzeitig zu erkennen, muss die Anwendung an mehreren Orten wie zum Beispiel im mehreren Wald-Bereichen getestet werden.

##Keine oder falsche Wetterinformationen

Es besteht die Gefahr, dass der Benutzer keine oder falsche Daten zum Wetter erhält. Dies kann bei einem Ritt außerorts bei plötzlich hervorziehendem Unwetter dem Reiter Probleme bereiten. Um dieses Problem zu umgehen, sollen in verschiedenen Städten die Informationen zum Wetter abgerufen werden, um einen bestmöglichen Vergleich zu erhalten.




#Spezifikation der Proof-Of-Concepts

Die aus den Risiken erarbeiteten Problematiken dienen uns als Hilfe für die Erstellung der Proof-Of-Concepts. Das Risiko Fehlschlagen der Implementierung kann eine drastische Folge für die Umsetzung des Projekts sein. Daraus ableitend sollen folgende Funktionalitäten zwingend getestet und realisiert werden. Die Verwirklichung der Funktionalitäten 7.1, 7.2 und 7.3 sind von äusserster Bedeutung für den Erfolg der Anwendung. Deshalb sollten diese Funktionen ordentlich durchdacht werden, um die Umsetzung zu gewährleisten.

##Wetterdaten per Push-Notifications erhalten

Es soll getestet werden ob der Erhalt von Push-Notifications realisiert werdenkann. Hierzu soll eine einfache Anwendung programmiert werden, welches dieWetterdaten in der Anwendung anzeigt und bei wichtigen Änderungen der Wet-terverhältnisse den Benutzer benachrichtigt.Das Programm soll an 10 verschiedenen Orten getestet werden. Mit Hilfe einerStoppuhr soll die Zeit gemessen werden, wie lange die Anwendung bei Änderungen des Wetters für die Benachrichtigung beansprucht.Das Testen gilt als erfolgreich, wenn der Erhalt von wichtigen Wetterdaten ermöglicht werden kann und der Erhalt von Änderungen bezüglich des Wettersnicht mehr als 30 Sekunden beträgt. Das Fail-Kriterium wäre dementsprechendder Erhalt von Wetterdaten, jedoch nicht in Form von Push-Benachrichtigungen.Benötigt die Anwendung länger als 30 Sekunden zur Anzeige von Änderungen des Wetters gilt dies auch als Nicht-Erfolgreich. Ist die Push-Benachrichtigung nicht umsetzbar, soll darauf verzichtet werden,da der zeitliche Intervall der Anzeige von Wetter-Änderungen wichtiger für dieBenutzer der Anwendung ist. Die Wetterdaten sollen durch die Anwendungdirekt abrufbar sein.

##GPS Lokalisierung ermöglichen

Die GPS Lokalisierung ist zwingend notwendig, um die Routenplanungen in derImplementierungsphase zu ermöglichen. Die Erstellung der Routen soll anhandder Google Maps API realisiert werden.Der Erfolg der Funktion hängt von der Präzision der Lokalisierung ab, die an 30 verschiedenen Standorten getestet werden soll. Hier soll die Zeit ebenfallsgemessen werden, da die Ortung nicht all zu lang dauern sollte. Die zeitlicheSpanne von 30 Sekunden solle auch nicht gesprengt werden. Das Exit-Kriterium ist bei dieser Funktion die präzise Ortung an verschiedenenOrten. Als Fail-Kriterium würde es genügen, wenn eine einzige Lokalisierung,die in den 30 Testversuchen vorgenommen werden sollen, fehlschlägt. Besteht die Gefahr, dass die Google Maps API nicht verwendet werden kann,sollte die Alternative der Gebrauch der OpenStreetMap API sein, die eine andereVorgehensweise und einen anderen Komplexitätsgrad aufweist.

##Versenden und Empfangen von Nachrichten über Google Cloud Messaging

Der Nachrichtenaustausch soll über die Schnittstelle Google Cloud Messagingrealisiert werden. Es soll getestet werden, ob das Versenden einer Nachricht vonBenutzer A zu Benutzer B und anders herum das Empfangen umgesetzt werdenkann.Zum Testen sollen 6 unterschiedliche Smartphones mit dem Betriebssystem An-droid genutzt werden, die alle miteinander Nachrichten austauschen sollen. DieBenachrichtigung sollte binnen 5 Sekunden ankommen. Sowohl das Versenden als auch das Empfangen der Nachrichten sollte ermöglicht werden. Schlägt die Umsetzung bei einem einzigen Smartphone fehl, gilt sie als gescheitert. Da diese Funktion aber als zusätzliche Funktion zur Optimierung der Anwendung gedacht ist und die Umsetzung nicht für den Erfolgder Anwendung notwendig ist, soll bei Scheitern dieses Proof-Of-Concepts aufdie Funktion verzichtet werden. Dadurch kann Zeit für die programmierlastigePräzisierung der zuvor genannten wichtigen Funktionen gewonnen wer



#Architekturdiagramm

![Architekturdiagramm](https://github.com/EISSS2015/EISSS15ERGUELKAYA/blob/master/Meilenstein%202/Meilenstein%202%20Artefakte/Bilder/Architektur.png)

Das Architekturdiagramm soll die Verteiltheit und die einzelnen Kommunikationsabläufe des Systems darstellen. Die Abbildung wurde anhand der erarbeiteten Funktionalitäten skizziert. Die Anwendungsnutzer unterscheiden sich nicht, da jeder Benutzer Zugriff auf alle Funktionalitäten haben, auch wenn beispielsweise Sponsoren nicht alle Funktionalitäten des Systems benötigen. 

Aufgrund der Tatsache, dass die Mobilität der Reiter unterstützt werden soll,bietet sich uns die einzige Option einer mobilen Anwendung. Vielfältige Betriebssysteme bieten sich auf dem Markt zur Programmierung von mobilen Anwendungen an, unter Anderem Google Android, IOS, Windows Phone, Black-berry OS, Firefox OS uvm. Blackberry hat ihr Betriebssystem perfekt auf Business-Anwender abgestimmt. Zudem ist die Nutzung der E-Mail Dienste leistungsstark. Eingeschränkte Multimedia-Eigenschaften benachteiligen das Betriebssystem. Die Vorteile von BlackberryOS sind nicht für unser Projekt von Vorteil.
Das Windows Phone bietet eine sehr hohe Performance und eine simple intuitive Bedienung. Jedoch ist die App-Auswahl deutlich kleiner als bei Android und Apple. Das Betriebssystem IOS von Apple bietet auch eine sehr hohe Performance. Jedoch ist die Nutzung verschiedener Schnittstellen von Google nicht nutzbar. Eine Einarbeitung in die Programmiersprache Swift kann enorm viel Zeit in Anspruch nehmen. Da bei Android mit der Programmiersprache Java programmiert werden kannund die Google Produkte perfekt eingebunden werden können fällt die Entscheidung auf Android [(4)](http://de.statista.com/statistik/daten/studie/182363/umfrage/prognostizierte-marktanteile-bei-smartphone-betriebssystemen/). Im Zusammenhang mit Android ist eine Programmierungmittels Java und XML die beste Möglichkeit, das Projekt umzusetzen, da das Projekt Java voraussetzt und XML in dem Modul Web-basierte Anwendungen praktisch schon umgesetzt wurde. 

Die zentrale Datenerhaltung soll auf dem Server stattfinden. Dadurch können Datenverluste vermieden werden. Durch das Architekturmodell REST - Representational State Transfer - für verteilte Systeme, soll die Anwendung ihre Datenpublizieren und abgreifen können. Die Clients sollen auf die vom Server bereit-gestellten Ressourcen durch das Transportprotokoll HTTP zugreifen können.Im Gegensatz zur Webservice SOAP [(5)](https://www.mittwald.de/blog/webentwicklung-webdesign/webentwicklung/restful-webservices-1-was-ist-das-uberhaupt) - Simple Object Access Protocol - bietet REST nicht so komplexe XML-Nachrichten, welches ein wesentlicher Nachteilvon SOAP ist. Als Kommunikationsmittel und gleichzeitig als Push-Dienst soll Google Cloud Messaging [(6)](https://developer.android.com/google/gcm/index.html) verwendet werden. Die Gründe hierfür beruhen sich auf der Tatsache, Google Cloud Messaging ein kostenloser Dienst ist und es genügend Informationen zur Implementierung vorhanden sind, die bei der Umsetzung vonBedeutung sein können, da es sich um einen erstmaligen Kontakt mit Androidhandelt. Durch Google Cloud Messaging wird die synchrone und asynchrone Kommunikation zwischen Serverinstanzen und der mobilen Endgeräte ermöglicht. 

Die Bereitstellung der Wetterdaten soll durch die Schnittstelle openweather API realisiert werden. Die openweather API ermöglicht einen kostenlosen Zugriff auf die Wetterdaten, solange es sich nicht um ein kommerzielles Produkt handelt. Es soll lediglich die Herkunft der Wetterdaten im Endprodukt sichtbar sein. Ein Nachteil ist, dass die kostenlose Schnittstelle auf 10000 Zugriffe im Monat eingeschränkt ist. Jedoch sollten die Zugriffe völlig ausreichen. Ein weiterer Grund für die Wahl der Wetter API ist, dass für die Anfragen an die Schnittstelle ein einfaches REST-Format verwendet wird. Die Wetterinformationen sollen durch die HTTP-Operation GET abgerufen und im JSON-Formatherausgegeben werden. Zur Routenplanung stehen zwei Alternativen zur Verfügung, zum Einen Google Maps und zum Anderen die OpenStreetMap. Die OpenStreetMap ist flexibler im Gegensatz zu Google Maps und bietet eine grosse Bandbreite an Informationen in den Karten. Jedoch überragt Google Maps [(7)](https://developers.google.com/maps/?hl=de) im Design- und Farb-Schema. Die Städte-Namen werden in Google Maps so angezeigt, dass Menschen, die nicht die Europäischen Buchstaben beherschen, in ihren eigenen Ländern keine Probleme haben, da die Buchstaben sich automatisch je nach Land anpassen. Die OpenStreetMap verfügt eine solche Funktionalität nicht. Ausserdem sind die Karten von der OpenStreetMap eng gehalten, sodass die Karten einige Adressen, Parks oder beispielsweise sogar wichtige Gebäude wie Krankenhäuser nicht enthalten. Daraus ist ab zu leiten, dass eventuell wichtige Routen zum Reiten fehlen können. Diese relevanten Fakten sollten für das Planen der Routen, durch die Verwendung von Google Maps API sprechen. Die API ist weit verbreitet undstellt Karten für mobile Anwendungen zur Verfügung. Zu dem ist die API völlig kostenlos und ermöglicht als Routenplaner 2500 Anfragen pro Tag. Karten können individuell angepasst werden. Das heisst, dass Daten wie zum Beispiel vorhandene Routen oder Bilder beliebig hervorgehoben werden können. Zudem sollte erwähnt werden, dass bereits vorhanden Routen zum Reiten in GoogleMaps vorhanden sind.