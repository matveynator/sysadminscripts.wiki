```
curl -L "https://raw.githubusercontent.com/matveynator/sysadminscripts/main/lxc-convert-from-vserver" > /usr/local/bin/lxc-convert-from-vserver; chmod +x /usr/local/bin/lxc-convert-from-vserver;
```


### /etc/network/interfaces
```
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto eno1
iface eno1 inet manual
address 1.2.3.4
netmask 255.255.255.240
gateway 1.2.3.3
dns-nameservers 1.1.1.1 8.8.8.8

auto br0
iface br0 inet static
bridge_ports eno1
bridge_fd 0
bridge_hello 2
bridge_maxage 12
bridge_stp off
up ip route add 1.2.3.5/32 dev br0

```