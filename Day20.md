# Day 20 — Web Application Security: Disk Residual Risks & DoS Mitigation

**Date:** 17 July 2026 (Friday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Analyze server-side security vulnerabilities in traditional file-processing web apps.
- Learn defensive patterns for volatile memory processing, request size limits, and cache control.

## Topics Covered & Work Done
1. **Disk Persistence Vulnerabilities**
   - Examined why writing user uploads to `/tmp` or `C:\Temp` creates **Disk Residual Exposure** (forensic recovery after `unlink`), **Multi-Tenant Risk** (shared hosting access), and **Storage I/O Bottlenecks**.
2. **Zero-Storage In-Memory Paradigm**
   - Studied how reading HTTP multipart streams directly into volatile RAM avoids `open()` / `write()` calls on host storage and leaves memory sanitization to Python reference counting and garbage collection (`gc`).
3. **DoS & Caching Safeguards**
   - Reviewed server memory exhaustion risks from unbounded uploads and how enforcing `MAX_CONTENT_LENGTH` (50 MB) aborts oversized requests (HTTP 413).
   - Studied HTTP `Cache-Control: no-store` headers to prevent browser/proxy caching of sensitive responses.

## Practical Exercises & Key Takeaways
- Outlined the memory lifecycle of an HTTP upload handler: stream ingestion -> transformation -> Base64 output -> scope termination and reference-count zeroing.
- Documented exception sanitization rules so failed cryptographic operations never leak raw stack traces to users.

## Project Relevance
- Forms the core security architecture (Sections 1.7–1.9, 3.6.8–3.6.9, and 4.5) of our zero-storage web application.
