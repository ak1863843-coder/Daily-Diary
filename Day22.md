# Day 22 — Exploring `cryptography.fernet` & Key Lifecycle Management

**Date:** 21 July 2026 (Tuesday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Install and explore Python's `cryptography` library (`cryptography==42.0.5`).
- Implement prototype encryption and decryption scripts using `cryptography.fernet`.
- Handle `InvalidToken`, `ValueError`, and `TypeError` exceptions cleanly.

## Topics Covered & Work Done
1. **PyCA `cryptography.fernet` Internals**
   - Studied `Fernet.generate_key()`, which generates a URL-safe Base64-encoded 32-byte key (16 bytes for AES-128 encryption + 16 bytes for HMAC-SHA256 signing).
   - Verified how `fernet.encrypt(data)` returns an authenticated Base64 token and `fernet.decrypt(token)` verifies HMAC before decrypting.
2. **Single-Use Key Model**
   - Practiced generating a fresh, brand-new key per encryption operation so compromise of one file's key never exposes other files.
3. **Exception Handling**
   - Tested what happens when passing a wrong key (`InvalidToken`), malformed non-Base64 string (`ValueError`), or incorrect type (`TypeError`), catching `(InvalidToken, ValueError, TypeError)` safely.

## Practical Exercises & Key Takeaways
- Built a CLI prototype script that encrypts an in-memory byte payload, prints the single-use key, tampers with one byte of ciphertext to observe `InvalidToken`, and verifies clean recovery with the valid key.

## Project Relevance
- Directly validated the cryptographic engine logic later integrated into `app.py`'s `/encrypt` and `/decrypt` routes.
