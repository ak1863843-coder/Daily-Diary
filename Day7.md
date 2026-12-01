# Day 7 — Switching Concepts, VLANs & 802.1Q Trunking in Packet Tracer

**Date:** 30 June 2026 (Tuesday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Understand Layer 2 switching tables, broadcast domains, and network segmentation.
- Configure Virtual LANs (VLANs) and IEEE 802.1Q trunk links in Cisco Packet Tracer.
- Implement Router-on-a-Stick inter-VLAN routing.

## Topics Covered & Work Done
1. **Switch Operation & Broadcast Isolation**
   - Reviewed how switches learn MAC addresses dynamically and why flat networks suffer from excessive broadcasts and lateral movement risks.
2. **VLAN Configuration**
   - Created multiple VLANs on a Cisco 2960 switch (e.g., VLAN 10 — Engineering, VLAN 20 — Security, VLAN 30 — Management).
   - Assigned access ports using `switchport mode access` and `switchport access vlan <id>`.
3. **Trunking & Inter-VLAN Routing**
   - Configured 802.1Q trunk ports (`switchport mode trunk`) between switches and toward a router.
   - Created router sub-interfaces (`GigabitEthernet0/0.10`, `0/0.20`) with `encapsulation dot1Q` to route traffic securely between VLANs.

## Practical Exercises & Key Takeaways
- Verified that hosts in VLAN 10 could not directly reach VLAN 20 without passing through the Layer 3 router sub-interfaces.
- Used `show vlan brief` and `show interfaces trunk` to troubleshoot misconfigured port assignments.

## Project Relevance
- Network segmentation with VLANs demonstrates the defense-in-depth principle: isolating sensitive systems reduces multi-tenant and lateral-access risks, complementing application-level zero-storage encryption.
