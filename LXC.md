## lxc convert from vserver script Debian9 (lxc2.0):
```
curl -L "https://git.io/JMHwJ" > /usr/local/bin/lxc-convert-from-vserver; chmod +x /usr/local/bin/lxc-convert-from-vserver; /usr/local/bin/lxc-convert-from-vserver 
```

#disable systemd-networkd as it is A SHIT:
```
systemctl disable systemd-networkd
```

##
```
auto br0
iface br0 inet loopback
bridge_ports none
bridge_fd 0
bridge_hello 2
bridge_maxage 12
bridge_stp off
```


## SELECTEL /etc/network/interfaces
```
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto eno1
iface eno1 inet manual

auto br0
iface br0 inet static
address 1.2.3.4
netmask 255.255.255.240
gateway 1.2.3.3
bridge_ports eno1
bridge_fd 0
bridge_hello 2
bridge_maxage 12
bridge_stp off
dns-nameservers 1.1.1.1 8.8.8.8
up ip route add 1.2.3.5/32 dev br0
```