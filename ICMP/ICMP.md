# ICMP (Internet Control Message Protocol)

## 1. What is ICMP?
**ICMP** is a network layer protocol used by network devices (routers, servers) to send error messages and operational information.
Unlike TCP or UDP, ICMP is **not** used to exchange data between systems, but rather to troubleshoot the connection itself.

---

## 2. Key Message Types

### A. Echo Request & Echo Reply (Ping)
The most common use. Checks if a host is reachable.
*   **Type 8**: Echo Request
*   **Type 0**: Echo Reply

### B. Destination Unreachable (Type 3)
Sent by a router if it cannot find a path to the destination.
*   *e.g., "Network Unreachable", "Host Unreachable", "Port Unreachable".*

### C. Time Exceeded (Type 11)
Sent when a packet's **TTL** (Time To Live) reaches zero. This prevents packets from looping forever.
*   *Used by Traceroute*.

### D. Source Quench (Type 4)
"Slow down!" - Sent when a router is overwhelmed (congestion control).

---

## 3. How Ping Works (Sequence)

```mermaid
sequenceDiagram
    participant PC1 (Sender)
    participant Router
    participant PC2 (Target)
    
    PC1->>Router: ICMP Echo Request (Type 8)
    Router->>PC2: Forward Request
    PC2->>Router: ICMP Echo Reply (Type 0)
    Router->>PC1: Forward Reply
    
    Note over PC1: "Reply from PC2: bytes=32 time=4ms TTL=128"
```

## 4. How Traceroute Works
Traceroute uses the **TTL** (Time To Live) field to map the path.

1.  Send Packet with **TTL=1**.
    *   Router 1 drops it (TTL=0) and sends **"Time Exceeded"**. (Now we know Router 1's IP).
2.  Send Packet with **TTL=2**.
    *   Router 2 drops it and sends **"Time Exceeded"**. (Now we know Router 2).
3.  Repeat until Target is reached.

```mermaid
sequenceDiagram
    participant PC
    participant R1 as Router 1
    participant R2 as Router 2
    participant Target
    
    Note over PC: Packet 1 (TTL=1)
    PC->>R1: Reach R1?
    R1--xPC: Time Exceeded (ICMP Type 11)
    
    Note over PC: Packet 2 (TTL=2)
    PC->>R2: Passed R1... Reach R2
    R2--xPC: Time Exceeded (ICMP Type 11)
    
    Note over PC: Packet 3 (TTL=3)
    PC->>Target: Reach Target!
    Target-->>PC: Echo Reply (Success)
```
