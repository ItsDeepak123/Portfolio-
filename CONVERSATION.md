# Portfolio Development & Conversation History

**Project:** Deepak Prajapati - Developer Portfolio  
**Path:** `C:\Portfoliyo`  
**Date:** November 1, 2026  

---

## 1. Conversation Summary

In this session, the portfolio codebase was examined, updated with a new profile picture, and served locally on a development server.

### Actions Taken:
1. **Inspected and Launched Project:**
   - Explored directory structure (`index.html`, `css/styles.css`, `js/script.js`, `new_portfolio/`).
   - Opened `index.html` in the user's default browser.

2. **Replaced Profile Image:**
   - Processed the user-uploaded portrait photograph.
   - Saved the image directly into the portfolio root as [`profile.png`](profile.png).
   - Updated the hero section in [`index.html`](index.html#L60-L63):
     ```html
     <div class="hero-image">
         <img src="profile.png" alt="Deepak Prajapati">
     </div>
     ```
   - Enhanced image presentation in [`css/styles.css`](css/styles.css#L273-L281) to ensure the portrait remains a circular, unwarped crop:
     ```css
     .hero-image img {
         width: 35vw;
         max-width: 450px;
         aspect-ratio: 1 / 1;
         object-fit: cover;
         border-radius: 50%;
         box-shadow: 0 0 40px rgba(14, 165, 233, 0.2);
         animation: float 4s ease-in-out infinite;
         border: 5px solid var(--second-bg-color);
     }
     ```

3. **Configured & Started Localhost Server:**
   - Started a background HTTP server on port `3000`:
     ```powershell
     python -m http.server 3000 --directory "C:\Portfoliyo"
     ```
   - Verified server status with HTTP 200 OK.
   - Launched [http://localhost:3000](http://localhost:3000) in the browser.

---

## 2. Quick Reference & Commands

### Running Locally
To restart or run the server in any terminal:
```powershell
# Navigate to the folder
cd C:\Portfoliyo

# Run with Python
python -m http.server 3000

# Or with Node.js npx serve (alternative)
npx serve . -l 3000
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### Project Structure
```
C:\Portfoliyo\
├── index.html          # Main HTML structure & portfolio sections
├── profile.png         # Current profile photo
├── CONVERSATION.md     # This conversation & update record
├── css\
│   └── styles.css      # Styling, layout, and animations
├── js\
│   └── script.js       # Dynamic behavior & interactive scripts
└── new_portfolio\      # Certificates, awards, and secondary media
```
