# CSMA/CD (Carrier Sense Multiple Access / Collision Detection)

## 1. What is CSMA/CD?
**CSMA/CD** is a media access control method used most notably in early Ethernet technology for local area networking. It uses a sensing scheme to prevent packet collisions on a shared medium (like a Bus topology).

### Meaning of the Name:
*   **CS (Carrier Sense)**: Listen before you talk. Check if the line is quiet.
*   **MA (Multiple Access)**: Multiple devices share the same line.
*   **CD (Collision Detection)**: If two talk at once, detect the crash and stop.

---

## 2. The Process (Algorithm)

1.  **Sense**: The device listens to the channel.
    *   *Busy?* Wait.
    *   *Idle?* Transmit data.
2.  **Transmit**: Send the frame.
3.  **Detect**: While sending, keep listening.
    *   *Collision detected?* (High voltage signal).
4.  **Jam**: Send a "Jam Signal" to alert all other devices of the collision.
5.  **Backoff**: Wait a random amount of time (Random Backoff Algorithm) before trying again.

---

## 3. Visual Flowchart

```mermaid
graph TD
    Start([Start]) --> Listen{Line Idle?}
    Listen -- No --> Wait[Wait Interframe Gap]
    Wait --> Listen
    Listen -- Yes --> Transmit[Start Transmission]
    Transmit --> Check{Collision?}
    Check -- No --> Finish([Transfer Complete])
    Check -- Yes --> Jam[Send Jam Signal]
    Jam --> Attempts{Max Attempts?}
    Attempts -- Yes --> Error([Abort Error])
    Attempts -- No --> Backoff[Random Backoff Wait]
    Backoff --> Listen
```

---

## 4. Modern Relevance
In modern networks (Switched Ethernet), CSMA/CD is largely obsolete effectively because:
*   **Switches** create separate collision domains for each port.
*   **Full Duplex** allows sending and receiving simultaneously without collisions.
However, it remains a fundamental concept for understanding Half-Duplex shared media (like legacy Hubs or Wi-Fi's CSMA/CA).
