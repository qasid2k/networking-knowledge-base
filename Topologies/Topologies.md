# Network Topologies

## 1. Introduction
A **Network Topology** is the arrangement of the elements (links, nodes, etc.) of a communication network. It is the geometric representation of how clients are connected to each other.

---

## 2. Types of Topologies

### A. Bus Topology
All devices are connected to a single central cable, called the **bus** or **backbone**. Terminators are used at the ends.
*   **Pros**: Cheap, easy to install.
*   **Cons**: Single point of failure (cable break), Data collisions, difficult troubleshooting.

```mermaid
graph LR
    subgraph "Bus Topology"
    Term1[Terminator] --- Cable
    Cable --- PC1
    Cable --- PC2
    Cable --- PC3
    Cable --- PC4
    Cable --- Term2[Terminator]
    style Cable stroke-width:4px,fill:none,stroke:black
    end
```

### B. Star Topology
All devices connect to a central device, usually a **Switch** or **Hub**.
*   **Pros**: Easy to troubleshoot, cable failure only affects one node.
*   **Cons**: Expensive (cabling), central device is a single point of failure.

```mermaid
graph TD
    subgraph "Star Topology"
    Switch((Central Switch))
    Switch --- PC1
    Switch --- PC2
    Switch --- PC3
    Switch --- Printer
    end
```

### C. Ring Topology
Each device is connected to exactly two other devices, forming a closed loop. Data travels in one direction (unidirectional) or both (bidirectional).
*   **Pros**: Organized, handles heavy load better than Bus.
*   **Cons**: One break can crash the network.

```mermaid
graph LR
    subgraph "Ring Topology"
    PC1 --- PC2
    PC2 --- PC3
    PC3 --- PC4
    PC4 --- PC1
    end
```

### D. Mesh Topology
*   **Full Mesh**: Every device is connected to every other device. ($N(N-1)/2$ cables).
*   **Partial Mesh**: Some devices are connected to all, others only to some.
*   **Pros**: Robust/Redundant (No single point of failure), secure.
*   **Cons**: Extremely expensive, complex wiring.

```mermaid
graph TD
    subgraph "Full Mesh (4 Nodes)"
    A --- B
    A --- C
    A --- D
    B --- C
    B --- D
    C --- D
    end
```

### E. Hybrid Topology
A combination of two or more different topologies (e.g., Star-Bus or Star-Ring). This is most common in large enterprises.
