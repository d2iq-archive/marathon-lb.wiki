Welcome to the marathon-lb wiki!

## Examples

### Custom HTTP headers in health check

This example adds the `Host` header to the health check executed by HAProxy:

```json
{
  "id":"app",
  "labels":{
    "HAPROXY_GROUP":"external",
    "HAPROXY_0_BACKEND_HTTP_OPTIONS":"option  httpchk GET {healthCheckPath} HTTP/1.1\\r\\nHost: www\n  timeout check {healthCheckTimeoutSeconds}s"
  }
}
```