# Lakshmi Narasimha Machineni — Clinical Statistical Programming Portfolio

A responsive, accessible static portfolio built with HTML, CSS and vanilla JavaScript.

## Deploy with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`.
4. Save. The expected project URL is `https://narasimhamachineni.github.io/Narasimha-clinical-portfolio/`.

## Run locally
From the repository root:
```bash
python -m http.server 8000
```
Visit http://localhost:8000.

## Structure
- `index.html` — portfolio homepage
- `case-studies/` — three project case studies
- `assets/css/styles.css` — responsive styles
- `assets/js/main.js` — mobile navigation and reveal interactions
- `assets/images/` — profile photo and favicon
- `assets/cv/cv.html` — print-ready CV page (use Print / Save as PDF)

## Update personal links/assets
Search the HTML for LinkedIn, GitHub, email and CV links. Replace only with the correct current public URLs/files. The profile photo and CV included here came from the supplied portfolio materials.

## Project accuracy
Project statuses and descriptions are intentionally conservative. Add repositories, screenshots, test reports and metrics only when the actual artifacts are available. Use synthetic clinical data in public demonstrations. Do not publish employer-confidential code, study specifications or patient information.

## Accessibility & performance
Includes a skip link, semantic landmarks, keyboard-operable navigation, focus-visible states, reduced-motion support, descriptive image alternative text and responsive CSS. Google Fonts are optional; system fallbacks are provided.
