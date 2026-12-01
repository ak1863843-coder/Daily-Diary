# Day 13 — Nmap Scan Techniques: SYN, TCP Connect, UDP & Timing

**Date:** 08 July 2026 (Wednesday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Differentiate between Nmap TCP and UDP scanning mechanisms.
- Control target port ranges and scan timing templates.

## Topics Covered & Work Done
1. **TCP Scan Types**
   - **TCP SYN Scan (`-sS`):** Half-open scan sending `SYN`, waiting for `SYN-ACK` (open) or `RST` (closed), and tearing down without completing the 3-way handshake.
   - **TCP Connect Scan (`-sT`):** Uses the OS `connect()` system call to complete the full 3-way handshake (used when raw socket privileges are unavailable).
2. **UDP Scanning (`-sU`)**
   - Understood why UDP scanning is slower (no handshake; relying on ICMP Port Unreachable errors and rate limits).
3. **Port Specification & Timing**
   - Practiced `-p 22,80,443,5000`, `-p 1-1024`, `--top-ports 100`, and `-p-` (all 65,535 ports).
   - Reviewed timing templates `-T0` (Paranoid) through `-T5` (Insane), using `-T3`/`-T4` for standard lab checks.

## Practical Exercises & Key Takeaways
- Scanned a local test server running web and SSH services using `-sT` and `-sS` and compared scan duration and packet behavior.
- Observed how port `5000` (Flask's default development port) shows up during targeted local scans.

## Project Relevance
- Practical understanding of how scanners detect open application ports (such as HTTP/Flask ports) informs deployment hygiene and local testing awareness.
