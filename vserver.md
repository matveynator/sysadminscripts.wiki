## debian 9 "stretch"

```
echo "deb http://repo.psand.net/ stretch main" > /etc/apt/sources.list.d/vserver.list
curl http://repo.psand.net/pubkey.txt | apt-key add -
apt-get update
apt-get install util-vserver util-vserver-build linux-image-vserver-4.9-beng
```