# ARP (Address Resolution Protocol)

## 1. What is ARP?
**ARP** stands for **Address Resolution Protocol**. Its primary function is to map a known **IP Address** (Layer 3) to a physical **MAC Address** (Layer 2).

### Why do we need it?
When a computer wants to send data to another specific computer on the same Local Area Network (LAN), it knows the destination IP address, but switches communicate using MAC addresses. ARP provides binding between the two.

---

## 2. How ARP Works (The Process)

1.  **Check Cache**: "Do I already know the MAC for this IP?" (Check `arp -a`).
2.  **ARP Request**: If not in cache, send a **Broadcast** (FFFF.FFFF.FFFF) message: *"Who has IP 192.168.1.5? Tell me."*
3.  **ARP Reply**: The device with that IP replies via **Unicast**: *"I am 192.168.1.5, here is my MAC address."*
4.  **Update Cache**: The sender saves the mapping for future use.

---

## 3. ARP Sequence Diagram

```mermaid
sequenceDiagram
    participant Sender as PC1 (192.168.1.2)
    participant Switch
    participant Target as PC2 (192.168.1.5)
    
    Note over Sender: User tries to Ping 192.168.1.5
    Sender->>Sender: Check ARP Cache (Empty)
    
    rect rgb(200, 255, 200)
    Note over Sender, Target: **ARP Request (Broadcast)**
    Sender->>Switch: Who is 192.168.1.5? (Dest: FF:FF:FF...)
    Switch->>Target: Broadcasts Frame typically
    end
    
    rect rgb(200, 200, 255)
    Note over Sender, Target: **ARP Reply (Unicast)**
    Target->>Switch: I am 192.168.1.5 (MAC: BB:BB...)
    Switch->>Sender: Forwards Unicast to PC1
    end
    
    Note over Sender: Updates ARP Cache (192.168.1.5 = BB:BB...)
    Sender->>Target: Can now send IP Packet (Ping)
```

---

## 4. Key ARP Commands (Windows)
*   `arp -a`: Displays the current ARP cache tables.
*   `arp -d`: Deletes the ARP cache (useful for troubleshooting specific connection issues).
