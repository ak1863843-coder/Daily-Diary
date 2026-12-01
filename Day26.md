# Day 26 — Project Planning, Feasibility Study & Requirement Analysis

**Date:** 27 July 2026 (Monday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Finalize the capstone project proposal (**File Encryption and Decryption Tool**) with mentor Ms. Priyanka.
- Conduct technical, operational, and economic feasibility studies.
- Define formal Software Requirement Specifications (SRS), hardware/software requirements, and SDLC methodology.

## Topics Covered & Work Done
1. **Feasibility Study**
   - **Technical:** Python 3.10+, Flask 3.0+, and `cryptography.fernet` support in-memory byte stream handling without external databases.
   - **Operational:** Single-page browser UI requires zero client installation.
   - **Economic:** 100% open-source stack with minimal deployment overhead.
2. **Requirements Specification**
   - Defined data requirements (multipart file upload <= 50 MB, Base64 key for decryption, Base64 Data URI output), performance targets (~38–55 MB/s), dependability (HMAC-SHA256 verification), and security constraints (zero disk writes).
   - Documented software requirements (Windows 10/11 or Linux, Python 3.10+, Flask 3.0+, `cryptography.fernet`, VS Code, Chrome/Edge) and hardware baselines (Core i3+, 4 GB RAM minimum / 8 GB recommended).
3. **Expected Hurdles & Iterative SDLC**
   - Listed technical challenges (Fernet key handling, invalid-key exceptions, Base64 streaming, UI integration) and adopted the **Iterative SDLC Model** for the 7-day build phase.

## Practical Exercises & Key Takeaways
- Prepared the project schedule and requirements checklist for review before starting Day 1 of implementation.

## Project Relevance
- Directly corresponds to Chapter 2 (Requirement Analysis and System Specification) of the final training report.
