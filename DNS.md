# DNS (Domain Name System)

## What is DNS?

DNS is the **phonebook of the Internet**. Humans remember names like `google.com`, but computers route traffic using numeric **IP addresses** like `142.250.181.206` (IPv4) or `2a00:1450:4009:81f::200e` (IPv6). DNS is the system that translates human-friendly domain names into the IP addresses machines need.

Without DNS, you'd have to memorize the IP address of every website you wanted to visit.

---

## Key Concepts & Vocabulary

| Term | Meaning |
|------|---------|
| **Domain name** | A human-readable address, e.g. `www.example.com` |
| **IP address** | The numeric address of a server, e.g. `93.184.216.34` |
| **Resolver** | The client-side service that performs lookups on your behalf (usually run by your ISP or a public provider like `8.8.8.8`) |
| **Nameserver** | A server that holds DNS records and answers queries |
| **DNS record** | An entry that maps a name to a value (see record types below) |
| **TTL** (Time To Live) | How long a record may be cached, in seconds |
| **Zone** | A portion of the DNS namespace managed by a particular organization |

---

## The Anatomy of a Domain Name

Domain names are read **right to left**, from most general to most specific:

```
            www  .  example  .  com  .
             |        |          |     |
        subdomain  second-    top-   root
                   level     level  (implied dot)
                   domain    domain
                   (SLD)     (TLD)
```

- **Root** (`.`) — the top of the hierarchy (usually invisible)
- **TLD** — Top-Level Domain (`.com`, `.org`, `.net`, `.uk`, etc.)
- **SLD** — the name you register (`example`)
- **Subdomain** — a prefix you control (`www`, `mail`, `blog`)

---

## How a DNS Lookup Works (Step by Step)

Suppose you type `www.example.com` into your browser. Here's what happens:

```
   You (browser)
        |
        | 1. "What is the IP of www.example.com?"
        v
   Recursive Resolver  ---(checks its cache first)
        |
        | 2. Ask the Root Nameserver
        v
   Root Server  -->  "I don't know, but ask the .com TLD servers"
        |
        | 3. Ask the .com TLD Nameserver
        v
   TLD Server   -->  "Ask example.com's Authoritative server at ns1.example.com"
        |
        | 4. Ask the Authoritative Nameserver
        v
   Authoritative -->  "www.example.com is 93.184.216.34"  (with a TTL)
        |
        | 5. Resolver caches the answer and returns it to you
        v
   You connect to 93.184.216.34
```

### The 4 server types involved

1. **Recursive resolver** — does the legwork, asking other servers until it gets an answer. It caches results to speed up future lookups.
2. **Root nameserver** — directs the resolver to the correct TLD server. There are 13 root server *identities* (A–M) worldwide.
3. **TLD nameserver** — handles a top-level domain (e.g., all `.com` names) and points to the authoritative server.
4. **Authoritative nameserver** — has the actual, definitive record for the domain.

### Caching makes it fast

Most lookups never reach the root servers. The answer is usually cached somewhere along the way — in your browser, your operating system, or the recursive resolver — until the TTL expires.

---

## Common DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | Maps a name to an IPv4 address | `example.com → 93.184.216.34` |
| **AAAA** | Maps a name to an IPv6 address | `example.com → 2606:2800:220:1:248:1893:25c8:1946` |
| **CNAME** | Alias one name to another name | `www.example.com → example.com` |
| **MX** | Mail exchange — where to deliver email | `example.com → mail.example.com (priority 10)` |
| **TXT** | Arbitrary text (used for SPF, DKIM, domain verification) | `"v=spf1 include:_spf.google.com ~all"` |
| **NS** | Delegates a zone to nameservers | `example.com → ns1.example.com` |
| **PTR** | Reverse lookup (IP → name) | `34.216.184.93.in-addr.arpa → example.com` |
| **SOA** | Start of Authority — metadata about the zone | serial, refresh, retry, expiry values |

---

## Try It Yourself (Commands)

On **Windows (PowerShell)**:

```powershell
# Basic lookup
Resolve-DnsName example.com

# Look up a specific record type
Resolve-DnsName example.com -Type MX
Resolve-DnsName example.com -Type AAAA

# Classic tool (also on Windows)
nslookup example.com
nslookup -type=MX example.com
```

On **Linux/macOS**:

```bash
dig example.com            # full query/answer detail
dig example.com MX         # mail records
dig +short example.com     # just the IP
host example.com           # quick lookup
```

**What to look for in the output:** the answer section showing the IP, the record type, and the TTL counting down as the result stays cached.

---

## DNS and Transport (Connection to TCP/UDP)

DNS traditionally runs over **UDP port 53** because lookups are small, fast, and benefit from low overhead. If a response is too large (e.g., over 512 bytes) or for **zone transfers** between servers, DNS falls back to **TCP port 53**.

Modern privacy-focused variants encrypt DNS:
- **DoT** (DNS over TLS) — port 853
- **DoH** (DNS over HTTPS) — port 443, blends in with normal web traffic

> See the companion document **TCP-vs-UDP.md** for why UDP suits quick queries and TCP suits reliable bulk transfers.

---

## Security Notes

- **DNS spoofing / cache poisoning** — an attacker injects forged records so you're sent to a malicious IP. Mitigated by **DNSSEC**, which cryptographically signs records.
- **DNSSEC** — adds digital signatures so resolvers can verify a record genuinely came from the authoritative server and wasn't tampered with.
- **Privacy** — plain DNS is unencrypted, so anyone on the path can see which sites you look up. DoH/DoT address this.

---

## Quick Summary

- DNS turns **names → IP addresses**.
- It's a **distributed, hierarchical** system: root → TLD → authoritative.
- A **recursive resolver** does the work and **caches** results (controlled by **TTL**).
- Different **record types** serve different purposes (A, AAAA, CNAME, MX, TXT...).
- It mostly uses **UDP port 53**, falling back to **TCP** for large responses.
