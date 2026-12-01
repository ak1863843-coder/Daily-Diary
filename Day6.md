# Day 6 — Packet Tracer Lab: DHCP Configuration & Simulation Mode

**Date:** 29 June 2026 (Monday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Configure a dedicated DHCP server and router-based DHCP pools in Cisco Packet Tracer.
- Inspect live packet headers step-by-step using Packet Tracer Simulation Mode.

## Topics Covered & Work Done
1. **DHCP Server Configuration**
   - Added a Server-PT node to the LAN topology, configured its static IP (`192.168.1.2/24`), and enabled the DHCP service.
   - Defined the default gateway, DNS server, starting IP (`192.168.1.10`), subnet mask, and maximum user pool.
2. **Router CLI DHCP Setup**
   - Practiced basic Cisco IOS CLI modes (User EXEC, Privileged EXEC `enable`, Global Config `configure terminal`).
   - Configured `ip dhcp excluded-address` and `ip dhcp pool` commands on a router interface.
3. **Packet Flow Inspection in Simulation Mode**
   - Filtered protocols to ARP, DHCP, ICMP, and HTTP.
   - Captured and stepped through the 4-way DORA exchange and ARP broadcast/unicast resolution.

## Practical Exercises & Key Takeaways
- Switched client PCs from Static to DHCP and confirmed automatic IP lease assignment via `ipconfig`.
- Inspected OSI Layer 2 (source/destination MAC) and Layer 3 (source/destination IP) PDU details inside Packet Tracer's Event List.

## Project Relevance
- Seeing how broadcast protocols like ARP and DHCP operate on a LAN highlighted how attackers on the same broadcast domain can intercept unencrypted traffic if files are not encrypted beforehand.
