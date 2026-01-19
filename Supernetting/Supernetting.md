# Networking Concept: Supernetting

## 1. Introduction to Supernetting
**Supernetting**, also known as **Route Summarization** or **Route Aggregation**, is the process of combining multiple smaller networks (subnets) into a single larger network (supernet).

It is essentially the inverse of subnetting. While subnetting divides a network to isolate traffic, supernetting combines routes to make routing tables more efficient.

![Route Aggregation Visual](./images/route_aggregation_visual.png)

## 2. Why Supernetting?
The primary goal is **Efficiency**.
*   **Routing Table Size**: Internet routers hold hundreds of thousands of routes. Advertising every single small /24 subnet would crash the internet. Supernetting allows a router to say "Send everything for these 4 networks to me" in a single line.
*   **Stability**: If one small link flaps (goes up/down), the summary route remains stable, reducing updates across the internet.

## 3. Rules for Supernetting
To supernet networks, three rules must be met:
1.  **Contiguous**: The networks must be sequential (e.g., 1.0, 2.0, 3.0).
2.  **Power of 2**: You must combine $2^n$ networks (2, 4, 8, 16, etc.).
3.  **Alignment**: The first network's starting IP must be divisible by the block size.

## 4. How It Works (CIDR)
Supernetting finds the **Common Prefix**—the bits that are identical across all the networks you want to combine.

### Example: Combining 4 Class C Networks
We want to merge:
*   192.168.0.0/24
*   192.168.1.0/24
*   192.168.2.0/24
*   192.168.3.0/24

**Step 1: Convert to Binary**
Look at the third octet (0, 1, 2, 3):
*   0 = 000000 **00**
*   1 = 000000 **01**
*   2 = 000000 **10**
*   3 = 000000 **11**

**Step 2: Find the matching bits**
The first **6 bits** are the same (000000). The last 2 bits differ.
Adding the first two octets (8 + 8 = 16 bits) + these 6 bits = **22 Bits**.

**Step 3: New Mask**
The new common prefix is **/22**.
The summary route is **192.168.0.0/22**.

![CIDR Supernetting Binary](./images/cidr_supernetting_binary.png)

## 5. Subnetting vs. Supernetting

| Feature | Subnetting (VLSM) | Supernetting (CIDR) |
| :--- | :--- | :--- |
| **Direction** | Large -> Small | Small -> Large |
| **Bits** | Host bits -> Network bits | Network bits -> Host bits |
| **Mask** | Becomes longer (/24 -> /26) | Becomes shorter (/24 -> /22) |
| **Goal** | Segmentation, Security | Efficiency, Route Reduction |

---
*Note: Due to system limitations, the comparison visual could not be generated at this time, but the table above summarizes the key differences.*
