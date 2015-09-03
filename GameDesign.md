Siehe [#16](https://github.com/OsnaCS/dbp-game/issues/16)

#GameDesign

##Layout

![Layout Image](https://cloud.githubusercontent.com/assets/7412768/9599804/f9fa9e62-5096-11e5-9f9d-22bd309eef84.jpg)

- Der Bereich oben Links im Fenster stellt die spielerbezogenen Informationen dar.
  - Avatarbild
  - Nickname
  - LogoutButton
- Da drunter befindet sich ein kleiner Bereich für die Ranglistenpunkte. Ein Klick bringt einen auf die Rangliste an der eigenen Stelle
- Da drunter befindet sich eine Menüleiste in der alle Schaltflächen untereinander abgebildet werden.
  
  - Beispielmenüpunkt(Linkziel)

  - Einstellungen(Einstellungen für Email, Avatar, etc.)
  - Rangliste(Erster auf Rangliste)
  - Handel(Serverseitiger Ressourcentauscher)
  - Forschungen
  - Stationen
  - Anlagen
  - Einheiten

- Unten auf der Seite befindet sich ein Footer.
 
- Rechts von der Spielerinformationsfläche befindet sich das Spielbanner mit Spielnamen

- Rechts von der Rangpunkteanzeige werden die Mutterschiffsspezifischen Ressourcen des aktuell ausgewählten Mutterschiffes angezeigt

- Rechts von der Menüleiste befindet sich das Hauptfenster

- Rechts im Hauptfenster werden die Mutterschiffe angezeigt mit einem Highlight auf dem aktuell ausgewählten Mutterschiff. Ein Klick auf ein anderes Mutterschiff wechselt das aktive Mutterschiff.

- Unter den Mutterschiffen befindet sich ein Button, um sich ein neues Schiff zu kaufen. 

- Alle Infos werden entweder durch ein Event in der Datenbank direkt aktualisiert oder bei einem Neuladen der Seite anhand des letzten Zeitstempels nachgerechnet.

##Benutzer

- Ein Benutzer besitzt eine ID, Emailadresse, Avatarbild, Loginname, Loginpasswort und einen Anzeigenickname
- Ein Benutzer besitzt einen Rangpunktestand
- Ein Benutzer besitzt 1-9 Mutterschiffe
- Ein Benutzer besitzt eine Tabelle mit jeder Forschung und dem aktuellen Level.
- Ein Benutzer besitzt einen Zeitstempel der letzten Aktualisierung.

### Rangliste

Eine Tabelle mit allen Spielern und ihren Rangpunkten
Ein Spieler erhält Rangpunkte durch Spielzeit oder am Ende eines Kampfes.

##Forschung

##Schiffe

Ein Schiff 


##Stationen

##Anlagen

##Einheiten

##Interaktion

###Neues Schiff kaufen

###Baulisten

###Kampfsystem

###Handel

###Nachrichten

###Spionage

###Expeditionen

###Reisen