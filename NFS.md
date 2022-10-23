# NFS

Identify NFS:
``` bash
sudo nmap -sT -sV -sU -p 2049 <IP>
```

NFS Nmap Scan:
`nmap --script nfs-ls,nfs-showmount,nfs-statfs <IP>`

Mount NFS Directory:
``` bash
mkdir /mnt/<full/mount/directory/path>
mount -t nfs <NFS Server IP>:/<exported_NFS_dir> <created mount point> -o nolock
# Confirm that the mount has been set
mount
```
Navigate to the mounted directory and review discovered contents:
``` bash
cd <mnt_point> && ls -al
```