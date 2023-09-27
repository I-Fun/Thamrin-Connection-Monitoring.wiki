In order to expose Thamrin Connection Monitoring to the web securely, it is recommended to proxy it behind a traditional webserver such as nginx or Apache. Below are some example configurations that you could use.

Unlike other web apps, Thamrin Connection Monitoring is based on WebSocket. You need two more headers **"Upgrade"** and **"Connection"** in order to accept WebSocket on a reverse proxy.

Thamrin Connection Monitoring **does not support a subdirectory** such as `http://example.com/thamrin-connection`. Please prepare a domain or sub-domain to do that.

- [Nginx](#nginx)
- [Apache](#apache)
- [Caddy](#caddy)
- [Caddy with Docker-Compose](#caddy-with-docker-compose)
- [Https-Portal](#https-portal)
- [Nginx Proxy Manager](#nginx-proxy-manager)
- [Synology Builtin Reverse Proxy](#synology-builtin-reverse-proxy)
- [Traefik](#Traefik)
- [Cloudflare](#cloudflare)
- [Cloudflare Tunnels](#cloudflare-tunnels)
- [OpenLiteSpeed](#openlitespeed)
- [HAProxy](#haproxy)
- Others
  - [SSL/HTTPS](#sslhttps)


# Nginx

With SSL:
```nginx
server {
  listen 443 ssl http2;
  # Remove '#' in the next line to enable IPv6
  # listen [::]:443 ssl http2;
  server_name sub.domain.com;
  ssl_certificate     /path/to/ssl/cert/crt;
  ssl_certificate_key /path/to/ssl/key/key;
  # *See "With SSL (Certbot)" below for details on automating ssl certificates

  location / {
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   Host $host;
    proxy_pass         http://localhost:5001/;
    proxy_http_version 1.1;
    proxy_set_header   Upgrade $http_upgrade;
    proxy_set_header   Connection "upgrade";
  }
}
```

Without SSL:
```nginx
server  {
    listen 80;
    # Remove '#' in the next line to enable IPv6
    # listen [::]:80;
    server_name    sub.domain.com;
    location / {
        proxy_pass         http://localhost:5001;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
    }
}
```

With SSL (Certbot):
```nginx
server {
  # If you don't have one yet, you can set up a subdomain with your domain registrar (e.g. Namecheap)
  # Just create a new host record with type='A Record', host='<subdomain>', value='<ip_address>'.
  
  server_name your_subdomain.your_domain.your_tld;

  location / {
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   Host $host;
    proxy_pass         http://localhost:5001/;
    proxy_http_version 1.1;
    proxy_set_header   Upgrade $http_upgrade;
    proxy_set_header   Connection "upgrade";
  }
}

# Once that's completed, you can run
# sudo apt install python3-certbot-nginx
# sudo certbot --nginx -d your_domain -d your_subdomain.your_domain -d www.your_domain
# And Certbot will auto-populate this nginx .conf file for you, while also renewing your certificates automatically in the future.
```

# Apache
With SSL:
```apache
<VirtualHost *:443>
  ServerName sub.domain.com
  SSLEngine On
  SSLCertificateFile /path/to/ssl/cert/crt
  SSLCertificateKeyFile /path/to/ssl/key/key
  # Protocol 'h2' is only supported on Apache 2.4.17 or newer.
  Protocols h2 http/1.1

  ProxyPass / http://localhost:5001/
  RewriteEngine on
  RewriteCond %{HTTP:Upgrade} =websocket
  RewriteRule /(.*) ws://localhost:5001/$1 [P,L]
  RewriteCond %{HTTP:Upgrade} !=websocket
  RewriteRule /(.*) http://localhost:5001/$1 [P,L]
</VirtualHost>
```

Without SSL:
```apache
<VirtualHost *:80>
  ServerName sub.domain.com

  ProxyPass / http://localhost:5001/
  RewriteEngine on
  RewriteCond %{HTTP:Upgrade} websocket [NC]
  RewriteCond %{HTTP:Connection} upgrade [NC]
  RewriteRule ^/?(.*) "ws://localhost:5001/$1" [P,L]
</VirtualHost>
```

# Caddy

```nginx
subdomain.domain.com {
    reverse_proxy 127.0.0.1:5001
}
```

# Caddy with Docker-compose

If you run Thamrin Connection Monitoring using Docker-Compose and don't already have a reverse proxy, this is a simple way to configure Caddy. You only need to replace 'status.example.org' with your domain.

```yml
version: '3'
networks:
  default:  
    name: 'proxy_network'
services:
  thamrin-connection:
    image: i-fun/thamrin-connection:1
    restart: unless-stopped
    volumes:  
      - /srv/uptime:/app/data
    labels:   
      caddy: status.example.org
      caddy.reverse_proxy: "* {{upstreams 5001}}"
  caddy:
    image: "lucaslorentz/caddy-docker-proxy:ci-alpine"
    ports:    
      - "80:80" 
      - "443:443"
    volumes:  
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /srv/caddy/:/data
    restart: unless-stopped
    environment:
      - CADDY_INGRESS_NETWORKS=proxy_network
```

# Https-Portal

Enabling "WEBSOCKET=true", or the equivalent in your docker environment variables will do the trick.  
Link to https-portal Websocket under [Advanced Usage](https://github.com/SteveLTN/https-portal#configure-nginx-through-environment-variables).

Example docker-compose.yml file using Https-Portal:

```
version: '3.3'

services:
  https-portal:
    image: steveltn/https-portal:1
    ports:
      - '80:80'
      - '443:443'
    links:
      - thamrin-connection
    restart: always
    environment:
      DOMAINS: 'status.domain.com -> http://thamrin-connection:5001'
      STAGE: 'production' # Don't use production until staging works
      # FORCE_RENEW: 'true'
      WEBSOCKET: 'true'
    volumes:
      - https-portal-data:/var/lib/https-portal

  thamrin-connection:
    image: i-fun/thamrin-connection:1
    container_name: thamrin-connection
    volumes:
      - ./thamrin-connection:/app/data
    ports:
      - 5001:5001

volumes:
  https-portal-data:
```
Only change "status.domain.com" to your domain

# Nginx Proxy Manager

Please enable "WebSockets Supports"


# Synology Builtin Reverse Proxy


1. Bind IP to localhost when starting Kuma

```bash
docker run -d --restart=always -p 127.0.0.1:3002:5001 -v thamrin-connection:/app/data --name thamrin-connection i-fun/thamrin-connection:1
```

2. On your NAS, open *Control Panel* and then *Login Portal* 
3. Click on *Advanced*
4. Open *Reverse Proxy* 
5. Create a new Entry with the following values:

![Reverse Proxy](./img/Synology-reverse-proxy.png)

# Traefik
```
labels:
    - "traefik.enable=true"
    - "traefik.http.routers.thamrin-connection.rule=Host(`YourOwnHostname`)"
    - "traefik.http.routers.thamrin-connection.entrypoints=https"
    - "traefik.http.routers.thamrin-connection.tls=true"
    - "traefik.http.routers.thamrin-connection.tls.certresolver=myresolver"
    - "traefik.http.services.thamrin-connection.loadBalancer.server.port=5001"
```
Add the above to your `docker-compose.yml` file and replace "YourOwnHostname" with the hostname you want to use. When setup correctly, Traefik can automatically get a Let’s Encrypt certificate for your service.

# Cloudflare

You must enable "WebSockets" in Cloudflare Dashboard:

Cloudflare Dashboard -> Network -> Enable WebSockets

Read more:
https://github.com/i-fun/thamrin-connection-monitoring/issues/138#issuecomment-890485229

# Cloudflare Tunnels

It is the easiest way in my opinion.

Read more: https://github.com/i-fun/thamrin-connection-monitoring/wiki/Reverse-Proxy-with-Cloudflare-Tunnel

# OpenLiteSpeed

Create a new virtual host through the graphical admin like you normally would.

**Basic tab**
- Name: `thamrin-connection`
- Virtual Host Root:	`/path/to/thamrin-connection`
- Enable Scripts/ExtApps:	`Yes`

**External app tab**
- Add a `web server` app type
- Name: `thamrin-connection`
- Address:	`http://localhost:5001`

**Context tab**

- Add a `proxy` context
- URI:	`/`
- Web Server:	`[VHost Level]: thamrin-connection`
- Header Operations:
  ```
  Upgrade websocket
  Connection upgrade
  ```
- Access Allowed:	`*`

**Web Socket Proxy tab**

- Add a `Web Socket Proxy Setup`
- URI:	`/`
- Address: `127.0.0.1:5001`

**SSL tab (if needeed)**

- Private Key File: `/path/to/ssl/key/privkey.pem`
- Certificate File: `/path/to/ssl/cert/fullchain.pem`
- Chained Certificate: `yes`

Perform a graceful restart and launch thamrin-connection.

# HAProxy

No special configuration is required when using HAProxy as a reverse
proxy although you may wish to add the `timeout tunnel` option to either
the `defaults`, `listen`, or `backend` sections. If using the `timeout
tunnel` option, it is also recommended to set `timeout client-fin` to
handle instances where the client stops responding. 

Read more: 
http://cbonte.github.io/haproxy-dconv/2.4/configuration.html#4.2-timeout%20tunnel

# Others

## SSL/HTTPS

It is recommended to use SSL (HTTPS) with your web-server to avoid MiTM attacks when on a public network. If using caddy these certificates will be auto-generated and updated.

If using Apache or NGINX, it is recommended to use CertBot to manage SSL for free, it uses Let’s Encrypt to get it’s certificates and keeps them renewed. You can also use your own certificates and place them as shown above. If using CertBot use the "Without SSL" settings and then run certbot on it and it will automatically configure auto-HTTPS redirection.
