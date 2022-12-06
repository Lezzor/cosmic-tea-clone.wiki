List Running Services / Processes / Users  
``` bash
ps auxw  
```
List Inetd Services  
``` bash
ls -al /etc/init.d/  
```
List xinetd Services  
``` bash
ls -al /etc/xinetd.d/  
```
Contents of Xinetd services  
``` bash
cat /etc/xinetd.d/*  
```
Find services in /etc/init.d not owned by root and list their permissions  
``` bash
find /etc/init.d/ ! -uid 0 -type f 2>/dev/null |xargs ls -la  
```
List Running Services (Debian/CentOS/Redhat/Ubuntu)  
``` bash
service --status-all  
```
Print the status of a service  
``` bash
service nginx status  
```
List Known Services (SysV)  
``` bash
chkconfig --list  
```
Print the status of a service (Debian/CentOS)  
``` bash
service nginx status
```
Print status of all services (Debian/CentOS)  
``` bash
service --status-all  
```
List all Systemd services (Debian/CentOS/Redhat)  
``` bash
systemctl list-unit-files  
```
Syslog Configuration  
``` bash
cat /etc/syslog.conf  
```
Samba Configuration  
``` bash
cat /etc/samba/smb.conf  
```
MySQL Configuration  
``` bash
cat /etc/mysql/my.cnf  
```
OpenLDAP Configuration  
``` bash
cat /etc/openldap/ldap.conf  
```
NFS Exports  
``` bash
cat /etc/exports  
```
Inetd Configuration  
``` bash
cat /etc/inetd.conf  
```
Rsyslog Configuration  
``` bash
cat /etc/rsyslog.conf  
cat /etc/rsyslog.d/
```
Apache2 Configuration  
``` bash
cat /etc/apache2/apache2.conf  
```
Httpd configuration  
``` bash
cat /etc/httpd.conf  
```
Find all .conf Files  
``` bash
find / -name *.conf 2> /dev/null
```