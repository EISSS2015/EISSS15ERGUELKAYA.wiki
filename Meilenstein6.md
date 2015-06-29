#Prozessassessment


Zu Beginn des Projektes hätte das Entwicklerteam eine konkretere Domäne spezifizieren und festgelegen müssen. Dies war sehr problematisch, so dass Meilenstein 1 sehr viel Zeit gekostet hat und die Umsetzung von Meilenstein 2 darunter gelitten hat. Bei der PoC's Spezifikation hätten besser durchdachte  Entscheidungen und Ziele gesetzt werden müssen, die in der Zeitplanung umsetzbar gewesen wären, wie z.B. bei der Realisierung einer Push-Notification über GCM. Es wurde keine Zeit zur Einarbeitung in die Implementierung von GCM berücksichtigt.Das hatte zu folge das dieser PoC's nicht erfüllt werden konnte. Das Entwicklerteam hätte die Darstellung vom Architekturmodell und dem Kommunikationsmodell konkreter gestalten müssen. Da es an Erfahrung gemangelt hat, hat die Korrektur sehr viel Zeit in Anspruch genommen. Am Anfang bei der Umsetzung des MCI-Teils, hat sich das Entwicklerteam zu sehr am Draft orientiert, dabei tauchten immer wieder Unstimmigkeiten auf, weil der Projektbezug nicht eindeutig war. Man hätte sich direkt an der ISO orientieren müssen. Weitere Verzögerungen traten innerhalb der Teamarbeit auf. Durch die parallele Arbeit mussten immer wieder Korrekturen vorgenommen werden. Des weiteren hatte das Team auch noch Schwierigkeiten bei den Formulierungen, welches zu Missverständnissen bei den Betreuern geführt haben. Bei der WBA Modellierung hätte sich das Entwicklerteam vorab vertiefter in die Thematik REST einarbeiten müssen. Bei der Gestaltung des Prototypen hätten die Android Design Prinzipien berücksichtigt werden müssen. Der Prototyp wurden erst nach der Iteration den Android Design Prinzipien angepasst. Bei der Evaluation konnten nicht die gewünschte Anzahl an Personen getestet werde, da in Meilenstein 4 zu viel Zeit in die Verbesserungen investiert wurde. Abschließend kann man sagen, das die Entwicklung sehr steinig war im Bezug auf das Verständnis in einzelne Umsetzungen. Es müssten mehrmalige Korrekturen vorgenommen werden. Und es traten große Defizite im Architektur Verständnis und in der Implementierung auf. Eine lückenlose Vorbereitung in Wba und Implementierung hätten das Entwicklerteam Zeit erspart.


#Fazit


Die Ziele, die bereits in Meilenstein 1 festgelegt und in Meilenstein 2 vertieft wurden, wurden alle berücksichtigt und zum größten Teil erfolgreich umgesetzt. Teilweise wurden viel zu hohe Ziele angesetzt, welches das Problem mit sich gebracht hat, dass jedes einzelne Artefakt der Meilensteine enorm viel Zeit gekostet hat. Man sollte jedoch erwähnen, dass das Dokument noch umfangreicher gewesen wäre, wenn es an Zeit nicht gemangelt hätte. Die Implementierungen für die POC's waren erfolgreich. Da entschieden wurde, dass für die Routenplanung die Google Maps API verwendet werden sollte, wurde das POC auch dementsprechend mit der Google Maps API umgesetzt. Für den weiteren Verlauf des Projektes sollte aber die OpenStreetMap API benutzt werden. Die Umstellung von Google Maps auf die OpenStreetMap war sehr problematisch, da die OpenStreetMap eine komplexere Implementierung mit sich gebracht hat.

Die ISO wurde zum größten Teil abgearbeitet und es wurde versucht, die Ziele für den MCI-Teil bestmöglich umzusetzen.
In der Evaluationsphase beispielsweise wurde festgelegt, dass zunächst 8 Probanden das System testen sollten und anschließend mit Attrakdiff eine zusätzliche Evaluation durchgeführt werden sollte. Trotz dessen konnte durch die Evaluation eine Iteration durchgeführt werden. Diese ergab weitere Anforderungen und eine Verbesserung des papierbasierten Prototypen.

Die Ziele, die für die Modellierung des WBA-Teils angesetzt wurden, konnten teilweise umgesetzt werden. So sind die Datenstrukturen beispielsweise noch nicht vollständig. Die Ziele, die in Meilenstein 2 bei der Architekturbegründung festgelegt wurden konnten zum Teil realisiert werden.

Das User-Interface für den funktionalen Protoyp konnte bereits frühzeitig umgesetzt werden. Das Parsen und Anzeigen der Wetterdaten über die von der Openweather bereitgestellten XML-Dateien, konnte auf dem Client ausgeführt werden. Der funktionale Prototyp enthält nicht den Funktionsumfang, der geplant war. Dies liegt daran, dass es der erste Kontakt mit Android war. Es wurde zu viel Zeit in die Programmierung mit Android gesetzt, so dass zu wenig Zeit für die Implementierung des Servers übrig war.

#Installationsdokumentation


##Systemvoraussetzungen

Folgende Voraussetzungen müssen erfüllt sein, damit die Anwendung verwendet werden kann:


* Java 7 oder höher

* Smartphone mit dem Betriebssystem Android  4.0.3 oder höher 


##Verwendung des Servers

Zunächst muss Node.js runtergeladen und installiert werden, damit der Server aufgerufen werden kann. Hierfür muss das Terminal geöffnet und folgendes eingegeben werden:\newline

**> brew install node**

Danach muss in den Ordner von Node gewechselt werden. Dort wird Express installiert:\newline

**> npm install -g express**

**> npm install -g express-generator**

Des weiteren muss die MongoDB installiert werden:

**> brew install mongodb**

Um den MongoDB Server zu starten wird folgendes im Terminal eingegeben:\newline

**> brew install mongodb**

**> npm install**

Anschließend muss Atom runtergeladen und installiert werden. Nachdem Atom installiert ist, kann das Projekt im Github runtergeladen werden. Das Projekt muss in Atom geöffnet werden.

Im Terminal muss in den Ordner gewechselt werden, wo sich das Projekt befindet. Anschließend kann der Server gestartet werden:

**> node server.js**

Über 'http://localhost:8080/hauptmenu' werden die Ressourcen dargestellt.



##Verwendung des Clients


Zunächst muss Android Studios installiert werden. Danach kann das Projekt im Github runtergeladen werden. Der runtergeladene Ordner muss in Android Studios über **File > New > Import Project** importiert werden. Hier gibt man den Pfad zum Ordner an. Sobald der Ordner importiert wurde, kann man die App über den Emulator ausführen lassen.  