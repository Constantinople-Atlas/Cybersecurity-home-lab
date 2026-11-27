# Phase 5 Assessment and Completion

## Phase overview

**Phase 5 — Linux Network Services and Server Building**

This phase introduced the deployment and verification of an Nginx web server on the Ubuntu Server virtual machine. The practical included a custom static webpage, VirtualBox NAT forwarding, UFW restrictions, HTTP testing, and basic service diagnostics.

## Phase objectives

- Install and verify Nginx.
- Identify the web server's listening port.
- Understand the default site configuration and document root.
- Serve a custom HTML page.
- Reach the guest web server from the Windows host.
- Restrict HTTP access with UFW.
- Inspect HTTP responses and Nginx logs.
- Understand Nginx master/worker processes and static-file permissions.
- Explain the complete browser-to-server request path.

## Assessment result

The user completed a 10-question multiple-choice assessment.

**Recorded result: 10/10.**

The assessment covered:

1. Nginx's role as a web server.
2. TCP port 80 and HTTP.
3. VirtualBox NAT port forwarding.
4. UFW source restrictions.
5. Nginx document root and index-file selection.
6. Access and error logs.
7. HTTP status codes.
8. Master and worker processes.
9. Worker-account file permissions.
10. Configuration testing.

The user also completed a final verbal recap of the request path.

## Final practical recap

The user described the sequence as follows, in substance:

- The browser sends a request to the Windows host's loopback address on port 8080.
- VirtualBox NAT forwards the traffic to port 80 on the Ubuntu guest.
- UFW allows the expected VirtualBox NAT gateway source and blocks other incoming sources under the default incoming-deny policy.
- Nginx receives the connection and serves the HTML page.

The technical refinement is that TCP connection establishment occurs before the HTTP request and response are exchanged. Nginx then resolves `/` to the configured index file and returns the HTML response for the browser to render.

## End-to-end request path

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

## Completion checklist

- [x] Updated the Ubuntu guest and rebooted after the approved package upgrade.
- [x] Installed Nginx.
- [x] Verified the Nginx service.
- [x] Verified the HTTP listener.
- [x] Inspected the default Nginx site configuration.
- [x] Inspected the document root and original welcome page.
- [x] Configured VirtualBox NAT forwarding from host port 8080 to guest port 80.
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
- [ ] Review, commit, and push the Phase 5 lesson and lab files to GitHub.

## Deferred exercise

A deliberately long-lived HTTP connection demonstration remains planned for a later lesson when Nginx is revisited. It was not performed in this phase. No temporary Nginx configuration was introduced for it.

## Repository layout

The intended separation is:

```text
docs/
└── linux/
    └── web-servers/
        ├── 01-nginx-installation-and-fundamentals.md
        ├── 02-nginx-configuration-and-document-root.md
        ├── 03-virtualbox-nat-and-ufw-http-access.md
        ├── 04-hosting-a-custom-html-page.md
        ├── 05-http-testing-and-nginx-logs.md
        ├── 06-nginx-processes-permissions-and-security.md
        └── 07-phase-5-assessment-and-completion.md

labs/
└── linux/
    └── web-servers/
        └── nginx/
            ├── README.md
            └── html/
                └── index.html
```

The documents in `docs/` are individual teaching lessons and assessment records. The practical assets and rebuild reference remain under `labs/`.

## Phase status

The Nginx practical, knowledge assessment, and recap are complete. Formal repository completion remains pending review of the individual Markdown files, Git staging, commit, and push.

Do not mark the phase as pushed or committed until those Git operations have actually succeeded.
