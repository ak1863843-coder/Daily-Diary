# Day 18 — Cryptography Foundations: Classical Ciphers, Symmetric vs. Asymmetric

**Date:** 15 July 2026 (Wednesday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Understand the historical evolution of cryptography from classical ciphers to modern standards.
- Compare symmetric encryption (DES, AES, Fernet) with asymmetric encryption (RSA, ECC).

## Topics Covered & Work Done
1. **History of Cryptography**
   - **Classical Era:** Substitution and shift ciphers such as the Caesar Cipher.
   - **Mechanical Era:** Multi-layered rotor encryption (e.g., World War II Enigma machine).
   - **Modern Digital Era:** Block cipher standards — DES (now legacy/insecure due to 56-bit key) and AES (Advanced Encryption Standard: 128/192/256-bit keys).
2. **Symmetric vs. Asymmetric Encryption**
   - **Symmetric (Fernet / AES):** Single shared secret key for encryption and decryption; extremely fast with minimal CPU overhead; ideal for bulk binary files.
   - **Asymmetric (RSA / ECC):** Public key + private key pair; slower and computationally heavy; suited for key exchange and digital signatures rather than large file encryption.

## Practical Exercises & Key Takeaways
- Created a side-by-side comparison table (Key Usage, Execution Speed, Data Size, Algorithmic Standard) between Symmetric (AES-128/AES-256) and Asymmetric (RSA 2048/4096, ECC).
- Concluded that symmetric authenticated encryption (AES-128 via Fernet) is optimal for fast bulk file encryption in a web tool.

## Project Relevance
- Directly established the algorithmic selection in Section 1.2.2 of the project report: using symmetric Fernet encryption for high-throughput file protection.
