# Availability Zones

## What is an Availability Zone?

An **Availability Zone (AZ)** is one or more **physically separate data centers** within a cloud **Region**, each with its own independent **power, cooling, and networking**. AZs are close enough to each other for fast, low-latency communication, but far enough apart that a physical disaster (fire, flood, power outage) in one won't affect the others.

> **Analogy:** Think of a **Region as a city**, and **Availability Zones as separate buildings** in that city — each on its own power grid and water supply. If one building loses power, the others keep running. You'd never keep both copies of your important documents in the same building; you spread them out so one fire can't destroy everything.

---

## The Hierarchy

```
Cloud Provider (AWS, Azure, GCP, ...)
│
├── Region  (a geographic area, e.g. "Europe - Frankfurt")
│   │
│   ├── Availability Zone A   ┐
│   ├── Availability Zone B   ├── isolated data centers,
│   └── Availability Zone C   ┘   linked by a fast private network
│
└── Region  (another area, e.g. "US East - Virginia")
    ├── AZ A
    ├── AZ B
    └── AZ C
```

- **Region** = a geographic location (a city/area).
- **Availability Zone** = an isolated *failure domain* inside that region.
- A region typically contains **2–6 AZs** (commonly 3).

---

## The Problem It Solves

A single data center is a **single point of failure**. If it loses power, floods, or its network fails, every application running there goes offline.

Availability Zones let you run your application across **multiple isolated locations simultaneously**, so the failure of any one location doesn't take your service down. This is the foundation of **High Availability (HA)** in the cloud.

---

## How It Works in Practice

You deploy your application **across multiple AZs**:

```
        ┌──────── Load Balancer (spans AZs) ────────┐
        │                                            │
   ┌────▼─────┐      ┌──────────┐      ┌─────────────▼┐
   │   AZ-A   │      │   AZ-B   │      │     AZ-C      │
   │  Server  │      │  Server  │      │    Server     │
   │  DB copy │ <--> │  DB copy │ <--> │   DB copy     │
   └──────────┘      └──────────┘      └───────────────┘
```

- A **load balancer** distributes incoming traffic across instances in different AZs.
- Your **database** is replicated across AZs (e.g. a primary in one, a standby in another).
- If **AZ-A** fails, the load balancer routes traffic to AZ-B and AZ-C, and the standby database is promoted. Users barely notice the disruption.

---

## Worked Scenario: An E-Commerce Web App

Let's walk through a realistic setup for an online store called **ShopFast**, deployed across **3 Availability Zones** in a single region. We'll see normal operation, then what happens when a zone fails.

### The Architecture

```
                         Internet
                            │
                ┌───────────▼────────────┐
                │   Load Balancer (LB)    │   spans all 3 AZs
                └──┬──────────┬────────┬──┘
                   │          │        │
        ┌──────────▼──┐ ┌─────▼─────┐ ┌▼───────────┐
        │    AZ-A     │ │   AZ-B    │ │   AZ-C     │
        │             │ │           │ │            │
        │ Web Server  │ │Web Server │ │Web Server  │
        │     #1      │ │    #2     │ │    #3      │
        │             │ │           │ │            │
        │ DB: PRIMARY │ │DB: Standby│ │DB: Standby │
        │  (read+write)│ │ (replica) │ │ (replica)  │
        └──────────────┘ └───────────┘ └────────────┘
              ▲                ▲              ▲
              └──── synchronous replication ──┘
```

**Components:**
- **Load Balancer** — spans all three AZs, distributes incoming traffic.
- **Web/App servers** — one (or more) running in each AZ, all identical.
- **Database** — a **primary** in AZ-A handling reads + writes, with **standby replicas** in AZ-B and AZ-C kept in sync.

### Normal Operation (a customer places an order)

1. A customer opens **shopfast.com**; DNS points them to the **Load Balancer**.
2. The LB picks a healthy web server — say **Web Server #2 in AZ-B** — and forwards the request.
3. Web Server #2 needs to save the order, so it writes to the **PRIMARY database in AZ-A**.
4. The primary **synchronously replicates** that write to the standby replicas in AZ-B and AZ-C, so all three copies match.
5. The response goes back through the LB to the customer. ✅

> Notice the request was served from AZ-B but the write went to the primary in AZ-A — the AZs cooperate over the fast private network.

#### "But if the request hit Web Server #2 in AZ-B, how did the write reach AZ-A?"

This is a common point of confusion. The key: **a web server and a database are separate components**, even when they sit in the same AZ. Web Server #2 is **not** tied to the database copy next to it — it connects to whichever database is the **primary**, over the fast private network between AZs.

The rule that makes this work:

> **Only the PRIMARY database accepts writes. Standby replicas are read-only copies.**

So the standby in AZ-B *cannot* be written to. Every web server — no matter which AZ it's in — sends its writes to the single primary:

```
   Customer
      │
      ▼
 Load Balancer ──► Web Server #2  (in AZ-B)
                        │
                        │  "save this order"
                        │  → connects to the PRIMARY (not the local copy!)
                        ▼
              ┌───────────────────────┐
              │  PRIMARY DB in AZ-A   │  ◄── the write lands here
              └──────────┬────────────┘
                         │ replicates to keep copies in sync
            ┌────────────┴────────────┐
            ▼                         ▼
   Standby in AZ-B            Standby in AZ-C
   (read-only copy)           (read-only copy)
```

| Component | Where it lives | Accepts writes? |
|---|---|---|
| Web Server #2 | AZ-B | N/A — it's a server, not a database |
| Standby replica | AZ-B | ❌ No — read-only |
| **Primary DB** | AZ-A | ✅ Yes — all writes go here |

**The web server's location doesn't decide where writes go — the location of the *primary* does.** The web server uses a connection endpoint (usually a DNS name) that always points to the current primary, wherever it is.

So why keep a standby in AZ-B at all? Two reasons:
- **Reads** — standby replicas can serve read-only queries (e.g. "show the product catalog"), offloading the primary.
- **Failover** — if the primary in AZ-A dies, the standby in AZ-B is **promoted** to primary and *then* starts accepting writes (see the failure scenario below).

#### "How are the primary and standby actually differentiated?"

The databases are **identical software** — "primary" and "standby" are just **roles** assigned to them, not different products. Here's how that role is tracked and discovered.

**1. The role is a label, not a built-in property.** All three instances run the same database software. One is *designated* primary; the others are told "you are standbys — replicate from the primary and stay read-only." This designation is state that **can change** (that's exactly what failover does).

**2. How the databases know who's who** — a coordinating layer tracks the roles, using one of:
- **A cluster manager / orchestrator** — a controller (e.g. AWS RDS's management layer, Patroni for PostgreSQL, a Kubernetes operator) that holds the authoritative answer to "who is primary right now."
- **A consensus protocol** — the nodes themselves *vote* and agree on a leader using algorithms like **Raft** or **Paxos**. The elected leader = primary.

The instances continuously exchange **heartbeats** — small "I'm alive" signals:

```
   Primary (AZ-A)
      │  heartbeat every ~1s
      ├──────────────► Standby (AZ-B)   "primary still alive ✓"
      └──────────────► Standby (AZ-C)   "primary still alive ✓"
```

If the primary's heartbeats **stop**, the others conclude it has failed and trigger **failover** — a standby is promoted.

**3. How the web servers find the primary.** Web servers do **not** hardcode "AZ-A." They connect to a **stable endpoint** that always resolves to the current primary:
- A **DNS name / cluster endpoint** — e.g. `shopfast-db.writer.internal`. During failover this name is **repointed** to the new primary, so the web server keeps using the same name and is automatically directed to the right node.
- There are often two endpoints: a **writer endpoint** (the primary, for writes) and a **reader endpoint** (load-balanced across the read-only standbys).

```
   Web Servers  ──►  "shopfast-db.writer.internal"   (a stable DNS name)
                            │
                            │  resolves to →
                            ▼
                     whichever node is PRIMARY right now
                     (AZ-A today, AZ-B after a failover)
```

**4. What happens to the roles during failover:**

```
 BEFORE failover                AFTER AZ-A dies
 ───────────────                ───────────────
 AZ-A: PRIMARY   ✓              AZ-A: ✗ down
 AZ-B: standby                  AZ-B: PRIMARY   ← promoted by the manager/vote
 AZ-C: standby                  AZ-C: standby (now replicates from AZ-B)

 writer endpoint → AZ-A         writer endpoint → AZ-B (repointed automatically)
```

The cluster manager (or the elected consensus) **promotes** a standby, **repoints the endpoint** to it, and the remaining standbys start replicating from the new primary. The web servers never change their config — they keep hitting the same endpoint name.

> **In short:** primary and standby are the same software in different **roles**. A coordinating layer (a cluster manager, or the nodes voting via Raft/Paxos) tracks who is primary using **heartbeats**, and clients always reach the primary through a **stable endpoint name** that gets repointed during failover.

### Failure Scenario (AZ-A goes down)

Imagine **AZ-A loses power** — taking down Web Server #1 *and* the primary database.

```
        ┌──────────────┐ ┌───────────┐ ┌────────────┐
        │    AZ-A      │ │   AZ-B    │ │   AZ-C     │
        │   ✗ DOWN ✗   │ │Web Server │ │Web Server  │
        │              │ │    #2     │ │    #3      │
        │ (offline)    │ │DB:PRIMARY*│ │DB: Standby │
        └──────────────┘ └─────▲─────┘ └────────────┘
                               │
                    * promoted from standby
```

Here's how the system heals itself:

1. **Web traffic:** The load balancer's **health checks** detect Web Server #1 is unreachable and **stop sending traffic to AZ-A**. All requests now go to Web Servers #2 and #3 in AZ-B and AZ-C. Customers keep browsing — no downtime.
2. **Database failover:** The system detects the primary is gone and **promotes the standby replica in AZ-B to become the new primary**. Because it was kept in sync, **no committed data is lost**.
3. **Result:** After a brief failover (seconds to a minute), ShopFast is fully operational on two AZs. Customers barely notice.

### Recovery

When **AZ-A comes back online**:
- Its web server rejoins the load balancer pool and starts receiving traffic again.
- Its database re-syncs from the current primary and resumes as a standby replica.
- You're back to full 3-AZ redundancy.

### Why This Works

| Without multi-AZ | With multi-AZ (this scenario) |
|---|---|
| One data center failure = **total outage** | One AZ failure = **automatic failover**, service stays up |
| Database loss could mean **lost data** | Synchronous replicas mean **no committed data lost** |
| Manual, slow recovery | Load balancer + DB failover recover **automatically** |

---

## Key Characteristics

| Property | Detail |
|---|---|
| **Isolation** | Independent power, cooling, physical security, and networking |
| **Proximity** | Close enough for **low latency** (typically < 1–2 ms between AZs) |
| **Connectivity** | Linked by high-bandwidth, redundant **private** fiber |
| **Synchronous replication** | Low latency allows near-real-time data syncing across AZs |

---

## Availability Zone vs. Region

| Concern | Multi-AZ (within one region) | Multi-Region |
|---|---|---|
| Protects against | Single data center failure | Entire region / geographic disaster |
| Latency between | Very low (< 2 ms) | Higher (cross-country / ocean) |
| Complexity & cost | Moderate | High |
| Typical use | **High availability** (most apps) | **Disaster recovery**, global low latency, data residency laws |

For most applications, spreading across **multiple AZs within a single region** is the standard, cost-effective way to achieve high availability. **Multi-region** is layered on top when you need disaster recovery, global reach, or legal data-residency compliance.

---

## Benefits

- **High Availability** — survive a data center failure with little or no downtime
- **Fault tolerance** — isolated failure domains contain problems to one zone
- **Low-latency redundancy** — replicate data across zones in near-real-time
- **Scalability** — spread load across more physical capacity

---

## Trade-offs & Things to Watch

- **Cost** — running redundant resources in multiple AZs costs more; **cross-AZ data transfer** is often billed separately.
- **Complexity** — your application and database must be designed to handle failover.
- **Not automatic** — deploying everything into a single AZ gives you none of the benefits. You must *architect* for multi-AZ deployment.

---

## Provider Naming (Same Idea, Different Labels)

| Provider | Term | Example |
|---|---|---|
| **AWS** | Availability Zones | `eu-central-1a`, `eu-central-1b` |
| **Azure** | Availability Zones | Zones 1, 2, 3 within a region |
| **Google Cloud** | Zones | `us-central1-a`, `us-central1-b` |

---

## Quick Summary

- An **Availability Zone** is an isolated data center (or group of them) within a cloud **Region**, with independent power, cooling, and networking.
- A **Region** contains **multiple AZs** (usually 3), connected by fast, low-latency private links.
- Deploying across **multiple AZs** is the standard way to achieve **High Availability** and fault tolerance.
- **Multi-AZ** protects against a data center failure; **Multi-Region** protects against a whole-region disaster.
- The benefits require deliberate design — and come with added **cost** and **complexity**.
