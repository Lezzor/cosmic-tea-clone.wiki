List Cron Jobs  
``` bash
cat /etc/crontab  
ls -al /etc/cron*  
```
Find World-Writable Cron jobs  
``` bash
find /etc/cron* -type f -perm -o+w -exec ls -l {} \;  
```
Find Cron Jobs Owned by Other Users  
``` bash
find /etc/cron* -user $user  
# Ex: find /etc/cron* -user admin
```