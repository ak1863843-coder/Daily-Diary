# Day 15 — Nmap Scripting Engine (NSE) & Scan Report Exporting

**Date:** 10 July 2026 (Friday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Use the Nmap Scripting Engine (NSE) for automated service enumeration and security checks.
- Export and organize scan outputs in standard formats for audit documentation.

## Topics Covered & Work Done
1. **Nmap Scripting Engine (NSE)**
   - Explored NSE script categories: `default` (`-sC`), `safe`, `discovery`, `auth`, and `vuln`.
   - Practiced running targeted scripts such as `http-title`, `http-headers`, `http-methods`, and `ssl-enum-ciphers`.
2. **Scan Output Formats**
   - Generated normal output (`-oN`), XML output (`-oX`), grepable output (`-oG`), and all-formats (`-oA`).
3. **Interpreting Security Headers**
   - Checked HTTP responses for security headers such as `Cache-Control` and `Content-Type`.

## Practical Exercises & Key Takeaways
- Executed `nmap -sV -sC -oN scan_report.txt <lab-target>` and reviewed HTTP method exposure (`GET`, `POST`, `OPTIONS`) and response headers.
- Documented findings in a structured vulnerability summary table.

## Project Relevance
- Checking HTTP headers with `http-headers` reinforced why our project enforces non-caching headers (`Cache-Control: no-store`) and restricts routes strictly to `GET /` and `POST /encrypt`, `POST /decrypt`.
