# Day 8 — Static & Dynamic Routing Across Multi-Subnet Topologies

**Date:** 01 July 2026 (Wednesday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Design a multi-router WAN/LAN topology in Cisco Packet Tracer.
- Configure static routes, default routes, and dynamic routing (OSPF/RIP overview).
- Verify routing tables and end-to-end packet paths.

## Topics Covered & Work Done
1. **Multi-Router Topology Design**
   - Connected three routers representing branch offices with separate LAN subnets (`192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`) linked by `/30` point-to-point transit subnets.
2. **Static & Default Routing**
   - Configured `ip route <dest-network> <mask> <next-hop-ip>` on each router.
   - Added a default route (`0.0.0.0 0.0.0.0`) toward an ISP/gateway router.
3. **Dynamic Routing Concepts**
   - Compared distance-vector (RIP) vs. link-state (OSPF) routing protocols.
   - Tested single-area OSPF configuration (`router ospf 1`, `network ... area 0`) and verified neighbor adjacencies.

## Practical Exercises & Key Takeaways
- Inspected routing tables via `show ip route` to distinguish directly connected (`C`), static (`S`), and OSPF (`O`) routes.
- Ran `tracert` between remote PCs and observed hop-by-hop forwarding across routers.

## Project Relevance
- Tracing multi-hop paths across intermediate routers underscored that data traversing external or semi-trusted links passes through third-party infrastructure, making end-to-end file encryption essential.
