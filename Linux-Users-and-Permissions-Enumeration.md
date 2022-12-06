Last logged on users:
``` bash
last -a
```
Currently Logged on users:
``` bash
who
w
```
Current User / UID-GID / Home Directory:
``` bash
whoami
id
grep $USER /etc/passwd
grep $USER /etc/passwd | cut -f6 -d":"
```
Groups:
``` bash
cat /etc/group
```
All Users (UID and GID information)
``` bash
for user in $(cat /etc/passwd | cut -f1 -d":"); do id $user; done
```
All UID 0 Accounts:
``` bash
cat /etc/passwed | cut -f1,3,4 -d":" |grep "0:0" | cut -f1 -d":" | awk '{print $1}'
```
Find files with "history" in their name:
``` bash
find /* -name *.*history* -print 2> /dev/null
```
Find files owned by a specific user:
``` bash
find / -user $user
```
Find files owned by a particular group:
``` bash
find / -user $group
```
Find file types owned by a particular user
``` bash
find / -user $user -name "*.sh"
```
Find all setuid (SUID) Executables
``` bash
find / -perm -4000 -type f 2>/dev/null
```
Read /etc/sudoers:
``` bash
cat /etc/sudoers
```
Read /etc/shadow:
``` bash
cat /etc/shadow
```
Find world-writable files:
``` bash
find / -perm -0002 -type d 2>/dev/null
```
Check current users' sudo access:
``` bash
sudo -l
```
Check for binaries in current users' sudo entry that allow breaking out of shell
``` bash
sudo -l | grep vi
sudo -l | grep nmap
sudo -l | grep python
sudo -l | grep irb
```
Check permissions for files /root directory
``` bash
ls -als /root/*
```