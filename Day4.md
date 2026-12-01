# Day 4 — Core Network Protocols (ARP, ICMP, DHCP, DNS, HTTP/HTTPS, TCP/UDP)

**Date:** 25 June 2026 (Thursday)  
**Phase:** Phase 1 — Basic Networking & Cisco Packet Tracer  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Understand how essential infrastructure and application protocols operate.
- Compare connection-oriented (TCP) and connectionless (UDP) transport protocols.
- Learn common well-known TCP/UDP port numbers and their security implications.

## Topics Covered & Work Done
1. **Infrastructure Protocols**
   - **ARP:** Resolving IPv4 addresses to MAC addresses on a local broadcast domain.
   - **ICMP:** Echo Request/Reply diagnostics (`ping`, `tracert`) and error reporting.
   - **DHCP:** Dynamic IP allocation via the DORA process (Discover, Offer, Request, Acknowledge).
   - **DNS:** Hierarchical domain-name-to-IP resolution.
2. **Transport Layer: TCP vs. UDP**
   - Studied the TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`), sequence numbers, acknowledgments, and flow control.
   - Compared TCP reliability with UDP low-overhead datagrams (used by DNS, DHCP, streaming).
3. **Application Layer & Port Numbers**
   - Reviewed standard ports: FTP (20/21), SSH (22), Telnet (23), SMTP (25), DNS (53), HTTP (80), HTTPS (443).
   - Discussed plaintext protocol risks (HTTP, Telnet, FTP) vs. encrypted equivalents (HTTPS, SSH, SFTP).

## Practical Exercises & Key Takeaways
- Used `ping`, `tracert`, `nslookup`, and `netstat` to observe active TCP connections and listening ports on a local machine.
- Noted how unencrypted HTTP POST/GET traffic exposes raw binary payloads to network sniffers.

## Project Relevance
- Understanding HTTP multipart form uploads (`POST /encrypt`, `POST /decrypt`) and plaintext transmission risks directly supports the security rationale of the File Encryption and Decryption Tool.
