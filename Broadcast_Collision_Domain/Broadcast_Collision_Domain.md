# Networking: Broadcast vs. Collision Domains

## 1. Definitions

### Collision Domain
A **Collision Domain** is a network segment where data packets can collide with one another when being sent on a shared medium.
*   If two devices transmit at the same time, a "collision" occurs, and both must wait and retransmit.
*   **Key Device**: Hubs extend collision domains; Switches break them.

### Broadcast Domain
A **Broadcast Domain** is a logical division of a computer network, in which all nodes can reach each other by broadcast at the Data Link Layer.
*   If a device sends a broadcast frame (FFFF.FFFF.FFFF), every device in this domain receives it.
*   **Key Device**: Switches extend broadcast domains; Routers break them.

---

## 2. Network Devices & Domains

### A. The Hub (Layer 1)
A **Hub** is a dumb device. It has no intelligence. When it receives data on one port, it blindly repeats it out to **ALL** other ports.
*   **Collision Domain**: 1 (The entire hub is one big danger zone).
*   **Broadcast Domain**: 1.

```mermaid
graph TD
    subgraph "Single Collision Domain (Chaos)"
    H[HUB]
    PC1 --- H
    PC2 --- H
    PC3 --- H
    style H fill:#f9f,stroke:#333
    end
```

### B. The Switch (Layer 2)
A **Switch** is intelligent. It learns MAC addresses. When it receives data, it sends it **ONLY** to the specific destination port (if known).
*   **Collision Domains**: **N** (Where N is the number of active ports). Each port is its own safe lane.
*   **Broadcast Domain**: 1 (Broadcasts still go everywhere).

```mermaid
graph TD
    subgraph "1 Broadcast Domain, 3 Collision Domains"
    S[SWITCH]
    PC1 === S
    PC2 === S
    PC3 === S
    style S fill:#bbf,stroke:#333
    end
```

### C. The Router (Layer 3)
A **Router** connects different networks. It does **not** forward broadcast traffic by default.
*   **Collision Domains**: N (Each port).
*   **Broadcast Domains**: N (Each interface is a separate network).

```mermaid
graph TD
    subgraph "Network A"
    PC1 --- S1[Switch 1]
    S1 --- R
    end
    
    R[ROUTER]
    
    subgraph "Network B"
    R --- S2[Switch 2]
    S2 --- PC2
    end
    
    style R fill:#bfb,stroke:#333
```

---

## 3. Comparison Table

| Device | OSI Layer | Separates Collision Domains? | Separates Broadcast Domains? |
| :--- | :--- | :--- | :--- |
| **Hub** | Layer 1 (Physical) | **No** (1 Total) | **No** (1 Total) |
| **Switch** | Layer 2 (Data Link) | **Yes** (1 per Port) | **No** (1 Total) |
| **Router** | Layer 3 (Network) | **Yes** (1 per Interface) | **Yes** (1 per Interface) |

### Summary Rule of Thumb
*   **Hub**: Extends everything (More collisions, more noise).
*   **Switch**: Breaks Collisions, Extends Broadcasts.
*   **Router**: Breaks Everything (Isolates networks completely).
