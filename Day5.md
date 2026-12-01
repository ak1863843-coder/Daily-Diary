# Day 5 — Introduction to Cisco Packet Tracer & Basic LAN Setup

**Date:** 26 June 2026 (Friday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Install and navigate the Cisco Packet Tracer workspace.
- Learn device categories, cable types, and basic Ethernet wiring rules.
- Build and test a functional single-subnet Local Area Network (LAN).

## Topics Covered & Work Done
1. **Cisco Packet Tracer Workspace**
   - Explored Logical vs. Physical views, Realtime vs. Simulation modes, and the device/connection palettes.
2. **Network Hardware & Cabling**
   - Distinguished between end devices (PCs, Laptops, Servers) and intermediate devices (2960 Switches, 1941/2911 Routers).
   - Learned when to use Copper Straight-Through cables (unlike devices: PC-to-Switch, Switch-to-Router) vs. Copper Cross-Over cables (like devices: PC-to-PC, Switch-to-Switch) and Console cables.
3. **First LAN Topology Lab**
   - Placed a Cisco 2960 switch and four PCs in the workspace.
   - Assigned static IPv4 addresses in `192.168.1.0/24` (`192.168.1.10`–`.13`, mask `255.255.255.0`).

## Practical Exercises & Key Takeaways
- Verified end-to-end Layer 2/Layer 3 connectivity across all four hosts using the Packet Tracer Command Prompt (`ping`).
- Observed switch link lights transitioning from amber (STP listening/learning) to green (forwarding).

## Project Relevance
- Hands-on topology building in Packet Tracer built intuition for how client hosts connect to application servers across local networks before adding security layers.
