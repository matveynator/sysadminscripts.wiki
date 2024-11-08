### Boot Partition UUID Conversion Script

#### Purpose
This script converts the `/boot` partition's entry in `/etc/fstab` from a device-based format (e.g., `/dev/sda1`) to a UUID-based format. Using UUIDs ensures consistent mounting, even if disk names change, improving system reliability.

#### How It Works
1. **Check for Existing UUID**: The script first checks if `/boot` is already using a UUID. If yes, it notifies the user and exits.
2. **Device Selection**: If not, it lists devices mounted as `/boot` and prompts the user to select one.
3. **Retrieve UUID**: The script fetches the UUID of the selected device.
4. **Backup Creation**: It creates a timestamped backup of `/etc/fstab`.
5. **Modify `/etc/fstab`**: The script replaces the `/boot` entry with the UUID.

#### Usage
Run the script as root. Follow the prompts to update `/boot` to use a UUID automatically.


```
curl 'https://raw.githubusercontent.com/matveynator/sysadminscripts/refs/heads/main/boot-from-uuid-fix' > /usr/local/bin/boot-from-uuid-fix; chmod +x /usr/local/bin/boot-from-uuid-fix; /usr/local/bin/boot-from-uuid-fix
```