# Day 23 — Introduction to Flask Framework, Routing & Flash Messaging

**Date:** 22 July 2026 (Wednesday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Learn the Flask WSGI micro web framework (`Flask==3.0.2`).
- Implement HTTP `GET` and `POST` routes, file upload handling, and session flash messages.

## Topics Covered & Work Done
1. **Flask Application Lifecycle**
   - Learned how `Flask(__name__)` initializes the WSGI app, configures `app.secret_key`, and maps URL paths via `@app.route(...)`.
2. **Handling File Uploads & Form Inputs**
   - Practiced extracting uploaded files using `request.files.get("file")` and form text fields using `request.form.get("key", "").strip()`.
   - Configured `app.config["MAX_CONTENT_LENGTH"] = 50 * 1024 * 1024` (50 MB) to reject oversized requests automatically.
3. **Flash Messaging & Redirects**
   - Implemented `flash("...")` paired with `return redirect(url_for("index"))` to deliver validation errors cleanly without leaving users on broken POST states.

## Practical Exercises & Key Takeaways
- Built a minimal Flask test server with `/` (`GET`), `/encrypt` (`POST`), and `/decrypt` (`POST`) stub routes and tested empty submissions and missing fields in the browser.

## Project Relevance
- Established the exact routing structure (`app.py`) and input-validation pattern used in the production File Encryption and Decryption Tool.
