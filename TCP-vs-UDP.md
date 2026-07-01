# TCP vs UDP

## The Big Picture

TCP and UDP are the two main **transport layer** protocols of the Internet. They both run *on top of* IP (the Internet Protocol), and their job is to carry your application's data between two computers.

The core difference in one sentence:

> **TCP** is like a phone call (reliable, ordered, connection established first).
> **UDP** is like sending postcards (fast, fire-and-forget, no guarantees).

---

## Where They Fit (The Layer Model)

```
+------------------------------------------+
|  Application   (HTTP, DNS, video, games) |
+------------------------------------------+
|  Transport     <-- TCP or UDP live here  |
+------------------------------------------+
|  Internet      (IP - addressing/routing) |
+------------------------------------------+
|  Link          (Ethernet, Wi-Fi)         |
+------------------------------------------+
```

IP gets a packet to the right machine, but it makes **no promises** — packets can be lost, duplicated, or arrive out of order. TCP and UDP each decide how (or whether) to deal with that.

---

## TCP (Transmission Control Protocol)

TCP is **connection-oriented** and **reliable**. Before any data is sent, the two sides establish a connection, and TCP then guarantees that the data arrives **complete and in order**.

### Key features

- **Connection setup** via a *three-way handshake*
- **Reliable delivery** — lost packets are detected and **retransmitted**
- **Ordered** — data is reassembled in the order it was sent
- **Error checking** — corrupted segments are discarded and resent
- **Flow control** — prevents a fast sender from overwhelming a slow receiver
- **Congestion control** — backs off when the network is busy

### The Three-Way Handshake

Before sending data, TCP sets up the connection:

```
Client                          Server
  |                                |
  |  ---------- SYN ------------>  |   "Can we talk? Here's my sequence number."
  |                                |
  |  <------ SYN-ACK -----------   |   "Yes. Here's mine, and I acknowledge yours."
  |                                |
  |  ---------- ACK ------------>  |   "Acknowledged. Let's go."
  |                                |
  |  ====== data flows ========>   |
```

Closing the connection uses a similar handshake (FIN / ACK).

### The cost

All these guarantees add **overhead** and **latency**: extra round-trips for setup, acknowledgments, and waiting/retransmitting when packets are lost. That's the price of reliability.

---

## UDP (User Datagram Protocol)

UDP is **connectionless** and **unreliable** (in the technical, non-judgmental sense). It just sends packets — called **datagrams** — without any setup or guarantees.

### Key features

- **No connection** — just send immediately, no handshake
- **No guarantee of delivery** — packets may be lost, and UDP won't resend them
- **No ordering** — packets may arrive in a different order than sent
- **Minimal overhead** — tiny header, no tracking state
- **Fast** — no waiting for acknowledgments or retransmissions

### When "good enough, right now" beats "perfect, eventually"

For a live video call, a packet that arrives late is **useless** — you'd rather skip it and keep the conversation real-time than freeze waiting for a re-send. UDP is perfect for this. If reliability is needed, the *application* can add just the bits it wants on top of UDP.

---

## Side-by-Side Comparison

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented (handshake first) | Connectionless (just send) |
| Reliability | Guaranteed delivery | Best-effort, no guarantee |
| Ordering | Data arrives in order | No ordering guarantee |
| Retransmission | Yes, automatic | No |
| Speed | Slower (more overhead) | Faster (minimal overhead) |
| Header size | 20–60 bytes | 8 bytes |
| Flow/congestion control | Yes | No |
| Data unit | Segment / stream | Datagram |
| Best for | Accuracy matters | Speed matters |

---

## Real-World Examples

### Use **TCP** when every byte must arrive correctly:

- **Web browsing** (HTTP/HTTPS) — you need the whole page, correct
- **Email** (SMTP, IMAP, POP3)
- **File transfer** (FTP, SFTP)
- **SSH** remote login
- **Database** connections

### Use **UDP** when speed/timeliness beats perfection:

- **Live video & voice calls** (VoIP, video conferencing)
- **Online gaming** — latest position matters more than old packets
- **Live streaming** (some protocols)
- **DNS lookups** — small, quick, easy to just retry
- **DHCP** (automatic IP address assignment)

---

## A Concrete Analogy

| Scenario | TCP | UDP |
|----------|-----|-----|
| Sending a contract | Registered mail with signature confirmation — you *know* it arrived, intact and complete | Dropping postcards in a mailbox — fast, but you don't know if they arrived |
| Phone call setup | "Hello? Can you hear me? Yes? Good." (handshake) | Shouting across a room — no setup, might be missed |

---

## Ports (Common to Both)

Both TCP and UDP use **port numbers** to identify which application a packet belongs to. The same port number can be used independently by TCP and UDP.

| Service | Port | Protocol |
|---------|------|----------|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP (and UDP for HTTP/3 / QUIC) |
| DNS | 53 | UDP (TCP fallback) |
| SSH | 22 | TCP |
| DHCP | 67/68 | UDP |
| SMTP (email) | 25 | TCP |

---

## A Modern Twist: QUIC / HTTP/3

For a long time, "the web = TCP." But modern web traffic increasingly uses **QUIC**, which is built **on top of UDP**. QUIC reimplements reliability and ordering itself — but more efficiently than TCP, with faster connection setup and better handling of packet loss. This shows the design lesson: when you need control, you can build reliability features on UDP *à la carte* rather than taking TCP's whole package.

---

## Try It Yourself (Commands)

On **Windows (PowerShell)**:

```powershell
# See active TCP connections
Get-NetTCPConnection | Select-Object LocalAddress,LocalPort,RemoteAddress,State

# Test a TCP connection to a port
Test-NetConnection example.com -Port 443

# Show listening ports (TCP and UDP)
netstat -ano
```

On **Linux/macOS**:

```bash
ss -tuln          # list TCP (t) and UDP (u) listening (l) sockets, numeric (n)
nc -vz host 443   # test a TCP port
```

---

## Quick Summary

- Both are **transport protocols** running over IP.
- **TCP** = reliable, ordered, connection-based — but slower. Use when **correctness matters**.
- **UDP** = fast, connectionless, no guarantees — use when **speed/timeliness matters**.
- TCP does the work of reliability *for* you; with UDP, the **application** decides what (if anything) to add.
- The handshake, acknowledgments, and retransmissions are what make TCP reliable — and what make it slower.
