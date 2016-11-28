Gerätekonfigurationen können über die URL:  
`http(s)://[IP des Gira Homeserver's]:[PORT#####]/config?accessToken=[TOKEN]` eingesehen bzw. "hochgeladen" werden.  
(Die Gerätekonfiguration ist auch über "Gira Homeserver->Debug->Amazon Echo Server->Appliances configuration edit" erreichbar.)  
Hinweise: 
* die erwartete Zeichencodierung ist ISO-8859-1. (bzw. ü=\u00fc, ...)
* es erfolgt aktuell kein Prettyprint beid er Ausgabe der Konfiguration
* die Syntaxprüfung des Konfigurationstextes ist aktuell nur rudimentär
* die Gruppenadresse die bei `percent` definiert ist, muss vom Typ "8-bit (0..100%/EIS6) sein

Beispiel für eine Gerätekonfiguration unter Verwendung einer 3-stufigen KNX-Gruppenadresse:
```javascript
[
  {"room" : "Küche", "appliances" : [{"name" : "Deckenleuchte", "onOff" : "1/2/3"}]},
  {"room" : "Wohnzimmer", "appliances" : [ 
    {"name" : "Deckenleuchte", "onOff":"1/2/4", "percent":"1/2/5"},
    {"name" : "Stehleuchte", "onOff":"1/2/6", "percent":"1/2/7", "aliases" : ["Stehlampe Wohnzimmer"]},
    {"name" : "Vitrine", "onOff":"1/2/8", "aliases" : ["Vitrinenbeleuchtung Wohnzimmer"]}
  ]},
  {"appliances" : [
    {"name" : "Lichtszene Essen", "onOff":"1/3/1", "value":"0"},
    {"name" : "Lichtszene Deko", "onOff":"1/3/1", "value":"1"}
  ]}
]
```

Bei der Gruppierung der Geräte über den Bezeichner "room" wird der Raumname dem Gerätenamen (aber nicht den Aliasnamen) der untergeordneten Geräte vorangestellt.  
D.h. die Gerätenamen für das Wohnzimmer lauten "Wohnzimmer Deckenleuchte", "Wohnzimmer Stehleuchte", "Stehlampe Wohnzimmer", "Wohnzimmer Vitrine".  
Als Besonderheit wird aktuell die erste "appliance" dem Raum zugeordnet.  
D.h. der Befehl "Alexa schalte das Licht im Wohnzimmer ein/aus" führt dazu, dass nur die Deckenleuchte im Wohnzimmer ein/ausgeschaltet wird.  

