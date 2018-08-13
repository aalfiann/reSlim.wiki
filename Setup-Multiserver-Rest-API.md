How to Setup Multiserver Rest API
---
One of benefit using Rest API is able to run multiserver to scale horizontally purpose.

### Known Issues
- **SimpleCache** and **UniversalCache** class is a filebased cache and works great for single server.
- **FlexibleConfig** is using SQLite, which is can not be shared using PDO. The reason we use this because there is probability to set different config in each server.

### Use case
Assume that we have three server and all of it server only use single same database. 
- Server A : IP 111.111.111.001 >> server1.yourdomain.com/api
- Server B : IP 111.111.111.002 >> server2.yourdomain.com/api
- Server C : IP 111.111.111.003 >> server3.yourdomain.com/api