### Boot Partition UUID Conversion Script

#### What's the Deal?
Tired of `/boot` giving you headaches when you change your hardware setup? This script transforms your `/boot` entry in `/etc/fstab` from a flimsy device path (like `/dev/sda1`) to a rock-solid UUID. Think of it as giving your boot partition a VIP pass — it gets recognized no matter how chaotic things get inside your system.

#### Why Bother?
- **No More Boot Drama**: UUIDs ensure your system knows exactly which partition to use for `/boot`, even if you swap hardware or rearrange disks.
- **Always Picks the Right One**: Guarantees `/boot` mounts the correct partition every single time.
- **Set It and Forget It**: Once done, you’ll have fewer worries about unexpected boot issues or device name changes ruining your day.

#### How It Works
1. Run the script as root — it’s got some important changes to make.
2. If `/boot` is already using a UUID, you’ll get a friendly message, and you can skip along your merry way.
3. If it’s not, you’ll be prompted to pick the `/boot` device from a list.
4. The script handles everything — backs up `/etc/fstab` and updates it to use the UUID.

With this done, you can rest easy knowing your `/boot` is ready to handle whatever hardware chaos comes its way!


```
curl 'https://raw.githubusercontent.com/matveynator/sysadminscripts/refs/heads/main/boot-from-uuid-fix' > /usr/local/bin/boot-from-uuid-fix; chmod +x /usr/local/bin/boot-from-uuid-fix; /usr/local/bin/boot-from-uuid-fix
```