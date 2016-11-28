**Achtung:** Der Baustein verwendet aus dem freien Nummernbereich die **Bausteinnummer 10013** bitte vor dem Import **prüfen ob diese bereits vergeben ist**!  

1. Gira Homeserver Logikbaustein "10013_Amazon Echo (10013)_V0.1.hsl" downloaden
2. Importieren des Logibausteins im "Gira Experten" (Experten neu starten) - der Baustein wird in die **Rubrik "#WJL"** einsortiert
3. Anlegen von zwei internen Kommunikationsobjekten "Amazon Echo Start/Stop" (1-bit) und "Amazon Echo Log" (14-Byte Text). Der Echo-Service kann mit dem Kommunikationsobjekt "Amazon Echo Start/Stop" gestartet bzw. gestoppt werden. Damit der Echo-Service automatisch beim Start des Homeservers startet, kann der Init-Wert des Kommunikationsobjekts mit 1 belegt werden. Hinweis: Der Echo-Service startet erst ca. 10 Sekunden nach der Initialiserung des Homeservers.
4. Arbeitsblatt im grafischen Logikeditor anlegen und Baustein auf das Arbeitsblatt ziehen und wie folgt "verknüpfen":
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/hsLogikbaustein.png|alt=Homeserver Logikbaustein]]  
Bausteineingang 2 mit gewählten `[PORT]` belegen  
Bausteineingang 3 mit gewählten `[TOKEN]` belegen
5. Im "Gira Experten" das Projekt "mit Bilder+Daten+Ansagen" auf den Homeserver übertragen
6. Bei erfolgreicher Installation erscheint nach dem starten des Homeservers auf der Debug-Seite eine neue Rubrik "Amazon Echo Server". 
7. Unter der Rubrik findet man zwei Links:  
**SSL-Certificate->show** Zum Einsehen des hochgeladenen SSL-Zertifikates  
**Appliances configuration->edit** Zum Editieren der Gerätekonfiguration  

  
