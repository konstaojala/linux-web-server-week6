# Week 6 - docker, searXNG, DNS and https

## Project overview

This project implements searXNG metasearch engine using docker on a CSC pouta linux server. Nginx is used as a reverse proxy and two virtual websites are configured with separate document roots.

**Public server IP:** `195.148.23.252`

### SearXNG container

Following docker image was used:
- Image: searxng/searxng:latest
- Container name: searxng
- Container port: 8080
- Host port: 127.0.0.1:8080

Container runs in the background. Its web port is bound to localhost so public requests reach it through Nginx.

### SearXNG reverse proxy

Nginx forwards requests from:

http://195.148.23.252/salainenhakukone/

to searXNG container at: `http://127.0.0.1:8080`

### Docker evidence

**Running container:**

![Docker ps output](docker-ps.png)

**Container resource usage:**

![Docker stats output](docker-stats.png)

**SearXNG web interface:**

![SearXNG web interface](searxng-web.png)

### DNS configuration

Server has the following DNS names:

 `srv072.dyn.oulu.net` - `195.148.23.252` 
 
 `fip-195-148-23-252.kaj.poutavm.fi` - `195.148.23.252` 

`srv072.dyn.oulu.net` DNS record was configured using hurricane electric dynamic DNS.

### Wildcard certificate

Wildcard TLS certificate for `*.dyn.oulu.net` was installed.

Certificate and private key are stored securely on the server under:

`/etc/nginx/ssl/certs/`

The private key is not included in this repository.

### Virtual web servers

Three Nginx server blocks provide two separate websites.

**Secure website**

http://srv072.dyn.oulu.net
https://srv072.dyn.oulu.net
Document root: `/var/www/srv072`

**Second website**

http://fip-195-148-23-252.kaj.poutavm.fi
Document root: `/var/www/fip-195-148-23-252`

The two websites contain different HTML content and use separate document roots.

### Firewall

Pouta security group configuration permits incoming https traffic on TCP port 443. Existing SSH and http access is preserved.

## Final testing

The following checks were performed:

- Docker container starts and remains running.
- Docker resource usage was checked.
- SearXNG responds through the Nginx reverse proxy.
- Both DNS names resolve to the correct public IP.
- Wildcard certificate matches `srv072.dyn.oulu.net`.
- http and https websites return successful responses.
- Both virtual websites display different HTML content.

## Public links

**SearXNG**

http://195.148.23.252/salainenhakukone/

**Secure website**

https://srv072.dyn.oulu.net

**http website**

http://fip-195-148-23-252.kaj.poutavm.fi

**Docker evidence on the web server**

http://195.148.23.252/viikko6/docker-ps.png
http://195.148.23.252/viikko6/docker-stats.png

## What I learned

I learned how to install docker, run searXNG container, configure an Nginx reverse proxy, manage dynamic DNS, install a wildcard TLS certificate and configure multiple Nginx virtual hosts with separate document roots.
