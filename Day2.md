# Day 2 — Network Topologies, OSI Model & TCP/IP Suite

**Date:** 23 June 2026 (Tuesday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Learn physical and logical network topologies.
- Understand the 7-layer OSI reference model and the 4-layer TCP/IP model.
- Trace data encapsulation and de-encapsulation across network layers.

## Topics Covered & Work Done
1. **Network Topologies**
   - Compared Star, Bus, Ring, Mesh, and Hybrid topologies in terms of fault tolerance, cabling cost, and single points of failure.
2. **The OSI Reference Model**
   - Studied all seven layers: Physical (1), Data Link (2), Network (3), Transport (4), Session (5), Presentation (6), and Application (7).
   - Identified Protocol Data Units (PDUs) at each layer: Bits, Frames, Packets, Segments, and Data.
3. **The TCP/IP Model & Encapsulation**
   - Mapped OSI layers to the TCP/IP suite (Network Access, Internet, Transport, Application).
   - Traced how headers (MAC, IP, TCP/UDP) wrap application payloads during encapsulation and get stripped during de-encapsulation.

## Practical Exercises & Key Takeaways
- Built a reference chart matching common protocols and hardware devices (hubs/repeaters at Layer 1, switches at Layer 2, routers at Layer 3) to their respective OSI layers.
- Analyzed how Presentation-layer transformations (encoding and encryption) protect Application-layer payloads.

## Project Relevance
- Clarified where encryption operates in the network stack (Application/Presentation layer) versus transport/network layers, directly informing how our future Flask web tool secures file bytes before HTTP delivery.
