# Nginx Processes, Permissions, and Security

## Lesson overview

This lesson examines Nginx's master/worker process model, the permissions required to serve static content, configuration validation, build information, and security implications observed in the lab.

## Learning objectives

- Distinguish the Nginx master process from worker processes.
- Explain why workers run as a less-privileged account.
- Verify that the worker account can read website content.
- Test Nginx configuration syntax.
- Understand what build information and a full configuration dump reveal.
- Identify key security boundaries in the lab.

## 1. Inspect Nginx processes

The process list was checked:

```bash
ps -ef | grep '[n]ginx'
```

Captured output:

```text
root        1263       1  0 14:07 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
www-data    1266    1263  0 14:07 ?        00:00:00 nginx: worker process
www-data    1267    1263  0 14:07 ?        00:00:00 nginx: worker process
```

### Master process

The master process ran as `root`. It manages the Nginx process lifecycle and coordinates workers. It handles operations such as reading configuration and managing listening sockets.

### Worker processes

The workers ran as `www-data`. They handle incoming client requests and serve content.

Running request-handling workers as a less-privileged account is an important privilege-separation measure.

## 2. Inspect website file permissions

The custom file had this recorded metadata:

```text
-rw-r--r-- 1 root root 303 Nov 27 15:43 /var/www/html/index.html
```

This is mode `644`:

- Owner (`root`): read and write.
- Group (`root`): read.
- Others: read.

The parent directory had this metadata:

```text
drwxr-xr-x 2 root root 4096 Nov 27 15:43 /var/www/html
```

Mode `755` permits directory traversal and reading by other users, while only the owner can modify directory entries.

## 3. Test readability as the worker account

The worker account was used to read the page:

```bash
sudo -u www-data cat /var/www/html/index.html
```

The command successfully printed the complete custom HTML page.

This verified that the Nginx worker account could read the static content. It did not need write access.

This is an application of least privilege: grant a service only the permissions it needs to perform its task.

## 4. Test Nginx configuration syntax

The configuration test was run:

```bash
sudo nginx -t
```

Captured output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

This verifies that Nginx can parse the loaded configuration. When future lessons require configuration changes, test the configuration before reloading or restarting the service.

No Nginx configuration changes were required for this lesson.

## 5. Inspect Nginx build information

The build details were checked:

```bash
nginx -V
```

Captured version information included:

```text
nginx version: nginx/1.24.0 (Ubuntu)
built with OpenSSL 3.0.13 30 Jan 2024
TLS SNI support enabled
```

The output also listed build options such as:

```text
--conf-path=/etc/nginx/nginx.conf
--http-log-path=/var/log/nginx/access.log
--error-log-path=stderr
--pid-path=/run/nginx.pid
--with-http_ssl_module
--with-http_stub_status_module
--with-http_realip_module
```

`nginx -V` reports version and build-time options. The presence of a compiled module does not mean that it is configured or actively used.

The build-time error log destination was standard error, while the loaded Ubuntu configuration explicitly set the error log to `/var/log/nginx/error.log`.

## 6. Inspect the loaded configuration

The full configuration was inspected:

```bash
sudo nginx -T
```

The command reported that the syntax was okay and the test was successful, then printed the main configuration and included files.

Important directives included:

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;

events {
    worker_connections 768;
}

http {
    sendfile on;
    tcp_nopush on;
    types_hash_max_size 2048;
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    access_log /var/log/nginx/access.log;
    gzip on;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

### Selected directive explanations

- `user www-data` sets the account used by worker processes.
- `worker_processes auto` lets Nginx choose a worker-process count based on available CPU resources.
- `pid` identifies the PID file location.
- `error_log` sets the error-log destination.
- `worker_connections 768` sets the maximum simultaneous connections a worker can open, subject to other limits. It is not a guarantee of 768 users.
- `sendfile on` enables the operating system's `sendfile` mechanism where applicable.
- `tcp_nopush on` adjusts TCP packet behavior in conjunction with sendfile on supported platforms.
- `mime.types` maps file extensions to MIME types.
- `default_type` is the fallback MIME type.
- `ssl_protocols` lists protocol versions for TLS-enabled server contexts. Its presence does not mean this lab's HTTP site was serving HTTPS.
- `access_log` sets the access log.
- `gzip on` enables response compression where applicable.
- `include` loads additional configuration fragments.

**Disclosure warning:** Review `nginx -T` output before sharing it publicly. Full configuration dumps can reveal paths, hostnames, upstream services, and other operational details.

## 7. Security observations

### Privilege separation

The master process ran as root while request-handling workers ran as `www-data`. The static page was owned by root and readable by the worker, without granting the worker write access.

### Firewall scope

The UFW default incoming policy was `deny`. HTTP was allowed from the VirtualBox NAT gateway source address `10.0.2.2`. The SSH rule was retained for administration.

### Host forwarding scope

The VirtualBox forwarding rule bound the host-side address to `127.0.0.1`. This limited host-side access to the local machine.

### Plain HTTP

The page was served over HTTP, which does not encrypt request or response content. This isolated lab is not a production TLS deployment.

### Listener versus exposure

Nginx listened on wildcard IPv4 and IPv6 guest addresses. That fact alone does not mean the service was publicly reachable. NAT forwarding, firewall policy, routing, and upstream controls also determine reachability.

## 8. Deferred connection exercise

A demonstration of a deliberately long-lived HTTP connection was discussed. A quick `curl` test showed `Connection: keep-alive` and:

```text
* Connection #0 to host 127.0.0.1 left intact
```

The response was too small and completed too quickly to reliably observe in a later socket snapshot. A subsequent `ss` snapshot showed two established SSH connections on guest TCP port 22; the HTTP exchange had already completed.

The user chose to defer a deliberately long-lived HTTP connection demonstration until a later lesson when Nginx is revisited.

**No temporary Nginx endpoint, delay configuration, or special connection-holding route was created.**

## Review questions

1. What is the responsibility of the Nginx master process?
2. Which account ran the worker processes?
3. Why does the worker need read access but not write access to a static page?
4. What does `nginx -t` verify?
5. Why should a full `nginx -T` output be reviewed before public sharing?
