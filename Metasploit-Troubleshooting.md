Exploit itself
1. Check LHOST is configured as a legitimate IP
2. Check LPORT is not being used by another exploit
3. Check target architecture is correct if it is priv-esc
4. Check RHOST and RPORT are configured


If pivoting is involved:
1. Check target port is open
2. Check if proxychains/pivoting is working
3. Check via pingsweep via metasploit