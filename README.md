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
- `assets/images/` — supplied profile photo and favicon
- `assets/cv/Lakshmi_Narasimha_Machineni_CV.pdf` — downloadable PDF CV
- `assets/cv/cv.html` — browser-friendly print-ready CV
- `assets/cv/cv.html` — browser-friendly print-ready CV

## Update personal links/assets
Search the HTML for LinkedIn, GitHub, email and CV links. Replace only with the correct current public URLs/files. The profile photo is the portrait supplied for this portfolio. The PDF CV is a compact, selectable-text version of the CV content provided in this conversation.

## Project accuracy
Project statuses and descriptions are intentionally conservative. Add repositories, screenshots, test reports and metrics only when the actual artifacts are available. Use synthetic clinical data in public demonstrations. Do not publish employer-confidential code, study specifications or patient information.

## Accessibility & performance
Includes a skip link, semantic landmarks, keyboard-operable navigation, focus-visible states, reduced-motion support, descriptive image alternative text and responsive CSS. Google Fonts are optional; system fallbacks are provided.


## Evidence-led project links
- ClinicalOps AI Agent: https://github.com/NarasimhaMachineni/clinical-ai-agent
- ClinicalOps audit report: https://github.com/NarasimhaMachineni/clinical-ai-agent/blob/main/AUDIT_REPORT.md
- ClinicalOps validation orchestrator: https://github.com/NarasimhaMachineni/clinical-ai-agent/blob/main/engines/clinicalValidationOrchestrator.js
- ClinicalOps SAS/R examples and v18 acceptance suite are linked from the ClinicalOps case study.

The ClinicalOps repository README documents 252/252 automated acceptance tests passing across its v13–v18 suites. The portfolio labels this as repository-reported evidence; it is not an independent test run or a formal GxP/CSV certification. The static GitHub Pages UI does not run SAS or R interpreters in the browser; those require an external or local runtime.
