Known Hostnames/IPs:
``` bash
cat /etc/hosts
```
IP interfaces info:
``` bash
ifconfig
ip addr show
```
Routing Information:
``` bash
route -n
ip ro show
```
TCP and UDP Network Connections:
``` bash
netstat -auntp
watch ss -twurp
```
Print IPSEC VPN Keys (Root required):
``` bash
ip xfrm state list
```
Iptables rules (root required):
``` bash
iptables -L -n
```
ARP Table:
``` bash
arp -a
```
DNS Server Information:
``` bash
cat /etc/resolv.conf
```