**Hinweise:**
* Sollte der Test noch ohne SSL-Zertifikat erfolgen, ist in den nachfolgenden URL's das Protokol `https` durch `http`zu ersetzen.
* Bei Verwendung von https muss man für das eigens ausgestellte SSL-Zertifikat eine Ausnahme im Browser hinzufügen. (Achtung: dies wird nicht bei jedem Browser unterstützt - evtl. Firefox verwenden)
* falls man bei der Auswahl seines `[TOKEN]` Sonderzeichen verwendet hat, müssen diese URL-Codiert werden
* als `[APPLIANCE_ID]` muss eine ID aus dem Response des Discovery-Requests verwendet werden
* `messagesId` muss angegeben werden ist jedoch im lokalen Test nicht relevant also einfach "xyz" verwenden

### Folgende URL's können im Webbrowser verwendet werden, um die lokale Installation/Konfiguration zu testen:

**Discovery Message**  
Request: `https://[GIRA_HOMESERVER_IP]:[PORT]/discovery?accessToken=[TOKEN]&messageId=xyz`
  
Response: `{"header": {"payloadVersion": "2", "namespace": "Alexa.ConnectedHome.Discovery", "name": "DiscoverAppliancesResponse", "messageId": "xyz"}, "payload": {"discoveredAppliances": []}}`  

Falls man noch keine Geräte konfiguriert hat, ist das Array der "discoveredAppliances" noch leer.
Für die nachfolgenden Tests sollte man zumindest ein Gerät (`Appliance`) definieren um zu testen ob die Steuerung des Gerätes über den KNX-Bus funktioniert. (siehe auch Punkt 2. Gerätekonfiguration)  
Beispiel:
```javascript
[
  {"room" : "Küche", "appliances" : [{"name" : "Deckenleuchte", "onOff" : "1/2/3"}]}
]
```

Response nach dem "hochladen " der Konfiguration mit dem Gerät "Küchen Deckenleuchte":  
```javascript
{"header": {"payloadVersion": "2", "namespace": "Alexa.ConnectedHome.Discovery", "name": "DiscoverAppliancesResponse", "messageId": "xyz"}, 
"payload": {"discoveredAppliances": [
{"modelName": "n.a.", "actions": ["turnOn", "turnOff"], "friendlyDescription": "K\u00fcche", "version": "1.0", "manufacturerName": "n.a.", "friendlyName": "K\u00fcche", "applianceId": "1", "isReachable": true}, 
{"modelName": "n.a.", "actions": ["turnOn", "turnOff"], "friendlyDescription": "K\u00fcche Deckenleuchte", "version": "1.0", "manufacturerName": "n.a.", "friendlyName": "K\u00fcche Deckenleuchte", "applianceId": "1_1", "isReachable": true}]}}
```  
_**Achtung**: die 1-bit KNX-Gruppenadresse "1/2/3" muss mit der Gruppenadresse der Lampe ersetzen werden, welche geschaltet werden soll._

**TurnOn Request**  
https://[GIRA_HOMESERVER_IP]:[PORT]/control?applianceId=[APPLIANCE_ID]&request=TurnOnRequest&ccessToken=[TOKEN]&messageId=xyz

**TurnOff Request**  
https://[GIRA_HOMESERVER_IP]:[PORT]/control?applianceId=[APPLIANCE_ID]&request=TurnOffRequest&ccessToken=[TOKEN]&messageId=xyz

**SetPercentageRequest Request**  
https://[GIRA_HOMESERVER_IP]:[PORT]/control?applianceId=[APPLIANCE_ID]&request=SetPercentageRequest&value=50.0&ccessToken=[TOKEN]&messageId=xyz

**IncrementPercentageRequest Request**  
https://[GIRA_HOMESERVER_IP]:[PORT]/control?applianceId=[APPLIANCE_ID]&request=IncrementPercentageRequest&value=20.0&ccessToken=[TOKEN]&messageId=xyz

**DecrementPercentageRequest Request**  
https://[GIRA_HOMESERVER_IP]:[PORT]/control?applianceId=[APPLIANCE_ID]&request=DecrementPercentageRequest&value=20.0&ccessToken=[TOKEN]&messageId=xyz
