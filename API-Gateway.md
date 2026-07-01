# API Gateway

## What is an API Gateway?

An **API Gateway** is a server that sits between **clients** (web apps, mobile apps, third-party services) and your **backend services**. It is a single entry point that receives every incoming API request, applies cross-cutting logic (security, routing, limits), forwards the request to the correct backend service, and returns the response to the client.

> **Analogy:** Think of a hotel **front desk**. Guests don't walk into the kitchen, housekeeping, or maintenance directly. They go to the front desk, which authenticates them, routes their request to the right department, and handles billing and information — all from one place. The API Gateway is that front desk for your services.

```
                    ┌─────────────────┐
   Web App   ───┐   │                 │   ┌──> Users Service
   Mobile    ───┼─> │   API Gateway   │───┼──> Orders Service
   3rd Party  ──┘   │                 │   └──> Payments Service
                    └─────────────────┘
                    (auth, routing, rate
                     limiting, caching, logging)
```

---

## The Problem It Solves

In a **microservices** architecture, an application is split into many small, independent services. Without a gateway, every client would have to:

- Know the network address of **every** individual service
- Implement **authentication** separately for each service
- Make **many round-trips** to assemble a single screen of data
- **Break** whenever a service is moved, renamed, split, or scaled

The API Gateway hides all of this complexity behind **one stable entry point**, so clients stay simple and the backend can evolve freely.

---

## Core Responsibilities

| Responsibility | What it does |
|---|---|
| **Routing** | Sends `/users/*` to the Users service, `/orders/*` to the Orders service, etc. |
| **Authentication & Authorization** | Validates API keys, JWT tokens, or OAuth *before* requests reach the backend |
| **Rate limiting / Throttling** | Caps how many requests a client can make (e.g. 1000/min) to prevent abuse |
| **Load balancing** | Distributes traffic across multiple instances of a service |
| **Caching** | Stores and returns repeated responses, reducing backend load |
| **Request/Response transformation** | Reshapes data or converts formats (e.g. XML ↔ JSON) |
| **SSL/TLS termination** | Handles HTTPS encryption/decryption in one place |
| **Logging & Monitoring** | Central point to observe, measure, and analyze all traffic |
| **Aggregation** | Combines results from several services into a single response |

---

## When Is It Used?

**Good fits:**

- **Microservices architectures** — the most common reason; one front door for many services.
- **Public APIs** — when exposing APIs to external developers and you need API keys, quotas, and billing.
- **Mobile/web backends** — to give frontends one clean, optimized entry point (the *Backend for Frontend* pattern).
- **Legacy migration** — put a gateway in front of an old monolith, then gradually move functionality into services behind it (the *Strangler Fig* pattern).
- **Consistent security** — when auth, rate limiting, and logging must be enforced uniformly across all services.

**When you probably don't need one:**

- A small single-service application — a gateway would just add an extra hop and operational overhead with little benefit.

---

## Benefits

| Benefit | Why it matters |
|---|---|
| **Single entry point** | Clients deal with one address instead of dozens |
| **Centralized security** | Authentication & rate-limiting enforced once, consistently |
| **Decoupling** | Backend services can change/split without breaking clients |
| **Reduced client complexity** | Frontends don't orchestrate many separate calls |
| **Cross-cutting concerns in one layer** | Logging, caching, TLS handled centrally |
| **Better performance** | Caching and aggregation reduce client round-trips |

---

## Types & Flavors

### 1. By deployment model
- **Managed / cloud-based** — AWS API Gateway, Azure API Management, Google Cloud API Gateway.
  *Less operational work, scales automatically, pay-per-use.*
- **Self-hosted / open-source** — Kong, NGINX, Tyk, KrakenD.
  *More control and customization, but you operate it yourself.*

### 2. By design pattern
- **Single / general-purpose gateway** — one gateway serving all client types.
- **Backend for Frontend (BFF)** — a separate, tailored gateway per client type (e.g. one for mobile, one for web), each returning exactly the data that client needs.

### 3. Related concept — Service Mesh
- **API Gateway** manages **north–south** traffic (clients ↔ your system).
- **Service Mesh** (e.g. Istio, Linkerd) manages **east–west** traffic (service ↔ service *within* your system).
- They are complementary and often used together in large systems.

---

## Impact & Trade-offs

### Positive impact
- Simpler clients and frontends
- Consistent, centralized security
- Easier scaling and observability
- Freedom to evolve the backend without breaking clients

### Costs & risks (and how to handle them)
| Risk | Mitigation |
|---|---|
| **Single point of failure** — if the gateway is down, everything is unreachable | Deploy it **highly available / redundant** with multiple instances |
| **Added latency** — it's an extra network hop | Usually small; offset by caching and connection reuse |
| **Operational complexity** — one more component to run and secure | Use a managed gateway to offload ops where possible |
| **Potential bottleneck** — must handle total traffic | Scale horizontally; enable caching and load balancing |

**Bottom line:** For microservices and public APIs, the benefits clearly outweigh the costs — *provided* the gateway is designed for high availability so it doesn't become a single point of failure.

---

## Quick Summary

- An API Gateway is a **single entry point** between clients and backend services.
- It centralizes **routing, security, rate limiting, caching, and monitoring**.
- Essential for **microservices** and **public APIs**; overkill for tiny single-service apps.
- Comes as **managed cloud** services or **self-hosted** software; can follow a **single** or **BFF** pattern.
- Biggest watch-out: make it **highly available** so it doesn't become a single point of failure.
