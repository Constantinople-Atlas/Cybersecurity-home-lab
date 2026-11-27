# Nginx Review Questions and Answers

This document contains the answers to the review questions for all seven standalone Nginx lessons in Phase 5.

---

# Lesson 1 — Nginx Installation and Fundamentals

## 1. What is the role of Nginx in this lab?

Nginx acts as a web server. It receives HTTP requests from clients and returns web content, such as HTML pages.

## 2. Which TCP port did the default HTTP service use?

TCP port **80**.

## 3. What does `systemctl is-active nginx` confirm?

It confirms whether systemd considers the Nginx service active and running.

## 4. Why does a listening socket not guarantee remote reachability?

Because firewalls, NAT, routing, and network restrictions can prevent clients from reaching the listening service.

## 5. What does HTTP status `200 OK` mean?

It means the HTTP request was successfully processed.

---

# Lesson 2 — Nginx Configuration and Document Root

## 1. What is the purpose of `sites-available`?

It stores Nginx website configuration files that are available to be enabled.

## 2. What does the symlink in `sites-enabled` point to?

It points to the actual website configuration file inside `/etc/nginx/sites-available/`.

## 3. What is the document root in this lab?

`/var/www/html`

## 4. Why did `index.html` take precedence over the Ubuntu welcome page?

Because the Nginx configuration lists `index.html` before `index.nginx-debian.html`. Nginx checks the filenames in order.

## 5. What does `try_files $uri $uri/ =404` do?

It checks whether the requested file or directory exists. If neither exists, Nginx returns a `404 Not Found` response.

---

# Lesson 3 — VirtualBox NAT and UFW HTTP Access

## 1. What does VirtualBox forward from the host to the guest?

It forwards incoming connections on the configured host IP and port to the specified guest IP and port.

## 2. Why does the browser use port 8080 while Nginx listens on port 80?

Because VirtualBox maps host port `8080` to guest port `80`.

## 3. What source address did the guest observe for forwarded browser requests?

`10.0.2.2`, the VirtualBox NAT gateway address.

## 4. What does the UFW rule restrict?

It permits TCP traffic to guest port 80 only when the source address is `10.0.2.2`.

## 5. Why is `127.0.0.1` significant in the host forwarding rule?

It is the Windows host's loopback address. Binding to it restricts access to the forwarded service through the local host rather than exposing that host port on all network interfaces.

---

# Lesson 4 — Hosting a Custom HTML Page

## 1. Where was the custom page stored?

`/var/www/html/index.html`

## 2. Why did Nginx select `index.html` instead of the original welcome page?

Because `index.html` appears first in the configured index-file list.

## 3. What does file mode `644` allow?

- Owner: read and write.
- Group: read.
- Others: read.

## 4. Why was the file tested as `www-data`?

Because Nginx worker processes run as `www-data`. Testing confirmed that the worker account could read the HTML file.

## 5. Why does the Nginx worker not need write access to this static page?

Because serving a static HTML file only requires reading it. Write access is unnecessary and would increase security risk.

---

# Lesson 5 — HTTP Testing and Nginx Logs

## 1. What is the difference between GET and HEAD?

- `GET` requests a resource and normally returns its response body.
- `HEAD` requests the headers that would accompany a GET response, without returning the normal response body.

## 2. What does HTTP 404 mean?

It means the requested resource could not be found on the server.

## 3. Which log records client requests and status codes?

`/var/log/nginx/access.log`

## 4. Which log provides Nginx diagnostic messages?

`/var/log/nginx/error.log`

## 5. Why was the missing favicon request harmless to the main webpage?

Because the browser requested an optional icon file that did not exist. The main HTML page was still served successfully with HTTP `200 OK`.

---

# Lesson 6 — Nginx Processes, Permissions, and Security

## 1. What is the responsibility of the Nginx master process?

It manages Nginx, reads configuration, manages listening sockets, and controls worker processes.

## 2. Which account ran the worker processes?

`www-data`

## 3. Why does the worker need read access but not write access to a static page?

It needs to read the HTML content to send it to clients. It does not need to modify the file.

## 4. What does `nginx -t` verify?

It checks whether the Nginx configuration syntax is valid and whether the configuration can be tested successfully.

## 5. Why should a full `nginx -T` output be reviewed before public sharing?

Because it can reveal sensitive operational information, including server names, directory paths, network details, and backend configurations.

---

# Lesson 7 — Phase 5 Assessment and Completion

## 1. What is Nginx's role as a web server?

It receives HTTP requests and serves web content to clients.

## 2. Which TCP port did Nginx use for HTTP?

Port `80`.

## 3. What is VirtualBox NAT port forwarding?

It maps a connection arriving at a host IP and port to a specified guest IP and port.

## 4. Why was the UFW HTTP rule restricted to `10.0.2.2`?

Because that was the source address observed by the Ubuntu guest for forwarded HTTP traffic.

## 5. What is Nginx's document root?

`/var/www/html`

## 6. What is the purpose of the Nginx access log?

It records client requests, requested resources, HTTP status codes, response sizes, and other request details.

## 7. What does HTTP 404 mean?

The requested resource was not found.

## 8. What is the difference between the Nginx master and worker processes?

The master manages the server and its workers. The workers handle incoming client requests.

## 9. Why does the Nginx worker need read access to the HTML file?

So it can retrieve the file's contents and send them to the requesting client.

## 10. What does `nginx -t` do?

It checks Nginx configuration syntax before applying configuration changes.

---

# Final Knowledge Check

Answer these five questions without looking at the answers above. They are intended to confirm your understanding of the complete Nginx request path.

1. Why can Nginx be active and listening on port 80 but still be inaccessible from Windows?
2. What is the difference between VirtualBox NAT forwarding and a UFW firewall rule?
3. Why does Nginx run its worker processes as `www-data` instead of root?
4. When a browser requests `/`, how does Nginx decide which HTML file to serve?
5. Explain the complete journey of a request from `http://127.0.0.1:8080` on Windows to the HTML page served by Ubuntu.
