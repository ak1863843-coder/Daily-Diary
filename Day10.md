# Day 10 — Cybersecurity Fundamentals: CIA Triad & Threat Landscape

**Date:** 03 July 2026 (Friday)  
**Phase:** Phase 2 — Cybersecurity & Nmap Reconnaissance  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Transition from foundational networking to core cybersecurity principles.
- Understand the CIA Triad, authentication/authorization/accounting (AAA), and risk terminology.
- Categorize threat actors, vulnerabilities, exploits, and attack surfaces.

## Topics Covered & Work Done
1. **The CIA Triad**
   - **Confidentiality:** Preventing unauthorized disclosure of sensitive data (achieved via encryption and access controls).
   - **Integrity:** Ensuring data is not altered or tampered with in transit or at rest (achieved via hashing and HMACs).
   - **Availability:** Ensuring authorized users can reliably access systems without disruption (protected against DoS/resource exhaustion).
2. **Risk Management Terminology**
   - Distinguished between assets, threats, vulnerabilities, exploits, and risk (`Risk = Threat × Vulnerability × Impact`).
3. **Threat Actors & Attack Surfaces**
   - Reviewed external attackers, insider threats, multi-tenant cloud neighbors, and passive network eavesdroppers.

## Practical Exercises & Key Takeaways
- Mapped real-world file handling scenarios (source code, financial audits, medical records) against Confidentiality, Integrity, and Availability requirements.
- Identified how missing integrity checks allow silent ciphertext tampering.

## Project Relevance
- Every design goal of the **File Encryption and Decryption Tool** directly implements the CIA Triad: AES-128-CBC (Confidentiality), HMAC-SHA256 (Integrity), and a 50 MB `MAX_CONTENT_LENGTH` cap (Availability).
