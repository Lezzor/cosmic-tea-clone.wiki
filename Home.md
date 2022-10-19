# Cosmic Tea Clone Methodology

## Recon

### Information Gathering
#### General Scanning
First perform an nmap scan of the network:
+ [LINK]

Kick off the responder listener: [LINK]

Boot up a Wireshark session

After identifying the remote hosts, perform DNS recon using:
+ [LINK]

Furthermore you can run Nessus against the remote hosts: [LINK]

### Exploitation

#### NetBIOS / SMB
If you see the following ports you are working with NetBios or SMB:
+ UDP 137: Name Services
+ UDP 138: Datagram Services
+ TCP 139: Session Services
+ TCP 445

Refer to the following section for NetBios / SMB enumeraton: [LINK]

#### SNMP
If you see the following ports, you are working with SNMP:
+ UDP 161
+ UDP 162

Reference: [LINK]

#### SSH
Run brute force tools: [LINK]

#### Web app

If there is any login or basic authentication pages, run brute force tools: [LINK]

#### Sniffing
Review wireshark output: [LINK]

Perform responder and multirelay attack: [LINK]

Perform MitM with ettercap: [LINK]

Perform MitM with Bettercap and ARP Spoofing (NOTE: Put HTTPS stuff here too): [LINK]




