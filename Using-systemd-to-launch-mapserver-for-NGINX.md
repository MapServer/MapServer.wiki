This has been adapted from the [QGIS Server instructions.](https://docs.qgis.org/3.40/en/docs/server_manual/getting_started.html#installation-on-debian-based-systems) which in turn was based on a tutorial from [OSLANDIA](https://oslandia.com/en/2018/11/23/deploying-qgis-server-with-systemd/). It has been written in the context of using an NGINX webserver on Fedora. Adjust this for your given platform. 

### Step 1: Create a mapserver socket template. 

Create a new file located at `/etc/systemd/system/mapserver@.socket` that contains the following: 

```[Unit]
Description=MapServer Listen Socket (instance %i)`

[Socket]
Accept=false
ListenStream=/var/run/mapserver-%i.sock
SocketUser=nginx
SocketGroup=nginx
SocketMode=0600

[Install]
WantedBy=sockets.target
```

### Step 2: As `root` enable and start sockets

```for i in 1 2 3 4; do systemctl enable --now mapserver@$i.socket; done ```

### Step 3: Create a mapserver service template

Create a new file located at `/etc/systemd/system/mapserver@.service` that contains the following:

```
[Unit]
Description=MapServer Service (instance %i)

[Service]
User=nginx
Group=nginx
StandardOutput=null
StandardError=journal
StandardInput=socket
ExecStart=/usr/local/bin/mapserv
EnvironmentFile=/usr/local/etc/env

[Install]
WantedBy=multi-user.target
```
Note: The file `/usr/local/etc/env` contains the details of your mapserver.conf:
```
MAPSERVER_CONFIG_FILE=/usr/local/etc/mapserver.conf
```
### Step 4: As `root` enable and start services

```for i in 1 2 3 4; do systemctl enable --now mapserver@$i.service; done ```

### Step 5: Adjust your NGINX http server config: 

```
upstream mapserver_backend {
    server unix:/var/run/mapserver-1.sock;
    server unix:/var/run/mapserver-2.sock;
    server unix:/var/run/mapserver-3.sock;
    server unix:/var/run/mapserver-4.sock;
    }

server
...
    location /map/ {
        gzip off;
        fastcgi_index mapserv?*;
        fastcgi_param SCRIPT_NAME /usr/local/bin/mapserv;
        include fastcgi_params;
        fastcgi_pass mapserver_backend;
    }
```


