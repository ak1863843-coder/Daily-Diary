# Day 17 — Assessing Unencrypted Data Transmission Risks

**Date:** 14 July 2026 (Tuesday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Consolidate Phase 2 cybersecurity and Nmap lessons by evaluating real-world data exposure risks.
- Identify the gap between network-level controls and file-level confidentiality/integrity.

## Topics Covered & Work Done
1. **Vulnerability of Unprotected File Transfers**
   - Analyzed risks to proprietary source code, financial audits, medical records, and identity documents when stored or transferred in plaintext.
   - Reviewed threats: packet sniffing, unauthorized duplication, physical media theft, and multi-tenant temporary folder exposure.
2. **Conventional Utility Weaknesses**
   - Discussed why traditional web file utilities that save uploads to `/tmp` or `C:\Temp` suffer from **Disk Residual Exposure** (forensic recovery after deletion), **Multi-Tenant Risks**, and **Disk I/O Bottlenecks**.
3. **Transitioning to Cryptographic Solutions**
   - Discussed with mentor Ms. Priyanka how encrypting files into authenticated ciphertext before storage or transfer closes these gaps.

## Practical Exercises & Key Takeaways
- Drafted a threat-comparison matrix contrasting disk-backed file processors against volatile RAM-only processing.
- Reviewed Phase 2 assessments and prepared to dive into applied cryptography starting Day 18.

## Project Relevance
- This analysis directly forms the **Problem Formulation** and **Existing vs. Proposed System** foundation (Sections 1.5–1.8) of our File Encryption and Decryption Tool.
