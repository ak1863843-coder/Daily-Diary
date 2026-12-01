# Day 21 — Python Fundamentals for Security Tools: Byte Streams & Base64

**Date:** 20 July 2026 (Monday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Set up the Python 3.10+ development environment in Visual Studio Code.
- Practice working with raw `bytes`, `io.BytesIO` memory streams, `os.urandom`, and `base64` encoding.

## Topics Covered & Work Done
1. **Python Environment & PEP 8 Standards**
   - Verified Python 3.11 installation, configured VS Code, and reviewed PEP 8 naming, indentation, and clean error handling conventions.
2. **Volatile Memory Streams (`io.BytesIO`)**
   - Practiced allocating in-memory byte buffers, writing/reading binary data, and resetting stream pointers with `.seek(0)` without touching the filesystem.
3. **Base64 Binary-to-ASCII Transformation (RFC 4648)**
   - Learned how `base64.b64encode()` converts raw 8-bit binary ciphertext into an ASCII-safe 64-character subset (`A–Z`, `a–z`, `0–9`, `+`, `/`, `=`) and `.decode("ascii")` produces UTF-8/ASCII strings suitable for HTML templates.
4. **OS Cryptographic Entropy (`os.urandom`)**
   - Tested generating random session secrets (`os.urandom(24)`) for secure session cookies/flash messaging.

## Practical Exercises & Key Takeaways
- Wrote short Python test scripts reading sample binary files into `bytes` / `io.BytesIO`, Base64-encoding them, and verifying round-trip byte equality using `hashlib.sha256`.

## Project Relevance
- Every data-handling primitive used in `app.py` (`os.urandom(24)`, `file.read()`, `base64.b64encode(...).decode("ascii")`) was practiced and verified today.
