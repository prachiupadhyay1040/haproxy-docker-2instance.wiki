### ## Welcome to the haproxy-docker-2instance wiki!

# ### Task :
 
**Setup the Haproxy with the  sample code running in any  web server two instances.**
**Enable the default status of haproxy on the different port with username/password.**

**Step 1: Create two instances of a web application, one instance of HAProxy, and a bridge network to join them together. Use the following command to create a new bridge network in Docker:**

$ sudo docker network create --driver=bridge mynetwork

**Step 2: Then use the docker run command to create and run two instances of the web application.**

$ sudo docker run -d \ --name web1 --net mynetwork jmalloc/echo-server:latest

$ sudo docker run -d \ --name web2 --net mynetwork  jmalloc/echo-server:latest
Step 3: Now check the running containers by docker ps command:
$ sudo docker ps
**Step 4: Create a file named haproxy.cfg in the current directory and add the following to it:**

$ vim /haproxy/etc/haproxy/haproxy.cfg

Global
  stats socket /var/run/api.sock user haproxy group haproxy mode 660 level admin expose-fd listeners
  log stdout format raw local0 info

defaults
  mode http
  timeout client 10s+
  timeout connect 5s
  timeout server 10s
  timeout http-request 10s
  log global

frontend stats
  bind *:8404
  stats enable
  stats uri /
  stats show-node
  stats auth admin:password
  stats refresh 30s

frontend myfrontend
  bind :80
  default_backend webservers

backend webservers
  server s1 web1:8080 check
  server s2 web2:8080 check

**Step 5: Next, create and run an HAProxy container and map its port 80 to the same port on the host by including the -p argument. Also map port 8404 for the HAProxy Stats page:**
$ sudo docker run -d    --name haproxy-1    --net mynetwork    -v $(pwd):/usr/local/etc/haproxy:ro    -p 80:80    -p 8404:8404    haproxytech/haproxy-alpine:2.4
** Step 6: Now run  docker ps command to see that HAProxy is running:**



**Step 7: You can access the echo-server web application at http://localhost. Each request to it will be load balanced by HAProxy. Also, you can see the HAProxy Stats page at http://localhost:8404.**

Document:
https://docs.google.com/document/d/19v8T5-jv3MC2eZ35SSnqieYA6H876gOs5siL9i9UI1A/edit







 


 






 