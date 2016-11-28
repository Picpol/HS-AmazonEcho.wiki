Die für die Anbindung benötigte Installation/Konfiguration ist doch sehr umfänglich und zum Teil auch recht komplex.
Deshalb wird empfohlen die Einrichtung schrittweise in folgender Reihenfolge durchzuführen:

1. Installation/Konfiguration/Test des Logikbausteins `10013_Amazon Echo (10013)_V0.1.hsl
` im Gira Home Server (noch ohne SSL-Zertifikat)
2. SSL-Zertifikat erstellen und den Punkt 1) mit SSL wiederholen
3. Dynamic DNS und Port-Weiterleitung im Internet Router einrichten
4. Installation/Konfiguration/Test der Lambda Funktion `GiraHS.js` im Amazon AWS-Server
5. Einrichtung des Alexa Smart Home Skills im Amazon Developer Server
6. Hinzufügen des Alexa Smart Home Skills als Trigger der Lambda Funktion im Amazon AWS-Server
7. In der Alexa-App den Smart Home Skill hinzufügen

Im weitern Verlauf der Dokumentation werden folgende Platzhalter (gekennzeichnet durch eckige Klammern) verwendet:
* **[GIRA_HOMESERVER_IP]** die IP-Adresse des Gira Homeservers
* **[DYNDNS]** der zu verwendende Dynamic DNS Hostname ohne `http/https` z.B.: `alexa.meineDomainName.de`
* **[PORT]** für die Anbindung zu verwendender, freie Portnummer z.B.: 30000. Im Internet-Router muss eine Port-Weiterleitung dieses Ports auf die IP-Adresse des Gira Homeservers konfiguriert werden.
* **[TOKEN]** für die Kommunikation zwischen Lambda-Funktion und Logikbaustein zu verwendendes Passwort
* **[APPLIANCE_ID]** Die vom Logikbaustein vergebene ID des zu steuernden Geräts. Wir zu einem späteren Zeitpunkt genauer erklärt.