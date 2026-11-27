# Nginx Installation and Fundamentals

## Lesson overview

This lesson introduces Nginx and records its installation and initial verification on the Ubuntu Server virtual machine used in the cybersecurity home lab.

## Learning objectives

- Explain the basic role of a web server.
- Install Nginx using Ubuntu's package manager.
- Check the Nginx systemd service.
- Understand the difference between a running service and a reachable service.
- Identify the HTTP port used by the default Nginx installation.

## Lab environment

| Component | Value |
|---|---|
| Guest OS | Ubuntu Server 24.04.5 LTS |
| VM name | `lab-base` |
| Guest user | `atlas_admin` |
| Web server | Nginx 1.24.0 (Ubuntu) |
| Guest IPv4 | `10.0.2.15` |
| HTTP | TCP port `80` |

The VM has 2 GB RAM, 2 virtual CPUs, and a 25 GB dynamically allocated virtual disk.

## 1. Prepare the operating system

The package index was refreshed:

```bash
sudo apt update
```

The user reviewed and approved the package upgrade:

```bash
sudo apt upgrade
```

The upgrade installed system updates, including a newer kernel, and the VM was rebooted with approval.

After reconnecting, the kernel was checked:

```bash
uname -r
```

Recorded output:

```text
6.8.0-151-generic
```

**Package cleanup note:** The package manager indicated that some older packages could be removed with `apt autoremove`. That command was not run. Review its proposed package list and obtain approval before removing packages.

## 2. Check the baseline network listeners

Before installing Nginx, the guest's listening sockets were inspected:

```bash
sudo ss -tulpn
```

The observed services included SSH on TCP port 22, a local DNS service on port 53, and DHCP client activity on UDP port 68. There was no web server listener on TCP port 80 or 443.

A listening socket means a process has bound a local address and port to receive traffic. A listener alone does not prove that a remote client can reach it; firewall and network configuration also matter.

## 3. Install Nginx

Nginx was installed with:

```bash
sudo apt install nginx
```

The installation completed successfully. The package version was recorded as `nginx 1.24.0-2ubuntu7.21`.

Nginx is web-server software that accepts HTTP requests and returns web content. It can also act as a reverse proxy and perform other network-facing functions. In this lab, it serves a static HTML page.

## 4. Verify the service

The service was inspected:

```bash
systemctl status nginx --no-pager
```

The captured status included:

```text
nginx.service - A high performance web server and a reverse proxy server
Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
Active: active (running) since Fri 2026-11-27 14:07:42 UTC
```

The status also showed a successful configuration test during startup, master PID 1263, and worker PIDs 1266 and 1267.

A concise check was also run:

```bash
systemctl is-active nginx
```

Output:

```text
active
```

`active` means systemd considers the service running. It does not, by itself, prove that a client can reach the web server.

## 5. Check the HTTP listener

The TCP listener was checked with:

```bash
sudo ss -ltnp | grep ':80'
```

Captured output:

```text
LISTEN 0      511          0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=1267,fd=5),("nginx",pid=1266,fd=5),("nginx",pid=1263,fd=5))
LISTEN 0      511             [::]:80           [::]:*    users:(("nginx",pid=1267,fd=6),("nginx",pid=1266,fd=6),("nginx",pid=1263,fd=6))
```

`0.0.0.0:80` indicates an IPv4 wildcard listener; `[::]:80` indicates an IPv6 wildcard listener. Nginx was listening on TCP port 80 on the guest.

A wildcard listener does not automatically mean public exposure. Reachability also depends on routing, NAT, firewall rules, and upstream network controls.

## 6. Make a local HTTP request

The first local request used:

```bash
curl -I http://127.0.0.1
```

The response began:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 615
```

Other headers included a date, last-modified timestamp, ETag, keep-alive information, and byte-range support.

`200 OK` indicates success. `Content-Type: text/html` identifies the response body as HTML. `curl -I` sends a HEAD request and displays response headers without retrieving the normal response body.

The initial body was retrieved with:

```bash
curl http://127.0.0.1
```

It returned the default Ubuntu Nginx welcome-page HTML.

## Key takeaways

- Nginx installed successfully on Ubuntu Server.
- systemd reported the service as active.
- Nginx listened on guest TCP port 80.
- A local HTTP request returned `200 OK`.
- Service status, socket state, and HTTP reachability are related but distinct checks.

## Review questions

1. What is the role of Nginx in this lab?
2. Which TCP port did the default HTTP service use?
3. What does `systemctl is-active nginx` confirm?
4. Why does a listening socket not guarantee remote reachability?
5. What does the HTTP status `200 OK` mean?
