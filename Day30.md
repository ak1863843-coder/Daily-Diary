# Day 30 — Project Day 3: Implementing Decryption Route (`/decrypt`) & Exception Handling

**Date:** 31 July 2026 (Friday)  
**Phase:** Phase 4 — Project: File Encryption and Decryption Tool (Day 3 of 7)  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Implement the `/decrypt` HTTP `POST` route in `app.py`.
- Enforce strict input validation, HMAC verification, and sanitized exception handling for invalid keys or tampered files.

## Work Done
1. **Multipart File & Secret Key Validation**
   - Extracted `file = request.files.get("file")` and `key_str = request.form.get("key", "").strip()`.
   - Added three guard checks redirecting back to `index` with clear flash messages:
     - Missing file: `"Please choose an encrypted file to decrypt."`
     - Missing key: `"Please paste the secret key that was used to encrypt this file."`
     - Empty file (`not encrypted_data`): `"The selected file appears to be empty."`
2. **Authenticated Decryption & Error Sanitization**
   - Wrapped `fernet = Fernet(key_str.encode())` and `decrypted_data = fernet.decrypt(encrypted_data)` inside `try ... except (InvalidToken, ValueError, TypeError):`.
   - On any wrong key, malformed Base64 key, or modified ciphertext (HMAC-SHA256 mismatch), flashed `"Decryption failed. Check that the key and file match."` without exposing Python tracebacks.
3. **Filename Restoration & Base64 Output**
   - Stripped the `.enc` suffix (`original_name[:-4]`) when present, or prefixed `"decrypted_"` otherwise.
   - Base64-encoded `decrypted_data` and rendered `result.html` with `mode="decrypt"`.

## Outcomes & Next Steps
- Verified full round-trip encryption and decryption on text and binary files, and confirmed wrong keys and altered ciphertexts fail gracefully.
- Next: Build the frontend templates (`index.html`, `result.html`) and styling (`style.css`) (Project Day 4).
