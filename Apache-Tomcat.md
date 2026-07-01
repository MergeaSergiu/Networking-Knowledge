# Apache Tomcat

## First — A Common Point of Confusion

Two different "Apache" products are often mixed up:

- **Apache HTTP Server** (often just "Apache" or `httpd`) — a **web server** that serves static content (mentioned in `Nginx.md`).
- **Apache Tomcat** — a **Java application server** (a *servlet container*). **This document is about Tomcat.**

Both come from the Apache Software Foundation, but they do different jobs.

---

## What is Apache Tomcat?

**Apache Tomcat** is an open-source **Java web application server** — more precisely, a **servlet container** (also called a *web container*).

Its core job: take an HTTP request from a browser, hand it to your **Java code**, and send the Java-generated response back to the browser.

```
   Browser ──HTTP──► Tomcat ──► your Java web app (Servlets / JSP)
                       │
                       └─ runs the Java code, returns HTML/JSON
```

If you've written a Java web application, Tomcat is what actually **runs** it and exposes it over HTTP.

---

## The Key Concept: Static vs. Dynamic Content

This is the heart of why Tomcat exists.

- A plain web server (Nginx, Apache HTTP) is great at serving **static** files — the same HTML/image/CSS for everyone.
- But many sites need **dynamic** content — pages generated *per request*, based on logic, the user, or a database (e.g. "Hello Sergiu, here are *your* orders").

Tomcat runs the **Java program** that generates that dynamic content on the fly.

---

## What "Servlet Container" Means

Two Java terms to know:

- **Servlet** — a Java class that handles HTTP requests and produces responses. The Java way to say "when a request comes to `/login`, run this code."
- **JSP (JavaServer Pages)** — HTML files with embedded Java, for building dynamic pages. (JSPs are compiled into servlets behind the scenes.)

A **servlet container** is the runtime that:
- **Loads and manages** your servlets (their lifecycle: create, run, destroy)
- **Maps URLs** to the right servlet
- Handles the **HTTP** plumbing, threads, and connections
- Manages **sessions** (remembering users across requests)

So Tomcat *is* a servlet container — it provides the environment your servlets live in, so you only write the business logic.

---

## How a Request Flows Through Tomcat

```
  1. Browser requests  http://site.com/app/orders
                │
                ▼
  2. Tomcat's Connector receives the HTTP request (e.g. on port 8080)
                │
                ▼
  3. Tomcat finds the matching web app + servlet for "/orders"
                │
                ▼
  4. The servlet runs your Java code (query DB, build response)
                │
                ▼
  5. Servlet returns HTML/JSON → Tomcat wraps it in an HTTP response
                │
                ▼
  6. Browser receives the page
```

---

## Tomcat's Architecture (Main Components)

Tomcat is organized as nested components:

- **Server** — the whole Tomcat instance.
- **Service** — groups connectors with an engine.
- **Connector** — listens for incoming requests on a port. Two common ones:
  - **HTTP connector** (default port **8080**) — handles browser requests directly.
  - **AJP connector** (port **8009**) — talks to a front-end web server like Apache/Nginx.
- **Engine / Host / Context**:
  - **Engine** — processes the requests.
  - **Host** — a domain name.
  - **Context** — a single web application.

---

## Deploying an App — The WAR File

Java web apps are packaged as a **WAR file** (Web Application Archive) — essentially a `.zip` containing your compiled code, JSPs, libraries, and configuration.

You deploy by dropping `myapp.war` into Tomcat's **`webapps/`** folder. Tomcat automatically unpacks and runs it, making it available at `http://localhost:8080/myapp`.

```
   tomcat/
   └── webapps/
       ├── myapp.war   ← drop your app here
       └── myapp/      ← Tomcat auto-extracts and runs it
```

---

## A Very Common Setup: Tomcat Behind a Reverse Proxy

Tomcat is frequently run **behind a reverse proxy** like Nginx:

```
   Client ──► Nginx ──────────────► Tomcat ──► Java app
              (port 443, HTTPS,        (port 8080,
               static files,            runs the Java code)
               load balancing)
```

- **Nginx** handles HTTPS, serves static files fast, and load-balances.
- **Tomcat** focuses on running the Java application logic.

This ties into your other notes:
- **Reverse Proxy** — Nginx in front of Tomcat is a textbook reverse-proxy setup (see `Reverse-Proxy-vs-Forward-Proxy.md`).
- **Nginx** — the front-end web server / load balancer (see `Nginx.md`).
- **Availability Zones** — you'd run multiple Tomcat instances across AZs, with Nginx load-balancing between them (see `Availability-Zones.md`).

---

## When You'd Use Tomcat

- You're running a **Java web application** (Servlets, JSP, Spring MVC, etc.)
- You need a **lightweight** server — Tomcat is far lighter than full Java EE servers like WildFly or WebSphere
- You're deploying **Spring Boot** apps — Spring Boot **embeds Tomcat** by default, so you often use it without installing it separately
- You need to serve dynamic, per-user content generated by Java code

---

## Tomcat vs. Related Things

| | What it is | Role |
|---|---|---|
| **Apache HTTP Server** | Web server | Serves static content, reverse proxy |
| **Nginx** | Web server / reverse proxy | Static content, load balancing, SSL |
| **Tomcat** | Servlet container | Runs **Java** web apps (dynamic content) |
| **Full app servers** (WildFly, WebSphere) | Java EE servers | Run Java apps + enterprise features (EJB, JMS) |

Tomcat sits between a plain web server and a full Java EE server: more than static serving, lighter than a full enterprise stack.

---

## Quick Summary

- **Apache Tomcat** is a **Java servlet container** — it runs Java web applications and serves their **dynamic** content over HTTP.
- Don't confuse it with **Apache HTTP Server** (a static web server) — different tools, same foundation.
- It manages **servlets** and **JSPs**, handling their lifecycle, URL mapping, sessions, and HTTP.
- Apps are deployed as **WAR files** dropped into the `webapps/` folder; the default port is **8080**.
- It's commonly run **behind Nginx** (reverse proxy) and is **embedded in Spring Boot** by default.
- Lighter than full Java EE servers; ideal for most Java web apps.
