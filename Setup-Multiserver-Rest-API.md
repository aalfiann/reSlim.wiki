How to Setup Multiserver Rest API
---
One of benefit using Rest API is able to run multiserver to scale horizontally purpose.

### Limitation
- Upload File is use dynamic url, so in frontend UI you should set which server is going to become image hosting.
- **SimpleCache** and **UniversalCache** class is a filebased cache and works great for single server.
- **FlexibleConfig** is using SQLite, which is can not be shared using PDO. The reason we use this because there is probability to set different config in each server.

### Use case
Assume that we have two server and all server only use single same database. 
- Server A : IP 111.111.111.001 >> server1.yourdomain.com/api
- Server B : IP 111.111.111.002 >> server2.yourdomain.com/api

### A. If You Don't have Redis server
**1. Disable built-in cache (SimpleCache and UniversalCache)**  
Example Config in Server A
```php
$config['reslim']['authcache']      = true;
$config['reslim']['simplecache']    = false;
$config['reslim']['universalcache'] = false;
```

Example Config in Server B
```php
$config['reslim']['authcache']      = true;
$config['reslim']['simplecache']    = false;
$config['reslim']['universalcache'] = false;
```
**Explanation**  
- **SimpleCache** and **UniversalCache** should be disabled because it uses filebased cache.  
If you still want to use filebased cache you should modify cache time in each router to maximum 60 seconds manualy. 
 
- Why we can allow authcache? Because it will cache the result of verified token and this will not touch any data from your app.  

**2. Done**  
Now your rest api is able to run multiserver. You can set through loadbalancer proxy or just create random connection to rest api url from frontend UI.

### B. If You have Redis server
**1. Assume that you have online Redis server on IP 111.111.111.001**  
Example Config in Server A
```php
$config['reslim']['authcache']      = true;
$config['reslim']['simplecache']    = true;
$config['reslim']['universalcache'] = true;
$config['redis']['enable']          = true;
$config['redis']['parameter']       = ['tcp://111.111.111.001:6379'];
$config['redis']['option']          = [];
```

Example Config in Server B
```php
$config['reslim']['authcache']      = true;
$config['reslim']['simplecache']    = true;
$config['reslim']['universalcache'] = true;
$config['redis']['enable']          = true;
$config['redis']['parameter']       = ['tcp://111.111.111.001:6379'];
$config['redis']['option']          = [];
```
**Explanation**  
- Set Redis enable to true and you can changed the redis parameter or set the option redis.  
- Make sure the Redis parameter using IP address which is already online.  
- We use predis library, for more detail you can read at here >> https://github.com/nrk/predis/wiki

**2. Done**  
Now your rest api is able to run multiserver. You can set through loadbalancer proxy or just create random connection to rest api url from frontend UI.

### Tips
- Multiserver will stronger if you setup **master to master** or using **clustered** database.  
- Cache for multiserver is recommended to use **Redis** or **Memcached**. But as default we only provide **Redis**.