Nun habt ihr euren Bot (hoffentlich) erfolgreich in Betrieb nehmen können. Nun findet ihr hier eine Liste aller Commands des Bots.  
  
**Musik-Commands:**  
  
_Präfix_ + join  
-> Joint deinem aktuellen Voicechannel.  
_Präfix_ + leave  
-> Der Bot leavt den Voicechannel. (`manage_guild`-Permission erforderlich)  
_Präfix_ + play <Suchbegriff/YouTube-Link>  
-> Der Bot spielt ein Lied von YouTube ab.  
_Präfix_ + pause  
-> Der Bot pausiert das aktuelle Lied. (`manage_guild`-Permission erforderlich)  
_Präfix_ + resume  
-> Der Bot setzt das aktuelle Lied fort. (`manage_guild`-Permission erforderlich)  
_Präfix_ + stop  
-> Der Bot cleart die Playlist und stoppt das aktuelle Lied. (`manage_guild`-Permission erforderlich)  
_Präfix_ + volume <1-100>  
-> Verändert die Lautstärke des Songs in Prozent.  
_Präfix_ + mute  
-> Mutet/Entmutet den Bot.  
_Präfix_ + queue  
-> Zeigt alle Lieder an, die sich momentan in der Queue befinden.  
_Präfix_ + compose <Noten/Pausen (von Leerzeichen separiert)>  
-> Spielt eine von dir komponierte Melodie ab.  
_Mögliche Noten/Pausen: c0.5, d0.5, e0.5, f0.5, g0.5, a0.5, h0.5, c1, d1, e1, f1, g1, a1, h1, longa, breve, sembibreve, minim, crotchet, quaver_  
_Präfix_ + playing  
-> Versendet ein Info-Embed zum aktuell gespielten Song  
_Präfix_ + radio <Channel/help>  
-> Spielt einen Radiochannel ab. (Für eine Liste der Channels, siehe `_Präfix_ + radio help`)  
  
**Moderation-Commands:**  
  
_Präfix_ + kick <Mention (Mention)>  
-> Kickt den gementionten User. (`kick_members`-Permission erforderlich)  
_Präfix_ + ban <Member (Mention)>  
-> Bannt den gementionten User. (`ban_members`-Permission erforderlich)  
_Präfix_ + set_logchannel <Channel (Mention)>  
-> Richtet einen Logchannel auf deinem Server ein. (`manage_guild`-Permission erforderlich)  
_Präfix_ + current_logchannel  
-> Zeigt den aktuellen Logchannel auf diesem Server an.  
_Präfix_ + report <Member (Mention)> <Grund>  
-> Reportet  einen User aufgrund des angegebenen Grundes. (`manage_guild`-Permission erforderlich)  
_Präfix_ + reports  
-> Listet alle Reports auf diesem Server auf. (`manage_guild`-Permission erforderlich)  
_Präfix_ + clear <1-100>  
-> Löscht die Anzahl von Nachrichten aus dem Channel. Diese darf 100 nicht überschreiten. (`manage_messages`-Permission erforderlich)  
  
**Fun-Commands:**  
  
_Präfix_ + rgif <Suchwort>  
-> Sucht und versendet ein random GIF von Giphy.  
_Präfix_ + avatar <Member (Mention; optional)>  
-> Versendet das Profilbild des gementionten Users. Wenn keiner gementiont wurde, versendet er das den Command-Benutzers.  
_Präfix_ + schlechter_witz  
-> Versendet einen wahnsinnig schlechten, zufällig ausgewählten Witz  
  
**XP-Commands:**  
  
_Präfix_ + server_xp <enable | disable>  
-> Aktiviert/Deaktiviert das XP-System auf entsprechendem Server. (`manage_guild`-Permission erforderlich)  
_Präfix_ + xp  
-> Zeigt deine aktuellen XP an.  
_Präfix_ + level  
-> Zeigt dein aktuelles Level an.  
_Präfix_ + leaderboard  
-> Zeigt dir die 10 Members auf dem Server mit den aktuell meisten XP an.  
  
**Utility-Commands:**  
  
_Präfix_ + status  
-> Versendet ein Statusembed des Bots.  
_Präfix_ + vote  
-> Zeigt die aktuell aktiven Abstimmungen auf diesem Server an.  
_Präfix_ + vote <start Thema | Option1 | Option2 | ... | Option9>  
-> Startet eine neue Abstimmung auf diesem Server. Es müssen mindestens 2 Optionen angegeben sein, maximal 9 sind möglich. Bitte beachte, dass sowohl Thema als auch die Optionen von `|`s separiert werden müssen.  
_Präfix_ + vote <end ID (optional)>  
-> Beendet eine aktive Abstimmung auf diesem Server. Wenn du die ID nicht weißt, gib sie nicht an, dann werden dir nochmals alle Abstimmungen aufgelistet, und du kannst die ID danach in den Chat tippen.  
_Präfix_ + eval <*Neue Zeile* Dein Code>  
-> Führt deinen Code in einem Codeblock aus. Bite beginne eine neue Zeile, und benutze Codeblocks mit 3 Backticks.  
  
**Das wärs auch schon gewesen. Viel Spaß mit dem Bot!**  
Bei Fragen/Problemen/Bugs, erstelle doch gerne eine Pull Request oder ein Issue, oder schreibe `Vale#5252` über Discord an.