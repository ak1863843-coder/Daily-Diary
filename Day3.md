# Day 3 — IPv4 Addressing, Subnetting (CIDR) & IPv6 Overview

**Date:** 24 June 2026 (Wednesday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Master binary-to-decimal conversion for IPv4 addresses.
- Learn classful vs. classless (CIDR) addressing and subnetting calculations.
- Distinguish between private (RFC 1918), loopback, and public IP ranges, along with IPv6 basics.

## Topics Covered & Work Done
1. **IPv4 Address Structure**
   - Reviewed 32-bit dotted-decimal notation, network ID vs. host ID bits, and traditional Class A/B/C/D/E ranges.
   - Identified special-purpose ranges: private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and loopback (`127.0.0.1`).
2. **Subnetting & CIDR Notation**
   - Practiced calculating subnet masks, network addresses, broadcast addresses, and usable host counts (`2^h - 2`) for prefixes such as `/24`, `/25`, `/26`, `/27`, and `/28`.
   - Learned Variable Length Subnet Masking (VLSM) concepts to minimize IP waste.
3. **IPv6 Fundamentals**
   - Reviewed 128-bit hexadecimal IPv6 notation, zero compression rules, and why IPv6 resolves IPv4 address exhaustion.

## Practical Exercises & Key Takeaways
- Solved 15 subnetting practice problems dividing a `192.168.10.0/24` block into department-specific subnets for Engineering, HR, and Admin labs.
- Verified local host IP configuration and loopback interfaces using command-line tools (`ipconfig`).

## Project Relevance
- Accurate IP addressing and subnet segmentation are prerequisites for setting up Cisco Packet Tracer labs, running targeted Nmap scans, and binding local web services (`127.0.0.1` / LAN hosts) safely during development.
