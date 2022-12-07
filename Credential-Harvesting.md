## Linux
### Mimipengiun
Can fetch credentials from memory using mimipenguin: https://github.com/huntergregal/mimipenguin

Works on the following apps:
+ GDM Password: Kali Desktop, Debian Desktop
+ Gnome Keyring: Ubuntu desktop, archlinux desktop
+ VSFTPd: Active FTP Connections
+ Apache2: Active HTTP Basic Auth Sessions
+ OpenSSH: Active SSH Sessions - Sudo usage


Python version of Mimipengiun is generally more reliable but .sh version is also available for usage

Usage: `./mimipenguin`

### Stealing Credentials From Swap
If you are root, you can steal creds from the swap memory

Identify swap memory using: 
+ `swapon -s`
+ `cat /proc/swaps`

Then you can run strings against the swap memory:

``` bash
strings /dev/sda5 | grep "password="
strings /dev/sda5 | grep "&password="
```

You can also use swap_digger to automatically find creds: https://github.com/sevagas/swap_digger

Usage: `sudo ./swap_digger.sh -vx`