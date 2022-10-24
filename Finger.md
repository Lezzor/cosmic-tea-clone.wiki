Port 79

Nmap scan: `nmap --script finger <IP> -p79`

User enumeration:
``` bash
for name in $(cat /usr/share/wordlists/metasploit/unix_users.txt);
	do finger $name@<ip>;
done > vald_users.txt
```