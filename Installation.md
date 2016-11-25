Grundvoraussetzung für alle folgenden Schritte ist, dass ein Amazon-Account vorhanden ist. Es wird davon ausgegangen, dass bereits für alle folgenden Amazon-Dienste vorab das Konto jeweils eingerichtet wurde (Hinweis: bei der Einrichtung die gleiche E-Mail Adresse wie beim Amazon-Account verwenden), die Einrichtung dieser ist nicht Bestandteil dieser Anleitungen. 
  
Für die spätere Kommunikation über HTTPS zwischen dem Webservice des Logikbaustein (Echo-Service) und der Lambda-Funktion auf dem Amazon AWS wird ein SSL-Zertifikat benötigt. Ein "Self-Signed" Zertifikat ist dafür ausreichend.
(Evtl. ist eine Kommunikation auch ohne Zertifikat über HTTP möglich. Da dies jedoch für mich keine Option war habe ich das nicht getestet.)
  
Zur Anbindung muss man sich einen freien Port aussuchen (im weiteren Dokument als [PORTXXXXX] bezeichnet), welchen man in seinem Internet-Router auf seinen Gira Homeserver weiterleitet.  
Des Weiteren muss ein "beliebiger" Text als Access Token (im weiteren Dokument als [TOKEN] bezeichnet) für den Zugriff von aussen gewählt werden.

## Voraussetzungen  
Folgende grundlegende Voraussetzungen sollten erfüllt sein, bevor du mit der Einrichtung beginnst: 
* Gira Homeserver Firmware >= 4.4
* Amazon Echo oder Amazon Dot
* Weiterleitung von [PORTXXXXX] vom Router auf den Gira Homeserver

## Self-Signed Zertifikat erstellen
siehe auch: [Amazon - Configuring Your Web Service to Use a Self-Signed Certificate](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/testing-an-alexa-skill#h2_sslcert) (Hierfür kann auch die im Repository vorhandene Vorlage cert.conf verwendet werden.)
Das fertige Zertifikat sollte folgendes aussehen haben:
>-----BEGIN PRIVATE KEY-----  
ASLKJLlkJLKDASLK...  
-----END PRIVATE KEY-----  
-----BEGIN CERTIFICATE-----  
OIAIASDOASDJ...  
-----END CERTIFICATE-----  

Dazu muss der Inhalt der Dateien "private-key.pem" und "certificate.pem" konkateniert und unter dem Dateinamen "**amazonEchoSSL.cert**" im **hsupload** Verzeichnis des "Gira Experten Projektes" abgespeichert werden.  
Falls mit dem Logikbaustein noch kein Zertifikat hochgeladen wird, kann der Echo-Webservice zwischenzeitlich statt mit "https" mit "http" angesprochen werden.

## Gira Homeserver - Installation/Konfiguration/Test
**Achtung:** Der Baustein verwendet aus dem freien Nummernbereich die **Bausteinnummer 10013** bitte vor dem Import **prüfen ob diese bereits vergeben ist**!  

1. Hsl-Datei "10013_Amazon Echo (10013)_V0.1.hsl" downloaden
2. Importieren des Logibausteins im "Gira Experten" (Experten neu starten) - der Baustein wird in die Rubrik "#WJL" einsortiert
3. Anlegen von zwei internen Kommunikationsobjekten "Amazon Echo Start/Stop" (1-bit) und "Amazon Echo Log" (14-Byte Text). Der Echo-Service kann mit dem Kommunikationsobjekt "Amazon Echo Start/Stop" gestartet bzw. gestoppt werden. Damit der Echo-Service automatisch beim Start des Homeservers startet, kann der Init-Wert des Kommunikationsobjekts mit 1 belegt werden. Hinweis: Der Echo-Service startet erst ca. 10 Sekunden nach der Initialiserung des Homeservers.
4. Arbeitsblatt im grafischen Logikeditor anlegen und Baustein auf das Arbeitsblatt ziehen und wie folgt "verknüpfen":
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/hsLogikbaustein.png|alt=Homeserver Logikbaustein]]  
Bausteineingang 2 mit gewählten [PORTXXXXX] belegen  
Bausteineingang 3 mit gewählten [TOKEN] belegen
5. Im "Gira Experten" das Projekt "mit Bilder+Daten+Ansagen" auf den Homeserver übertragen
6. Bei erfolgreicher Installation erscheint unter der Debug-Seite des Homeservers eine neue Rubrik "Amazon Echo Server". 
7. Unter der Rubrik findet man zwei Links:  
**SSL-Certificate->show** Zum Einsehen des hochgeladenen SSL-Zertifikates  
**Appliances configuration->edit** Zum Editieren der Gerätekonfiguration  
8. Test der lokalen Installtion
Durch Aufruf der nachfolgenden URL:  
`http(s)://[Gira Homeserver IP]:[PORTXXXXX]/discovery?accessToken=[TOKEN]&messageId=xyz`  
sollte folgender Response ausgegeben werden:  
`{"header": {"payloadVersion": "2", "namespace": "Alexa.ConnectedHome.Discovery", "name": "DiscoverAppliancesResponse", "messageId": "xyz"}, "payload": {"discoveredAppliances": []}}`  
Nachdem man noch keine Geräte konfiguriert hat, ist das Array der "discoveredAppliances" noch leer.  
  
## Amazon - Installation/Konfiguration
TODO: Beschreibung muss analog zu [FHEM Punkte 1.3 - 1.6](http://www.fhemwiki.de/wiki/Alexa-Fhem) noch erstellt werden.