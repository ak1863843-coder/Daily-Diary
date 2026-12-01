# Day 27 — System Architecture, DFDs, Use Case & Execution Flowcharts

**Date:** 28 July 2026 (Tuesday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Design the 3-Tier Layered Architecture for the File Encryption and Decryption Tool.
- Draft the Data Flow Diagrams (DFD), Use Case Diagram, Application Execution Flowchart, and Sequence Diagram.

## Topics Covered & Work Done
1. **3-Tier Layered Architecture**
   - **Client Tier:** Browser UI (`index.html`, `result.html`, `style.css`) handling multipart uploads and Data URI downloads.
   - **Business Logic Tier:** Flask WSGI controller (`app.py`) enforcing the 50 MB `MAX_CONTENT_LENGTH` cap, managing flash notifications, and catching cryptographic exceptions.
   - **Cryptographic Engine Tier:** `cryptography.fernet` executing OS-entropy key generation, AES-128-CBC + PKCS7 encryption/decryption, and HMAC-SHA256 signing/verification.
2. **Structured Design Models**
   - Mapped **DFD Level 0 & Level 1**: User -> Web Interface -> Request Validation (50 MB cap) -> RAM Byte Stream -> Fernet Engine -> Base64 Encoding -> Browser Download.
   - Mapped **Use Cases (UC-1 to UC-8)**: Access UI, Upload for Encryption, Validate Size, Generate 32-Byte Key, Process Cryptographic Action, Input Encrypted File & Key, Validate HMAC & Key, Download Payload.
   - Traced the **Execution Flowchart** and **Sequence Diagram** for both `/encrypt` and `/decrypt` paths (including `HTTP 413` and `InvalidToken` branches).

## Practical Exercises & Key Takeaways
- Finalized the directory layout (`app.py`, `requirements.txt`, `templates/index.html`, `templates/result.html`, `static/style.css`) and confirmed no database schema is needed.
- Obtained mentor sign-off to begin the 7-day implementation sprint tomorrow.

## Project Relevance
- Directly corresponds to Chapter 3 (System Design) of the reference report and sets up Day 28 (Project Day 1).
