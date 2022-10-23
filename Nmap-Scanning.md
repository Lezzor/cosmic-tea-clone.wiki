# Nmap Scanning

Host identification:
`sudo nmap -vv -sn -T4 -n <IP>/<subnet>`

`netdiscover -r 10.10.10.0/24`

Scan a remote host using:
`sudo nmap -p- -sC -sV -vv -T4 -oA <subdomain> <target>`

Then scan for UDP Ports:

`sudo nmap -sU -p- -sC -sV -vv -T4 -oA <subdomain>_udp <target>`

If the Nmap scan is interrupted mid-execution, you can resume the scan using:
`sudo nmap --resume <file>.nmap`

Note: This only works if the scan was against multiple machines

Idle Scan: Perform scan on behalf of a different IP address
`-sI <zombie_IP:zombie_Port>` 
Idle requirements:
+ Identify a host which does not have a lot of traffic and uses incremental IP ID: `nmap -O -v [ip address]`  or `nmap --script ipidseq [IP] -p [open port]` should inform us if this is the case in our scan results
+ Run the command with an open port on the zombie
+ Example: `nmap -Pn -sI [zombieIP]:[zombie port] [target IP] -v`