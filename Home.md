_Der Autor dieses Programms haftet nicht für Schäden an Soft- oder Hardware_
_oder Vermögensschäden, die durch das Benutzen des Programms entstehen, es_
_sei denn diese beruhen auf einem grob fahrlässigen oder vorsätzlichen_
_Handeln des Autors, seiner Erfüllungsgehilfen oder seiner gesetzlichen_
_Vertreter._

Ziel dieses Projekts ist die **Anbindung von Amazon-Echo (Alexa) über den Gira Homeserver an den KNX Bus** zur Gebäudeautomation. Kern dieser Anbindung ist ein für den Gira Homeserver entwickelter Logikbaustein und eine dazugehörige AWS (Amazon Web Service) Lambda-Function. In der aktuellen Implementierung V0.1 wurden über die Smart Home Skill API, die "Discovery Messages", "On/Off Messages" und die "Percentage Messages" umgesetzt.

Die Kommunikationskette kann man sich vereinfacht wie folgt vorstellen:  
**Amazon Echo/Dot <=> Amazon Developer Konto (Smart Home Skill) <=> Amazon AWS Konto (GiraHS.js Lambda Funktion) <=> GiraHS Logikbaustein <=> KNX Bus**

**Voraussetzungen:**
* Gira Homeserver (getestet mit Firmware 4.4 und 4.5)
* Amazon Echo/Echo Dot
* Self Signed SSL-Certificate
* Dynamic DNS über MyFritz!, DynDns ...
* Port-Weiterleitung im Internet-Router
* Amazon Konto
* Amazon Developer Konto
* Amazon Webservice Konto (AWS-Konto)

**Hinweise zum AWS-Konto:**
Achtung: für die Registrierung am AWS müssen **Kreditkarteninformationen** eingegeben werden.
Die Einrichtung des AWS-Kontos ist zwar kostenlos, für die Nutzung der, für den Smart Home Skill benötigten, Lambda Funktion fallen jedoch bei Überschreitung gewisser Schwellwerte (Anforderungen > 1 Mio pro Monat bzw. Rechenzeit > 3,2 Mio. Sekunden Rechenzeit pro Monat) Kosten an.  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsKosten.png|alt=AWS Kosteninformationen]]  

Diese Schwellwerte sind jedoch weit davon entfernt von dem, was man als einzelner Haushalt je erreichen dürfte. Siehe nachfolgende Auswertung für mein Konto:  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsKostenBsp.png|alt=AWS Beispielauswertung]]  

