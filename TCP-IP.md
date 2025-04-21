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

Ähnlich wie Rechner mit IP-Adressen in Netzwerken adressiert werden, bedarf es einer Unterscheidung der Kommunikationsverbindungen zwischen spezifischen Anwendungen, die gemeinsam auf einem Rechner laufen. TCP- und UDP-Ports (Nummern) bilden eine Software-Abstraktion, um spezifische Anwendungen und deren Kommunikationsverbindungen voneinander unterscheiden zu können.

### Namensauflösung / Name Resolution ([DNS](https://www.elektronik-kompendium.de/sites/net/0901141.htm))

Deshalb werden statt IP-Adressen eher Namen zur Adressierung auf der Anwendungsebene verwendet. Das Domain Name System, kurz DNS, ist ein System zur Auflösung von Computernamen in IP-Adressen und umgekehrt. Man bezeichnet das als Namensauflösung. 

## Beim Besuchen einer Website wird folgendes Prozedere durchlaufen:
[Freecode DNS](https://www.freecodecamp.org/news/what-happens-when-you-visit-a-website/)

| Scheme | Authority | path to resource | parameters | anchor |
| ---    | ---       |---               |      ---   |  ---   |
|https://|www.exampleurl.com:443/ |path/to/file.html?|key=value1&key=value2|#somepartofthedocument|

* **Scheme**: The first part of an URL indicates the protocol that should be used to retrieve the resource. Websites use the HTTP and the HTTPS protocol, but we’ll see more details about this later. The `:` after the scheme is what separates it from the next part of the URL.

* **Authority: This part is composed by the domain name and the port number separated by a colon. The port is only mandatory when the standard ports of the HTTP protocol (_80 for HTTP and 443 for HTTPS_) are not being used by the web server. The `//` before the domain name indicates the beginning of the authority.

* **Path to resource: This is the abstract or physical path to the resource in the web server.

* **Parameters: A set of key/value pairs that add extra options to apply to the returning the requested resource. They are separated by a `&` and each web server has its own way to handle parameters. This section starts with `?`

* **Anchor: This section, if present, starts by a `#` and is handled by the browser to display a specific part of the returned document. For example, it can point to a specific section in a HTML document.


The [Domain Name System](https://en.wikipedia.org/wiki/Domain_Name_System) (DNS) is what puts together domain names and IP addresses.

Lookupn

browser cache --> OS cache --> DNS resolver --> Root DNS Server

DNS resolver:  internet provider’s DNS

The Root DNS server is a system that actually drives the entire internet. It is composed of thirteen servers distributed across the planet. It returns the query from the resolver with the relevant Top Level Domain server for the requested domain name.
 DNS resolver will cache the IP of that **Top Level Domain server** so it doesn’t have to ask the Root DNS server again for it.

The [Top Level Domain](https://en.wikipedia.org/wiki/Top-level_domain) (TLD) server stores the IP addresses of the authoritative name servers for the domain that the user is looking for. The TLD returns the authoritative name servers for the requested domain. **Authoritative Nameserver**: This server contains the DNS records that maps domain names to IP addresses. There is more than one name server attached to any domain. If the IP address is available, the authoritative nameserver responds to the DNS resolver query with the domain name’s IP address. If not available it will respond with an error. Then, the DNS resolver stores the IP and sends it back to the client’s browser.


### HTTP Request/Response

There are two types of HTTP messages:

* Requests, sent by the client to the server to trigger an action.

* Responses, sent from the server to the client as an answer to the previous request.

Messages are plain text documents, structured in a precise way determined by the communication protocol, in this case, HTTP.

The three parts included in a **HTTP request** are:

1. Request line: Includes the request method, which is a verb defining the action to perform. In the case we are covering in this blogpost, the browser will make a GET request to fetch a page from the server. The request line will also include the resource location, in this case an URL, and the protocol version being used.

2. Request header: A set of key value pairs. Two of them are mandatory. Host indicates the domain name to target, and Connection which is always set to close unless it must be kept open. The request header always ends with a blank line.

3. Request body: Is an optional field that allows sending data over the server.

The server will reply to the request with an HTTP response. Responses include information about the request status and may include the requested resource or data.

**HTTP responses** are structured in the following parts:

1. Status line: Includes the used protocol version, a status code and a status text, with a human readable description of the status code.

2. Headers: A set of key-value pairs that can either be general headers, applying to the whole message; response headers, giving additional information about the server status; or representation headers, describing the format and encoding for the message data if present.

3. Body: Contains the requested data or resource. If no data or resource is expected by the client, the response usually won’t include a body.


## [OSI model](https://en.wikipedia.org/wiki/OSI_model)

Layer | Protocol data unit (PDU) | Function[26]
---- | ---- | ----
7, Application | Data | High-level protocols such as for resource sharing or remote file access, e.g. HTTP.
6, Presentation| Data | Translation of data between a networking service and an application; including character encoding, data compression and encryption/decryption
5 ,Session | Data| Managing communication sessions, i.e., continuous exchange of information in the form of multiple back-and-forth transmissions between two nodes
4 ,Transport | Segment | Reliable transmission of data segments between points on a network, including segmentation, acknowledgement and multiplexing
3 ,Network | Packet, Datagram[27] | Structuring and managing a multi-node network, including addressing, routing and traffic control
2 ,Data link | Frame | Transmission of data frames between two nodes connected by a physical layer
1 ,Physical | Bit, Symbol | Transmission and reception of raw bit streams over a physical medium


Layer	[Protocol data unit](https://en.wikipedia.org/wiki/Protocol_data_unit) (PDU)	Function[[26]](https://en.wikipedia.org/wiki/OSI_model#cite_note-26)
Host
layers	7	[Application](https://en.wikipedia.org/wiki/Application_layer)	[Data](https://en.wikipedia.org/wiki/Data_(computing))	High-level protocols such as for resource sharing or remote file access, e.g. [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).
6	[Presentation](https://en.wikipedia.org/wiki/Presentation_layer)	Translation of data between a networking service and an application; including [character encoding](https://en.wikipedia.org/wiki/Character_encoding), [data compression](https://en.wikipedia.org/wiki/Data_compression) and [encryption/decryption](https://en.wikipedia.org/wiki/Encryption)
5	[Session](https://en.wikipedia.org/wiki/Session_layer)	Managing communication [sessions](https://en.wikipedia.org/wiki/Session_(computer_science)), i.e., continuous exchange of information in the form of multiple back-and-forth transmissions between two nodes
4	[Transport](https://en.wikipedia.org/wiki/Transport_layer)	[Segment](https://en.wikipedia.org/wiki/Packet_segmentation)	Reliable transmission of data segments between points on a network, including [segmentation](https://en.wikipedia.org/wiki/Packet_segmentation), [acknowledgement](https://en.wikipedia.org/wiki/Acknowledgement_(data_networks)) and [multiplexing](https://en.wikipedia.org/wiki/Multiplexing)
Media
layers	3	[Network](https://en.wikipedia.org/wiki/Network_layer)	[Packet](https://en.wikipedia.org/wiki/Network_packet), [Datagram](https://en.wikipedia.org/wiki/Datagram)[[27]](https://en.wikipedia.org/wiki/OSI_model#cite_note-27)	Structuring and managing a multi-node network, including [addressing](https://en.wikipedia.org/wiki/Address_space), [routing](https://en.wikipedia.org/wiki/Routing) and [traffic control](https://en.wikipedia.org/wiki/Network_traffic_control)
2	[Data link](https://en.wikipedia.org/wiki/Data_link_layer)	[Frame](https://en.wikipedia.org/wiki/Frame_(networking))	Transmission of data frames between two nodes connected by a physical layer
1	[Physical](https://en.wikipedia.org/wiki/Physical_layer)	[Bit](https://en.wikipedia.org/wiki/Bit), [Symbol](https://en.wikipedia.org/wiki/Symbol_rate#Symbols)	Transmission and reception of raw bit streams over a physical medium

# [Secure Shell: SSH](https://de.wikipedia.org/wiki/Secure_Shell)

Secure Shell oder SSH bezeichnet ein [kryptographisches](https://de.wikipedia.org/wiki/Kryptographie) [Netzwerkprotokoll](https://de.wikipedia.org/wiki/Netzwerkprotokoll) für den sicheren Betrieb von [Netzwerkdiensten](https://de.wikipedia.org/wiki/Netzwerkdienst) über ungesicherte Netzwerke.[[1]](https://de.wikipedia.org/wiki/Secure_Shell#cite_note-rfc4251-1) Häufig wird es verwendet, um lokal eine entfernte [Kommandozeile](https://de.wikipedia.org/wiki/Kommandozeile) verfügbar zu machen, d. h., auf einer lokalen Konsole werden die Ausgaben der entfernten Konsole ausgegeben, und die lokalen Tastatureingaben werden an den entfernten Rechner gesendet. - Fernwartung

SSH verwendet die [Client–Server](https://de.wikipedia.org/wiki/Client-Server-Modell)-Architektur. Eine SSH-Client-Anwendung verbindet sich also mit einem SSH-Server.[[3]](https://de.wikipedia.org/wiki/Secure_Shell#cite_note-rfc4252-3) Die Protokollspezifikation wird in zwei Versionen unterschieden, bezeichnet als SSH-1 und SSH-2.

Noch vor einer Authentifizierung des Clients wird für die Dauer der Sitzung ein geheimer Schlüssel zwischen Server und Client ausgehandelt, mit dem die gesamte nachfolgende Kommunikation verschlüsselt wird. Dabei identifiziert sich zunächst der Server dem Client gegenüber mit einem [RSA](https://de.wikipedia.org/wiki/RSA-Kryptosystem)-, [DSA](https://de.wikipedia.org/wiki/Digital_Signature_Algorithm)- oder [ECDSA](https://de.wikipedia.org/wiki/Elliptic_Curve_DSA)-Zertifikat, wodurch Manipulationen im Netzwerk erkannt werden können (kein anderer kann sich als ein bekannter Server ausgeben). Für die eigentliche Verschlüsselung der Verbindung werden bei SSH-2 [AES](https://de.wikipedia.org/wiki/Advanced_Encryption_Standard), [3DES](https://de.wikipedia.org/wiki/3DES), [Blowfish](https://de.wikipedia.org/wiki/Blowfish), [Twofish](https://de.wikipedia.org/wiki/Twofish) und andere [symmetrische Verschlüsselungsverfahren](https://de.wikipedia.org/wiki/Symmetrisches_Kryptosystem) verwendet. Sofern von beiden Seiten unterstützt, wird unter bestimmten Voraussetzungen (z. B. übertragene Datenmenge, verstrichene Zeit) wieder ein neuer Schlüssel ausgehandelt, um einen Angriff auf die Sicherung der Transportschicht zu erschweren.
