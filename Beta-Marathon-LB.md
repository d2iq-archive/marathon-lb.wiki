Beta Marathon-LB uses HAProxy 1.8.3.

If you have a custom HAPROXY_HEAD, you should make the following changes prior to upgrading to the beta-marathon-lb package:

1. Replace this line:
  ```
  stats socket /var/run/haproxy/socket
  ```
  with this line:
  ```
  stats socket /var/run/haproxy/socket expose-fd listeners
  ```