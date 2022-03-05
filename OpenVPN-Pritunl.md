Tested on Debian 10/11 (mongodb uses "buster" apt repo for "bullseye" (not an error)). Docs: [https://docs.pritunl.com/docs](https://docs.pritunl.com/docs).

# Install:
```
curl -L https://raw.githubusercontent.com/matveynator/sysadminscripts/main/pritunl | sudo bash
```

# Uninstall (edit /etc/rc.local)
```
apt-get --purge remove pritunl* mongodb-*
```
