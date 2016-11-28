Für die Kommunikation über HTTPS zwischen dem Webservice des Logikbaustein (Echo-Service) und der Lambda-Funktion auf dem Amazon AWS wird ein SSL-Zertifikat benötigt. Ein "Self-Signed" Zertifikat ist dafür ausreichend.

siehe auch: [Amazon - Configuring Your Web Service to Use a Self-Signed Certificate](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/testing-an-alexa-skill#h2_sslcert) (Hierfür kann auch die im Repository vorhandene Vorlage cert.conf verwendet werden.)  
Das fertige Zertifikat sollte folgendes aussehen haben:
>-----BEGIN PRIVATE KEY-----  
...  
-----END PRIVATE KEY-----  
-----BEGIN CERTIFICATE-----  
...  
-----END CERTIFICATE-----  

Dazu muss der Inhalt der Dateien "private-key.pem" und "certificate.pem" konkateniert und unter dem Dateinamen "**amazonEchoSSL.cert**" im **hsupload** Verzeichnis des "Gira Experten Projektes" abgespeichert und mit dem Projekt neu übertragen werden.  
Solange noch kein Zertifikat hochgeladen wurde, kann der Echo-Webservice zwischenzeitlich statt mit "https" mit "http" angesprochen werden.
