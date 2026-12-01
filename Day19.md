# Day 19 — Authenticated Encryption: AES-128-CBC, PKCS7, IVs & HMAC-SHA256

**Date:** 16 July 2026 (Thursday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Study block cipher modes (CBC), padding schemes (PKCS7), and Initialization Vectors (IVs).
- Understand why confidentiality alone is insufficient without Message Authentication Codes (HMAC-SHA256).
- Learn the Encrypt-then-MAC (AEAD) paradigm and constant-time digest verification.

## Topics Covered & Work Done
1. **AES-128 in CBC Mode & PKCS7 Padding**
   - Studied how Cipher Block Chaining XORs each 128-bit plaintext block with the previous ciphertext block, starting from a random 128-bit IV (`os.urandom`).
   - Reviewed PKCS7 padding for aligning arbitrary file byte lengths to 128-bit block boundaries.
2. **Integrity & Tamper Detection**
   - Learned how Padding Oracle attacks (e.g., POODLE) exploit unauthenticated CBC ciphertexts.
   - Studied **Encrypt-then-MAC**: computing an `HMAC-SHA256` tag over the version header, timestamp, IV, and ciphertext using a separate signing sub-key (`Km`), distinct from the encryption sub-key (`Ke`).
3. **Timing Side-Channel Prevention**
   - Understood why HMAC verification must use constant-time comparison (`hmac.compare_digest()`) rather than standard byte-by-byte equality.

## Practical Exercises & Key Takeaways
- Traced the structure of a Fernet token: Version (`0x80`), Timestamp (64-bit), IV (128-bit), Ciphertext (variable), and HMAC-SHA256 (256-bit).
- Verified how a single bit flip in ciphertext immediately invalidates the HMAC tag before decryption occurs.

## Project Relevance
- Explains the exact cryptographic guarantees documented in Sections 3.6.2, 3.6.5, 3.6.6, and 4.5 of the File Encryption and Decryption Tool report.
