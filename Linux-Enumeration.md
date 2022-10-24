# Automated Tools
LinEnum: https://github.com/rebootuser/LinEnum
Usage: `./LinEnum.sh -r report -e /tmp/ -t \e[00m\n`

We can use LinPrivChecker for searching for Priv Esc methods: https://github.com/sleventyeleven/linuxprivchecker

Usage Python2 : 
```bash
wget https://raw.githubusercontent.com/sleventyeleven/linuxprivchecker/master/linuxprivchecker.py
python linuxprivchecker.py -w -o linuxprivchecker.log
```
Usage Python3: 
``` bash
pip install linuxprivchecker
linuxprivchecker -w -o linuxprivchecker.log
```

Unix-privesc-check: https://pentestmonkey.net/tools/unix-privesc-check/unix-privesc-check-1.4.tar.gz

Usage Including unzip:
``` bash
tar -xf unix-privesc-check-1.4.tar.gz
./unix-privesc-check
```

# Manual Enumeration
## Network Enumeration
Identify hosts on internal network:
+ `ifconfig -a`: Network interfaces 
+ `route -n`: Network Routes 
+ `traceroute -n <IP>`: Identify network hops between hosts 
+ `cat /etc/resolv.conf`: Identify DNS Server and AD 
+ `arp -en`: ARP Cache to identify other hosts 
+ `netstat -auntp`: Identify active connections 
+ `lsof`: Check listening ports 
+ `ss -twurp`: View active connections 

Fetch active connections with only awk, grep, and TCP access:
```bash
awk 'function hextodec(str,ret,n,i,k,c){
    ret = 0
    n = length(str)
    for (i = 1; i <= n; i++) {
        c = tolower(substr(str, i, 1))
        k = index("123456789abcdef", c)
        ret = ret * 16 + k
    }
    return ret
}
function getIP(str,ret){
    ret=hextodec(substr(str,index(str,":")-2,2)); 
    for (i=5; i>0; i-=2) {
        ret = ret"."hextodec(substr(str,i,2))
    }
    ret = ret":"hextodec(substr(str,index(str,":")+1,4))
    return ret
} 
NR > 1 {{if(NR==2)print "Local - Remote";local=getIP($2);remote=getIP($3)}{print local" - "remote}}' /proc/net/tcp 
```

Test outbound connections using portquiz.net: `nmap -sT -p- portquiz.net`

## System Information
OS Version for finding exploits: 
+ `uname -a`: Kernel Version
+ `cat /etc/issue`: OS
+ `cat /etc/*-release`: OS

Enumerate users to identify targets:
+ `id`: Current user information
+ `grep $USER /etc/passwd`: User information
+ `lastlog`: Recent logins
+ `w`: Who is currently logged into the system
+ `last`: Last logged on users
+ `echo $PATH`: View PATH variable


All users and GID Information for target root users:
``` bash
for user in $(cat /etc/passwd | cut -f1 -d":"); do id $user; done
```

Run `id` RAW in case of EDR:
``` bash
awk -F: 'END {print "uid:"u" gid:"g" groups:"gg}{if($1=="Uid"){split($2,a," ");u=a[1]}if($1=="Gid"){split($2,a," ");g=a[1]}if($1=="Groups"){gg=$2}}' /proc/self/status
```

Check access for commonly used programs and target users:
+ `cat /etc/passwd`: Read passwd file
+ `cat /etc/sudoers`: Review sudoers file
+ `cat /root/.bash_history`: Read root's recent commands
+ `ls -als /root`: Read root directory
+ `find /home/* -name *.*history* -print 2> /dev/null`: Read other user's history files

List all UID (root) accounts:
``` bash
cat /etc/passwd | cut -f1,3,4 -d":" | grep "0:0" | cut -f1 -d":" | awk '{print $1}'
```


Cronjob and processes which might be abused:
+ `cat /etc/crontab && ls -als /etc/cron*` : View all cronjobs
+ `find /etc/cron* -type f -perm -o+w -exec ls -l {}\;` : Find world writable cronjobs
+ `ps auxwww`: List running processes
+ `ps -u root`: List processes running as root
+ `ps -u $USER`: List processes run by the current user

Privilege abuse vectors:
+ `sudo -l | grep vim`: Check if breakout program can be sudo'd
+ `sudo -l | grep vi`: Check if breakout program can be sudo'd
+ `sudo -l | grep nmap`: Check if breakout program can be sudo'd
+ `find / -perm -4000 -type f 2>/dev/null` Find SUID files owned by root
+ `find -perm -2 -type f 2> /dev/null`: Find world writable files
+ `ls -al /etc/*.conf` List all conf files in /etc/
+ `grep pass* /etc/*.conf`: Check files for the string `pass`
+ `lsof -n`: List open files

Enumerate packages and versions:
* `dpkg -l`: Review installed packages

Review software versions to search for exploits:
``` bash
sudo -V
httpd -v
apache2 -v
mysql -V
sendmail -d0.1
```

Print process binary/paths and permissions for excessive permissions:
``` bash
ps aux | awk '{print $11}' | xargs -r ls -la 2>/dev/null | awk '!x[$0]++'
```