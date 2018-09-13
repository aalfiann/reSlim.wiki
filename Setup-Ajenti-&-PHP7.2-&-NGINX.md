How to setup Ajenti & PHP7.2 & NGINX
---
Today, PHP7.2 has very big improvement for performance and NGINX is the best server to handle thousand concurrent connections. So in this tutorial we will run PHP7.2 & NGINX in Ubuntu 14.04 and Ajenti-V Panel for easy to manage multiple website hosting.

### Requirements
- VPS with fresh installed Ubuntu 14.04
- IP Public static
- Registered domain

### A. Install Ajenti + Ajenti-V
- Set Hostname
```
nano /etc/hostname
nano /etc/hosts
```

- Set Timezone
```
dpkg-reconfigure tzdata
```

- Reboot to refresh the hostname
```
reboot
```

- 