# Cosmic Tea Clone Methodology
## Recon
First perform an nmap scan of the network and its associated hosts
Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Nmap-Scanning)

Kick off the responder: [LINK]

Boot up a Wireshark session

After identifying the remote hosts, perform DNS recon: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/DNS-Recon#dns-recon)

Run Nessus against the remote hosts: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Nessus)

## Exploitation

### Windows
If the remote host is running windows, check if it is vulnerable to eternal-blue

Reference: [LINK]

### SMTP
SMTP Ports:
+ TCP 25

Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/SMTP)

### Finger
Finger port:
+ TCP 79

Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Finger)

### Java RMI
Port: 1099

Java RMI has known vulnerabilities: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Exploiting-Java-RMI)

### Portmapper
Portmapper ports:
+ TCP/UDP 111
+ TCP/UDP 32771

Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Portmapper)


### NetBIOS / SMB
If you see the following ports you are working with NetBios or SMB:
+ UDP 137: Name Services
+ UDP 138: Datagram Services
+ TCP 139: Session Services
+ TCP 445

Perform NetBios / SMB enumeration and attacks: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/SMB)

### SNMP
If you see the following ports, you are working with SNMP:
+ UDP 161
+ UDP 162

Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/SNMP)

### SSH
Run brute force tools: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/SSH-Bruteforce)

### VNC
Run brute force tools: [LINK]
Use Known VNC Exploits: [LINK]

### SQL
#### MySQL
Brute Force: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/MySQL-Brute-Force)



### Web app

If there is any login or basic authentication pages, run brute force tools: [LINK]

If there are CGI scripts you can test for shellshock: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Shellshock)

#### Apache Tomcat
There are brute force tools for Apache Tomcat: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Apache-Tomcat:-Brute-Force)

You can deploy a backdoor using Apache Tomcat using WAR file: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Apache-Tomcat:-Malicious-.war-Deployment)

#### dRuby RMI
Version 1.8 of dRuby RMI is vulnerable to an RCE: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/dRuby-RMI-RCE)

### NFS
If you see the following ports, you are working with SNMP:
+ TCP 2049
+ UDP 2049

Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/NFS)

### Sniffing
Review wireshark output: [LINK]

Perform responder and multirelay attack: [LINK]

Perform MitM with ettercap: [LINK]

Perform MitM with Bettercap and ARP Spoofing (NOTE: Put HTTPS stuff here too): [LINK]

### SSL
Heartbleed Attacks: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Heartbleed)

## Post-Exploitation

### Initial Compromise

When you compromise a new host, first set up some form of persistence so you don't have to rely on your initial exploit to get back into the host.
Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Post-Exploitation-Persistence)

Gather info about the current environment host.     
+ Linux Reference: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Enumeration)

Remember to fetch all the credentials: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Credential-Harvesting)  
Remember you can use the gathered hashes for pass-the-hash attacks: [LINK]

### Privilege Escalaton
#### Windows
Enumerate the system: [LINK]

If a connected host has SMB enabled: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Enumerating-SMB-From-Network-Workstation)

Use publicly available exploits: [LINK]  
Use DLL Hijacking: [LINK]  
Use Unquoted Service Paths: [LINK]

#### Linux
Enumerate the following:
+ [System Information](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-System-Information-Enumeration)
    + Identify Version based vulnerabilities
    + Find connected drives to expand attack surface
+ [Network Information](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Network-Information-Enumeration)
    + Identify additional targets
    + Identify services to sniff
    + Identify DNS servers to attack
+ [User and Permissions](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Users-and-Permissions-Enumeration)
    + Identify other target users and groups to attack
    + Read sensitive configuration files from other users
    + Edit scripts from other users to privilege escalate
+ [Cleartext Credentials enumeration](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Cleartext-Passwords-Enumeration)
    + Cleartext credentials could give accounts for local systems and remote systems
+ [Jobs and Tasks](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Jobs-and-Tasks-Enumeration)
    + Custom jobs which run as root or use higher privileges could be editable by the attacker
    + We might be able to edit jobs to perform unanticipated actions
+ [Linux Services and Configuration Files Enumeration](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Services-and-Configuration-Files-Enumeration)
    + Read configuration files for credentials/hashes
    + Modify service configuration for privilege escalation
    + Services may be outdated and vulnerable

If you identify a SUID binary or a common binary which you have sudo privileges on, check out the following site for breakout methods using those binaries: https://gtfobins.github.io

Escape Restricted shells: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Escape-Restricted-Shells)

For priv-esc binary targets, check if you can inject your own shared object libraries: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Shared-Object-Library-Loading-Attack)

Use publicly available exploits for services: [LINK]

Leverage publicly available kernel exploits: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Kernel-Exploits)
### After Obtaining Root
#### Lateral Movement
Host has SSH refer to: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Lateral-Movement-via-SSH)

Host has Samba: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Lateral-Movement-via-Samba)

Host has Firefox refer to: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Linux-Lateral-Movement-via-Firefox)

#### Set Up Pivoting
Set up pivoting: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Pivoting)
Post Exploitation Enumeration: [[LINX]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Post-Exploitation-Enumeration)

## Mid-exam I am crying

What can go wrong with metasploit: [[LINK]](https://github.com/Lezzor/cosmic-tea-clone/wiki/Metasploit-Troubleshooting)
