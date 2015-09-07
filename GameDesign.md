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
  - Management
  - Forschungen
  - Stationen
  - Anlagen
  - Einheiten

  - Navigation

- Unten auf der Seite befindet sich ein Footer.
 
- Rechts von der Spielerinformationsfläche befindet sich das Spielbanner mit Spielnamen.

- Rechts von der Rangpunkteanzeige werden die Mutterschiffsspezifischen Ressourcen des aktuell ausgewählten Mutterschiffes angezeigt.

- Rechts von der Menüleiste befindet sich das Hauptfenster.

- Rechts im Hauptfenster werden die Mutterschiffe angezeigt mit einem Highlight auf dem aktuell ausgewählten Mutterschiff. Ein Klick auf ein anderes Mutterschiff wechselt das aktive Mutterschiff.

- Unter den Mutterschiffen befindet sich ein Button, um sich ein neues Schiff zu kaufen. 

- Alle Infos werden entweder durch ein Event in der Datenbank direkt aktualisiert oder bei einem Neuladen der Seite anhand des letzten Zeitstempels nachgerechnet.

##Benutzer

- Ein Benutzer besitzt eine ID, Emailadresse, Avatarbild, Loginname, Loginpasswort und einen Anzeigenickname.
- Ein Benutzer besitzt einen Rangpunktestand.
- Ein Benutzer besitzt eine Tabelle mit allen Nachrichten die ihm zukamen, sowie dem Absender und einem Zeitstempel.
- Ein Benutzer startet ohne Rohstoffe.
- Ein Benutzer besitzt 1-9 Mutterschiffe.
- Der Benutzer darf zu jeder Zeit maximal 3 + Level der Pioniersausbildung viele Mutterschiffe haben.
- Ein Benutzer besitzt eine Tabelle mit jeder Forschung und dem aktuellen Level.
- Ein Benutzer besitzt einen Zeitstempel der letzten Aktualisierung.
- Ein Benutzer besitzt eine Tabelle mit allen Einheitsverbänden, die unterwegs sind. Die Informationen sind:
  - Anzahl und Typ der Einheiten, die unterwegs sind.
  - Art der Reise
  - Startzeit
  - Gesamtreisezeit
  - Startmutterschiff
  - Zielmutterschiff

## Rangliste

- Eine Tabelle mit allen Spielern und ihren Rangpunkten.
- Ein Spieler erhält Rangpunkte durch Spielzeit oder am Ende eines Kampfes.

##Forschung

- Die Forschungszeit wird mit jedem Level doppelt so hoch.
- Damit gilt die Forschungszeit = (Startzeit * 2^altes Level)/(1 + 0,1 * Level des Forschungsgebäudes) 
- Jede Forschung kann unendlich hoch gelevelt werden nur drei Forschungen besitzen einen Maximalwert:
  - Pilotentraining Max. Wert = 20
  - Pionierausbildung Max. Wert = 6
  - Netzwerk Max. Wert = 8

- Die Startzeiten sind unterteilt in 4 Tiers.

|Tier|Startzeit|
|---|---|
1 | 2 Minuten
2 | 4 Minuten
3 | 8 Minuten
4 | 1 Tag

Die Forschungskosten werden mit einem Faktor von 500 in der GUIAnzeige multipliziert.

|Forschung|Tier|Kosten Metall|Kosten Kristall|Kosten Treibstoff|Forschungsgebäude- vorrausetzung|Forschungs- vorraussetzung I|Forschungs- vorraussetzung II|
|---|---|---|---|---|---|---|---|
Hüllen|1|10|0|0|2|/|/
Laser|1|4|3|0|2|/|/
Spionage|1|0|3|1|2|/|/
Triebwerk|2|8|0|3|4|Hüllen 4|/
Ionen|2|4|8|0|6|Laser 10|/
Schild|2|0|6|2|8|Hüllen 10|Ionen 2
Pilotentraining|3|20|0|5|8|Triebwerk 4|/
Kinetik|3|20|10|0|10|Ionen 10|/
Pioniersausbildung|4|320|0|100|12|Pilotentraining 8|/
Netzwerk|4|0|160|100|12|Spionage 12|/

Forschungsnutzen:
- Hüllen : Alle Einheiten und Anlagen erhalten pro Hüllenlevel 10% mehr Hülle.
- Laser : Alle Einheiten und Anlagen erhalten pro Laserlevel 10% mehr Schaden, wenn diese Laserwaffen benutzen.
- Spionage : Spionagechancen werden besser.
- Triebwerk : Treibstoffverbrauch wird pro Triebwerklevel um 10% reduziert.
- Ionen : Alle Einheiten und Anlagen erhalten pro Ionenlevel 10% mehr Schaden, wenn diese Ionenwaffen benutzen.
- Schild : Alle Einheiten und Anlagen erhalten pro Schildlevel 10% mehr Schild.
- Pilotentraining : Misstrefferchance wird pro Pilotentraininglevel um 1% von 30% reduziert.
- Kinetik : Alle Einheiten und Anlagen erhalten pro Kinetiklevel 10% mehr Schaden, wenn diese Kinetikwaffen benutzen.
- Pioniersausbildung : Erhöht pro Level die maximale Anzahl der Mutterschiffe um 1.
- Netzwerk : Ermöglicht mit 1 + Netzwerklevel vielen Mutterschiffen an derselben Forschung zu forschen.

##Mutterschiffe

- Ein Mutterschiff besitzt Werte für jede der drei Ressourcen.
- Ein Mutterschiff besitzt eine Tabelle mit allen Stationen die Energy erzeugen oder verbrauchen und dazu den Prozentwert für die Auslastung der Stationen.
- Ein Mutterschiff besitzt eine Tabelle mit allen Bauaufträgen(Bestehend aus Anlage/Einheit/Forschung/Station und der dazugehörigen Startzeit und Gesamtzeit und der Höhe der Änderung).
- Ein Mutterschiff besitzt eine Tabelle mit allen Stationen und dem aktuellen Level.
- Ein Mutterschiff besitzt eine Tabelle mit allen Anlagen und der aktuellen Anzahl.
- Ein Mutterschiff besitzt eine Tabelle mit allen Einheiten und der aktuellen Anzahl.

##Management

- Anzeige der Energiestationsauslastungen und einem Slider zur Anpassung dieser Werte.
- Energie kann erzeugt werden von dem Energiegenerator, dem Verbrennungsgenerator und dem Solarpanel.
- Energie wird verbraucht von den Scannern.
- Energie wird nicht gesammelt sondern, das gesamte erzeugen von Energie ist der Maximalwert für den Energieverbrauch.
- Wenn mehr verbraucht wird als erzeugt, dann wird mit dem Kehrwert als Faktor die Ressourcenproduktion von allen Scannern multipliziert und so gemindert.
- Wird zum Beispiel doppelt so viel Energie verbraucht als erzeugt wird, dann wird der Kehrwert also halb so viel an Ressourcen erzeugt.  

##Stationen

- Ein neues Mutterschiff hat alle Stationen auf Level 0.
- Jedes Level einer Station belegt einen Ausbauplatz.
- Die aktuell benutzen Ausbauplätze sind die Summe aller Stationenlevel ohne die Erweiterungsplattform.
- Die aktuell maximalen Ausbauplätze sind 100 + Level der Erweiterungsplattform * 10.
- Sind alle Ausbauplätze belegt kann nur die Erweiterungsplattform gebaut werden.
- Die Bauzeit wird mit jedem Level doppelt so hoch.
- Damit gilt die Bauzeit = (Startzeit * 2^altes Level)/(1 + 0,1 * Level des Baugebäudes) 
- Jede Station kann unendlich hoch gelevelt werden.

- Die Startzeiten sind unterteilt in 3 Tiers.

|Tier|Startzeit|
|---|---|
1 | 2 Minuten
2 | 4 Minuten
3 | 8 Minuten

Die Baukosten werden mit einem Faktor von 500 in der GUIAnzeige multipliziert.

|Station|Tier|Kosten Metall|Kosten Kristall|Kosten Treibstoff|Gebäude- vorrausetzung|
|---|---|---|---|---|---|
Scanner Metall|1|4|1|0|/
Scanner Kristall|1|2|2|0|/ 
Scanner Treibstoff|1|2|0|1|/ 
Energiegenerator|1|0|1|1|/
Verbrennungsgenerator|2|4|0|1|Energiegenerator 4 
Baugebäude|1|2|1|0|/
Werft|2|4|0|1|Baugebäude 2
Forschungsgebäude|2|0|2|1|Baugebäude 4
Erweiterungsplattform|3|8|0|2|Baugebäude 10
Reparaturgebäude|3|8|4|0|Baugebäude 8
Ressourcenlager Metall|1|3|1|0|/
Ressourcenlager Kristall|1|1|2|0|/
Ressourcenlager Treibstoff|1|1|0|1|/
Ressourcentresor Metall|2|6|2|0|Ressourcenlager Metall 4
Ressourcentresor Kristall|2|2|4|0|Ressourcenlager Kristall 4
Ressourcentresor Treibstoff|2|2|0|2|Ressourcenlager Treibstoff 4


Stationennutzen:
Scanner Metall : Verbraucht 2^(Level) an Energie. Erzeugt 2000 * 1,5^Level Metall pro Stunde.
Scanner Kristall : Verbraucht 2^(Level) an Energie. Erzeugt 2000 * 1,5^Level Kristall pro Stunde.
Scanner Treibstoff : Verbraucht 2^(Level) an Energie. Erzeugt 1000 * 1,5^Level Treibstoff pro Stunde.
Energiegenerator : Erzeugt 2^(Level+1) an Energie. 
Verbrennungsgenerator : Erzeugt 2^(Level+1) an Energie. Verbraucht 500 * 1,5^Level Treibstoff pro Stunde.
Baugebäude : Erhöht Baugeschwindigkeit von Stationen um 10%.
Werft : Erhöht Baugeschwindigkeit von Einheiten und Anlagen um 10%.
Forschungsgebäude : Erhöht Forschungsgeschwindigkeit um 10%.
Erweiterungsplattform : Erhöht Ausbauplätze um 10.
Reparaturgebäude : Repariert Anlagen nach einem Kampf.
Ressourcenlager Metall : Lagerkapazität für Metall beträgt 10000 * 2^Level. 
Ressourcenlager Kristall : Lagerkapazität für Kristall beträgt 10000 * 2^Level.
Ressourcenlager Treibstoff: Lagerkapazität für Treibstoff beträgt 5000 * 2^Level.
Ressourcentresor Metall : Schützt 2000 * 2^Level Metallressourcen vor der Plünderung.
Ressourcentresor Kristall : Schützt 2000 * 2^Level Kristallressourcen vor der Plünderung.
Ressourcentresor Treibstoff : Schützt 1000 * 2^Level Treibstoffressourcen vor der Plünderung.

##Anlagen

Anlagen Leveln nicht sondern werden einfach additiv gebaut.
Die Zeit für den Bau von X Anlagen beträgt 2 * Gesamtkosten der Anlage * X in Minuten.

Jedes Solarpanel erzeugt 4 Energie.

Ressourcenfaktor wie gehabt 500.
Hüllenfaktor ist 1000.
Angriffsfaktor ist 10.

|Anlagen|Kosten Metall|Kosten Kristall|Kosten Treibstoff|Kosten Gesamt|Hülle|Angriff|Angriffsart|Werft- vorrausetzung|Forschungs- vorraussetzung I|Forschungs- vorraussetzung II|
|---|---|---|---|---|---|---|---|---|---|---|
Solarpanel|0|2|1|8|1|0|/|2|Hülle 2|/
Kleiner Schild|50|100|0|250|100|0|/|6|Schild 2|/
Großer Schild|200|400|0|1000|500|0|/|8|Schild 6|/
Raketenturm|2|0|0|2|2|1|Normal|2|/|/
Kleines Lasergeschütz|3|1|0|5|2|2|Laser|4|Laser 4|/
Großes Lasergeschütz|12|4|0|20|10|10|Laser|8|Laser 8|/
Kleiner Ionenbeschleuniger|2|3|0|8|4|4|Ionen|6|Ionen 4|/
Großer Ionenbeschleuniger|8|12|0|32|20|20|Ionen|8|Ionen 8|/
Massenbeschleuniger|80|20|0|120|80|80|Kinetik|10|Kinetik 4|/
Orbitale Waffenplattform|1000|0|200|1800|1000|1000|Kinetik|12|Kinetik 10|/
Geheimwaffe|0|500|1000|5000|2000|1|Kinetik|16|Pioniersausbildung 6|Netzwerk 8

##Einheiten

Einheiten Leveln nicht sondern werden einfach additiv gebaut.
Die Zeit für den Bau von X Einheiten beträgt 2 * Gesamtkosten der Einheiten * X in Minuten.

Ressourcenfaktor wie gehabt 500.
Hüllenfaktor ist 1000.
Angriffsfaktor ist 10.
Frachtraumfaktor ist 100.

|Einheiten|Kosten Metall|Kosten Kristall|Kosten Treibstoff|Kosten Gesamt|Hülle|Angriff|Angriffsart|Frachtraum|Geschwindigkeit|Werft- vorrausetzung|Forschungs- vorraussetzung I|Forschungs- vorraussetzung II|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
Expeditionsschiff|40|0|10|80|50|2|Laser|400|8|6|Triebwerk 4|Laser 4
Kleiner Transporter|5|2|0|9|2|0|/|80|4|4|Triebwerk 2|/
Großer Transporter|20|8|0|36|8|0|/|400|8|8|Hülle 8|Triebwerk 8
Spionagedrohne|2|0|2|10|1|0|/|1|128|4|Hülle 2|Spionage 2
Jäger|2|1|0|4|1|1|Laser|2|8|2|Hülle 2|Laser 2
Fregatte|20|10|0|40|10|12|Laser|5|8|4|Triebwerk 4|Laser 12
Kreuzer|20|40|0|100|10|50|Ionen|8|4|6|Triebwerk 6|Ionen 6
Bomber|20|0|10|60|20|10|Kinetik|5|4|8|Triebwerk 8|Kinetik 6
Zerstörer|200|100|0|400|200|500|Kinetik|20|4|10|Triebwerk 10|Kinetik 8
Bombenteleporter|0|250|100|900|100|50|Normal|100|1|12|Triebwerk 10|Kinetik 12
EMP-Schiff|0|400|100|1200|100|20|Ionen|120|1|10|Triebwerk 10|Ionen 12
Mobiler Schild|0|4|1|12|5|0|/|2|4|10|Triebwerk 10|Schild 10

##Navigation

Unter diesem Reiter sieht man eine Liste mit allen Einheitenverbänden die Unterwegs sind.
Es werden alle Reisen angezeigt. Die Eigenen und die, die eigene Mutterschiffe als Ziel haben.
Es muss dargestellt werden, welche Richtung gerade geflogen wir(Hin- oder Rückweg), sowie die Art der Reise.
Außerdem muss klar sein, ob der Start der eigene war oder der eines Anderen.

Bsp.: 
- Links ist der Start dargestellt, Rechts das Ziel.
- In der Mitte findet man einen Pfeil für Hin- oder Rückrichtung, sowie die verbleibende Zeit der jeweiligen Hin- oder Rückrichtung und die Art der Reise.

##Interaktion

###Neues Mutterschiff kaufen

Man erhält durch den Button im Layout bei den Schiffen direkt ohne Zeit ein neues Mutterschiff, sofern man noch nicht zu viele Mutterschiffe hat. Es werden dann die Ressourcen abgezogen. Die Kosten betragen 400 Metall und 200 Kristall. Die Kosten werden mit dem selben Faktor der Forschung(500) in der GUIAnzeige multipliziert.

###Baulisten

- Jedes Schiff speichert eine Bauliste für jedes Baugebäude(Baugebäude, Werft, Forschungsgebäude).
- Wird nun ein Bauauftrag eingegeben(Icon geklickt) wird dies an die zuständige Bauliste weitergegeben und es wird überprüft, ob dies zulässig ist.
- Alle Listen überprüfen nach vorhandenen Ressourcen.
- Die Baugebäude und die Forschungsgebäude prüfen, ob schon etwas in Bau ist, da sie nur einen Auftrag groß sind.
- Die Werft erlaubt 5 Aufträge, die nacheinander abgearbeitet werden.
- Während Bau und Forschung das Level immer um einen erhöhen, kann man bei Werftaufträgen die Anzahl der zu bauenden Einheiten angeben. Die Bauzeit wird einfach mit der Anzahl multipliziert.
- Die Forschungsgebäudeliste prüft zusätzlich noch in wie vielen anderen Mutterschiffen dieselbe Forschung geforscht wird. Die Gesamtanzahl aller Mutterschiffe die an derselben Forschung forschen dürfen ist Netzwerklevel + 1.
- Wenn noch kein anderes Mutterschiff an dieser Forschung forscht wird der Auftrag ordnungsgemäß mit der definierten Forschungszeit erstellt. 
- Wenn schon ein anderes Mutterschiff daran forscht und Netzwerk hoch genug ist, wird der Auftrag erstellt. Er kostet nun aber nichts.
- Man berechnet die verbleibende Zeit anhand des Startzeitstempels und der aktuellen Zeit. 
- Die neue verbleibende Zeit = (alte verbleibende Zeit / alte Gesamtzeit) * (Startzeit * 2^altes Level)/(1 + 0,1 * Summierte Level aller Forschungsgebäude, die diese Forschung betreiben) 
- Die neue Gesamtzeit ist die neu ausgerechnete verbleibende Zeit plus Differenz zwischen des Startzeitstempels und der aktuellen Zeit.

###Kampfsystem

####Spionagephase

Alle Verteidigende Einheiten feuern direkt ohne Schild auf die angreifenden Spionagesonden.

Sie treffen, sobald ihr Zufallstrefferwert zwischen 0 und 1 unterhalb des Ergebnisses folgender Formel liegt:
- Schwelle = (Spionagelevel des Verteidigers - Spionagelevel des Angreifers)*0,05 + 0,5

Treffen die Verteidiger wird der Schaden den angreifenden Spionagesonden angerechnet.

Nun wird getestet, ob noch Spionagesonden in dem angreifenden Einheitenverband vorhanden sind, wenn ja werden diese zurückgeschickt und es wird ein Spionagebericht erstellt(siehe Spionage).

####Spezialphase

Diese Phase wird für beide Parteien durchgeführt und bestimmt, ob die gegnerische Partei in der Kampfphase ihren Schild erhält oder nicht.

Sei X die Anzahl der eigenen EMP-Schiffe.
Würfelt der Zufallswert unter folgende Formel, wird der gegnerische Schild außer Kraft gesetzt:
- Schwelle = (1-1/(1+0,5*X))

####Kampfphase

- Angreifer beginnen.
- Es wird über jeden Einheitentyp iteriert von Stark nach schwach.
- Die komplette Menge dieses Einheitentyps feuert nun gebündelt auf eine zufällige Zielgruppe.
- Die Zielgruppe wird, wie folgt, berechnet:
  - Es wird gewürfelt zwischen 0 und (1,3 - 0,01 * Level des eigenen Pilotentrainings)
  - Wird echt größer als 1 gewürfelt, war der Schuss ein Miss.
  - Die Chancen die jeweiligen Zielgruppen zu treffen berechnen sich mit: (Gesamtzahl der Hülle der Zielgruppe[Eiheitentyp] / Gesamtzahl der Hülle aller Einheiten). Addiert ergeben diese Chancen 1 und werden einfach hintereinandergepackt, um das jeweilige Zufallsintervall für den Zufallstrefferwert zu bestimmen.
  - Nun wird der Gesamtschaden der schießenden Einheit von der Gesamthülle der Zielgruppe abgezogen.
  - Solange noch Schildpunkte vorhanden sind, werden die Zielgruppen nicht wie oben berechnet, sondern es wird von 0 bis 1 auf das Schild gefeuert.
  - Fällt durch einen Angriff das Schild auf kleiner gleich 0, feuern alle weiteren Einheitstypen für diese Runde entweder als Miss oder auf den leeren Schild und verfallen damit.
  - Die Zielgruppenberechnung der Hüllen findet, dann erst im nächsten Zug statt.
- Am Ende des Zugs werden die gegnerischen Einheiten Zahlen gepunktet. Obacht: Bsp.: Sollte Gesamthülle von 10 Schiffen 100 sein und der Schaden 55 ==> Es verbleiben 5 Schiffe, aber die Gesamthülle beträgt 45.
- Sinkt eine Gesamthülle auf kleiner gleich 0 nach Abzug des Schadens verfällt der restliche Schaden und kann damit einfach ignoriert werden.
- Da erst am Ende des Zugs die Einheiten zahlen geupdatet werden und nur der Gesamthüllenwert aktuell ist, ist es möglich mit einer Gruppe auf eine schon zerstörte Zielgruppe zu schießen, dieser Schaden verfällt dann komplett.

Der Gesamtschaden eines schießenden Einheitstyps berechnet sich wie folgt:
- Anzahl der Einheiten * Angriffspunkte * (1 + 0,1 * Level der Waffenforschung des Einheitentyps)
- Dieser Wert wird mit einem Faktor multipliziert, sofern die angreifende Waffenart eine Stärke gegen die Verteidigung hat.

Zugehörige Waffentypen sind bei den Schiffen hinterlegt.

- Laserwaffen haben als Faktor 1,5 auf Schaden gegen Hülle.
- Innenwaffen haben als Faktor 1,5 auf Schaden gegen Schild.
- Der Bomber hat als Faktor 10 auf Schaden gegen Anlagen.
- Der Bombenteleporter hat als Faktor 1000 auf Schaden gegen Orbital Plattformen.

Die Gesamthülle eines Einheitstyps berechnet sich wie folgt:
- Anzahl der Einheiten * Hüllenpunkte * (1 + 0,1 * Level der Hüllenforschung)

Der Gesamtschild eines Einheitstyps berechnet sich wie folgt:
- Anzahl der Einheiten * Schildpunkte * (1 + 0,1 * Level der Schildforschung)

Schildpunkte der Einheiten, die ein Schild erzeugen:
- Der kleine Schild besitzt 100 Schildpunkte.
- Der grosse Schild besitzt 500 Schildpunkte.
- Der mobile Schild besitzt   5 Schildpunkte.

####Endphase
- Am Ende des gesamten Kampfes werden X% der Anlagen des Verteidigers wiederhergestellt.
  - X% = (0,5 - (0,5 / (1 + 0,1 * Level des Reparaturgebäudes))) ( * 100( damit es % sind))
  - Dies geschieht für jeden Anlagentyp gleichverteilt und es wird so wiederhergestellt, dass X nicht überschritten wird.
  - Sollten also Einheiten mit Wert von 70 wiederhergestellt werden, und dieser Einheitentyp ist pro Einheit 40 Wert. Dann wird nur eine Einheit(Wert 40) wiederhergestellt, da zwei Einheiten(Wert 80) den X Wert überschreiten.

- Sollte der Angreifer gewonnen haben, erhält alle Ressourcen vom Verteidiger, sofern diese nicht im Tresor versteckt sind und er den nötigen Lagerraum nach dem Kampf noch übrig hat.
  - Bsp.: Der Verteidiger besitzt 800.000 Metall, 500.000 Kristall und 200.000 Treibstoff.
  - Der Angreifer hat an Lagerraum als Summe 400.000
  - Der Verteidiger hat einen Metalltresor für 300.000 Einheiten.
  - Der Verteidiger hat einen Kristalltresor für 300.000 Einheiten.
  - Der Verteidiger hat einen Treibstofftresor für 100.000 Einheiten.
  - Der Angreifer sieht also nur 500.000 Metall, 200.000 Kristall und 100.000 Treibstoff.
  - Nun wird ein Quotient berechnet vom Lagerraum und den sichtbaren Ressourcen.
    - Quotient = (Lagerraum / Sichtbare Ressourcen)
    - Im Beispiel Quotient = 400.000/800.000 = 0,5.
  - Der Angreifer erhält nun Quotient * Ressource als Kampfgewinn.
  - Im Beispiel also 0,5 * 500.000 = 250.000 Metall, 0,5 * 200.000 = 100.000 Kristall und 0,5 * 100.000 = 50.000 Treibstoff.


- Beide Parteien erhalten ihre Rangpunkterhöhungen abhängig von den Einheitenwerten, die sie beim Gegner zerstört haben.
  - Bsp.: Man hat beim Gegner 2 Jäger und einen kleinen Transporter zerstört.
  - Ein Jäger hat den Wert 4, da er 2 Metall(Wert 1) kostet und 1 Kristall(Wert 2)
  - Ein kleiner Transporter hat den Wert 9, da er 5 Metall(Wert 1) kostet und 2 Kristall(Wert 2)
  - Damit erhält man nun 2 * 4 + 1 * 9 Rangpunkte.

###Handel

Dieser Reiter führt zu einem Automatischen Ressourcen Converter.
Der Server würfelt einmal am Tag alle relevanten zufälligen Werte aus. Diese gelten dann für alle Spieler gleich. Es gibt für jede Ressource einen Zufallswert zwischen 0,3 und 0,9.

Man wählt die Ressource, die man verkaufen will, dann werden werden die Umrechnungsfaktoren, wie folgt berechnet:
- Die zu verkaufende Ressource wird mit ihren Zufallswert multipliziert. 
- Die anderen Ressourcenwerte behalten ihren Wert(Metall = 1; Kristall = 2; Treibstoff = 4;).
- Die Formel für die zu erhaltene Ressourcen Menge ist:
  - Erhaltene Ressourcen = Verkaufte Ressourcen * (Wert zu verkaufender Ressourcen/Wert zu kaufender Ressourcen)

Bsp.: Kristall wird verkauft. Zufallswerte für Metall, Kristall und Treibstoff sind 1/0,4;1/0,5;1/0,6.

Resultierende Werte sind: Metall bleibt bei 1; Kristall wird zu 1; Treibstoff bleibt bei 4.
Damit erhält man entweder Treibstoff im Verhältnis 4(Verkauf):1(Kauf) oder Metall im Verhältnis 1:1.

Die Berechnung sieht dann so aus für Treibstoff:
- Treibstoff gekauft = Kristall verkauft * (2*0,5[Kristallwert nach Zufall]/4[Treibstoffwert]) 
Die Berechnung sieht dann so aus für Metall:
- Metall gekauft = Kristall verkauft * (2*0,5[Kristallallwert nach Zufall]/1[Metallwert]) 
 
###Nachrichten

Eine Nachricht besitzt einen Inhalt einen Zeitstempel und einen Absender und wird beim Empfänger gespeichert.

###Spionage

-Spionage wird von einem Kampfevent ausgelöst, sofern die Verteidigende Flotte nicht alle angreifenden Spionagesonden zerstört hat.
- Wird also nun ein Spionageevent ausgelöst erhält der Spionierende Benutzer eine Nachricht mit dem Spionagebericht. Dieser ist abhängig vom Spionagelevel des Spionierenden. 

|Spionagelevel|Inhalt des Berichts|
|---|---|
2 | Es erscheinen nur die summierte Gesamtzahl der Einheiten und Anlagen und die summierte Gesamtzahl der Ressourcen.
8| Nun wird vom Typ unterschieden. Man erfährt die einzelnen Ressourcenwerte und die einzelnen Anzahlen eines jeden Typs der verteidigenden Anlagen und Einheiten.
16| Nun erfährt man zusätzlich die Level jeder Forschung des Verteidigers.

###Expeditionen

- Einheiten können auf eine Expedition geschickt werden.
- Es muss mindestens ein Expeditionsschiff im Einheitenverband vorhanden sein. 
- Es wird die Expeditionsdauer vorweg als Gesamtreisezeit in Stunden gewählt.
- Zuerst wird gewürfelt, ob überhaupt etwas passiert ist.
  - Dies ist abhängig von der Zeit die gewählt wurde.
  - Schwelle ab der beim Würfeln etwas passiert = 1 - (1 / (1 + Reisezeit in h))
- Es gibt nun vier verschiedene Events, wobei ausgewürfelt wird, welches eintritt.
- Für jedes Event gibt es verschiedene Nachrichten, diese werden gleichmäßig zufällig verteilt ausgewürfelt.

|Event|Wahrscheinlichkeitsraum|Beschreibung|
|---|---|---|
Zerstörung|0,0-0,2|Alle Einheiten der Expeditionsflotte werden zerstört
Kampf|0,2-0,4|Es werden Einheiten abhängig zur Expeditionsflotte zufällig generiert und es findet ein Kampf statt. Kampfstärke der Piraten zufällig zwischen 70% und 130% der Expeditionsflotte.
Ressourcen|0,4-0,8|Es werden zufällig 30%-200% nur vom Lagerraum der speziellen Ressourcen-/Expeditionsschiffe gedroppt. Es werden zwei Werte zwischen 0 und 1 ausgewürfelt und diese Geben die prozentuale Verteilung der drei Ressourcen an. Die Ressourcen können aber auch von den Begleitschiffen zurücktransportiert werden.
Bergen|0,8-1,0|Man bekommt gefundene Einheiten. Es wird für jede Einheit zufällig gewürfelt, welche man bekommt. Es wird der Wert der gefundenen Einheiten aufsummiert und man hört auf mit dem Würfeln, sobald 10% des Einheitswertes der Expeditionsflotte überschritten werden.

Bergen:
- Mit 10% Chance bekommt man einen Kreuzer(Wert 100).
- Mit 20% Chance bekommt man eine Fregatte(Wert 40).
- Mit 30% Chance bekommt man einen mobiler Schildgenerator(Wert 8).
- Mit 40% Chance bekommt man einen Jäger(Wert 4).

###Reisen

- Man wählt für jeden Einheitstyp die Anzahl die in diesem Einheitsverband mitfliegen soll.
- Dann wählt man die Art der Reise.
  - Angriff oder Handel.
- Bei einem Angriff startet ein Kampfevent beim Eintreffen der Flotte, danach fliegt sie zurück.
- Bei einem Handel werden alle Ressourcen am Ziel abgegeben und die Flotte fliegt zurück, sofern das Mutterschiff nicht das des Benutzers ist.

- Jede Reise weiß ihren Start und ihr Ziel, sowie die Start und die Gesamtzeit.
- Jede Strecke ist eine einzelne Reise(Rückflug ist immer Handel).
- Jede Reise wird bei Start und Ziel Benutzer abgespeichert und angezeigt.
- Der Treibstoff ist nur für den Hinweg relevant. Es muss die doppelte Treibstoffmenge geladen werden, da man auf der Hinreise auch den Rückweg bezahlen muss.
- Der Treibstoff ist direkt nach Start der Reise verloren und blockiert nicht mehr den Lagerraum.

Die Gesamtzeit eines Hin- oder Rückwegs berechnet sich wie folgt:
- V := Geschwindigkeit der langsamsten Einheit im Einheitsverband
- Zeit in Minuten = ((RangpunkteStart/RangpunkteZiel)^2)*(960/V) * Randomwert(0,8;1,2)

Die benötigte Treibstoffmenge eines Hin- oder Rückwegs berechnet sich wie folgt:
- Treibstoffmenge in Einheiten Treibstoff = (Hüllenmaß + Frachtraummaß)*(Zeit in Stunden)/(1+0,1 * Triebwerksforschungslevel)