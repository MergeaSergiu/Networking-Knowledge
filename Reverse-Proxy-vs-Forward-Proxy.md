# Reverse Proxy vs Forward Proxy

## What is a Proxy?

A **proxy** is an intermediary that sits between two parties and passes traffic between them. The single most important question that separates the two types is:

> **Whose side is the proxy on — the client's, or the server's?**

- A **forward proxy** acts on behalf of **clients** — it hides *who is making the request*.
- A **reverse proxy** acts on behalf of **servers** — it hides *which server answers the request*.

---

## Visual Comparison

```
FORWARD PROXY  (sits in front of CLIENTS)
─────────────────────────────────────────
  Client A ─┐
  Client B ─┼──► Forward Proxy ──► Internet ──► Any Website
  Client C ─┘    (represents the clients)
                 the website sees the PROXY, not the clients

REVERSE PROXY  (sits in front of SERVERS)
─────────────────────────────────────────
                              ┌──► Server 1
  Client ──► Internet ──► Reverse Proxy ──► Server 2
                              └──► Server 3
             the client sees the PROXY, not the real servers
```

---

## Forward Proxy

The client is configured to send its requests *through* the proxy. The destination server only ever sees the proxy's IP address — never the real client.

> **Analogy:** ordering through a **personal shopper**. The store knows the shopper came in, but not who they're really buying for.

**Common uses:**
- **Anonymity / privacy** — hide the client's real IP (a VPN is essentially a forward proxy)
- **Bypassing restrictions** — access geo-blocked or filtered content
- **Corporate / school filtering** — route all user traffic through a proxy to block certain sites and log activity
- **Caching** — cache frequently requested external content to save bandwidth

**Who controls it:** usually the **client side** (the user or their organization).

---

## Reverse Proxy

The client just makes a normal request to a website. Behind the scenes, the reverse proxy receives it and decides which backend server should handle it. The client has no idea there are multiple servers — or which one answered.

> **Analogy:** calling a company's **receptionist / switchboard**. You dial one number; they route you to the right department. You never see the internal extensions.

**Common uses:**
- **Load balancing** — spread requests across many backend servers
- **Security** — hide and protect backend servers (they are never directly exposed)
- **SSL/TLS termination** — handle HTTPS in one place
- **Caching & compression** — serve cached responses, compress data
- **Single entry point** — one address for many services (what an API Gateway and Nginx provide)

**Who controls it:** the **server side** (the website / service owner).

---

## Side-by-Side Comparison

| Aspect | Forward Proxy | Reverse Proxy |
|---|---|---|
| Sits in front of | **Clients** | **Servers** |
| Acts on behalf of | The client | The server |
| Hides | The **client's** identity from the server | The **server's** identity/structure from the client |
| Who sets it up | The user / their organization | The website / service owner |
| Client aware of it? | Yes — client is configured to use it | No — looks like a normal website |
| Typical goals | Anonymity, filtering, bypassing blocks | Load balancing, security, caching, SSL |
| Examples | VPNs, corporate web filters, Squid | Nginx, HAProxy, Cloudflare, API Gateways |

---

## The Easiest Way to Remember It

> **Forward proxy = protects / represents the *client*.**
> **Reverse proxy = protects / represents the *server*.**

Both sit in the middle and forward traffic — the difference is purely **which end they are working for**.

---

## Real-World Scenarios

### Forward Proxy Scenarios

**Scenario 1 — Company blocks social media and logs traffic**
A corporation routes all employee internet traffic through a forward proxy. When an employee tries to open `facebook.com`, the proxy checks it against a blocklist and refuses. Every request is logged for compliance.
```
  Employee ──► Corporate Forward Proxy ──► Internet
                  │
                  ├─ allowed?  → forward the request
                  └─ blocked?  → deny + log it
```
*Why a forward proxy:* control and visibility sit on the **client side** — the company decides what its users can reach.

**Scenario 2 — Accessing geo-restricted content**
A user in one country wants to watch a service only available in another. They connect through a forward proxy (or VPN) located in the allowed country. The streaming service sees the proxy's IP, thinks the request is local, and serves the content.
*Why a forward proxy:* it **hides the client's real location/identity** from the destination.

**Scenario 3 — Saving bandwidth in a school**
A school with 1,000 students routes traffic through a caching forward proxy. The first student to open a popular learning site downloads it; the proxy caches it and serves the other 999 from cache — saving bandwidth and speeding things up.

---

### Reverse Proxy Scenarios

**Scenario 1 — Handling a traffic spike (load balancing)**
An e-commerce site expects huge traffic on a sale day. A reverse proxy sits in front of 5 identical app servers and spreads requests across them. If one server crashes, the proxy stops sending it traffic. Customers only ever see one address.
```
                       ┌──► App Server 1
   Shoppers ──► Reverse Proxy ──► App Server 2
                       ├──► App Server 3 ...
                       └──► (skips any unhealthy server)
```
*Why a reverse proxy:* it **distributes load and hides** the pool of servers behind one entry point.

**Scenario 2 — One domain, many microservices**
A site `shop.com` is actually several services. A reverse proxy routes by URL path:
```
  shop.com/products  ──► Products service
  shop.com/cart      ──► Cart service
  shop.com/account   ──► Accounts service
```
*Why a reverse proxy:* it gives clients **one clean address** while routing to different backends (this is exactly the API Gateway pattern).

**Scenario 3 — Centralized HTTPS (SSL termination)**
A company runs 10 internal services. Instead of configuring HTTPS certificates on all 10, they put a reverse proxy in front. It handles all HTTPS encryption/decryption, then talks to the backends over plain HTTP inside the private network.
*Why a reverse proxy:* security work is **done once**, at the edge.

**Scenario 4 — Protecting backends + serving cached content (CDN)**
A reverse proxy like Cloudflare sits in front of a website. It caches static content and serves it from locations near users, absorbs malicious traffic (e.g. DDoS), and never exposes the origin server's real IP.
*Why a reverse proxy:* it **shields and accelerates** the backend.

---

### Quick "Which one do I need?" guide

| If your goal is… | Use a… |
|---|---|
| Hide or control **users/clients** | Forward proxy |
| Bypass geo-blocks / stay anonymous | Forward proxy (or VPN) |
| Filter & log what employees access | Forward proxy |
| Spread traffic across **multiple servers** | Reverse proxy |
| Put **one address** in front of many services | Reverse proxy |
| Handle **HTTPS/SSL** in one place | Reverse proxy |
| **Protect & cache** your backend | Reverse proxy |

---

## How This Connects to Your Other Notes

- **Nginx** — the classic example of a **reverse proxy**; it can also load-balance and terminate SSL (see `Nginx.md`).
- **API Gateway** — a specialized reverse proxy that adds auth, rate limiting, and routing (see `API-Gateway.md`).
- **Availability Zones** — a reverse proxy / load balancer is what distributes traffic across servers in multiple AZs (see `Availability-Zones.md`).

---

## Quick Summary

- A **proxy** is a middleman that forwards traffic; the type depends on **whose side it's on**.
- **Forward proxy** sits in front of **clients**, hides the client, and is used for anonymity, filtering, and bypassing restrictions (e.g. VPNs).
- **Reverse proxy** sits in front of **servers**, hides the backend, and is used for load balancing, security, caching, and SSL (e.g. Nginx, Cloudflare).
- Remember: **forward = for the client, reverse = for the server.**
