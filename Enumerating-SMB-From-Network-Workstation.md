After performing nmap scan of the work station we will notice port 445 open.

View all privileges shared with machine using: `net view [IP]`

Ensure that the IP is used, not domain name

Note: If you receive an error message `Access is denied.` even though you are SYSTEM. Try rerunning the command as a different process
``` batch
migrate -N explorer.exe
shell
```

Then run net view.

Connect to the resources using: `net use [LETTER] \\[IP]\\[SHARE_NAME]`

Then you can view the contents of the directory like so: `dir [LETTER]:`