# Hosting a Custom HTML Page with Nginx

## Lesson overview

This lesson records how a custom static HTML page was created in the Nginx document root and served without modifying the default Nginx site configuration.

## Learning objectives

- Identify the Nginx document root.
- Create a static HTML file with elevated permissions.
- Understand file ownership and mode `644`.
- Verify readability as the Nginx worker account.
- Confirm that Nginx serves the custom page.

## 1. Confirm the document root

The active default site used:

```nginx
root /var/www/html;
index index.html index.htm index.nginx-debian.html;
```

The original directory contained the Ubuntu welcome page:

```bash
ls -l /var/www/html
```

Initial output:

```text
total 4
-rw-r--r-- 1 root root 615 Nov 27 14:07 index.nginx-debian.html
```

## 2. Create the custom page

The custom page was created at `/var/www/html/index.html`:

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

### Command explanation

- `sudo` runs `tee` with elevated privileges so it can write into the system document root.
- `tee` reads standard input and writes it to the named file.
- `> /dev/null` discards the copy that `tee` would otherwise print to the terminal.
- `<<'EOF'` starts a quoted here-document. The content is passed literally until the closing `EOF`.
- Quoting the delimiter prevents shell variable and command substitution inside the HTML.

## 3. Verify the file and permissions

The file was checked:

```bash
ls -l /var/www/html/index.html
```

Captured output:

```text
-rw-r--r-- 1 root root 303 Nov 27 15:43 /var/www/html/index.html
```

The file is owned by `root:root` and has mode `644`:

- Owner: read and write.
- Group: read.
- Others: read.

The parent directory was inspected:

```bash
ls -ld /var/www/html
```

Captured output:

```text
drwxr-xr-x 2 root root 4096 Nov 27 15:43 /var/www/html
```

Mode `755` permits directory traversal and reading by other users, while only the owner can modify directory entries.

## 4. Test access as the Nginx worker account

The Nginx worker account is `www-data`. Its ability to read the static page was tested directly:

```bash
sudo -u www-data cat /var/www/html/index.html
```

The command successfully printed the complete HTML page.

This is a useful permission test: the worker needs read access to serve a static page. It does not need write access to the page.

## 5. Test the local response

The local page was retrieved:

```bash
curl http://127.0.0.1
```

It returned the custom HTML.

The HTTP headers were also checked:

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

The `Content-Length` of 303 bytes matched the recorded custom file size.

## 6. Test from Windows

The Windows browser was refreshed at:

```text
http://127.0.0.1:8080
```

The custom page appeared with the heading:

```text
My Nginx Web Server
```

Because `index.html` appears before `index.nginx-debian.html` in the configured index list, Nginx selected the custom page for `/`. The original welcome page was preserved.

## Security considerations

- Static content was owned by root.
- The file mode allowed reading but not writing by the Nginx worker account.
- The worker account's access was tested directly.
- No Nginx configuration change was needed to publish the page.
- Avoid making the document root or static content world-writable.

## Review questions

1. Where was the custom page stored?
2. Why did Nginx select `index.html` instead of the original welcome page?
3. What does file mode `644` allow?
4. Why was the file tested as `www-data`?
5. Why does the Nginx worker not need write access to this static page?
