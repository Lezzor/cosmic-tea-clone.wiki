## Autoroute
Once you boot up a meterpreter session on a remote host, you can route your Metasploit traffic through that remote host using the autoroute module:
``` bash
run autoroute -s [network_id]/[subnet_mask]
# Modern method of doing this is using the below in meterpreter
run /windows/manage/autoroute
```
If you want to run tools outside of Metasploit through tunnel boot up a SOCKS proxy using Metasploit
```
use auxiliary/server/socks_proxy
set srvport 9050
set VERSION 4a
run
```
Whenever running a command in bash, prepend it with `proxychains -q` and it will go through the SOCKS proxy. You can test this using a known remote host like so:
`proxychains -q nmap -p80  -T4 -Pn -sT [TARGET_IP]`

**AVOID USING SUDO WITH NMAP IN PROXYCHAINS**