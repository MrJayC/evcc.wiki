## Unsere Linksammlung rund um Linux und Raspberry Pi

- www.rasbperry.com
- Grundbefehlt, wie cd, ls, sudo oder nano
Du findest aber auch jede Menge Infos und Videos dazu im Netz, wie z.B.:  
https://www.youtube.com/watch?v=VRFM1qQ1-TQ (kommt auch nano drin vor) und/oder
nur nano (englisch) https://www.youtube.com/watch?v=45KO4KO2DTo

### Raspberry Pi Kurzanleitung Image Installation
1. Image mittels [Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) auf SD bringen
Die *Lite* Version ist unter „Raspberry Pi OS (other)“ zu finden!
2. [Einrichtung ssh-Zugriff](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md): Leere ssh Datei auf SD erstellen
3. Booten und dann via ssh verbinden. Z.B. `ssh pi@raspberrypi` oder einem anderen ssh-Client, wie [KiTTY](http://www.9bis.net/kitty/#!index.md) oder [PuTTY](https://www.putty.org).
4. Wichtig: Password mittels `passwd` ändern! siehe auch https://www.raspberrypi.org/documentation/configuration/security.md
5. Update/upgrade der aktuellen Installtion: `sudo apt update` und `sudo apt full-upgrade`

>Tipp für macOS User  
RSA Keygen on Mac  
`ssh-keygen`  
`ssh-copy-id pi@raspberrypi`  
Damit muss man dann nicht jedesmal das Passwort für den Raspberry Pi eingeben.

### Raspberry Pi Admin Web Interface
Wer möchte kann sich das Admin Web Interface [*Webmin*](https://www.webmin.com) installieren:
1. `sudo nano /etc/apt/sources.list` und dann folgendes hinzufügen: `deb https://download.webmin.com/download/repository sarge contrib`
2.  `wget http://www.webmin.com/jcameron-key.asc`
3.  `sudo apt-key add jcameron-key.asc`
4.  `sudo apt update`
5.  `sudo apt install webmin`
6. Das Web Interface ist dann unter https://raspberrypi:10000/ zu erreichen
