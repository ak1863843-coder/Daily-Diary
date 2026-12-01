# Day 9 — Network Security in Packet Tracer: ACLs & Device Hardening

**Date:** 02 July 2026 (Thursday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Implement packet filtering using Standard and Extended Access Control Lists (ACLs) in Packet Tracer.
- Apply basic Cisco IOS device hardening measures (SSH, encrypted passwords, port security).

## Topics Covered & Work Done
1. **Access Control Lists (ACLs)**
   - Compared Standard ACLs (1–99, filtering by source IP, placed close to destination) with Extended ACLs (100–199, filtering by source/destination IP, protocol, and port, placed close to source).
   - Understood implicit `deny any` at the end of every ACL and top-down rule evaluation.
2. **Extended ACL Lab**
   - Configured rules permitting HTTP/HTTPS traffic from a client subnet to an internal web server while blocking unauthorized Telnet/FTP access.
3. **Device Hardening**
   - Replaced plaintext Telnet management with SSHv2 (hostname, domain-name, RSA key generation, `transport input ssh`).
   - Enabled `service password-encryption`, `enable secret`, and switch port security (`switchport port-security`) to restrict MAC flooding.

## Practical Exercises & Key Takeaways
- Tested allowed vs. blocked traffic in Packet Tracer Simulation Mode and verified hit counts with `show access-lists`.
- Completed Phase 1 networking labs and reviewed all Packet Tracer configurations with the mentor.

## Project Relevance
- Completed the networking foundation required before moving into active cybersecurity reconnaissance (Nmap) and application-layer cryptography.
