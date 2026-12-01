# Day 16 — Network Defense, Firewalls, IDS/IPS & Port Hardening

**Date:** 13 July 2026 (Monday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Translate Nmap reconnaissance findings into defensive hardening actions.
- Compare stateful/stateless firewalls, IDS, and IPS mechanisms.

## Topics Covered & Work Done
1. **Firewalls & Filtering**
   - Compared packet-filtering (stateless ACLs), stateful inspection firewalls, and Web Application Firewalls (WAFs).
   - Connected Day 9 Packet Tracer ACL rules to real host firewalls (`ufw` / Windows Defender Firewall).
2. **IDS vs. IPS**
   - Studied signature-based vs. anomaly-based detection and how noisy Nmap scans (`-sS`, `-A`) appear in IDS alerts.
3. **Attack Surface Reduction**
   - Reviewed principles of least privilege, disabling unused ports/services, and enforcing payload size limits at the web server boundary.

## Practical Exercises & Key Takeaways
- Configured local firewall rules on a lab host to block unused ports and re-scanned with Nmap to verify ports transitioned from `open`/`closed` to `filtered`.
- Reviewed how network perimeter controls must still be backed by application-level encryption.

## Project Relevance
- Reinforced defense-in-depth: even when network firewalls filter unauthorized ports, allowed HTTP file-upload endpoints require payload caps (`50 MB`) and strong cryptography.
