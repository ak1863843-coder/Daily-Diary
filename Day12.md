# Day 12 — Introduction to Nmap: Host Discovery & Port States

**Date:** 07 July 2026 (Tuesday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Understand the role of network reconnaissance in authorized security assessments.
- Install and run basic Nmap host discovery scans in a controlled lab environment.
- Interpret Nmap's six port states.

## Topics Covered & Work Done
1. **Introduction to Nmap (Network Mapper)**
   - Studied ethical scanning guidelines and authorization requirements (scanning only owned or lab-authorized subnets).
2. **Host Discovery (Ping Sweeps)**
   - Used `nmap -sn <subnet>` (e.g., `192.168.56.0/24`) to identify live hosts without performing full port scans.
   - Explored ARP discovery on local Ethernet segments vs. ICMP Echo/TCP SYN probes across routed subnets.
3. **Nmap Port States**
   - Learned the exact meaning of `open`, `closed`, `filtered`, `unfiltered`, `open|filtered`, and `closed|filtered`.

## Practical Exercises & Key Takeaways
- Ran controlled discovery scans against local virtual lab machines and loopback interfaces (`127.0.0.1`).
- Compared host discovery results against firewall rules to understand why ICMP-blocked hosts appear offline without `-Pn`.

## Project Relevance
- Reconnaissance with Nmap reinforces why web servers and local Flask services should minimize exposed ports and bind carefully during testing.
