_Der Autor dieses Programms haftet nicht für Schäden an Soft- oder Hardware_
_oder Vermögensschäden, die durch das Benutzen des Programms entstehen, es_
_sei denn diese beruhen auf einem grob fahrlässigen oder vorsätzlichen_
_Handeln des Autors, seiner Erfüllungsgehilfen oder seiner gesetzlichen_
_Vertreter._

Ziel dieses Projekts ist die **Anbindung von Amazon-Echo (Alexa) über den Gira Homeserver an den KNX Bus** zur Gebäudeautomation. Kern dieser Anbindung ist ein für den Gira Homeserver entwickelter Logikbaustein und eine dazugehörige AWS (Amazon Web Service) Lambda-Function.  
In der aktuellen Implementierung V0.3 wurden über die Smart Home Skill API, 
* die "Discovery Messages"
* "On/Off Messages"
* "Percentage Messages" 
* und die "Temperature Control Messages" umgesetzt. 

**Zusätzlich** kann man optional den in diesem "Softwarepaket" enthaltenen **Custom Skill** anbinden, mit welchem auch **Abfragen auf den KNX Bus** möglich sind. 

Die Einrichtung ist leider relativ umfangreich und nicht ganz ohne (siehe auch Kommentare im Projektforum:  [Smarthome.py](https://knx-user-forum.de/forum/supportforen/smarthome-py/1021150-amazon-alexa-plugin) bzgl. der Einrichung der Amazon-Konfiguration) 

**Hintergrundinformationen:**  
Die Kommunikationskette kann man sich vereinfacht wie folgt vorstellen:  
**Amazon Echo/Dot <=> Amazon Developer Konto (Smart Home Skill) <=> Amazon AWS Konto (GiraHS.js Lambda Funktion) <=> GiraHS Logikbaustein <=> KNX Bus**

Bevor man mit Alexa seine Geräte mit dem Smart-Home Skill steuern kann, müssen diese Alexa bekannt sein. Dies wird mittels einem sogenannten "Discovery Requests" erreicht, welchen man jedesmal auslösen muss wenn man seine Gerätekonfiguration ändert. Der Mechanismus für den Custom Skill läuft nach einem ähnlichen Schema ab, hier müssen die zu steuernden/abzufragenden KNX-Objekte mittels des Sprachkommando's "Suche meine KNX Objekte" ermittelt werden.

Die Einrichtung besteht hierbei aus folgenden Teilaufgaben:  
1. Logikbaustein - Gira Homeserver  
2. erste kleine JSON-Gerätekonfiguration, am besten mit nur ein oder zwei steuerbaren Geräte  
3. SSL und Portweiterleitung  
4. GiraHS_V0.3.zip als Lambda-Funktion - Amazon Web Services (AWS)  
5. Smart-Home-Skill - Amazon Developer Konto  
6. Account Linking/Login With Amazon - Amazon Developer Konto  
7. optional Custom-Skill - Amazon Developer Konto  

Die Teilaufgaben 4,5 sowie 5,6 hängen gegenseitig voneinander ab. D.h. es müssen jeweils gegenseitig Informationen eingetragen werden, was die Sache noch komplizierter macht.

Wenn man das geschafft hat, muss man seinen Smart-Home Skill noch innerhalb der Alexa-App aktivieren und in der Alexa App nach seinen steuerbaren Geräten bzw. im Custom-Skill nach seinen KNX-Objekten suchen.

**Voraussetzungen:**
* Gira Homeserver (Firmware >= 4.2)
* Amazon Echo/Echo Dot
* Self Signed SSL-Certificate
* Dynamic DNS über MyFritz!, DynDns ...
* Port-Weiterleitung im Internet-Router
* Amazon Konto
* Amazon Developer Konto
* Amazon Webservice Konto (AWS-Konto)

### Hinweise zum AWS-Konto:   
Achtung: für die Registrierung am AWS müssen **Kreditkarteninformationen** eingegeben werden.
Die Einrichtung des AWS-Kontos ist zwar kostenlos, für die Nutzung der für den Smart Home Skill benötigten Lambda Funktion, fallen jedoch bei Überschreitung gewisser Schwellwerte (Anforderungen > 1 Mio pro Monat bzw. Rechenzeit > 3,2 Mio. Sekunden Rechenzeit pro Monat) Kosten an.  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsKosten.png|alt=AWS Kosteninformationen]]  

Diese Schwellwerte sind jedoch weit davon entfernt von dem, was man als einzelner Haushalt je erreichen dürfte. Siehe nachfolgende Auswertung für mein Konto:  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsKostenBsp.png|alt=AWS Beispielauswertung]]  


[[weiter zu "0. Installation"|0. Installation]]