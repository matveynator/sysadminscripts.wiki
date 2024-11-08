### Boot Partition UUID Script

#### Why Use It?
Keeps `/boot` consistent and reliable, even with hardware changes.

#### How It Works
1. Run as root.
2. If `/boot` already uses a UUID, no changes needed.
3. If not, select the `/boot` device.
4. The script updates `/etc/fstab` and creates a backup.

Done! `/boot` is now resilient to changes.