# Day 25 — Responsive Frontend Design with HTML5 & CSS3

**Date:** 24 July 2026 (Friday)  
**Phase:** Phase 3 — Cryptography, Python/Flask & Project Design  
**Organization:** Sortiq Solutions Pvt. Ltd., Mohali  
**Mentor:** Ms. Priyanka  

---

## Objectives
- Design a clean, modern, responsive dark-themed UI using CSS3 Grid and Flexbox.
- Ensure clear visual feedback for encryption keys, warnings, flash errors, and mobile viewports.

## Topics Covered & Work Done
1. **Layout & Dark-Theme Palette**
   - Structured a centered `.wrap` container (`max-width: 720px`) with a two-column `.cards` CSS Grid (`grid-template-columns: 1fr 1fr`) separating Encrypt and Decrypt workflows.
   - Added a responsive breakpoint (`@media (max-width: 640px)`) stacking cards into a single column (`1fr`) on smaller screens.
2. **Component Styling**
   - Styled dashed file-picker buttons (`.filebtn`), monospace secret-key inputs and `.keybox` display (`word-break: break-all`), red error `.flash` banners, amber `.warn` notices, and green `.download` buttons.
3. **Static Asset Integration**
   - Linked external stylesheet via Flask's `{{ url_for('static', filename='style.css') }}`.

## Practical Exercises & Key Takeaways
- Built and previewed a static HTML/CSS prototype for both landing and result screens across desktop (`1366×768+`) and mobile widths.

## Project Relevance
- Produced the visual design patterns implemented in `static/style.css` (119 lines) as documented in Chapter 5 and Appendix A.4.
