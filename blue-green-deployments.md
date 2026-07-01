# Blue/Green Deployments

A reference on the blue/green release strategy — what it is, why it works, and
how the traffic-switching mechanism is actually implemented under the hood.

---

## 1. Concept

A **blue/green deployment** runs **two identical production environments** and
keeps only one of them serving live traffic at any moment.

- **Blue** — the currently released version, serving all production traffic.
- **Green** — the new version, deployed in parallel but isolated from real users.

You release by deploying the new build to Green, validating it, and then
**redirecting traffic** from Blue to Green. Because Blue is left intact, a
rollback is just a second redirect back to Blue — no rebuild, no redeploy.

```
Before switch                         After switch
                                      
  Users                                Users
    │                                    │
    ▼                                    ▼
 ┌──────┐   ┌──────┐                ┌──────┐   ┌──────┐
 │ BLUE │   │GREEN │                │ BLUE │   │GREEN │
 │ v1   │◄──│ v2   │                │ v1   │   │ v2   │◄── live
 │ LIVE │   │ idle │                │ warm │   │ LIVE │
 └──────┘   └──────┘                └──────┘   └──────┘
            (validating)            (kept for rollback)
```

### Why use it

| Benefit | Explanation |
|---------|-------------|
| Near-zero downtime | The cutover is a routing change, not a restart |
| Instant rollback | Re-point traffic at Blue; no redeploy required |
| Safe pre-cutover testing | Validate Green in a real prod-like environment |
| Atomic, predictable | The switch is a single reversible operation |

### Main cost

You temporarily run **two full environments**, so you pay for roughly double the
infrastructure during the deployment window. You also need a discipline around
**stateful concerns** (databases, sessions) — covered in §5.

---

## 2. How the switch actually works (internal mechanism)

The "magic" of blue/green is entirely in **how traffic is routed and re-routed**.
The deployment artifact is boring; the routing layer is where the mechanism lives.
There are three common implementation layers, in increasing order of precision and
speed of rollback.

### 2.1 Load-balancer / target-group switching (most common)

Modern load balancers (AWS ALB/NLB, NGINX, Envoy, HAProxy) separate **what the
client connects to** (a *listener* on a port) from **where requests are sent**
(a *target group* / *backend pool* / *upstream*).

```
            ┌──────────────────────────────────────┐
  Client ─► │ Listener (e.g. :443)                  │
            │   rule: forward → <active target grp> │
            └───────────────────┬──────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                                ▼
 ┌────────────────────┐                       ┌────────────────────┐
 │ Target Group BLUE  │                       │ Target Group GREEN │
 │  registered hosts: │                       │  registered hosts: │
 │   10.0.1.11:8080   │                       │   10.0.2.21:8080   │
 │   10.0.1.12:8080   │                       │   10.0.2.22:8080   │
 │  health: passing   │                       │  health: passing   │
 └────────────────────┘                       └────────────────────┘
```

**The cutover is a metadata update**, not a data-plane migration:

1. Green hosts are registered into the **Green target group**.
2. The load balancer **health-checks** Green hosts (e.g. `GET /healthz` every
   few seconds). They only become *eligible* targets after passing N consecutive
   checks.
3. The operator updates the **listener rule** to forward to the Green target
   group instead of Blue. Internally this rewrites the forwarding entry in the
   load balancer's routing table.
4. **New connections** are now hashed/balanced onto Green's registered hosts.
   **Existing in-flight connections** to Blue are *not* killed — see connection
   draining (§2.4).

Because step 3 only flips a pointer, it propagates across the load balancer's
nodes in seconds and is fully reversible by flipping the pointer back.

### 2.2 DNS-level switching (coarsest)

Here the two environments have separate endpoints (separate load balancers or
IPs), and you switch by updating a **DNS record** (e.g. a Route 53 record, or a
weighted/failover record set) to resolve to Green instead of Blue.

```
 example.com  A/ALIAS ─► blue-lb.example.net    (before)
 example.com  A/ALIAS ─► green-lb.example.net   (after)
```

**Internal caveat — TTL and caching.** DNS answers are cached by resolvers and
clients for the record's **TTL**. Even with a low TTL (e.g. 60s), some clients
ignore it or cache longer, so:

- The cutover is **not atomic** — traffic bleeds over gradually.
- Rollback is **slow** for the same reason (the old answer is still cached).

This is why load-balancer switching (§2.1) is preferred when available — the LB
is a single authoritative routing point, so there's no cache to wait out.

### 2.3 Service-mesh / weighted routing (most precise)

In a mesh (Envoy/Istio, Linkerd, App Mesh) or via a proxy that supports
**weighted upstreams**, routing is expressed as percentages:

```
route example-svc:
  - destination: blue   weight: 100
  - destination: green  weight: 0       ← flip to 0/100 to cut over
```

The proxy's data plane reads these weights and uses a **weighted random / smooth
weighted round-robin** algorithm per request. Setting Green to 100% is the
cutover; this is also what enables **canary** (see §6) — you ramp 0 → 10 → 50 →
100 instead of flipping all at once.

### 2.4 Connection draining (graceful cutover)

A correct cutover must not chop existing requests in half. Load balancers handle
this with **connection draining** (AWS calls it *deregistration delay*):

1. When Blue is removed from rotation, it's marked **`draining`**, not deleted.
2. **No new connections** are routed to Blue.
3. **Existing connections** are allowed to complete, up to a timeout
   (e.g. 30–300s).
4. After the timeout (or once connections finish), Blue hosts are fully
   deregistered.

```
state of a Blue host during cutover:

  in-service ──► draining ──────────► deregistered
                 │  ▲                     
   new conns ────┘  │ existing conns finish (or timeout)
   rejected         │
```

This is why blue/green achieves near-zero downtime: the switch is graceful at
the connection level, not a hard kill.

### 2.5 Health checks as the gate

Health checks are the safety interlock for the whole mechanism. A target group
will not send traffic to a host until it passes its health check, and will pull
a host that starts failing. Typical knobs:

| Setting | Meaning |
|---------|---------|
| Path / protocol | e.g. `GET /healthz` over HTTP |
| Interval | How often to probe (e.g. every 10s) |
| Healthy threshold | Consecutive passes to mark "healthy" (e.g. 3) |
| Unhealthy threshold | Consecutive fails to mark "unhealthy" (e.g. 2) |
| Timeout | Max time to wait for a probe response |

Green must be **fully healthy before** the listener is flipped; many automated
systems also keep watching health (and metrics) *after* the flip and auto-roll
back on failure (§4).

---

## 3. The deployment sequence, end to end

```
1. Blue is live (v1), serving 100% traffic.
2. Provision Green environment (v2) — identical infra, new build.
3. Register Green behind the LB in a separate target group (no live traffic yet).
4. Health checks + smoke tests run against Green via a test listener/endpoint.
5. ── CUTOVER ── flip the listener/weight/DNS from Blue to Green.
6. Watch metrics during a "bake" window; Blue stays warm.
7a. Healthy → deregister/decommission Blue (or keep as next deploy's Green).
7b. Unhealthy → flip back to Blue (rollback), investigate Green offline.
```

Step 5 is the only user-visible moment, and it's the cheap, reversible one.

---

## 4. Automated rollback (how systems decide to revert)

Mature pipelines don't rely on a human watching a dashboard. They wire the
**bake window** to monitoring:

- Define alarms on the new environment: error rate, p99 latency, 5xx count,
  saturation, business KPIs.
- After the cutover, the deploy controller holds for a configured period and
  **subscribes to those alarms**.
- If an alarm trips during bake → controller flips the listener back to Blue
  automatically.
- If the window passes clean → Blue is torn down and the deploy is finalized.

This turns rollback into a sub-minute automatic event rather than an incident
response.

---

## 5. Stateful concerns (where blue/green gets hard)

The routing mechanism is stateless and easy. The difficulty is shared state.

### 5.1 Databases & schema migrations

Both Blue (v1) and Green (v2) typically talk to the **same database** during the
cutover and bake window. That means schema changes must be **backward- and
forward-compatible** — the *expand/contract* (a.k.a. parallel change) pattern:

```
Expand  : add new column/table; v2 writes it, v1 ignores it. Both work.
Migrate : backfill data; deploy v2 (green) reading the new shape.
Contract: only after Blue is retired, drop the old column/table.
```

Never ship a destructive migration (drop/rename column) in the same release that
flips traffic — it breaks whichever version isn't expecting it, and it makes
rollback impossible.

### 5.2 In-flight sessions

If the app stores session state in-memory on Blue, users mid-session can be
disrupted at cutover. Mitigations:

- Externalize session state (Redis, a shared store) so either environment can
  serve any user.
- Use connection draining (§2.4) so active sessions finish on Blue.
- Use sticky sessions only as a last resort — they complicate the clean switch.

### 5.3 Caches, queues, background workers

Workers and queue consumers also come in blue/green pairs. Decide explicitly
whether Green workers start consuming before, during, or after the web cutover,
and ensure message formats are compatible across versions (same expand/contract
discipline as the schema).

---

## 6. Blue/Green vs. Canary vs. Rolling

| Strategy | Traffic shift | Rollback | Extra infra | Risk surface |
|----------|---------------|----------|-------------|--------------|
| **Blue/Green** | All at once (0→100%) | Instant (flip back) | Full 2nd env | All users at cutover |
| **Canary** | Gradual (10→50→100%) | Shift back to 0% | Partial | Small % first |
| **Rolling** | Replace instances in batches | Slow (re-roll) | Minimal | Mixed versions live |

Blue/green and canary are closely related — both keep an old and new environment
side by side. The difference is whether the **weight** flips all at once
(blue/green) or ramps (canary). The same weighted-routing machinery in §2.3
implements both.

---

## 7. AWS implementation examples

### 7.1 ALB + two target groups (the primitive)

The cutover is editing the listener's default rule to forward to the Green
target group instead of Blue. Rollback re-points it to Blue. Connection draining
is the target group's **deregistration delay**.

### 7.2 AWS CodeDeploy (managed blue/green for EC2/ECS)

CodeDeploy automates §3 entirely:

1. Provisions the **replacement (Green)** fleet/task set.
2. Registers it behind a **test listener** for validation hooks
   (`appspec.yaml` lifecycle hooks: `BeforeAllowTraffic`, `AfterAllowTraffic`).
3. Shifts **production** traffic — all-at-once, **canary**, or **linear**
   (e.g. `CodeDeployDefault.ECSCanary10Percent5Minutes`).
4. Holds Blue for a configurable window and **auto-rolls back** on a CloudWatch
   alarm.

### 7.3 ECS / Fargate

Native blue/green via CodeDeploy: a new **task set** (Green) is created behind
the same ALB, validated, then traffic is shifted; the old task set is drained.

### 7.4 Lambda (aliases + weighted versions)

Serverless blue/green uses **function versions** and a weighted **alias**:

```
alias "prod":  v5 (blue) 100%  / v6 (green) 0%
       ↓ shift
alias "prod":  v5 (blue)   0%  / v6 (green) 100%
```

CodeDeploy can flip all-at-once or ramp the weights (canary/linear).

### 7.5 Route 53 (DNS-level)

Update an ALIAS/weighted record from the Blue endpoint to Green. Simple but
subject to DNS TTL caching (§2.2) — slower, less atomic cutover and rollback.

---

## 8. Checklist

- [ ] App is stateless or session state is externalized.
- [ ] Schema changes follow expand/contract; no destructive migration in the
      cutover release.
- [ ] Health check endpoint is meaningful (checks deps, not just "process up").
- [ ] Connection draining / deregistration delay is configured.
- [ ] Post-cutover alarms defined and wired to automatic rollback.
- [ ] Bake window long enough to surface real failures before tearing down Blue.
- [ ] Cost of running two environments during the window is acceptable.

---

## 9. Summary

Blue/green deployment is fundamentally a **routing trick**: keep two
environments, validate the idle one, then atomically re-point traffic — with the
old environment kept warm so rollback is another atomic re-point. The concept is
simple; the engineering rigor goes into the **routing layer** (load balancer
listeners, target-group health checks, connection draining) and into **shared
state** (backward-compatible schemas, externalized sessions). Get those right
and you get releases with near-zero downtime and near-instant rollback.
