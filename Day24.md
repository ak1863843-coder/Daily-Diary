# Day 24 — Jinja2 Templates, Multipart Uploads & Base64 Data URIs

**Date:** 23 July 2026 (Thursday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Build dynamic HTML5 pages using Flask's Jinja2 templating engine.
- Implement `multipart/form-data` upload forms and client-side downloads via Base64 Data URIs.

## Topics Covered & Work Done
1. **Jinja2 Templating Basics**
   - Used `render_template()` to pass mode flags (`mode="encrypt"` / `mode="decrypt"`), generated secret keys, filenames, and Base64 payloads to HTML templates.
   - Rendered flashed messages via `{% with messages = get_flashed_messages() %}` blocks.
2. **HTML5 Multipart Forms**
   - Configured `<form action="/encrypt" method="post" enctype="multipart/form-data">` and `<input type="file" name="file" required>` alongside a secret-key input for decryption.
3. **Zero-Storage Browser Downloads via Data URIs**
   - Implemented `<a class="download" href="data:application/octet-stream;base64,{{ file_b64 }}" download="{{ filename }}">` so the browser constructs and downloads the file directly from memory without a server-side `/download` file endpoint.

## Practical Exercises & Key Takeaways
- Tested conditional Jinja2 rendering (`{% if mode == "encrypt" %} ... {% else %} ... {% endif %}`) and verified cross-browser download behavior in Google Chrome and Microsoft Edge.

## Project Relevance
- Directly designed the template architecture for `templates/index.html` and `templates/result.html`.
