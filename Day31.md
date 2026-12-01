# Day 31 — Project Day 4: Building Frontend Templates (`index.html`, `result.html`) & `style.css`

**Date:** 03 August 2026 (Monday)  
**Phase:** Phase 4 — Project: File Encryption and Decryption Tool (Day 4 of 7)  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Implement the single-page upload portal (`templates/index.html`) and result/download portal (`templates/result.html`).
- Style the application (`static/style.css`) for clarity, responsiveness, and intuitive user feedback.

## Work Done
1. **Upload Portal (`templates/index.html`)**
   - Built the header explaining the single-use key model and added a Jinja2 flash alert container (`get_flashed_messages()`).
   - Created a side-by-side `.cards` layout with two forms:
     - **Encrypt a file:** `POST /encrypt` (`multipart/form-data`) with file selector and **Encrypt** button.
     - **Decrypt a file:** `POST /decrypt` (`multipart/form-data`) with file selector, `"Paste secret key here"` text input, and **Decrypt** button.
2. **Result & Key Presentation Portal (`templates/result.html`)**
   - **Encrypt Mode:** Displays `"File encrypted"`, renders the generated secret key inside `.keybox`, highlights the warning `"Without this key, the encrypted file cannot be recovered."`, and provides the `.enc` Data URI download button.
   - **Decrypt Mode:** Displays `"File decrypted"` and provides the direct Data URI download button (`data:application/octet-stream;base64,{{ file_b64 }}` with `download="{{ filename }}"`) plus a `"← Back to home"` link.
3. **Styling (`static/style.css`)**
   - Implemented the dark slate theme (`#0f172a` background, `#1e293b` cards, `#6366f1` primary buttons, `#22c55e` download buttons, `#7f1d1d`/`#fecaca` flash alerts) and mobile breakpoint at `max-width: 640px`.

## Outcomes & Next Steps
- Tested the complete UI workflow in Google Chrome and Microsoft Edge across encryption, decryption, and error flash states.
- Next: Execute comprehensive functional, SHA-256 integrity, and edge-case testing (Project Day 5).
