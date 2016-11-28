## AWS Lambda Funktion anlegen  
Für folgende Schritte muss man unter der Adresse [http://aws.amazon.com](http://aws.amazon.com) angemeldet sein. Darauf achten, dass neben eurem Namen rechts oben in der Titelleiste `Ireland` ausgewählt ist.  

1. Aus dem `Services` Menü unter `Compute` den Punkt `Lambda ` auswählen.  
[[https://github.com/Picpol/HS-AmazonEcho/blob/master/images/awsLambdaStart.png|alt=Menüpunkt Lambda auswählen]]  

2. Anschließend den Punkt `Get Started Now` auswählen.  
3. Bei `Select Blueprint` den Punkt  `Blank function` auswählen.  
4. Die nächste Seite mit `Next` überspringen (Der Trigger kann erst später nach der Erstellung des Smart Home Skill konfiguriert werden)
5. Auf der Konfigurationsseite bei Name den Wert `GiraHS` eingeben, bei `Runtime Node.js 4.3`. Bei `Role `den Wert `Choose an existing role` wählen und bei `Existing role` dann `lambda_basic_execution` wählen. Der Quellcode der Datei `GiraHS.js` aus dem Repository wird dann an die Stelle des großen Textfeldes vollständig eingefügt. Dann noch in den Zeilen 2-4 den Dyn-DNS Hostnamen `[DYNDNS]`, Port `[PORT]` und das Access Token `[TOKEN]` im Quellcode an die eigenen Werte anpassen. Anschließend alles mit `Next` bestätigen.  
6. Auf der Übersichtsseite dann `Create function` anklicken
7. Auf der folgenden Seite rechts oben den Text hinter ARN - `arn:aws:lambda:eu-west-1:XXXXXXXXXXXX:function:XXXX` zum späteren einfügen irgendwohin kopieren

