# Day 28 — Project Day 1: Environment Setup, Structure & Flask Configuration

**Date:** 29 July 2026 (Wednesday)  
**Phase:** Phase 4 — Project: File Encryption and Decryption Tool (Day 1 of 7)  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Initialize the `File-Encryption-Tool/` project repository and Python virtual environment.
- Pin exact package dependencies and configure the base Flask application (`app.py`).

## Work Done
1. **Project Directory Scaffolding**
   - Created the project structure in Visual Studio Code:
     - `app.py` (main Flask application and route controller)
     - `requirements.txt`
     - `templates/` (`index.html`, `result.html`)
     - `static/` (`style.css`)
2. **Dependency Pinning (`requirements.txt`)**
   - Configured and installed exact library versions:
     - `Flask==3.0.2`
     - `cryptography==42.0.5`
3. **Core Flask Initialization (`app.py`)**
   - Imported `base64`, `os`, `Flask`, `render_template`, `request`, `flash`, `redirect`, `url_for`, and `Fernet, InvalidToken` from `cryptography.fernet`.
   - Configured `app.secret_key = os.urandom(24)` for Flask session flash messages.
   - Enforced the 50 MB memory safety limit:
     - `MAX_FILE_SIZE = 50 * 1024 * 1024`
     - `app.config["MAX_CONTENT_LENGTH"] = MAX_FILE_SIZE`
   - Implemented the landing route `@app.route("/")` returning `render_template("index.html")`.

## Outcomes & Next Steps
- Verified the local Flask server starts cleanly on `127.0.0.1:5000` and enforces the 50 MB `MAX_CONTENT_LENGTH` limit at the WSGI router level.
- Next: Implement the in-memory `/encrypt` route and Base64 payload streaming (Project Day 2).
