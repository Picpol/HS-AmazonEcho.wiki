**Hinweis**: Die in den Test-Events verwendeten Platzhalter **[TOKEN]** und **[APPLIANCE_ID]** müssen durch die tatsächliche Werte ersetzt werden.  

Auf AWS anmelden in die `Lambda Managemant Console` wechseln und im linken Menü `Functions` auswählen:    
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsLambdaTest0.png|alt=AWS Lambda Test]]  

Durch Klick in die Zeile `GiraHS` die Lambda Funktion auswählen:  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsLambdaTest1.png|alt=AWS Lambda Test]]  

Unter Actions `Configure test event` auswählen:  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsLambdaTest2.png|alt=AWS Lambda Configure test event]]   

In dem sich öffnenden Fenster einen der nachfolgenden Test Events reinkopieren und unten rechts `Save and test` klicken
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsLambdaTest3.png|alt=AWS Lambda Input test event]] 

##Test-Events für GiraHS.js (AWS Labmda Function)

**Discovery**  
```javascript
{
  "header": {
    "payloadVersion": "2",
    "namespace": "Alexa.ConnectedHome.Discovery",
    "name": "DiscoverAppliancesRequest"
  },
  "payload": {
    "accessToken": "[TOKEN]"
  }
}
```
**TurnOn**  
```javascript
{
  "header": {
    "payloadVersion": "2",
    "namespace": "Alexa.ConnectedHome.Control",
    "name": "TurnOnRequest"
  },
  "payload": {
    "appliance": {
      "applianceId": "[APPLIANCE_ID]"
    },
    "accessToken": "[TOKEN]"
  }
}
```
**TurnOff**  
```javascript
{
  "header": {
    "payloadVersion": "2",
    "namespace": "Alexa.ConnectedHome.Control",
    "name": "TurnOffRequest"
  },
  "payload": {
    "appliance": {
      "applianceId": "[APPLIANCE_ID]"
    },
    "accessToken": "[TOKEN]"
  }
}
```
**SetPercentage**  
```javascript
{
  "header": {
    "payloadVersion": "2",
    "namespace": "Alexa.ConnectedHome.Control",
    "name": "SetPercentageRequest"
  },
  "payload": {
    "appliance": {
      "applianceId": "[APPLIANCE_ID]"
    },
    "percentageState": {
        "value": 50.0
    },
    "accessToken": "[TOKEN]"
  }
}
```
**IncrementPercentage**  
```javascript
{
  "header": {
    "payloadVersion": "2",
    "namespace": "Alexa.ConnectedHome.Control",
    "name": "IncrementPercentageRequest"
  },
  "payload": {
    "appliance": {
      "applianceId": "[APPLIANCE_ID]"
    },
    "deltaPercentage": {
        "value": 10.0
    },
    "accessToken": "[TOKEN]"
  }
}
```
**DecrementPercentage**  
```javascript
{
  "header": {
    "payloadVersion": "2",
    "namespace": "Alexa.ConnectedHome.Control",
    "name": "DecrementPercentageRequest"
  },
  "payload": {
    "appliance": {
      "applianceId": "[APPLIANCE_ID]"
    },
    "deltaPercentage": {
        "value": 10.0
    },
    "accessToken": "[TOKEN]"
  }
}
```