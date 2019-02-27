# Authentication

Subjects access Objects

Subjects --> access using Logical Access Controls or Technical Access Controls --> Objects

## AAA

- Authentication: to know who is the subject for specific scenario.

SSL/TLS with digital Certificate is an example 

- Authorization: to know if the subject is able to get the resource

- Accounting (Accountability): perform the actions using the corresponding account. It could be used to know when the actions were performed and also what actions were performed.

### Multi-Factor Authentication (Have, Are, Know - HAK)

- Have: Using something you have for authentication (ATM number)

- Are: Biometrics for authentication (Iris or fingerprint or sound of the voice)

- Know: Using something you know for authentication (PIN or password)

#### Biometrics

To get optimized option in biometrics, we have to get the Crossover Error Rate (CER or EER) that is the crossover between two rates, Type1 - False Reject Rate (FRR) and Type2 - False Accept Rate (FAR)

Most accurate order

- Iris recognition

- Retina scan

- Fingerprint recognition

- Palm recognition

- Face recognition

- Voice recognition

- Signature recognition

# Centrilized Access Management

Possible ways to centrilize access management: RADIUS, LDAP, TACACS, Diameter

SSO: Kerberos, SESAME, NetSP/KryptoKnight

## Radius

It uses UDP and is open protocol.

Clients from each connection option (RAS, VPN server, Ethernet switch, Wireless Access Point) can connect to AAA server where Radius is deployed.

## LDAP

It uses LDAP clients to connect to different resources. Active Directory or OpenLDAP are two examples.

## TACACS

Private protocol from Cisco.

It uses TCP.

## Diameter

It's a group of extensions for RADIUS. It supports encryption and comunication as RADIUS, also VoIP, mobile IP.

# Single Sign On (SSO)

Some protocols that includes SSO are Kerberos, SESAME, NetSP/KryptoKnight.

Kerberos  include Domain controller (DC) where keys are stored by the key distribution center (KDC). Ticket Granting Ticket is the stored ticket to know this person is already Signed On for specific server.

SESAME is similar to Kerberos, but it can use Simetric cryptography or assymetric.

# Attacks

- Brute Force: testing different passwords and could be applied by automated applications

- Dictionary: testing stored possible passwords 

- Rainbow table: Hasing stored passwords and improve velocity to test

- Pishing: Obtain personal information by different ways

- Sniffing: checking internet traffic to get important inforrmation

- Social Engineering: Getting different information from you and your contacts

- Electronic Monitoring: 

- Emanation: chekcing internet traffic by cables or by divices as switches.

## Solutions

- One Time Password (OTP) sync/async, Multi Factor Auth, Mem/Smart card.

- User training, Intrusion Prevention System (IPS), Honey Pots (fake servers), Pass Phrases, PW policies (complexity, age, history, attempts), TEMPEST.

 # Models & Techniques

- Technical, Physical, Administrative

- MAC (Mandatory Access Control) for example "just say no". Or setup Rules administrators for users and files, if the user has the level to get the file, he can get that.

- DAC (Discretiony Access Control): Like Active Directory does with assignment for specific groups the access to different folders and the members within this group, can do specific actions on these folders.

- RBAC (Role Based Access Control): Central-Administration help to delegate authorizations depending on the Roles.

- RBAC (Rule based access control): depending on the levels for subjects and objects, it will define the access privileges.

- Bell-La Padula. NRU (No read up)-NWD (no write down) (Confidentiality): Define levels for subjects and objects, and then define wich subjects have which level access for specific object

- Biba. NRD (No read down)-NWU ( no write up) (Integrity):

# CIA

- Confidentiality

- Integrity

- Availability. 







