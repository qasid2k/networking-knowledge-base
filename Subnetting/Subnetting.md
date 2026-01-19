# Networking Concept: Subnetting

## 1. Introduction to Subnetting
**Subnetting** is the practice of dividing a single network into two or more smaller networks (subnets). It allows for more efficient network management, improved security, and reduced broadcast traffic.

Without subnetting, we would waste a vast number of IP addresses. For example, a Class A network can hold over 16 million hosts—far too many for a single broadcast domain. Subnetting breaks this down into manageable chunks.

---

## 2. IP Address Structure
An IPv4 address is a 32-bit number, typically written in **dot-decimal notation** (e.g., 192.168.1.1). It is divided into two parts:
1.  **Network Portion**: Identifies the specific network.
2.  **Host Portion**: Identifies a specific device (host) on that network.

The length of these portions depends on the *IP Class* or the *Subnet Mask*.

![IP Address Structure](./images/ip_address_structure.png)

### Key Classes (simplified):
*   **Class A**: First octet is network. (Def Mask: 255.0.0.0)
*   **Class B**: First two octets. (Def Mask: 255.255.0.0)
*   **Class C**: First three octets. (Def Mask: 255.255.255.0)

---

## 3. The Subnet Mask
How does a computer know which part of the IP is Network and which is Host? The **Subnet Mask**.
*   A **1** in the mask means "This bit matters for the Network ID".
*   A **0** in the mask means "This bit is for the Host ID".

![Subnet Mask Visual](./images/subnet_mask_visual.png)

Common notation: **/24** (CIDR) means the first 24 bits are 1s (255.255.255.0).

---

## 4. How Subnetting Works (The Logic)
When a device sends data, it performs a bitwise **AND** operation between its IP address and the Subnet Mask. This calculation reveals the **Network ID**.

If the destination IP is on the *same* Network ID, it sends locally. If different, it sends to the Default Gateway (Router).

![ANDing Process](./images/anding_process.png)

### Borrowing Bits
To subnet, we "borrow" bits from the Host portion and give them to the Network portion.
*   **More Network Bits** = More Subnets.
*   **Fewer Host Bits** = Fewer Hosts per Subnet.

**Formulas:**
*   **Number of Subnets** = $2^n$ (where $n$ is bits borrowed).
*   **Number of Hosts** = $2^h - 2$ (where $h$ is remaining host bits).
    *   *Why -2?* One for the Network Address (first) and one for the Broadcast Address (last).

---

## 5. Subnetting Table & Examples (CIDR)
Let's take a standard Class C network (**192.168.1.0/24**) and subnet it.

![Subnetting CIDR Table](./images/subnetting_cidr_table.png)

### Example: /25 (Borrowing 1 bit)
*   **New Mask**: 255.255.255.128 (/25)
*   **Subnets**: 2 ($2^1$)
*   **Hosts**: 126 ($2^7 - 2$)
*   **Ranges**:
    1.  **Subnet 1**: 192.168.1.0 - 192.168.1.127 (Usable: .1 to .126)
    2.  **Subnet 2**: 192.168.1.128 - 192.168.1.255 (Usable: .129 to .254)

---

## Summary
Subnetting is about balancing the number of networks you need vs. the number of hosts per network. Mastering the binary math and powers of 2 is key to understanding network design!
