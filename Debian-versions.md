```
squeeze(6), wheezy (7), jessie (8) = vserver up to jessie
stretch (9), buster (10) = lxc1 up to buster
bullseye (11), bookworm (12), trixie (13) = lxc2 up to trixie

---- new version:
ln -s /var/run /run

ls -lah /var/run
lrwxrwxrwx 1 root root 4 Sep 30 21:20 /var/run -> /run
---
```


# squeeze(6), wheezy (7), jessie (8), stretch (9), buster (10), bullseye (11)
```
apt-get update;
apt-get -y --force-yes install lsb-release; 
cat > /etc/apt/sources.list <<EOF
#archive
deb http://archive.debian.org/debian/ `lsb_release -cs` main non-free contrib
EOF

apt-get update;

```


# bookworm (12), trixie (13)
```
cat > /etc/apt/sources.list <<EOF
#binary
deb http://deb.debian.org/debian/ $(lsb_release -cs) main contrib non-free non-free-firmware
deb http://deb.debian.org/debian/ $(lsb_release -cs)-updates main contrib non-free non-free-firmware
#deb http://deb.debian.org/debian $(lsb_release -cs)-proposed-updates main contrib non-free non-free-firmware
deb http://deb.debian.org/debian-security/ $(lsb_release -cs)-security main contrib non-free non-free-firmware
#deb http://deb.debian.org/debian/ $(lsb_release -cs)-backports main contrib non-free non-free-firmware
#sources
deb-src http://deb.debian.org/debian/ $(lsb_release -cs) main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian/ $(lsb_release -cs)-updates main contrib non-free non-free-firmware
#deb-src http://deb.debian.org/debian $(lsb_release -cs)-proposed-updates main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian-security/ $(lsb_release -cs)-security main contrib non-free non-free-firmware
#deb-src http://deb.debian.org/debian/ $(lsb_release -cs)-backports main contrib non-free non-free-firmware
EOF
apt-get update; 
```



