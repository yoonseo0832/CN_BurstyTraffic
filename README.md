# Managing Bursty Traffic in Event-Driven Systems 🚀

**Computer Networks - Group 3 (High-Throughput)**
*Team Members: 강성욱, 심규상, 이윤서, 하헌철*

[![Demo Video](https://img.shields.io/badge/Watch-Live_Demo_Video-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/watch?v=_B1sQEoNUAo)

---

## 📖 Introduction: The "New Normal" of Web Traffic

In the modern web ecosystem, traffic is rarely a steady stream. While streaming giants like Netflix or YouTube handle massive but **predictable** loads (Constant Throughput), event-driven systems face a completely different beast: **Bursty Traffic**. 

From university course registrations and K-pop concert ticketing to limited-stock live-commerce drops, traffic can idle for hours and then spike 10x to 100x within a single second. This tech blog explores the anatomy of these flash crowds, the engineering paradoxes they create, and a resilient, combined architecture designed to survive them.

---

## 💥 The Problem: Anatomy of a System Collapse

### 1. The Cost Paradox (Provisioning Dilemma)
When designing for bursty workloads, engineers face a lose-lose scenario if they rely purely on static hardware:
* **Provisioning for the AVERAGE:** Cost-effective, but results in catastrophic service collapse during peak events (over 90% request drop rate).
* **Provisioning for the PEAK:** Survives the spike, but wastes up to 95% of budget during idle hours (Over-provisioning).

### 2. Why Systems "Drop Off a Cliff"
When a 3-tier architecture (Web-WAS-DB) gets crushed by a burst, it doesn't just slow down—it dies. 

*\[![alt text](image.png)]*

The root cause lies in **Little’s Law** ($L = \lambda W$). As the arrival rate ($\lambda$) of requests exceeds the database's processing speed ($\mu$), the queue length ($L$) grows infinitely. 
1.  Tens of thousands of users attempt to write to the same database records (e.g., reserving a specific seat).
2.  The DB applies **pessimistic locks** to prevent data corruption.
3.  Web/WAS threads exhaust while waiting for the DB, connection pools deplete, and the system falls into a cascading failure. **Goodput** (valid data throughput) drops to zero.

---

## 🛠️ The Solutions: Controlling Supply and Demand

To prevent total outages, we must attack the problem from two angles: extending supply (infrastructure) and shaping demand (traffic flow).

### Solution 1: Hybrid Cloud Bursting (Scaling Supply)
During normal operations, workloads run on cost-effective on-premise servers. When a traffic spike is detected, the system dynamically provisions temporary virtual machines via public clouds (e.g., AWS, Google Cloud) using auto-scaling and Kubernetes.

* **The Trade-off (Provisioning Latency):** Cloud bursting is not instantaneous. Booting VMs and starting application containers takes tens of seconds (Cold Start). In a ticketing scenario, the initial 1-2 second flash crowd will still crush the primary database before the cloud reinforcements arrive.

### Solution 2: Virtual Waiting Room (Shaping Demand)
Because supply cannot scale instantly, we must buffer the demand. We introduce a Virtual Waiting Room functioning as a FIFO (First-In-First-Out) queue.
* **Redis (Token System):** A high-speed in-memory datastore issues queue positions and ETAs to users.
* **Kafka (Asynchronous Message Queue):** Once a user passes the queue, their final transaction (e.g., payment/booking) is passed to a Kafka topic. Backend workers consume these requests at a safe, controlled rate, completely shielding the Master DB from **Write Storms**.
* **The Trade-off (UX Cost):** Users are forced to wait. However, transparent ETAs provide a vastly superior User Experience compared to 502 Bad Gateway errors.

---

## 🌐 Protocol Optimization (L4 Defenses)

Application-layer (L7) defenses aren't enough. Network congestion during bursts causes severe packet loss. We optimize the transport layer using:
1.  **HTTP/3 (QUIC):** Replaces TCP with UDP. Prevents **Head-of-Line (HOL) Blocking**—if one packet is lost, independent streams continue rendering without halting the entire connection.
2.  **TCP BBR:** Google's congestion control algorithm that models actual bottleneck bandwidth instead of blindly cutting window sizes in half upon packet loss.

---

## ⚖️ The Combined Architecture & Reality Check

What happens when we combine Cloud Bursting, Virtual Waiting Rooms, and Protocol Optimization?

*\[![alt text](image-1.png)]*

**Logical Deduction:** The system survives. However, as our simulation proved, **defense isn't perfect**. Even with all protections enabled, a highly concentrated burst will still result in a small number of dropped requests (e.g., 30 drops out of 10,000 requests). 

### Unresolved Challenges (Why drops still happen):
1.  **Cloud Cold Starts:** Traffic that slips through before the queue logic fully activates.
2.  **Queue Size Limits:** To prevent OOM (Out of Memory) crashes on the Redis/Queue servers, max buffer sizes must be enforced. Excess traffic is intentionally dropped.
3.  **Network-Layer Limits:** Before traffic even reaches our application code, the Linux OS kernel's **TCP Backlog Queue** can fill up, causing the OS to physically drop SYN packets.

**The Ultimate Trade-off:** We cannot achieve zero drops during an extreme physical network bottleneck. However, this architecture successfully turns a **Total System Outage** (catastrophic failure) into a **Minor Inconvenience** (a short wait for most, a retry for a few). Furthermore, during normal traffic, the queue acts as a transparent "shock absorber" for micro-bursts, ensuring zero drops.

---

## 🏢 Real-World Case Studies

* **Interpark / Yes24:** Utilizing virtual waiting rooms for massive K-pop ticketing events.
* **Multi-Cloud Networking:** Workloads running on secure Rackspace/On-prem environments while bursting to AWS during spikes.
* **AWS Burstable Instances (T-Series):** Accumulating CPU credits during idle times and spending them during short, predictable micro-bursts.

---

## 🎯 Key Takeaways

1.  **Bursty ≠ Rare:** Unpredictable traffic spikes are the new normal in event-driven systems.
2.  **Over-provisioning Loses:** Throwing money at static hardware is an outdated, failing strategy.
3.  **Resilience over Perfection:** You cannot build a system that drops *zero* requests during a 100x physical spike. Engineering is about controlled degradation—sacrificing immediate access to preserve the database and keep the system alive.

---

## 📚 References

1. Kurose, J. F., & Ross, K. W. (2020). *Computer Networking: A Top-Down Approach* (8th ed.). Pearson.
2. Little, J. D. C. (1961). "A proof for the queuing formula: $L=\lambda W$." *Operations Research*, 9(3), 383-387.
3. Cardwell, N. et al. (2016). "BBR: Congestion-Based Congestion Control." *ACM Queue*, 14, 20-53.
4. Iyengar, J., & Thomson, M. (2021). "QUIC: A UDP-Based Multiplexed and Secure Transport." *IETF RFC 9000*.
5. Queue-it. (2025). "Virtual Waiting Rooms: Everything You Need to Know." [Online].
6. LoadView. (2025). "High Concurrency Load Testing: Ticket Drops & Booking Surges."

---
*This repository is a final project submission for the Computer Networks course (Group 3).*