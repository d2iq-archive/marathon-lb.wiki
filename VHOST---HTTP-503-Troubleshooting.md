The first step to do when troubleshooting Marathon-LB is to look at the active haproxy configuration.  This can be obtained by looking at your public agent IP address, URL `http://<public-agent-ip>:9090/_haproxy_getconfig`

The key portion is the set of frontends and backends:

```
frontend marathon_http_in
  bind *:80
  mode http
  use_backend %[req.hdr(host),lower,regsub(:.*$,,),map(/marathon-lb/domain2backend.map)]

frontend marathon_http_appid_in
  bind *:9091
  mode http
  use_backend %[req.hdr(x-marathon-app-id),lower,map(/marathon-lb/app2backend.map)]

frontend marathon_https_in
  bind *:443 ssl crt /etc/ssl/cert.pem
  mode http
  use_backend %[ssl_fc_sni,lower,map(/marathon-lb/domain2backend.map)]

frontend nginx_10000
  bind *:10000
  mode http
  use_backend nginx_10000

backend nginx_10000
  balance roundrobin
  mode http
  option forwardfor
  http-request set-header X-Forwarded-Port %[dst_port]
  http-request add-header X-Forwarded-Proto https if { ssl_fc }
  server 10_10_0_92_6599 10.10.0.92:6599
```

When using Marathon-LB with a HAPROXY_{n}_VHOST field, then the rough operation of Marathon-LB is as follows:

* Marathon-LB creates a file called `/marathon-lb/domain2backend.map` inside the container, containing a mapping of hostnames to backends.  You can see this by navigating to your public agent IP address, with URL `http://<public-agent-ip>:9090/_haproxy_getvhostmap`.  It will look something like this:

```
test.local nginx_10000
```

* When Marathon-LB receives an HTTP request on either port 80 or 443, it will look at the request headers to determine which backend to send it to:
  * If it comes in on port 80, it will use this line from the config: `use_backend %[req.hdr(host),lower,regsub(:.*$,,),map(/marathon-lb/domain2backend.map)]`, which tells it to do the following:
    1. Look at the hostname in the HTTP header, convert it to lowercase.