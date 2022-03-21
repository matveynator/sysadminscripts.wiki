```
#!/bin/bash

/etc/init.d/nginx stop
/etc/init.d/apache2 stop

DST_IP="1.2.3.4"

socat TCP4-LISTEN:80,fork TCP4:${DST_IP}:80 &&
socat TCP4-LISTEN:443,fork TCP4:${DST_IP}:443 &&
```