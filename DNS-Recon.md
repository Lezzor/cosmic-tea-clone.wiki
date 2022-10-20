# DNS Recon
## DNS Enumeration Tools
### Fierce
Usage:
`fierce -dns els-dns.site`

Can specify DNS server using
`fierce -dns els-dns.site -dns-servers ns1.els-dns.site`

### DNSEnum
Usage:
`dnsenum els-dns.site`

Manually set DNS Server using:
`dnsenum els-dns.site --dnsserver [dnsserver URL]`

Can manually define brute force list using -f:
`dnsenum els-dns.site -f [wordlist]`

Additional options:
+ `--private` Show and save private IPs at the end of the file domain_ips.txt
+ `--subfile <File>` Write all valid subdomains to the file
+ `--threads <VALUE>` Number of threads to perform different queries
+ `-p`,`--pages` Number of google pages to process when scraping names, default is 20, `-s` switch must be specified.
+ `-s`,`--scrap` The maximum number of subdomains that will be scraped from Google
+ `-f` Reads subdomains from this file to perform brute force

### DNSMap
Usage: `dnsmap els-dns.site`
Additional Options:
+ `-w` Define wordlist
+ `-r` Save results to specified file

The below will brute force a list of target domains in a bulk fashion 
`dnsmap-bulk.sh domains.txt /tmp/results`


## Zone Transfer
Perform Zone transfer request:
Windows:
```
nslookup
server [NAMESERVER FOR mydomain.com]
ls -d mydomain.com
```
Linux: `dig axfr @[Nameserver for target.com] target.com`

Remember there could be multiple DNS Servers associated with one domain and one of those DNS servers could be vulnerable

Sample output:

If this attack fails, we will just get a "Transfer Failed" error message

To grab the PTR records for a subnet using DNS Zone transfers use:
`dig axfr -x 192.168 @192.94.152.3`
