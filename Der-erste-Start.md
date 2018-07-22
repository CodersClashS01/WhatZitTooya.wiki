Nun könnt ihr euren Bot das erste mal starten.  
Dazu tippt ihr in die Konsole `python3 main.py`. Wenn ihr die Datei `config.json` nicht vorher schon ausgefüllt habt, werdet ihr über die Konsole durch alle benötigten Einstellungen hindurch geführt. Diese gehen wir hier mal kurz durch:  
  
**Token** -> Der Bot-Token, den ihr im Discord-Developers-Portal erhaltet.  
**Präfix** -> Der Prefix, über den der Bot auf Commands reagiert. Ein Standardpräfix ist, den Bot anzupingen.  
**Owner** -> Der Bot braucht für sensible Commands wie Eval einen Owner. Gib hier bitte deine ID an.  
**Battleships-Guild-ID** -> Mit dem Bot lässt sich das Spiel "Schiffe versenken" spielen. Was hier wichtig ist: Der Bot wird bei Schiffe versenken jeden Spieler von egal welchem Server auf einen bestimmten Server für Schiffe versenken einladen. Erstelle bitte einen neuen Server, den der Bot hierzu verwenden kann, gib deinem Bot Administrator-Berechtigungen, und kopiere dir die ID dieser Gilde. Gib sie in diesem Feld an.  
**Postgre-User** -> Der Benutzername deines Benutzeraccounts für PostgreSQL.  
**Postgre-Passwort** -> Das Passwort für deinen Benutzeraccount für PostgreSQL.  
**Postgre-Datenbank** -> Die erstellte Datenbank, mit der sich der Bot verbinden soll.  
**Postgre-Host** -> Der Host deines Postgre-Servers. Wenn es der lokale Rechner ist, gib bitte `127.0.0.1` an.  
**Postgre-Port** -> Der Port deines Postgre-Servers. Wenn nicht manuell geändert, gib bitte `5432` an.