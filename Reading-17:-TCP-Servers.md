#### Event Queues
* All objects in NodeJS that emit events are instances of the EventEmitter constructor

#### OSI Model
* Open Systems Interconnection Reference Model
* A seven layer model
* Created in the 1980s and still widely used today as a point of reference when working in networked systems.


| #  |  Layer |  Protocol Data Unit | Function  |  Examples |
|---|---|---|---|---|
| 7  | 	Application | Height Level APIs   | Height Level APIs   | HTTP, IMAP, POP, SSH  |
|  6 | Presentation	 |  Data |   Data translating, including encryption, character encoding, and compression |  Strings encoded with null terminated strings vs Strings defined by an Integer Length |
| 5  | Session | Data   |  Manages a session though passing data back and fourth |  NetBios and Remote Procedure Protocol (RPC) |
|  4 |  Transport |Segment/Datagram  | Reliable transmission of data between points on a network   |  TCP and UDP |
|  3 |Network |  Packet |  Managing the network through addressing, routing, and traffic control | IP and ICMP  |
|  2 | Network |  Frame  | Reliable transmission of frames between to physical layer nodes  | Ethernet and IEEE 802.11 wireless LAN  |
|  1 |Physical	 |  bit   | transmission and reception of raw data streams over a physical medium  | USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem  |



#### Internet Protocol Suite
* Conceptual model for the protocols used by the internet, often referred to as TCP/IP
* Described using 4 layers: Link, Internet, Transport, and Application.

|  Layer |Function   | Examples  |  
|---|---|---|
|  Application |  Provides high level data exchange for use in user application development |  HTTP, SMTP, FTP, DHCP |  
|  Transport	 | Provides process to process data exchange  | TCP, UDP, µTP  |   
| Internet  | Maintains computer addressing and identification and manages packet routing  |IPv4, IPv6, ICMP   |  
|  Link layer |Used to move packets between two different hosts   | MAC, ARP, DSL, Ethernet  |  

#### TCP
* Transmission Control Protocol
* Used by application layer protocols in the ICP. 
* Creates two way communication between two hosts
* TCP data transfers manage network congestion and use flow control
