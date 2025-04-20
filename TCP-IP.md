TCP: [Transmission Control Protocol/Internet Protocol](https://de.wikipedia.org/wiki/Transmission_Control_Protocol/Internet_Protocol)


Aufbau eines [Ethernet](https://de.wikipedia.org/wiki/Ethernet)-[Frames](https://de.wikipedia.org/wiki/Datenframe) mit maximalen IPv4- / TCP-Daten:

{| class="wikitable" style="text-align:center;"
|+ Aufbau eines [[Ethernet]]-[[Datenframe|Frames]] mit maximalen IPv4- / TCP-Daten
! OSI-<br />Schicht !! TCP/IP-Schicht !! colspan=11 |Struktur
|-
! 4 !! Transport
|colspan="7"| || [[TCP-Header]] || ''Nutzlast (1460 bytes)'' ||colspan="2"|
|-
! 3 !! Internet
|colspan="6"| || [[IP-Header]] ||colspan="2"|''Nutzlast (1480 bytes)'' ||colspan="2"|
|-
! 2 !! rowspan="2"| Netzzugang
|colspan="2"| || [[MAC-Adresse|MAC]]-Empfänger || MAC-Absender || [[IEEE 802.1Q|802.1Q]]-Tag (opt.) || [[EtherType]] ||colspan="3"|''Nutzlast (1500 bytes)'' || [[Frame Check Sequence]] ||
|-
! 1
| [[Datenpräambel|Präambel]] || [[Start of Frame]] ||colspan="8"| ''Nutzlast (1518/1522 bytes)'' || [[Interframe Gap]]
|-
!colspan="2"| [[Oktett (Informatik)|Oktette]]
| 7 || 1 || 6 || 6 || (4) || 2 || 20 || 20 || ≤1460 || 4 || 12
|}


TCP Referenzmodell: [TCP Referenzmodell](https://de.wikipedia.org/wiki/Internetprotokollfamilie#TCP/IP-Referenzmodell)
## Aufgaben und Funktionen von TCP/IP
Die zentrale Aufgabe von TCP/IP ist dafür Sorgen zu tragen, dass Datenpakete innerhalb eines dezentralen Netzwerks beim Empfänger ankommen. Dafür stellt TCP/IP die folgenden zentralen Funktionen bereit.

* Logische Adressierung / Logical Addressing (IP)
* Wegfindung / Routing (IP)
* Fehlerbehandlung und Flussteuerung / Error Control and Flow Control (TCP)
* Anwendungsunterstützung / Application Support (TCP/UDP)
* Namensauflösung / Name Resolution (DNS)

### Logische Adressierung / Logical Addressing (IP)
Deshalb bedarf es einer Möglichkeit das Netzwerk physikalisch (Topologie) und auch logisch (Adressierung) zu strukturieren. Innerhalb von TCP/IP übernimmt das Internet Protocol (IP) die logische Adressierung von Netzwerken und deren Teilnehmern. Dabei gelangen Datenpakete nur in das Netz, in dem sich das Ziel befindet. Die Verfahren der Adressierung sind zum Beispiel fest definierte Netzklassen, Subnetting und CIDR.

[IPv4-Adressen](https://www.elektronik-kompendium.de/sites/net/2011211.htm)

[IPv6-Adressen](https://www.elektronik-kompendium.de/sites/net/1902111.htm)

### Wegfindung / Routing (IP)
Für jedes einzelne Datenpaket wird in jedem Netzknoten auf dem Weg vom Sender zum Empfänger, der nächste Netzknoten ermittelt. Auf diese Weise findet ein Datenpaket den Weg zu seinem Empfänger, auch wenn der in einem unbekannten Netzwerk-Segment liegt. Der Aufbau einer Routing-Tabelle entscheidet, welche Routenwahlmethode verwendet wird. Diese Methode ist ein Algorithmus, der die Einträge in der Routing-Tabelle benutzt um die Route zu berechnen. Die häufigsten Routenwahlmethoden sind der **Distance-Vector-Algorithmus (DVA)** und der **Link-Status-Algorithmus (LSA)**.

* Distance-Vector-Algorithmus (DVA)

Der LSA bestimmt die Route anhand dem Status der Verbindungen, also deren Verfügbarkeit und Geschwindigkeit. Ein spezieller Sortieralgorithmus ermittelt dann z. B. den kürzesten Weg (Shortest Path) zum Ziel.
Beim Link-Status-Routing (LSR) werden die Änderungen in der Routing-Tabelle per Multicast zwischen den Routern ausgetauscht. In der Routing-Tabelle ist deshalb die gesamte Netzstruktur abgebildet. Der Router kennt deshalb jede erdenkliche Route.
Protokolle nach LSA werden als externe oder exterior Routing-Protokolle bezeichnet, die netzübergreifend genutzt werden.

Routing Information Protocol: 

* Link-Status-Algorithmus (LSA)

Jede Route wird anhand einiger Kriterien klassifiziert. Aus allen Routen wird dann die mit den optimalen Voraussetzungen gewählt. Besonders bei weit entfernten Zielen mit vielen Routen, lässt sich so die optimale Route ermitteln.
Beim Distance-Vector-Routing (DVR) werden die Routing-Tabellen mit dem direkten Nachbar-Router ausgetauscht. Die Routing-Tabelle wird in periodischen Abständen ausgetauscht. Das führt zu zusätzlichem Datenverkehr zwischen den Routern.
DVR-Protokolle werden als interne oder interior Routing Protokolle bezeichnet, die in lokalen Netzen genutzt werden.

### Fehlerbehandlung und Flussteuerung / Error and Flow Control (TCP)
Als verbindungsorientiertes Protokoll ist TCP für den Verbindungsaufbau und Verbindungsabbau zwischen zwei Stationen einer Ende-zu-Ende-Kommunikation zuständig. Obwohl es sich eher um eine virtuelle Verbindung handelt, stehen Sender und Empfänger während der Verbindungständig in Kontakt zueinander. Der Empfänger bestätigt dem Sender jedes empfangene Datenpaket. Trifft keine Bestätigung beim Absender ein, wird das Paket noch mal verschickt.

* Verbindungsaufbau (Connection Establishment)
Der Verbindungsaufbau läuft nach dem Three-Way-Handshake ab. Zuerst schickt der Client an den Server einen Verbindungswunsch (SYN). Der Server bestätigt den Erhalt der Nachricht (ACK) und äußert ebenfalls seinen Verbindungswunsch (SYN). Der Client bestätigt den Erhalt der Nachricht (ACK). Danach erfolgt der Datenaustausch zwischen Client und Server.

* Datenaustausch (Data Transfer)
Der Sender beginnt mit dem Senden des ersten Datenpakets (Send Paket 1). Der Empfänger nimmt das Paket entgegen (Receive Paket 1) und bestätigt den Empfang (Send ACK Paket 1). Der Sender nimmt die Bestätigung entgegen (Receive ACK Paket 1) und sendet das zweite Datenpaket (Send Paket 2). Der Empfänger nimmt das zweite Paket entgegen (Receive Paket 2) und bestätigt den Empfang (Send ACK Paket 2). Der Sender nimmt die zweite Bestätigung entgegen (Receive ACK Paket 2). Und so läuft der Datenaustausch weiter, bis alle Pakete übertragen wurden - in der Praxis werden emherer Pakete auf einmal verschickt.

* Fehlerbehandlung (Error Detection)
Um festzustellen, ob Datenpakete ankommen, wird ein Timer gesetzt. Läuft der Timer ab, dann muss der Sender das Datenpaket noch mal schicken.
Im Prinzip läuft die Kommunikation wie gewohnt. Der Sender beginnt mit dem Senden des ersten Datenpakets (Send Paket 1). Gleichzeitig setzt er einen Timer. Bekommt er die Bestätigung (Send ACK Paket 1) des Empfängers, dann sendet er das zweite Paket. Läuft der Timer jedoch ab, dann geht der Sender von einem Paketverlust aus und sendet das Datenpaket noch mal (Send Paket 1).

* Verbindungsabbau (Connection Termination)
Der Verbindungsabbau kann sowohl vom Client als auch vom Server vorgenommen werden. Zuerst schickt einer der beiden der Gegenstelle einen Verbindungsabbauwunsch (FIN). Die Gegenstelle bestätigt den Erhalt der Nachricht (ACK) und schickt gleich darauf ebenfalls einen Verbindungsabbauwunsch (FIN). Danach bekommt die Gegenstelle noch mitgeteilt, dass die Verbindung abgebaut ist (ACK).


Bezeichnung | Flag | Beschreibung
-- | -- | --
Urgent-Pointer |URG| Ist das URG-Flag gesetzt wird das Urgent-Pointer-Feld ausgewertet. Ein solches Datenpaket ist keiner Anwendung zugeordnet. Es hat eine besondere Priorität.
Acknowlodgement | ACK| Da sich die Acknowledgement-Nummer nicht bei jedem Datenpaket ändert, kennzeichnet ein gesetztes ACK-Flag die Gültigkeit der Acknowledgement-Nummer.
Push|PSH|TCP puffert einzelne Datenpakete bis eine größere zusammenhängende Datenmenge vorhanden ist. Ist das PSH-Flag gesetzt, wird dieses Paket sofort an den TCP-Port weitergeleitet.
Reset|RST|Ist ein Abbruch der TCP-Verbindung notwendig, wird das RST-Flag gesetzt. Es kommt auch zum Einsatz, wenn eine TCP-Verbindung abgewiesen wird.
Synronication| SYN|Das SYN-Flag wird gesetzt, wenn zwischen Sender und Empfänger eine Verbindung aufgebaut werden soll.
Final-Flag|FIN|Sind zwischen zwei Stationen alle Daten übertragen, senden beide Stationen ein TCP-Paket mit gesetztem FIN-Flag. Danach gilt die TCP-Verbindung als beendet.




### Anwendungsunterstützung / Application Support (TCP/UDP)

### Namensauflösung / Name Resolution (DNS)

