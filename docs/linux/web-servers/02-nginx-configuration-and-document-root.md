# Nginx Configuration and the Document Root

## Lesson overview

This lesson explains the Ubuntu Nginx configuration layout, the enabled default site, the document root, and how Nginx chooses an index file.

## Learning objectives

- Locate the main Nginx configuration directories.
- Explain the `sites-available` and `sites-enabled` relationship.
- Interpret the important directives in the default server block.
- Identify the document root and configured index-file order.
- Explain why adding `index.html` changes the page served at `/`.

## 1. Inspect the configuration directory

The configuration directory was listed:

```bash
ls -l /etc/nginx/
```

The output included `conf.d`, `modules-available`, `modules-enabled`, `sites-available`, `sites-enabled`, `snippets`, and `nginx.conf`, along with supporting configuration files.

## 2. Inspect enabled sites

The enabled-site directory was inspected:

```bash
ls -l /etc/nginx/sites-enabled/
```

Captured output:

```text
total 0
lrwxrwxrwx 1 root root 34 Nov 27 14:07 default -> /etc/nginx/sites-available/default
```

The `default` entry is a symbolic link to the actual file in `sites-available`.

- `sites-available` stores site configuration files.
- `sites-enabled` contains links to configurations that should be loaded.

## 3. Read the default site

The default configuration was read:

```bash
cat /etc/nginx/sites-available/default
```

The important active server block was:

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

### Directive explanations

- `server {}` defines a virtual server configuration.
- `listen 80` configures an IPv4 listener on port 80.
- `listen [::]:80` configures an IPv6 listener on port 80.
- `default_server` makes this server block the default for the relevant address and port when no other server block is selected.
- `root /var/www/html` identifies the document root used to resolve request paths in this location context.
- `index` lists candidate index files in order.
- `server_name _` is a conventional placeholder in the packaged default configuration. The underscore is not, by itself, a special wildcard instruction.
- `location /` applies the location rules to requests under `/`.
- `try_files $uri $uri/ =404` checks for the requested file and then directory; if neither exists, Nginx returns 404.

The file also contained commented examples for SSL, PHP, and other virtual hosts. They were not enabled or modified in this lesson.

## 4. Inspect the document root

The document root was listed:

```bash
ls -l /var/www/html
```

Initial captured output:

```text
total 4
-rw-r--r-- 1 root root 615 Nov 27 14:07 index.nginx-debian.html
```

The original welcome page metadata was inspected with:

```bash
stat /var/www/html/index.nginx-debian.html
```

The recorded metadata showed root ownership, mode `0644`, a size of 615 bytes, and one hard link.

## 5. Understand index-file selection

The configuration listed index files in this order:

```nginx
index index.html index.htm index.nginx-debian.html;
```

When a client requests `/`, Nginx checks the configured index names in order. Once `/var/www/html/index.html` was created later in the practical, it took precedence over `index.nginx-debian.html`.

This allowed the lab to serve a custom homepage without deleting the original welcome page or changing the Nginx configuration.

## Key takeaways

- Ubuntu separates available site files from enabled site links.
- The default site's document root was `/var/www/html`.
- The index directive checks filenames in order.
- The `try_files` rule returns 404 when the requested resource is not found.
- The default configuration was inspected but not changed during the practical.

## Review questions

1. What is the purpose of `sites-available`?
2. What does the symlink in `sites-enabled` point to?
3. What is the document root in this lab?
4. Why did `index.html` take precedence over the Ubuntu welcome page?
5. What does `try_files $uri $uri/ =404` do?
