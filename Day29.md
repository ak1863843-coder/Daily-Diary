# Day 29 — Project Day 2: Implementing In-Memory Encryption Route (`/encrypt`)

**Date:** 30 July 2026 (Thursday)  
**Phase:** Phase 4 — Project: File Encryption and Decryption Tool (Day 2 of 7)  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Implement the `/encrypt` HTTP `POST` route in `app.py`.
- Ensure zero disk writes by reading file streams purely into volatile RAM and returning Base64-encoded ciphertext alongside a single-use secret key.

## Work Done
1. **Input & Empty-File Validation**
   - Extracted uploaded file via `file = request.files.get("file")`.
   - Handled missing file or empty filename (`not file or file.filename == ""`) by flashing `"Please choose a file to encrypt."` and redirecting to `index`.
   - Read raw bytes directly into memory via `data = file.read()`, checking `if not data:` to flash `"The selected file appears to be empty."` for 0-byte uploads.
2. **Single-Use Key Generation & Fernet Encryption**
   - Generated a fresh 32-byte symmetric key per encryption request using `key = Fernet.generate_key()` and instantiated `fernet = Fernet(key)`.
   - Encrypted the in-memory byte stream with `encrypted_data = fernet.encrypt(data)` (AES-128-CBC + PKCS7 padding + HMAC-SHA256 signature).
3. **Output Naming & Base64 Encoding**
   - Appended `.enc` to the uploaded filename (`encrypted_name = file.filename + ".enc"`).
   - Encoded encrypted bytes for safe template delivery: `b64 = base64.b64encode(encrypted_data).decode("ascii")`.
   - Rendered `result.html` with `mode="encrypt"`, `key=key.decode()`, `filename=encrypted_name`, and `file_b64=b64`.

## Outcomes & Next Steps
- Confirmed with `curl` / browser tests that valid files produce a unique Fernet key and Base64-encoded `.enc` payload without creating any temporary files on disk.
- Next: Implement the `/decrypt` route and cryptographic exception handling (Project Day 3).
