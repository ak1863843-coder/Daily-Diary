# Day 14 — Nmap Service Version Detection (`-sV`) & OS Fingerprinting (`-O`)

**Date:** 09 July 2026 (Thursday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Identify running software versions and banners using Nmap service detection.
- Understand TCP/IP stack OS fingerprinting and aggressive scan modes.

## Topics Covered & Work Done
1. **Service & Version Detection (`-sV`)**
   - Learned how Nmap sends service probes after finding an open port and matches responses against `nmap-service-probes` to identify exact daemons (e.g., OpenSSH, Apache, Werkzeug/Flask).
   - Adjusted probe intensity with `--version-intensity`.
2. **OS Fingerprinting (`-O`)**
   - Studied how subtle differences in TCP ISN generation, window sizes, TTL, and IP ID behavior help infer the target OS.
3. **Aggressive Scanning (`-A`)**
   - Examined `-A` (combines `-O`, `-sV`, default NSE scripts `-sC`, and `--traceroute`) and when noisy scans trigger IDS/firewall alerts.

## Practical Exercises & Key Takeaways
- Ran `nmap -sV -p 80,443,5000 <lab-target>` to inspect HTTP server headers (such as Werkzeug/Python version banners).
- Discussed why suppressing unnecessary debug banners and running production WSGI servers matters in deployment.

## Project Relevance
- Observing that Flask's built-in development server exposes Werkzeug version details highlighted the importance of secure production practices and error sanitization.
