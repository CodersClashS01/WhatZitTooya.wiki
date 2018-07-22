**In dieser Datei werden wir uns mal anschauen, wie ihr euren Bot einrichtet!**  
  
Zuerst benötigt ihr vor dem Starten grundsätzlich einmal eine PostgreSQL-Datenbank.  
Ihr könnt PostgreSQL kostenlos hier downloaden: https://www.postgresql.org/  
  
Nachdem ihr das gemacht habt, geht den Installer durch, um PostgreSQL zu installieren. Danach solltet ihr auf eurem PC das Programm pgAdmin finden. Öffnet es, und ihr werdet zu einer grafischen Oberfläche von PostgreSQL weitergeleitet. Ratsam ist, zuerst einen neuen Benutzer zu erstellen, der nur `SELECT-`, `UPDATE-`, `INSERT-` und `DELETE-`Rechte hat. Sicherheitsmaßnahme.  
Danach erstellt ihr durch einen Klick auf `Object > Create > Database` (obere Leiste) eine neue Datenbank, und gebt euren frisch erstellten Benutzer als Besitzer an. Dann seid ihr hier schon fertig. Merkt euch lediglich den Namen der Datenbank, und eure Benutzerdaten, die werdet ihr später für den Bot brauchen. Den Rest macht der Bot selbstständig.  
  
Als nächstes müsst ihr natürlich einmal alle Requirements des Bots installieren. Dazu öffnet ihr eure Konsole, und gebt ein: `python3 -m pip install -U requirements.txt`.  
Zu guter Letzt benötigt ihr für die Voicefeatures allerdings ebenfalls noch FFmpeg. Dies könnt ihr unter Windows von der offiziellen Webseite (https://www.ffmpeg.org/) herunterladen, und die Datei `ffmpeg.exe` in den Bot-Ordner ziehen. Unter macOS/Linux genügt es, das Terminal zu öffnen, und `sudo apt-get install ffmpeg` einzugeben.  
  
**Bitte beachte noch, dass der Bot nicht! mit einer Python-Version niedriger als Python 3.6, oder einer Python-Version ab 3.7 kompatibel ist. Bestenfalls installierst du dir Python 3.6.6.**