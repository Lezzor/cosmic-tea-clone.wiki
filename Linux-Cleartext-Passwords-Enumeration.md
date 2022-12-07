Readability of apache/nginx access log:
``` bash
cat /var/log/apache/access.log
cat /var/log/apache2/access.log
cat /var/log/access.log
```
Search "user" and "pass" string in Apache Access Log:
``` bash
cat /var/log/apache/access.log |grep -E "^user|^pass"
```
Dump wireless pre-shared keys from NetworkManager Configuration:
``` bash
cat /etc/NetworkManager/system-connections/* | grep -E "^id|^psk"
```
Search for "password" string in conf files:
``` bash
grep -r "password" /etc/*.conf 2> /dev/null
```
PGP Keys:
``` bash
cat /home/*/.gnupg/secrings.gpgs
```
SSH Keys:
``` bash
cat /home/*/.ssh/id*
```
Show any LDAP, Local or NIS Accounts:
``` bash
getent passwd
```
Dump Samba user Database Information:
``` bash
pdbedit -L -w
pdbedit -L -v
```
Kerberos Tickets:
``` bash
cat /tmp/krb*
```
Search for files of .txt extension with "password" in their name:
``` bash
find / -name password*.txt 2> /dev/null
```