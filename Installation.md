Grundvoraussetzung für alle folgenden Schritte ist, dass ein Amazon-Account vorhanden ist. Es wird davon ausgegangen, dass bereits für alle folgenden Amazon-Dienste vorab das Konto jeweils eingerichtet wurde, die Einrichtung dieser ist nicht Bestandteil dieser Anleitungen.
Zur Anbindung muss man sich einen freien Port aussuchen (im weiteren Dokument als PORTXXXXX bezeichnet), welchen man in seinem Internet-Router auf einen Port des Gira Homeservers weiterleitet.

## Voraussetzungen  
Folgende grundlegende Voraussetzungen sollten erfüllt sein, bevor du mit der Einrichtung beginnst: 
* Gira Homeserver Firmware >= 4.4
* Amazon Echo oder Amazon Dot
* Weiterleitung von PORTXXXXX vom Router auf einen freien Port am Gira Homeserver

## Logikbaustein installieren  
**Achtung:** Der Baustein verwendet aus dem freien Nummernbereich die **Bausteinnummer 10013** bitte vor dem Import **prüfen ob diese bereits vergeben ist**!  

1. Hsl-Datei "10013_Amazon Echo (10013)_V0.1.hsl" downloaden
2. Importieren des Logibausteins im "Gira Experten" - der Baustein wird in die Rubrik "#WJL" einsortiert
3. Anlegen von zwei internen Kommunikationsobjekten "Amazon Echo Start/Stop" (1-bit) und "Amazon Echo Log" (14-Byte Text)
4. Arbeitsblatt im grafischen Logikeditor anlegen
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/hsLogikbaustein.png|alt=Homeserver Logikbaustein]]



