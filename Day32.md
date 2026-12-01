# Day 32 — Project Day 5: Functional, Integrity (SHA-256) & Edge-Case Testing

**Date:** 04 August 2026 (Tuesday)  
**Phase:** Phase 4 — Project: File Encryption and Decryption Tool (Day 5 of 7)  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Execute the formal cryptographic and functional test matrix (`TC-01` through `TC-07`).
- Verify bit-for-bit binary integrity using SHA-256 checksums before encryption and after decryption.

## Work Done
1. **Test Case Execution (`TC-01` – `TC-07`)**
   - **TC-01 (Standard Encryption):** Uploaded `.TXT` (1.2 MB) -> Encrypted successfully and returned a valid Fernet key (**PASS**).
   - **TC-02 (Standard Decryption):** Uploaded encrypted file + valid key -> Restored exact original file (**PASS**).
   - **TC-03 (Invalid Key Decryption):** Uploaded encrypted file + wrong key -> Aborted operation, caught `InvalidToken`, flashed error banner (**PASS**).
   - **TC-04 (Corrupted Payload):** Modified ciphertext bit + supplied valid key -> HMAC-SHA256 verification failed; displayed error alert (**PASS**).
   - **TC-05 (Size Boundary Check):** Uploaded `.PNG` image (48.5 MB) -> Processed cleanly within RAM without leaks (**PASS**).
   - **TC-06 (File Size Exceeded):** Uploaded `.ZIP` archive (52.1 MB) -> Intercepted at Flask route; returned HTTP `413 Payload Too Large` (**PASS**).
   - **TC-07 (Zero-Byte Upload):** Uploaded empty file (0 Bytes) -> Flashed prompt to select a non-empty file (**PASS**).
2. **SHA-256 Data Integrity Verification**
   - Computed the SHA-256 digest of a sample PDF document prior to encryption, encrypted and downloaded the `.enc` file, decrypted it with the generated key, and verified the restored file's SHA-256 hash matched bit-for-bit.

## Outcomes & Next Steps
- All 7 test cases (`TC-01`–`TC-07`) passed with zero data corruption and graceful error recovery.
- Next: Run performance benchmarks and verify zero-storage behavior (Project Day 6).
