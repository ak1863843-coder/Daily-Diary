# Day 11 — Common Cyber Attacks, Packet Sniffing Risks & OWASP Overview

**Date:** 06 July 2026 (Monday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Examine common network and web application attack vectors.
- Understand packet sniffing, Man-in-the-Middle (MitM), and Denial of Service (DoS) attacks.
- Review the OWASP Top 10 web security risks.

## Topics Covered & Work Done
1. **Network-Layer & Transit Threats**
   - **Packet Sniffing:** Capturing unencrypted binary streams on shared Wi-Fi, switches, or intermediate routers.
   - **Man-in-the-Middle (MitM) & Tampering:** Intercepting and modifying files or credentials in transit.
   - **Denial of Service (DoS):** Exhausting server RAM, CPU, or disk storage via oversized uploads or request floods.
2. **Web Application Security (OWASP)**
   - Reviewed key OWASP risks: Broken Access Control, Cryptographic Failures, Injection, Insecure Design, and Security Misconfiguration.
   - Discussed why exposing stack tracebacks on production errors leaks internal implementation details.

## Practical Exercises & Key Takeaways
- Analyzed sample HTTP traffic captures to see how plaintext file uploads appear on the wire vs. encrypted payloads.
- Documented defensive design rules: size limits, sanitized error alerts, and never leaving sensitive files on temporary disk paths.

## Project Relevance
- Directly shaped the project's security controls: enforcing a 50 MB request cap against DoS, catching `InvalidToken` without exposing stack traces, and keeping payloads encrypted.
