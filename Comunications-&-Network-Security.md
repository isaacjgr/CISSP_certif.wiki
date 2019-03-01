# Networking fundamentals

We have three protocols OSI that is just as the template (government USA worked at the begining), TCP/IP and Hybrid that is how it works nowadays.

## OSI

To memorize this think in this: All People Seem To Need Data Processing

### Application

It's the Scribe, for network.

1. Ports

1.1. TCP 

FTP 21

HTTP 80

HTTPS 443

IMAP 143

SMTP 25

POP3 110

SSH 22

Telnet 23

1.2. UDP

SNMP 161

DNS Reg 53

TFTP 69

### Presentation

It's the translator, for translation and encryption

### Session

It's the lawyer, for session startup or termination 

### Transport: It uses Segments. 

#### Protocols TCP (Transmission Control Protocol)

It's connection oriented

TCP Synchronized. Three way handshake. Clean delivery requesting if the segments were received.

HTTP uses TCP, 

#### UDP (User Datagram Protocol)

It is called Connection-less

UDP just send segments, it doesn't matter if the info were dropped fine.

DNS uses UDP, also VoIP

### Network: It uses Packets. 

Includes IP address v4 and v6.

Classes CIDR

- A: 1-127

- B: 128-191

- C: 192-223

- D: 224-239

- E: 240-255

ARP (Address Resolution Protocol) is the broadcast to know how to address by mapping.

ICMP (Internet Control Message Protocol) Protocol #1 

IGMP (internet Group Management Protocol). Protocol #2

UNICAST if when the information goes in one way, from specific device to another specific device.

### Data Link: It uses Frames. 

Switch or Bridge. MAC 48 bits.  

Switch manages the addresses and redirect the information correctly, with full duplex.

802.3 standart for internet

wireless 802.11 standart

### Physical: It uses Bits. 

And includes the cables (Fast Ethernet - 100 Million-bps, UTP, Fiber, Hubs). 

Multiplexing implement fault tolerance.

Backbones for redundancy.

## The TCP/IP has the following layers:

- Application

- Transport

- Internet

- Network Access

## And the Hybrid has the following layers

- Application

- Transport

- Network

- Data Link

- Physical

# Types of networks

- LAN: Local Area Network, also Wireless LAN is within this

- WAN: Wide Area Network, it is the connections between us and the service provider.

- Intra-Net: Private networks to provide information sharing just between known networks. For example two different sites from the same company.

- Inter_Net: Public networks connected.


# Firewall

It's used as packet filtering to allow or denied traffic, also as proxy.

Using Loggin could help to check who is performing actions, when...

Uses:

1. Packet filtering: filter by packets information, ports...

2. Stateful Filtering: Filtering by saving states and ports and allowing or dening.

3. Proxy, Application Layer Gateways, 3rd gen. firewalls: Filtering by protocols as HTTP, FTP, or by applications.

# VPN Virtual Private Networks

Also called Tunnel. It privides encryption, confidentiality, integrity by using Hasing algorithm, authentication by using ID.

## VPN types

- Tunnel

- Site to Site Tunnel: firewalls are acting as encryptors

- Remote Access VPN: using router or VPN dedicated server

- IPsec (SSL - TLS)

# Attacks

- Reconnaissance, Access, Disruption

- Sniffing / Eavesdropping

- Network scanning: Intrusion Prevention System (it can act against the attack), Intrusion Detection System (just to alert)

- Sunflood

- Teardrop

- DNS Poisoning, Spoofing

- DNS Zone Transfer

- Hyperlink spoofing

- IP spoofing