After performing nmap scan of the work station we will notice port 445 open.

View all privileges shared with machine using: `net view [TARGET]`

Note: If you receive an error message `Access is denied.` even though you are SYSTEM. Try rerunning the command as a different process
``` batch
migrate -N explorer.exe
shell
```

Then run net view.

Connect to the resources using: `net use \\[IP]\\[SHARE_NAME]`

Then you can view the contents of the directory like so: `dir [SHARE_NAME]:`