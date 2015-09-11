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
  - Schwelle ab der beim Würfeln etwas passiert = 1 - (1 / (1 + (Reisezeit in h* 0,2 )))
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