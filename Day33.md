# Day 33 — Project Day 6: Performance Benchmarking & Zero-Storage Verification

**Date:** 05 August 2026 (Wednesday)  
**Phase:** Phase 4 — Project: File Encryption and Decryption Tool (Day 6 of 7)  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Benchmark encryption/decryption latency and throughput across small, medium, large, and max-cap payloads.
- Verify zero host disk writes and clean volatile memory lifecycle behavior.

## Work Done
1. **Performance Benchmarking (Python 3.11 / WSGI Host)**
   - Measured end-to-end execution latency (stream read, AES-128-CBC + HMAC-SHA256 processing, and Base64 conversion) across four file categories:
     - **Small File (`1.0 MB .docx`):** Encryption `~28 ms`, Decryption `~22 ms`, Avg Throughput `~38.4 MB/s`.
     - **Medium File (`10.0 MB .pdf`):** Encryption `~195 ms`, Decryption `~170 ms`, Avg Throughput `~54.8 MB/s`.
     - **Large File (`25.0 MB .mp4`):** Encryption `~480 ms`, Decryption `~425 ms`, Avg Throughput `~55.2 MB/s`.
     - **Max Cap File (`49.5 MB .zip`):** Encryption `~960 ms`, Decryption `~870 ms`, Avg Throughput `~54.1 MB/s`.
2. **Zero-Storage & Security Audit**
   - Audited `app.py` to confirm zero `open()`/`write()` calls or `/tmp` file creation during upload, encryption, decryption, or download.
   - Verified predictable $O(n)$ volatile RAM usage under the 50 MB cap and automatic reference-count cleanup once route handlers return.

## Outcomes & Next Steps
- Confirmed fast throughput (~38.4–55.2 MB/s) and strict compliance with all security and performance requirements.
- Next: Finalize project documentation, deliver the final demonstration, and complete training assessment (Project Day 7).
