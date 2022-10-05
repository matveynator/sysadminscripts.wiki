# Mac OS X terminal hints


## Version
```
sw_vers
```

## VNC
```
/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -configure -allowAccessFor -specifiedUsers
/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -configure -allowAccessFor -allUsers -privs -all

```


## Disable firewall OpenBSD PF (VERY COOL FIREWALL!)
```
pfctl -d 
```