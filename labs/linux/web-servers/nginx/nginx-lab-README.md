# Nginx Web Server Lab

## 1. Lab overview

This practical lab documents the deployment of Nginx on the Ubuntu Server virtual machine used in the cybersecurity home lab.

The objectives were to:

- Install and verify Nginx.
- Understand the default Nginx website configuration.
- Serve a custom static HTML page.
- Access the guest web server from the Windows host through VirtualBox NAT port forwarding.
- Restrict HTTP access with UFW.
- Inspect HTTP responses, service processes, listening sockets, and Nginx logs.
- Verify that the Nginx worker account can read the website content.

The detailed lesson, explanations, captured command outputs, troubleshooting, and security discussion are maintained separately in `docs/linux/web-servers/01-nginx-web-server-fundamentals.md`.

## 2. Lab environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Virtualization | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04.5 LTS |
| VM name | `lab-base` |
| Guest username | `atlas_admin` |
| Web server | Nginx 1.24.0 (Ubuntu package) |
| Guest web server port | TCP 80 |
| Guest IPv4 address used in the forwarding rule | `10.0.2.15` |
| VirtualBox NAT gateway | `10.0.2.2` |
| Host URL | `http://127.0.0.1:8080` |
| Nginx document root | `/var/www/html` |
| Custom webpage on guest | `/var/www/html/index.html` |

## 3. Repository contents

```text
labs/
└── linux/
    └── web-servers/
        └── nginx/
            ├── README.md
            └── html/
                └── index.html
```

- `html/index.html` is the custom webpage created and tested during the lab.
- `README.md` describes the practical environment and the main deployment and verification steps.
- The full lesson document is stored separately under `docs/`.

## 4. Network path

The Windows browser reaches Nginx through this path:

1. The browser connects to `127.0.0.1` on host TCP port `8080`.
2. VirtualBox NAT port forwarding maps host TCP port `8080` to guest `10.0.2.15`, TCP port `80`.
3. The guest's UFW firewall evaluates the incoming connection.
4. The UFW rule permits TCP port `80` when the source is `10.0.2.2`, the VirtualBox NAT gateway.
5. Nginx accepts the TCP connection and processes the HTTP request.
6. Nginx selects `/var/www/html/index.html` and returns the HTML response.
7. The browser renders the returned HTML.

## 5. VirtualBox NAT port-forwarding rule

The rule configured for HTTP was:

| Setting | Value |
|---|---|
| Name | `Nginx-HTTP` |
| Protocol | TCP |
| Host IP | `127.0.0.1` |
| Host port | `8080` |
| Guest IP | `10.0.2.15` |
| Guest port | `80` |

The host-side loopback binding means the forwarded service is reached from the Windows host using its own loopback interface. It does not, by itself, make the service available to other devices on the LAN.

The guest IP is explicitly specified in this rule. If the guest's NAT address changes, the forwarding destination may need to be updated.

## 6. UFW firewall rule

The HTTP rule added on Ubuntu was:

```bash
sudo ufw allow from 10.0.2.2 to any port 80 proto tcp
```

The verified UFW status included:

```text
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
80/tcp                     ALLOW       10.0.2.2
OpenSSH (v6)               ALLOW       Anywhere (v6)
```

The verbose status also confirmed:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
```

The HTTP rule is restricted to the VirtualBox NAT gateway source address. The SSH rule was retained so that remote administration remained available.

## 7. Custom webpage

The repository copy of the HTML page is `html/index.html`:

```html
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
```

On the Ubuntu guest, the deployed file was:

```text
/var/www/html/index.html
```

The file was verified as owned by `root:root` with permissions `644` (`-rw-r--r--`). This allows the Nginx worker account to read the file without granting it write access.

## 8. Deploying the repository copy

From the Windows repository root, the existing SSH port-forwarding arrangement can be used to copy the HTML file to the guest's temporary directory:

```powershell
scp -P 2222 .\labs\linux\web-servers\nginx\html\index.html atlas_admin@127.0.0.1:/tmp/index.html
```

Then, in the Ubuntu SSH session, install it into the document root with root ownership and read-only access for non-owner users:

```bash
sudo install -o root -g root -m 644 /tmp/index.html /var/www/html/index.html
```

The `install` command copies the file to the destination while setting the requested owner, group, and mode. This deployment does not require an Nginx configuration change.

## 9. Verification commands

Run these commands on the Ubuntu guest.

### Check the service

```bash
systemctl is-active nginx
systemctl status nginx --no-pager
```

The service was verified as `active (running)`.

### Test Nginx configuration syntax

```bash
sudo nginx -t
```

Captured result:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Test the local HTTP response

```bash
curl -I http://127.0.0.1
```

A successful response was observed:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 303
Connection: keep-alive
```

Other response headers, including `Date`, `Last-Modified`, `ETag`, and `Accept-Ranges`, were also present.

### Check listening sockets

```bash
sudo ss -ltnp | grep ':80'
```

Nginx was listening on `0.0.0.0:80` and `[::]:80`, meaning it had IPv4 and IPv6 listening sockets on the guest.

### Check firewall policy

```bash
sudo ufw status verbose
```

### Check recent access and error logs

```bash
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
```

### Test from Windows

Open this address in the Windows browser:

```text
http://127.0.0.1:8080
```

The custom page was successfully displayed from the Windows host.

## 10. Troubleshooting reference

| Symptom | Useful checks |
|---|---|
| Browser cannot connect | Check the VirtualBox forwarding rule, `systemctl status nginx --no-pager`, `sudo ss -ltnp`, and `sudo ufw status verbose`. |
| Nginx is not active | Inspect `systemctl status nginx --no-pager` and `sudo journalctl -u nginx --no-pager -n 50`. |
| Configuration test fails | Run `sudo nginx -t` and read the reported file and line before making any change. |
| Website returns 404 | Check the requested path, `root` and `index` directives, file existence, and access log. |
| Default welcome page appears | Check whether `/var/www/html/index.html` exists. The configured index order places `index.html` before `index.nginx-debian.html`. |
| Permission-related failure | Inspect directory and file permissions, then test readability as the worker account with `sudo -u www-data cat /var/www/html/index.html`. |
| Unexpected HTTP response | Inspect `/var/log/nginx/access.log` and `/var/log/nginx/error.log`. |

Do not change firewall or Nginx configuration blindly. Identify the failing layer first and make a planned, reversible change only when necessary.

## 11. Security observations

- The Nginx master process ran as `root`; worker processes ran as `www-data`.
- The static HTML file was owned by `root:root` and had mode `644`.
- The `www-data` account successfully read the page. It did not need write permission.
- UFW's default incoming policy was `deny`.
- HTTP access was permitted from the VirtualBox NAT gateway address `10.0.2.2`.
- The VirtualBox host-side forwarding rule bound to `127.0.0.1`.
- Nginx listening on all guest interfaces does not alone mean it is publicly reachable. Reachability also depends on routing, NAT forwarding, and firewall policy.
- The lab used plain HTTP. HTTP does not encrypt application data. This isolated exercise is not a production TLS deployment.
- Review configuration output before sharing it publicly; full configuration dumps can reveal paths, hostnames, upstreams, and other operational details.

## 12. Deferred exercise

A demonstration of a deliberately long-lived HTTP connection is reserved for a later lesson when the Nginx server is revisited.

That exercise was not performed in this lab. No temporary Nginx endpoint or special delay configuration was added.

## 13. Cleanup considerations

The custom webpage can be removed from the guest with:

```bash
sudo rm /var/www/html/index.html
```

This allows the original `index.nginx-debian.html` welcome page to be selected again, provided that original file remains present.

This command does not uninstall Nginx, remove the firewall rule, or remove the VirtualBox forwarding rule. Those are separate changes and should only be made if intentionally dismantling the lab.

Do not run package autoremove or remove unrelated packages as part of this webpage cleanup.
