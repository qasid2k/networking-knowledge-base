# IPv4 Network Classes & Subnetting

## 1. Overview of IP Classes
IPv4 addresses were originally divided into "classes" to define the size of the network. While we use CIDR (Classless Inter-Domain Routing) today, understanding classes is fundamental.

There are 5 classes (A-E), but A, B, and C are used for hosts.

| Class | First Octet Range | Default Subnet Mask | CIDR | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **A** | 1 - 126 | 255.0.0.0 | /8 | Very large networks (ISPs) |
| **B** | 128 - 191 | 255.255.0.0 | /16 | Medium-sized networks (Universities) |
| **C** | 192 - 223 | 255.255.255.0 | /24 | Small networks (Home/Office) |
| **D** | 224 - 239 | N/A | N/A | Multicast |
| **E** | 240 - 255 | N/A | N/A | Experimental |

*Note: 127.x.x.x is reserved for loopback (localhost).*

---

## 2. Visualizing the Classes

```mermaid
pie title "IPv4 Address Space Distribution (Approx)"
    "Class A (50%)" : 50
    "Class B (25%)" : 25
    "Class C (12.5%)" : 12.5
    "Class D & E (12.5%)" : 12.5
```

---

## 3. Class-Based Subnetting

### Class A Subnetting (Default /8)
*   **Structure**: `Network.Host.Host.Host`
*   **Hosts per Network**: $2^{24} - 2$ = 16,777,214
*   **Example**: `10.0.0.0`
    *   To subnet, we borrow bits from the **2nd** octet typically.
    *   Borrowing 8 bits makes it a /16 (Like Class B).

### Class B Subnetting (Default /16)
*   **Structure**: `Network.Network.Host.Host`
*   **Hosts per Network**: $2^{16} - 2$ = 65,534
*   **Example**: `172.16.0.0`
    *   Common practice: Subnet into /24s (255.255.255.0).

### Class C Subnetting (Default /24)
*   **Structure**: `Network.Network.Network.Host`
*   **Hosts per Network**: $2^8 - 2$ = 254
*   **Example**: `192.168.1.0`
    *   This is the most common for subnetting practice.
    *   Borrowing 1 bit (/25) = 2 subnets of 126 hosts.
    *   Borrowing 2 bits (/26) = 4 subnets of 62 hosts.

```mermaid
graph TD
    subgraph "Class C Breakdown (192.168.1.0)"
    Network[192.168.1.0 /24] --> Sub1[Subnet 1: .0 - .127 /25]
    Network --> Sub2[Subnet 2: .128 - .255 /25]
    Sub1 --> Host1[.1 to .126]
    Sub2 --> Host2[.129 to .254]
    end
```

## Summary Formulas
*   **Number of Subnets** = $2^s$ (s = borrowed bits)
*   **Number of Hosts** = $2^h - 2$ (h = remaining host bits)
*   **Block Size** = $256 - \text{Subnet Mask Octet}$
    *   *e.g., If mask is 255.255.255.192, Block Size = 256 - 192 = 64.*
