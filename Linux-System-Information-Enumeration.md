Hostname:
``` bash
hostname
hostname -f
```
Kernel Version / Architecture:
``` bash
uname -a
cat /proc/version
```
OS:
``` bash
cat /etc/issue
cat /etc/*-release
```
List open files:
``` bash
lsof
```
Running Processes:
``` bash
ps auxw
ps -ef
```
Mounted File Systems:
``` bash
df -h
mount
```
Loaded Kernel Modules:
``` bash
lsmod
```
Loaded PCI Devices:
``` bash
lspci
```
Loaded USB Devices:
``` bash
lsusb
```
CPU Information:
``` bash
cat /proc/cpuinfo
```
Memory:
``` bash
cat /proc/meminfo
```
Hardware information:
``` bash
lshw
```
Kernel Messagse (With Timestamp):
``` bash
dmesg -T
```
Get MySQL Version  
``` bash
mysql –version  
```
Get sudo Version  
``` bash
sudo -V | grep “Sudo version”  
```
Get Apache2 Version  
``` bash
apache2 -v  
```
Get CouchDB Version  
``` bash
couchdb -V  
```
Get Postgres Version  
``` bash
psql -V  
```
List All Packages Installed and Versions (Debian/CentOS/Ubuntu)  
``` bash
dpkg -l  
```
List All Packages Installed and Versions (RedHat)  
``` bash
rpm –query -all  
```
List Installed Packages (Solaris)  
``` bash
pkginfo
```