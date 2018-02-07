Beta Marathon-LB uses HAProxy 1.8.3.

If you have a custom HAPROXY_HEAD, you should make the following changes prior to upgrading to the beta-marathon-lb package:

1. Remove the `daemon` line from the `global` config block.

2. In the `global` config block, modify this line

  ```
  stats socket /var/run/haproxy/socket
  ```

  to this:

  ```
  stats socket /var/run/haproxy/socket expose-fd listeners
  ```