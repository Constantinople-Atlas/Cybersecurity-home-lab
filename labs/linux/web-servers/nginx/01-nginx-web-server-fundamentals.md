# Nginx Web Server Fundamentals

## Lesson record

- **Phase:** 5 — Linux Network Services and Server Building
- **Lesson:** Nginx web server fundamentals and a static website
- **Environment:** Ubuntu Server 24.04.5 LTS virtual machine running in VirtualBox
- **Web server:** Nginx 1.24.0 (Ubuntu package)
- **Status:** Practical work, knowledge assessment, and recap completed
- **Deferred exercise:** Deliberately long-lived HTTP connection demonstration; reserved for a later lesson

## 1. Learning objectives

By the end of this lesson, the lab demonstrated how to:

1. Install Nginx on Ubuntu Server.
2. Verify the service and its listening TCP port.
3. understand the relationship between Nginx configuration files, enabled sites, document roots, and index files.
4. Publish a custom static HTML page without changing the default server configuration.
5. Reach the guest web server from the Windows host using VirtualBox NAT port forwarding.
6. Restrict HTTP access with UFW.
7. Interpret basic HTTP response headers and status codes.
8. Inspect access logs, error logs, running processes, and listening sockets.
9. Verify the permissions required by the Nginx worker account.
10. Explain the request path from the Windows browser to the webpage returned by Nginx.

## 2. Lab environment and baseline

The lab used the existing `lab-base` Ubuntu Server virtual machine.

| Component | Recorded value |
|---|---|
| Host OS | Windows 10 Pro 22H2 |
| Virtualization | VirtualBox 7.2.x |
| Guest OS | Ubuntu Server 24.04.5 LTS |
| VM name | `lab-base` |
| Guest account | `atlas_admin` |
| Guest IPv4 address | `10.0.2.15` |
| Guest network interface | `enp0s3` |
| NAT gateway | `10.0.2.2` |
| SSH host forwarding | Host TCP 2222 to guest TCP 22 |
| Nginx package version | `1.24.0-2ubuntu7.21` |
| Nginx version output | `nginx/1.24.0 (Ubuntu)` |
| Web root | `/var/www/html` |
| HTTP port | TCP 80 |
| Windows test URL | `http://127.0.0.1:8080` |

The virtual machine had 2 GB RAM, 2 virtual CPUs, and a 25 GB dynamically allocated virtual disk. Before installation, the recorded resource check showed approximately 1.9 GiB total memory, approximately 1.6 GiB available, 2 GiB swap unused, and approximately 18 GiB free on the root filesystem.

These values describe the lab at the time of the exercise; they are not universal Nginx requirements.

## 3. System update and preparation

Before installing the web server, the guest operating system was updated.

The following commands were used:

```bash
sudo apt update
sudo apt upgrade
```

The package upgrade installed updates, including a newer kernel. The user approved the upgrade and rebooted the virtual machine.

After reconnecting, the kernel version was verified:

```bash
uname -r
```

Recorded result:

```text
6.8.0-151-generic
```

The SSH service was checked and was active. The existing UFW firewall was also checked; it was active and had an OpenSSH allowance before the HTTP rule was added.

**Operational note:** The package manager indicated that older packages could potentially be removed with autoremove. That cleanup was not part of this lesson and was not performed. Do not run `apt autoremove` automatically; review the proposed package list and obtain approval before removing packages.

## 4. Establishing the pre-installation network baseline

Before Nginx was installed, the listening sockets were inspected:

```bash
sudo ss -tulpn
```

The observed services included:

- SSH on TCP port 22.
- A local DNS service on port 53.
- DHCP client activity on UDP port 68.

There was no Nginx listener on TCP port 80 or 443 at that point.

This baseline matters because it gives us a before-and-after comparison. Once Nginx is installed and running, a new TCP listener should appear on port 80.

### What does a listening socket mean?

A server process creates a socket and binds it to a local address and port so that it can receive network traffic. A TCP listener is waiting for incoming connection attempts. Seeing a listener confirms that a process has opened the socket; it does not, by itself, prove that a remote client can reach it. Firewall policy, routing, NAT, and host networking also affect reachability.

## 5. Installing Nginx

Nginx was installed with:

```bash
sudo apt install nginx
```

The package installation completed successfully. The installed package was recorded as `nginx 1.24.0-2ubuntu7.21`, together with `nginx-common`.

### What is Nginx?

Nginx is web-server software that can accept HTTP requests and return web content. It can also act as a reverse proxy and perform other network-facing roles. In this lesson, it was used as a web server for a static HTML page.

### Checking the service

The service was inspected with:

```bash
systemctl status nginx --no-pager
```

The captured status included:

```text
nginx.service - A high performance web server and a reverse proxy server
Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
Active: active (running) since Fri 2026-11-27 14:07:42 UTC
```

The status also showed a successful configuration test during service startup, a master process with PID 1263, and worker processes with PIDs 1266 and 1267.

The shorter check was:

```bash
systemctl is-active nginx
```

Recorded result:

```text
active
```

`active` means systemd considers the service running. It is a useful first check, but it should be combined with a request test and socket inspection.

## 6. First local HTTP test

The first local request was made from inside the Ubuntu guest:

```bash
curl -I http://127.0.0.1
```

The response was:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 615
```

Other headers were also returned, including a date, last-modified timestamp, ETag, keep-alive connection information, and byte-range support.

### Understanding the response

- `HTTP/1.1` identifies the HTTP protocol version used in the response.
- `200 OK` indicates that the request succeeded.
- `Server` identifies the server software in the response.
- `Content-Type: text/html` identifies the response body as HTML.
- `Content-Length: 615` was the length of the original default welcome page at that stage.
- `curl -I` sends a HEAD request, which asks for response headers without retrieving the normal response body.

The initial body was inspected with:

```bash
curl http://127.0.0.1
```

It returned the default Ubuntu Nginx welcome-page HTML.

## 7. Nginx listening on port 80

The listener was checked with:

```bash
sudo ss -tulpn | grep ':80'
```

Nginx was shown listening on:

```text
0.0.0.0:80
[::]:80
```

A later TCP-only check was:

```bash
sudo ss -ltnp | grep ':80'
```

The recorded output was:

```text
LISTEN 0      511          0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=1267,fd=5),("nginx",pid=1266,fd=5),("nginx",pid=1263,fd=5))
LISTEN 0      511             [::]:80           [::]:*    users:(("nginx",pid=1267,fd=6),("nginx",pid=1266,fd=6),("nginx",pid=1263,fd=6))
```

### Interpreting the addresses

- `0.0.0.0:80` means Nginx is listening on TCP port 80 on all guest IPv4 interfaces.
- `[::]:80` means it is listening on TCP port 80 on the IPv6 wildcard address.
- `LISTEN` is the TCP socket state.
- `511` is the reported listen backlog value.
- The process list associates the listening socket with the Nginx master and worker processes.

A wildcard listener does not automatically mean the service is exposed to the public internet. Network reachability also depends on the firewall, NAT, routing, and any upstream network controls.

## 8. Understanding the Nginx configuration layout

The configuration directory was inspected:

```bash
ls -l /etc/nginx/
```

The listing included:

- `conf.d`
- `modules-available`
- `modules-enabled`
- `sites-available`
- `sites-enabled`
- `snippets`
- `nginx.conf`
- Other supporting configuration files

The enabled site was inspected:

```bash
ls -l /etc/nginx/sites-enabled/
```

Recorded result:

```text
total 0
lrwxrwxrwx 1 root root 34 Nov 27 14:07 default -> /etc/nginx/sites-available/default
```

The `default` entry in `sites-enabled` is a symbolic link to the actual site configuration in `sites-available`.

This is a common Debian/Ubuntu packaging arrangement:

- `sites-available` stores site configuration files.
- `sites-enabled` contains links to the site configurations that should be loaded.

The default site configuration was read:

```bash
cat /etc/nginx/sites-available/default
```

Important directives in the active server block included:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Important directives

- `server { ... }` defines a virtual server configuration.
- `listen 80` configures an IPv4 TCP listener on port 80.
- `listen [::]:80` configures an IPv6 listener on port 80.
- `default_server` makes this server block the default for the relevant listening address and port when no other server block is selected.
- `root /var/www/html` identifies the document root used to resolve request paths in this location context.
- `index ...` lists candidate index files, in order.
- `server_name _` is a conventional placeholder name in the packaged default configuration. The underscore is not, by itself, a special wildcard instruction.
- `location /` applies the location rules to requests under `/`.
- `try_files $uri $uri/ =404` checks for the requested file and then directory; if neither is found, Nginx returns a 404 response.

The default configuration also contained commented examples for SSL, PHP, and other virtual hosts. They were not enabled or modified during this exercise.

## 9. Understanding the document root and default page

The document root was inspected:

```bash
ls -l /var/www/html
```

Recorded initial result:

```text
total 4
-rw-r--r-- 1 root root 615 Nov 27 14:07 index.nginx-debian.html
```

The original default page was inspected with:

```bash
stat /var/www/html/index.nginx-debian.html
```

The recorded metadata showed:

- Owner: `root`
- Group: `root`
- Permissions: `0644` (`-rw-r--r--`)
- Size: 615 bytes
- One hard link

### Why the index order matters

The active configuration listed:

```nginx
index index.html index.htm index.nginx-debian.html;
```

Nginx checks the index names in order. When we later created `/var/www/html/index.html`, it became the page returned for a request to `/`, ahead of the original `index.nginx-debian.html` page.

This allowed us to publish our own page without deleting the original welcome page or changing the Nginx configuration.

## 10. VirtualBox NAT port forwarding

The user wanted to access the web server from the Windows host, similarly to the existing SSH port-forwarding arrangement.

A VirtualBox NAT forwarding rule was added with these values:

| Setting | Value |
|---|---|
| Name | `Nginx-HTTP` |
| Protocol | TCP |
| Host IP | `127.0.0.1` |
| Host port | `8080` |
| Guest IP | `10.0.2.15` |
| Guest port | `80` |

The mapping is:

```text
Windows host 127.0.0.1:8080
        |
        | VirtualBox NAT port forwarding
        v
Ubuntu guest 10.0.2.15:80
        |
        v
Nginx
```

The existing SSH forwarding used host TCP port 2222 to guest TCP port 22.

### Why the guest IP was specified

The HTTP forwarding rule explicitly targets `10.0.2.15`. The existing SSH rule had a blank guest IP and still worked. In a VirtualBox NAT forwarding rule, leaving the guest IP blank allows VirtualBox to use the guest address associated with that NAT context. Specifying the guest address makes the intended destination explicit, but the rule may need updating if that address changes.

### Host loopback binding

The host IP was set to `127.0.0.1`, the Windows host's loopback address. The browser test therefore used:

```text
http://127.0.0.1:8080
```

This is a host-local access path. It is different from binding the host forwarding rule to all host interfaces.

## 11. Restricting HTTP with UFW

Before the HTTP rule was added, UFW was active and allowed SSH. The planned HTTP rule restricted access to the VirtualBox NAT gateway source address.

The command used was:

```bash
sudo ufw allow from 10.0.2.2 to any port 80 proto tcp
```

The verified status showed:

```text
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
80/tcp                     ALLOW       10.0.2.2
OpenSSH (v6)               ALLOW       Anywhere (v6)
```

The verbose status was:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
80/tcp                     ALLOW IN    10.0.2.2
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
```

### Understanding the rule

- `allow` creates an allow rule.
- `from 10.0.2.2` restricts the rule to packets whose source address is the VirtualBox NAT gateway.
- `to any` applies the rule to any local destination address on the guest.
- `port 80` selects the HTTP destination port.
- `proto tcp` restricts the rule to TCP.

The default incoming policy remained `deny`. The HTTP allowance did not replace the SSH rule.

### Important distinction

The source address observed by the guest for host-forwarded browser requests was `10.0.2.2`. This is why the rule used that address. Firewall rules should be based on observed and understood traffic paths, not guessed source addresses.

## 12. Testing from the Windows browser

The user opened:

```text
http://127.0.0.1:8080
```

The browser displayed the Nginx welcome page successfully.

This confirmed that the following pieces were working together:

1. Nginx was running.
2. Nginx was listening on guest TCP port 80.
3. VirtualBox forwarded host port 8080 to guest port 80.
4. UFW permitted the forwarded connection from `10.0.2.2`.
5. Nginx returned the requested webpage.

## 13. Creating the custom HTML page

The default welcome page was preserved. A new file was created at:

```text
/var/www/html/index.html
```

The command used was:

```bash
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Atlas Lab Web Server</title>
</head>
<body>
    <h1>My Nginx Web Server</h1>
    <p>This page is hosted on my Ubuntu Server cybersecurity lab.</p>
    <p>Nginx is serving my own HTML content successfully.</p>
</body>
</html>
EOF
```

### Understanding the command

- `sudo` runs the `tee` process with elevated privileges so it can write into `/var/www/html`.
- `tee` reads standard input and writes it to the named file.
- `> /dev/null` discards the copy that `tee` would otherwise print to the terminal.
- `<<'EOF'` starts a quoted here-document. The shell passes the content literally until the closing `EOF`.
- The quoted delimiter prevents shell expansion of variables and command substitutions inside the HTML.

The file was verified:

```bash
ls -l /var/www/html/index.html
```

Recorded result:

```text
-rw-r--r-- 1 root root 303 Nov 27 15:43 /var/www/html/index.html
```

The contents were read back and matched the HTML shown above.

### Why the permissions are appropriate

`-rw-r--r--` is mode `644`:

- Owner (`root`): read and write.
- Group (`root`): read.
- Others: read.

The Nginx worker account needs to read a static HTML file. It does not need to own or modify the file.

The parent directory was inspected:

```bash
ls -ld /var/www/html
```

Recorded result:

```text
drwxr-xr-x 2 root root 4096 Nov 27 15:43 /var/www/html
```

The directory mode `755` permits traversal and reading by other users while only the owner can modify directory entries.

## 14. Verifying the custom page

The local response body was requested:

```bash
curl http://127.0.0.1
```

It returned the custom HTML content.

The Windows browser was refreshed at `http://127.0.0.1:8080` and displayed the custom heading:

```text
My Nginx Web Server
```

The page was therefore served through the same host-to-guest forwarding path after the custom index file was added.

## 15. Access logs

The access log was inspected with:

```bash
sudo tail -n 10 /var/log/nginx/access.log
```

The captured entries included:

```text
127.0.0.1 - - [27/Nov/2026:14:25:31 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.5.0"
127.0.0.1 - - [27/Nov/2026:14:27:35 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.5.0"
10.0.2.2 - - [27/Nov/2026:15:04:01 +0000] "GET / HTTP/1.1" 200 409 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0"
10.0.2.2 - - [27/Nov/2026:15:04:03 +0000] "GET /favicon.ico HTTP/1.1" 404 196 "http://127.0.0.1:8080/" "Mozilla/5.0 ..."
127.0.0.1 - - [27/Nov/2026:15:46:57 +0000] "GET / HTTP/1.1" 200 303 "-" "curl/8.5.0"
10.0.2.2 - - [27/Nov/2026:15:47:31 +0000] "GET / HTTP/1.1" 200 238 "-" "Mozilla/5.0 ..."
```

The browser user-agent string was shortened in some displayed output. The full log entries contained the browser identification details.

### Access-log fields

A typical combined-format access log entry contains:

1. Client address.
2. Remote identity field, often `-`.
3. Authenticated user field, often `-`.
4. Timestamp.
5. Request line, including method, path, and protocol.
6. HTTP status code.
7. Response body size in bytes.
8. Referrer.
9. User-agent string.

### Observations

- `127.0.0.1` represented requests made locally from the Ubuntu guest.
- `10.0.2.2` represented browser traffic arriving through the VirtualBox NAT forwarding path.
- `HEAD /` returned status `200`.
- `GET /` returned status `200`.
- The browser requested `/favicon.ico`; because no favicon was created, that request returned `404`. This was harmless for the page itself.

The logged response byte count can differ between requests depending on the response and request handling. Do not infer a fault from a byte-count difference alone; correlate the request, status, headers, and actual content.

## 16. Error logs

The error log was inspected with:

```bash
sudo tail -n 10 /var/log/nginx/error.log
```

The captured output was:

```text
2026/11/27 14:07:42 [notice] 1263#1263: using inherited sockets from "5;6;"
```

This was a `[notice]` message, not an error report. It described Nginx using inherited sockets during startup under its service manager.

The output did not show an application error.

## 17. Deliberately requesting a missing page

A nonexistent path was requested:

```bash
curl -l http://127.0.0.1/does-not-exist.html
```

The lowercase `-l` option was used in the exercise; it is not the same as uppercase `-I`. The response body contained an Nginx `404 Not Found` page.

The access log later confirmed:

```text
127.0.0.1 - - [27/Nov/2026:16:01:44 +0000] "GET /does-not-exist.html HTTP/1.1" 404 162 "-" "curl/8.5.0"
127.0.0.1 - - [27/Nov/2026:16:02:53 +0000] "HEAD /does-not-exist.html HTTP/1.1" 404 0 "-" "curl/8.5.0"
```

### Why Nginx returned 404

The active location rule was:

```nginx
try_files $uri $uri/ =404;
```

Nginx checked whether the requested file or directory existed. Since the requested path was not found, it returned HTTP status `404`.

A 404 response is not necessarily evidence that Nginx is broken. It can be the correct response when a client requests a resource that does not exist.

## 18. Inspecting the Nginx build

The build information was checked with:

```bash
nginx -V
```

The captured output identified:

```text
nginx version: nginx/1.24.0 (Ubuntu)
built with OpenSSL 3.0.13 30 Jan 2024
TLS SNI support enabled
```

It also listed build configuration paths and compiled modules, including:

```text
--conf-path=/etc/nginx/nginx.conf
--http-log-path=/var/log/nginx/access.log
--error-log-path=stderr
--pid-path=/run/nginx.pid
--with-http_ssl_module
--with-http_stub_status_module
--with-http_realip_module
```

`nginx -V` reports version and build-time options. It does not mean every compiled module is configured or actively used.

The build information also showed that the default error log destination at build time was standard error; the loaded Ubuntu configuration explicitly set the error log to `/var/log/nginx/error.log`.

## 19. Testing and dumping the active configuration

The configuration syntax was tested:

```bash
sudo nginx -t
```

Captured output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

The full loaded configuration was inspected:

```bash
sudo nginx -T
```

The command first reported that the configuration syntax was okay and the test was successful. It then printed the main configuration and included files.

Important directives in `/etc/nginx/nginx.conf` included:

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf;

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

### Main configuration concepts

- `user www-data` sets the account used by Nginx worker processes.
- `worker_processes auto` lets Nginx determine a worker-process count based on available CPU resources.
- `pid /run/nginx.pid` identifies the PID file location.
- `error_log` sets the error-log destination.
- `include` loads additional configuration files.
- `worker_connections 768` sets the maximum number of simultaneous connections a worker process can open, subject to other limits. It is not a promise that the server can serve exactly 768 users.
- `sendfile on` enables the use of the operating system's `sendfile` mechanism for file delivery where applicable.
- `tcp_nopush on` adjusts TCP packet behavior in conjunction with sendfile on supported platforms.
- `mime.types` maps file extensions to MIME content types.
- `default_type application/octet-stream` is the fallback type when a more specific type is not found.
- `ssl_protocols` lists configured protocol versions for TLS-enabled server contexts. The presence of a directive does not mean this lab's HTTP site was serving HTTPS.
- `access_log` sets the access log.
- `gzip on` enables response compression where applicable.
- The `include` directives load additional configuration fragments and enabled site files.

The active default site still used `/var/www/html` as its root and the `index` order described earlier. No Nginx configuration changes were made during this lesson.

**Security note:** Review `nginx -T` output before sharing it publicly. A full configuration dump can reveal filesystem paths, hostnames, upstream services, and other operational details.

## 20. Process architecture

The process list was inspected:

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

The master process ran as `root`. It manages the Nginx process lifecycle and coordinates worker processes. It also handles operations such as reading configuration and managing listening sockets.

### Worker processes

The worker processes ran as `www-data`. They handle incoming client requests and serve content.

Running request-handling workers as a less-privileged account is an important privilege-separation measure. The worker account does not need unrestricted root privileges to read static website files.

## 21. Verifying access as the worker account

The file permissions were not judged only by looking at `ls`. The actual worker account was used to test readability:

```bash
sudo -u www-data cat /var/www/html/index.html
```

The command successfully printed the complete custom HTML page.

This demonstrated that `www-data` could read the page. It did not need write access to the file.

The resulting ownership and permission arrangement was:

- File owner: `root`
- File group: `root`
- Mode: `644`
- Web server worker account: `www-data`
- Required access for this static page: read

This is an example of the principle of least privilege: grant the service only the access it needs to perform its task.

## 22. HTTP response headers after publishing the custom page

The headers were checked again:

```bash
curl -I http://127.0.0.1
```

Captured response:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Fri, 27 Nov 2026 16:19:38 GMT
Content-Type: text/html
Content-Length: 303
Last-Modified: Fri, 27 Nov 2026 15:43:20 GMT
Connection: keep-alive
ETag: "6b09a518-12f"
Accept-Ranges: bytes
```

### Interpreting the headers

- `200 OK`: Nginx successfully handled the request.
- `Server`: identifies the Nginx version string returned by the server.
- `Date`: response generation time.
- `Content-Type`: the body is HTML.
- `Content-Length: 303`: the response body length was 303 bytes, matching the recorded custom HTML file size.
- `Last-Modified`: timestamp associated with the served file.
- `Connection: keep-alive`: the connection may be reused rather than closed immediately after this response.
- `ETag`: an entity tag used for cache validation.
- `Accept-Ranges: bytes`: indicates support for byte-range requests.

## 23. Understanding TCP connections and HTTP keep-alive

The user asked whether a connection to the web server could remain established in a way similar to an SSH session.

The distinction is important:

- SSH is an interactive remote-access protocol that can maintain a session for commands and terminal input/output.
- HTTP is an application protocol used for requests and responses.
- HTTP keep-alive allows a TCP connection to be reused for more than one HTTP request, subject to protocol version, server settings, client behavior, and connection timeouts.
- A reusable HTTP connection is not the same thing as an interactive shell session.

A test was performed with:

```bash
curl -v --limit-rate 1k http://127.0.0.1/
```

The verbose output showed a successful connection to `127.0.0.1:80`, an HTTP GET request, an HTTP `200 OK` response, and the response header `Connection: keep-alive`. Curl reported:

```text
* Connection #0 to host 127.0.0.1 left intact
```

The response was too small and completed too quickly to reliably observe the connection in a later `ss` snapshot.

A subsequent:

```bash
sudo ss -tnp
```

showed two established SSH connections to guest TCP port 22. The second SSH connection was associated with the additional terminal session; the short HTTP exchange had already completed.

### Deferred practical exercise

A deliberately long-lived HTTP connection demonstration was proposed, but the user chose to defer it until a later lesson when Nginx is revisited.

**No temporary Nginx configuration, delayed endpoint, or special connection-holding route was created.** This remains a planned future exercise.

## 24. Final network and firewall interpretation

The completed request path was:

```text
Windows browser
    |
    | HTTP request to 127.0.0.1:8080
    v
Windows host loopback
    |
    | VirtualBox NAT forwarding
    v
Ubuntu guest 10.0.2.15:80
    |
    | UFW permits TCP/80 from 10.0.2.2
    v
Nginx listening on TCP port 80
    |
    | Resolves / to the configured index file
    v
/var/www/html/index.html
    |
    | HTTP response
    v
Windows browser renders the HTML
```

The user correctly summarized the essential sequence during the final recap: the browser sends a request to the host's local port 8080; VirtualBox forwards it to port 80 on the guest; UFW permits the expected NAT-gateway source; Nginx accepts the connection and returns the HTML.

One refinement is that the TCP connection is established before the HTTP request and response are exchanged. Nginx then resolves the requested path to the configured index file and sends the response.

## 25. Troubleshooting lessons

### A. Separate the network layers

If the browser cannot reach the page, check each layer rather than changing several settings at once:

1. Is the Nginx service active?
2. Is Nginx listening on guest TCP port 80?
3. Does `curl http://127.0.0.1` work inside the guest?
4. Is the VirtualBox host-to-guest forwarding rule correct?
5. Does UFW allow the actual source address and destination port?
6. Does the Windows browser use the correct host address and port?

### B. Use logs to distinguish success and failure

The access log records requests and status codes. The error log provides operational diagnostics. A `404` in the access log can be a normal response to a nonexistent path rather than a server malfunction.

### C. Test permissions as the service account

A file appearing in `ls` does not prove the worker account can read it. Testing with `sudo -u www-data cat ...` directly checks the relevant account's access.

### D. Validate configuration before applying changes

`sudo nginx -t` checks configuration syntax. If a future lesson changes Nginx configuration, test it before reloading or restarting the service. This lesson did not require a configuration edit.

### E. Avoid unnecessary changes

The custom page was deployed by adding `index.html` to the existing document root. The default site configuration and original welcome file were preserved. No temporary connection endpoint was created.

## 26. Security implications

### Service privilege separation

The Nginx master process ran as root while workers ran as `www-data`. The worker account's access to the website was verified. Keeping static content owned by root and non-writable by the worker reduces the impact of a compromised worker process.

### Firewall scope

The HTTP rule allowed connections from the VirtualBox NAT gateway rather than permitting HTTP from every source. The default incoming policy remained deny. The SSH rule was retained to avoid disrupting administration.

### NAT is not a substitute for host security

The host forwarding rule bound to `127.0.0.1`, and the guest firewall restricted HTTP source traffic. These controls reduced exposure in this lab. They do not remove the need to understand the host firewall, guest firewall, and any network path that could reach the service.

### Plain HTTP

The lab served content over HTTP, not HTTPS. HTTP does not encrypt the request or response. Do not use this configuration as a production deployment for sensitive data.

### Configuration disclosure

Full configuration output can expose implementation details. Review it before publishing logs or screenshots outside the private lab repository.

## 27. Rebuild and repeat reference

The repository's practical files are stored under:

```text
labs/linux/web-servers/nginx/
├── README.md
└── html/
    └── index.html
```

The `html/index.html` file is the source copy of the webpage used in the lab.

From the Windows repository root, copy it to the guest's temporary directory using the existing SSH forward:

```powershell
scp -P 2222 .\labs\linux\web-servers\nginx\html\index.html atlas_admin@127.0.0.1:/tmp/index.html
```

Then deploy it on Ubuntu:

```bash
sudo install -o root -g root -m 644 /tmp/index.html /var/www/html/index.html
```

Verify:

```bash
sudo -u www-data cat /var/www/html/index.html
curl -I http://127.0.0.1
```

From Windows, visit:

```text
http://127.0.0.1:8080
```

These steps assume Nginx, the VirtualBox forwarding rule, and the UFW allowance remain configured as they were at the end of the lab. If rebuilding on a different VM or after dismantling the setup, inspect the current state first rather than assuming those settings still exist.

## 28. Cleanup

To remove only the custom page from the Ubuntu guest:

```bash
sudo rm /var/www/html/index.html
```

The original `/var/www/html/index.nginx-debian.html` file was preserved during the lesson. If it is still present, Nginx can use it as the next configured index file.

This cleanup command does not:

- Uninstall Nginx.
- Remove the UFW HTTP rule.
- Remove the VirtualBox NAT forwarding rule.
- Remove the original welcome page.
- Remove unrelated packages.

Those actions are separate and should only be performed after reviewing the consequences. Package autoremove was not performed as part of this lesson.

## 29. Knowledge assessment

The user completed a 10-question multiple-choice assessment and scored **10/10**.

The assessment covered:

- Nginx's role as a web server.
- TCP port 80 and HTTP.
- VirtualBox NAT port forwarding.
- UFW source restrictions.
- Nginx's document root and index-file selection.
- The purpose of access and error logs.
- HTTP status codes.
- Master and worker processes.
- Worker-account file permissions.
- Configuration testing.

The user also completed a final verbal recap of the request path from the Windows browser to the Ubuntu guest and back.

## 30. Phase 5 lesson completion record

The following work was completed:

- [x] Updated the Ubuntu guest and rebooted after the approved package upgrade.
- [x] Installed Nginx.
- [x] Verified the Nginx service.
- [x] Verified the HTTP listener.
- [x] Inspected the default Nginx site configuration.
- [x] Inspected the document root and original welcome page.
- [x] Configured VirtualBox NAT forwarding for host port 8080 to guest port 80.
- [x] Added a source-restricted UFW HTTP allowance.
- [x] Accessed the welcome page from the Windows browser.
- [x] Created and deployed a custom HTML page.
- [x] Verified the custom page locally and from Windows.
- [x] Inspected access and error logs.
- [x] Tested a missing page and interpreted the 404 response.
- [x] Inspected Nginx build information and loaded configuration.
- [x] Inspected master and worker processes.
- [x] Verified static-file readability as `www-data`.
- [x] Completed the 10-question assessment with a score of 10/10.
- [x] Completed the final request-path recap.
- [ ] Perform the deliberately long-lived HTTP connection demonstration — deferred to a later Nginx lesson.
- [ ] Review and commit the Phase 5 lesson and lab files to GitHub.

The practical lesson and assessment are complete. The phase should be marked formally complete in the repository after the documentation and lab assets have been reviewed, committed, and pushed.
