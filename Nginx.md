# Nginx

## What is Nginx?

**Nginx** (pronounced *"engine-x"*) is a high-performance, open-source **web server** — but it's best known as a **Swiss Army knife** of web infrastructure, because it plays several roles:

- **Web server** — serves websites and static files (HTML, CSS, JS, images, video)
- **Reverse proxy** — forwards requests to backend application servers
- **Load balancer** — distributes traffic across multiple servers
- **SSL/TLS terminator, caching layer, and API gateway**

It was created in 2004 to solve the **C10k problem** — handling 10,000+ simultaneous connections, which older servers (like early Apache) struggled with.

---

## Why It's Fast — The Key Idea

This is the most important concept to understand about Nginx.

Older servers used a **process/thread-per-connection** model: every visitor gets a dedicated thread. With thousands of visitors you get thousands of threads, consuming memory and CPU on context-switching.

Nginx uses an **event-driven, asynchronous** model instead:

```
   Old model (e.g. Apache prefork)      Nginx (event-driven)
   ─────────────────────────────       ────────────────────
   Request 1 → Thread 1                  ┌─────────────────┐
   Request 2 → Thread 2                  │  A few worker   │
   Request 3 → Thread 3                  │  processes      │
   ...        ...                        │  handle 1000s   │
   Request N → Thread N  (heavy!)        │  of connections │
                                         │  via an event   │
                                         │  loop (light!)  │
                                         └─────────────────┘
```

A small number of **worker processes** (often one per CPU core) each handle **thousands of connections** using an event loop — never blocking, just reacting to events ("data ready", "connection closed"). This makes Nginx extremely memory-efficient under heavy load.

---

## The Main Roles

### 1. Web server (static content)
Nginx is excellent at serving **static files** — HTML, CSS, JavaScript, images, video — directly from disk, very quickly. A simple website can be hosted with Nginx alone.

### 2. Reverse proxy (its most common role)
A **reverse proxy** sits in front of your application servers and forwards requests to them.

```
   Client ──► Nginx ──────► Your App (Node.js / Python / Java on port 3000)
              (port 80/443)         (hidden from the internet)
```

Why do this?
- Your app server (Node, Django, etc.) stays **hidden and protected**.
- Nginx handles HTTPS, compression, and slow-client connections so your app doesn't have to.
- Nginx can serve static files itself and pass only **dynamic** requests to the app.

> **Forward proxy vs. reverse proxy:** a *forward* proxy sits in front of **clients** (hiding who is making requests, like a VPN). A *reverse* proxy sits in front of **servers** (hiding and protecting the backend). Nginx is typically used as a reverse proxy.

### 3. Load balancer
Nginx can distribute incoming requests across multiple backend servers.

```
                  ┌──► App Server 1
   Client ──► Nginx ──► App Server 2
                  └──► App Server 3
```

Common strategies:
- **Round robin** — each server in turn (the default)
- **Least connections** — send to the server with the fewest active connections
- **IP hash** — the same client always goes to the same server (useful for sessions)

### 4. SSL/TLS termination
Nginx handles HTTPS encryption/decryption in one place, so backend apps can speak plain HTTP internally.

### 5. Caching
Nginx can cache responses so repeated requests are served instantly without bothering the backend.

---

## How It's Configured

Nginx is configured with **text config files** (typically `nginx.conf` and files under `sites-available/`). The structure uses **blocks** (called *contexts*) and **directives**.

A basic web server + reverse proxy:

```nginx
# A "server block" = one website/site
server {
    listen 80;                      # listen on port 80 (HTTP)
    server_name example.com;        # respond to this domain

    # Serve static files from a folder
    location / {
        root /var/www/html;
        index index.html;
    }

    # Forward /api requests to a backend app (reverse proxy)
    location /api/ {
        proxy_pass http://localhost:3000;
    }
}
```

- **`server { }`** — defines a virtual server (one site).
- **`location { }`** — rules for matching URL paths.
- **`listen`, `server_name`, `proxy_pass`** — directives that set behavior.

A load balancer config adds an **`upstream`** block:

```nginx
upstream my_app {
    server 10.0.1.10;     # backend in AZ-A
    server 10.0.1.11;     # backend in AZ-B
    server 10.0.1.12;     # backend in AZ-C
}

server {
    listen 80;
    location / {
        proxy_pass http://my_app;   # balances across the upstream group
    }
}
```

---

## When / Why You'd Use It

- **In front of a web app** (Node, Django, Rails, etc.) as a reverse proxy — the most common setup
- **Serving static sites or assets** very efficiently
- **Load balancing** across multiple app instances or Availability Zones
- **Terminating SSL** and adding security headers
- **Caching** to reduce backend load
- **High-traffic sites** that must handle many concurrent connections cheaply

---

## Nginx vs. Apache

| | Nginx | Apache |
|---|---|---|
| Architecture | Event-driven (async) | Process/thread per connection |
| Static content | Very fast | Slower |
| Under heavy load | Low memory, scales well | Higher memory use |
| Configuration | Centralized config files | Also `.htaccess` per-directory |
| Common role | Reverse proxy / load balancer | Traditional web server |

Both are excellent and are sometimes used **together** (Nginx in front as a reverse proxy, Apache behind it).

---

## How Nginx Connects to Your Other Notes

- **API Gateway** — Nginx is one of the tools used to *build* an API gateway / reverse proxy layer (see `API-Gateway.md`).
- **Availability Zones** — Nginx is often the **load balancer** that distributes traffic across servers in different AZs (the "Load Balancer" box in the AZ scenario could literally be Nginx — see `Availability-Zones.md`).
- **TCP vs UDP** — Nginx mainly handles HTTP/HTTPS over **TCP**, but can also load-balance raw **TCP** and **UDP** traffic (see `TCP-vs-UDP.md`).

---

## Quick Summary

- Nginx is a fast, open-source **web server, reverse proxy, and load balancer**.
- Its speed comes from an **event-driven, asynchronous** architecture (a few workers handle thousands of connections).
- Most common job: a **reverse proxy** in front of application servers, also handling **SSL, caching, and load balancing**.
- Configured via **`server`** and **`location`** blocks, with **`upstream`** for load balancing.
- Pairs naturally with **API Gateways**, **load balancing across Availability Zones**, and runs over **TCP** (with UDP support too).
