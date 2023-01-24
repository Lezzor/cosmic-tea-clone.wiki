
Perform general scans on the remote service:

`sudo nmap -sV -sC -p 161,162 -T4 [IP]`

You can also run snmpwalk, but the nmap scan is better anyway: `snmpwalk -c public -v1 192.168.102.149`

Usually, just enumerate users, services, and programs.
Then try to use the users for a brute force attack