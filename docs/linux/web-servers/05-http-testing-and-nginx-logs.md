# HTTP Testing and Nginx Logs

## Lesson overview

This lesson covers the HTTP tests used in the Nginx lab and how to interpret access-log entries, error-log messages, response headers, and a deliberate 404 response.

## Learning objectives

- Use curl to test HTTP responses.
- Distinguish GET and HEAD requests.
- Interpret common HTTP status codes and response headers.
- Read Nginx access logs and error logs.
- Recognize a normal 404 response for a missing resource.

## 1. Check the response headers

The following command was used:

```bash
curl -I http://127.0.0.1
```

After the custom page was installed, the captured response was:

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

### Header interpretation

- `200 OK`: the request succeeded.
- `Server`: identifies the server software string returned by Nginx.
- `Date`: response generation time.
- `Content-Type`: identifies the response body as HTML.
- `Content-Length`: body length in bytes; it was 303 for the custom page.
- `Last-Modified`: timestamp associated with the served file.
- `Connection: keep-alive`: the connection may be reused for another request, subject to protocol and timeout behavior.
- `ETag`: entity tag used for cache validation.
- `Accept-Ranges: bytes`: indicates byte-range request support.

`curl -I` sends a HEAD request, which asks for headers without retrieving the normal response body.

## 2. Inspect the access log

The access log was read with:

```bash
sudo tail -n 10 /var/log/nginx/access.log
```

Captured entries included:

```text
127.0.0.1 - - [27/Nov/2026:14:25:31 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.5.0"
127.0.0.1 - - [27/Nov/2026:14:27:35 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.5.0"
10.0.2.2 - - [27/Nov/2026:15:04:01 +0000] "GET / HTTP/1.1" 200 409 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0"
10.0.2.2 - - [27/Nov/2026:15:04:03 +0000] "GET /favicon.ico HTTP/1.1" 404 196 "http://127.0.0.1:8080/" "Mozilla/5.0 ..."
127.0.0.1 - - [27/Nov/2026:15:46:57 +0000] "GET / HTTP/1.1" 200 303 "-" "curl/8.5.0"
10.0.2.2 - - [27/Nov/2026:15:47:31 +0000] "GET / HTTP/1.1" 200 238 "-" "Mozilla/5.0 ..."
```

Some user-agent text was shortened in the displayed output.

### Access-log fields

A typical combined-format entry contains:

1. Client address.
2. Remote identity field, often `-`.
3. Authenticated user field, often `-`.
4. Timestamp.
5. Request line: method, path, and protocol.
6. HTTP status code.
7. Response body size in bytes.
8. Referrer.
9. User-agent string.

### Observations

- `127.0.0.1` represented requests made locally from the Ubuntu guest.
- `10.0.2.2` represented browser requests arriving through the VirtualBox NAT forwarding path.
- `HEAD /` returned status `200`.
- `GET /` returned status `200`.
- The browser requested `/favicon.ico`; because no favicon was created, that request returned `404`. The missing favicon did not prevent the webpage from loading.

## 3. Inspect the error log

The error log was inspected:

```bash
sudo tail -n 10 /var/log/nginx/error.log
```

Captured output:

```text
2026/11/27 14:07:42 [notice] 1263#1263: using inherited sockets from "5;6;"
```

This was a `[notice]` message, not an error report. It described Nginx using inherited sockets during startup under its service manager. The captured output did not show an application error.

## 4. Deliberately request a missing page

A nonexistent path was requested:

```bash
curl -l http://127.0.0.1/does-not-exist.html
```

The lowercase `-l` option was used in this exercise; it is not the same as uppercase `-I`. The response body contained an Nginx `404 Not Found` page.

The access log later confirmed:

```text
127.0.0.1 - - [27/Nov/2026:16:01:44 +0000] "GET /does-not-exist.html HTTP/1.1" 404 162 "-" "curl/8.5.0"
127.0.0.1 - - [27/Nov/2026:16:02:53 +0000] "HEAD /does-not-exist.html HTTP/1.1" 404 0 "-" "curl/8.5.0"
```

The active site rule was:

```nginx
try_files $uri $uri/ =404;
```

Nginx checked for the requested file and directory. Since neither existed, it returned 404.

A 404 is not necessarily evidence of a broken server. It can be the correct response when the requested resource does not exist.

## 5. Troubleshooting with logs

When a page fails:

1. Check the exact requested URL and path.
2. Check the HTTP status returned by curl or the browser.
3. Inspect the access log to confirm what Nginx received and returned.
4. Inspect the error log for server-side diagnostics.
5. Check the configured document root, index files, and file permissions before changing configuration.

Do not infer a fault from response byte counts alone. Correlate the request, status, headers, and actual content.

## Review questions

1. What is the difference between GET and HEAD?
2. What does HTTP 404 mean?
3. Which log records client requests and status codes?
4. Which log provides Nginx diagnostic messages?
5. Why was the missing favicon request harmless to the main webpage?
