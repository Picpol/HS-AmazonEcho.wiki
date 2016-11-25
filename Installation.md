Grundvoraussetzung für alle folgenden Schritte ist, dass ein Amazon-Account vorhanden ist. Es wird davon ausgegangen, dass bereits für alle folgenden Amazon-Dienste vorab das Konto jeweils eingerichtet wurde, die Einrichtung dieser ist nicht Bestandteil dieser Anleitungen.  
  
Für die spätere Kommunikation zwischen dem Logikbaustein und der Lambda-Funktion auf dem Amazon Web Service wird ein SSL-Zertifikat benötigt. Ein "Self-Signed" Zertifikat ist dafür ausreichend.  
  
Zur Anbindung muss man sich einen freien Port aussuchen (im weiteren Dokument als [PORTXXXXX] bezeichnet), welchen man in seinem Internet-Router auf seinen Gira Homeserver weiterleitet.  
Des Weiteren muss ein "beliebiger" Text als Access Token (im weiteren Dokument als [TOKEN] bezeichnet) für den Zugriff von aussen gewählt werden.  

## Voraussetzungen  
Folgende grundlegende Voraussetzungen sollten erfüllt sein, bevor du mit der Einrichtung beginnst: 
* Gira Homeserver Firmware >= 4.4
* Amazon Echo oder Amazon Dot
* Weiterleitung von [PORTXXXXX] vom Router auf den Gira Homeserver

## Self-Signed Zertifikat erstellen
siehe auch: [Self Signed Zertifikat erstellen](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/testing-an-alexa-skill#h2_sslcert) (Hierfür kann auch die Vorlage cert.conf verwendet werden.)
Das Zertifikat sollte folgendes aussehen haben:  
>-----BEGIN PRIVATE KEY-----  
ASLKJLlkJLKDASLK...  
-----END PRIVATE KEY-----  
-----BEGIN CERTIFICATE-----  
OIAIASDOASDJ...  
-----END CERTIFICATE-----  

Das erstellte Zertifikat muss unter dem Namen "**amazonEchoSSL.cert**" ins hsupload Verzeichnis des "Gira Experten Projektes" abgelegt werden.  
Falls mit dem Logikbaustein noch kein Zertifikat hochgeladen wird, sollte der Server statt mit "https" mit "http" angesprochen werden können.

## Logikbaustein installieren  
**Achtung:** Der Baustein verwendet aus dem freien Nummernbereich die **Bausteinnummer 10013** bitte vor dem Import **prüfen ob diese bereits vergeben ist**!  

1. Hsl-Datei "10013_Amazon Echo (10013)_V0.1.hsl" downloaden
2. Importieren des Logibausteins im "Gira Experten" (Experten neu starten) - der Baustein wird in die Rubrik "#WJL" einsortiert
3. Anlegen von zwei internen Kommunikationsobjekten "Amazon Echo Start/Stop" (1-bit) und "Amazon Echo Log" (14-Byte Text). Der Server im Baustein kann mit dem Kommunikationsobjekt "Amazon Echo Start/Stop" gestartet bzw. gestoppt werden. Damit der Server automatisch beim Start des Homeservers startet, kann man den Init-Wert mit 1 belegen. 
4. Arbeitsblatt im grafischen Logikeditor anlegen und Baustein auf das Arbeitsblatt ziehen und wie folgt "verknüpfen":
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/hsLogikbaustein.png|alt=Homeserver Logikbaustein]]  
Bausteineingang 2 mit gewählten [PORTXXXXX] belegen  
Bausteineingang 3 mit gewählten [TOKEN] belegen
5. Im "Gira Experten" das Projekt "mit Bilder+Daten+Ansagen" auf den Homeserver übertragen
6. Bei erfolgreicher Installation erscheint unter der Debug-Seite des Homeservers eine neue Rubrik "Amazon Echo Server"
7. 


