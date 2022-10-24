## Automated Enumeration

Verb and feature enumeration: `nmap --script smtp-commands <IP> -p 25`

Connect to remote host (banner discloses version, features, and verbs):
* `nc <IP> <PORTs>`
* `telnet <IP> <PORTs>`

Pentest Monkey User Enumeration script: http://pentestmonkey.net/tools/user-enumeration/smtp-user-enum

Usage: 
``` bash
smtp-user-enum -M VRFY -U users.txt -t <IP>
smtp-user-enum -M EXPN -U admin1 -t <IP>
smtp-user-enum -M RCPT -U users.txt -T <targets_file_list>
smtp-user-enum -M EXPN -D example.com -U users.txt -t <IP>
```
## Manual Enumeration
### RCPT
Test valid email using SMTP:
``` SMTP
HELO tester.localdomain
MAIL FROM: tester@tester.localdomain
RCPT TO: <user>@<domain>.com
```
Responses:
+ Valid user: `250 2.1.5`
+ Invalid user: `550 5.1.1`


### VRFY
EXPN User Enumeration:
``` SMTP
HELO tester.localdomain
EXPN <user>
```
Responses:
+ Valid user: `250 2.1.5`
+ Invalid user: `550 5.1.1`

### EXPN
VRFY User Enumeration:
``` SMTP
HELO tester.localdomain
VRFY <user>
```
Responses:
+ Valid user: `250 2.1.5`
+ Invalid user: `550 5.1.1`