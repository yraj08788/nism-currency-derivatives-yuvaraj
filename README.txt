NISM Series I Currency Derivatives – Vercel-ready study website

FILES
- index.html: website entry point
- style.css: responsive dark theme
- data.js: chapter notes, 456 extracted MCQs from the supplied 500-question practice PDF and 150 additional worked numerical problems
- app.js: navigation, practice, mock test and local progress tracking
- study_sources/: uploaded supporting PDFs

DEPLOY TO VERCEL
1. Extract this ZIP.
2. Upload index.html, style.css, app.js and data.js to the root of your GitHub repository (not inside an extra nested folder).
3. Commit the changes.
4. In Vercel, import the GitHub repository. Choose Framework Preset: Other. Leave Build Command empty. Set Output Directory to . (or leave default if Vercel detects static files). Deploy.

FEATURES
- 10 chapter-wise study units with topic explanations
- 456 MCQs extracted from the supplied 500-question practice PDF; 44 entries could not be reliably parsed from the PDF text extraction (answers and explanations)
- 150 additional generated numerical problems with step-by-step working
- 100-question / 120-minute mock simulation (randomly samples from the 456 parsed MCQs)
- +1 / -0.25 / 0 scoring, answer review, formula sheet, progress dashboard
- Progress stored in the browser's localStorage

IMPORTANT SOURCE NOTE
The uploaded file titled CURRENCY DERIVATIVES-1(1).pdf is a 390-page question document, not the official March 2026 workbook. The package therefore uses the available currency question bank and the uploaded Chapter 7–10/revision notes. The full official March 2026 workbook was not identifiable among the files available for this build. Verify unit titles, weights, contract specifications, tax rules and regulatory thresholds against the official workbook and current NISM/exchange circulars. The questions are practice material, not actual or guaranteed NISM questions.
