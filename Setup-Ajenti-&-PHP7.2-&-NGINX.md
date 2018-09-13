How to setup Ajenti & PHP7.2 & NGINX
---
Today, PHP7.2 has very big improvement for performance and NGINX is the best server to handle thousand concurrent connections. So in this tutorial we will run PHP7.2 & NGINX in Ubuntu 14.04 and Ajenti-V Panel for easy to manage multiple website hosting.

### Requirements
- VPS with fresh installed Ubuntu 14.04
- IP Public static
- Registered domain

### A. Install Ajenti + Ajenti-V + PHP7.2 + NGINX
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

- Install Ajenti Core
```
apt-get update
wget http://repo.ajenti.org/debian/key -O- | apt-key add -
echo "deb http://repo.ajenti.org/ng/debian main main ubuntu" >> /etc/apt/sources.list
apt-get update
apt-get install ajenti -y
service ajenti restart
```

- Uninstall Apache2 if any
```
sudo apt-get autoremove && sudo apt-get remove apache2* -y
```

- Install Properties common
```
sudo apt-get install -y software-properties-common -y
```

- Add repository PHP7
```
sudo apt-add-repository ppa:ondrej/php
sudo apt-get update
```

- Install Ajenti-v
```
sudo apt-get install ajenti-v ajenti-v-nginx ajenti-v-mysql ajenti-v-php7.2-fpm php7.2-mysql php7.2-curl php7.2-json php7.2-gd php7.2-curl php7.2-zip -y
```

- If you want FTP
```
sudo apt-get install ajenti-v-ftp-pureftpd -y
```

- If you want mail
```
sudo apt-get install ajenti-v-mail -y
```

- If you want POP support (for gmail etc.)
```
sudo apt-get install courier-pop -y
```

- Restart All Services
```
sudo service php7.0-fpm restart
sudo service nginx restart
sudo service ajenti restart
```

### B. Setup reSlim on Ajenti
- In this case assume your domain is `server1.omovv.com`
- Go to https://yourip:8000  
    Username: root  
    Password: admin

- Change default password  
  To change password is on `Password` menu

- Go to `Websites` menu  
  Input your domain in `New` field, then click `Create`  
  After done you can see your website like in this picture:  
  ![](https://i.imgur.com/hef0FzQ.png)

- Now click `Manage` then on `General` tab input like in this picture  
  ![](https://i.imgur.com/80kf0Lt.png)

- Now on `Domain` tab input like in this picture  
  ![](https://i.imgur.com/fEKXhnb.png)