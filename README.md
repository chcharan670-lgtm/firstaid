# First Aid — Complete Frontend Website

A responsive first-aid education website built with plain HTML, CSS and JavaScript, featuring animated glassmorphism styling.

## Run locally
1. Extract the ZIP file.
2. Open `first_aid_website` in VS Code.
3. Open `index.html` with the Live Server extension, or double-click it to open in a browser.
4. An internet connection is needed for Google Fonts and the QR-code library CDN. The core website works locally without a backend.

## Features
- Responsive homepage and mobile navigation
- Searchable and filterable first-aid topic library (60 topics)
- Step-by-step guide modal with warnings and escalation advice
- Problem-specific medicine information in each topic guide
- Medicine safety directory
- Interactive first-aid kit checklist
- QR generator for a published public HTTPS website URL
- Downloadable QR image and copy-link action
- Motion effects, keyboard support and reduced-motion support
- No login, backend or API key required

## Create a QR code everyone can scan
1. Publish the website to a public hosting service such as Netlify or GitHub Pages.
2. Copy the final public HTTPS URL (for example, `https://your-site.netlify.app`).
3. Open the published website and scroll to **One scan. Help within reach.**
4. Paste the public URL and choose **Create QR**.
5. Download the QR image, scan-test it on another phone using mobile data, then share or print it.

A QR code made from `file://`, `localhost`, or a private computer address will not work for people elsewhere. This project does not automatically publish the website or reserve a custom domain; hosting must happen first.

## Medical safety notice
This is educational content, not a clinical decision tool. Problem-specific medicine panels explain broad medicine categories and safety considerations; they do not prescribe, recommend self-medication, calculate doses or replace a clinician/pharmacist. Do not take or give medicine based on this website. Ask a parent/guardian and qualified healthcare professional before any medicine decision. Emergency topics may require emergency services rather than medicine. In India, call 112 for emergencies.

Some less-common topics use general safety guidance rather than a complete condition-specific protocol. Have every guide reviewed against current local clinical guidance by a qualified medical professional before public deployment. Verify emergency contact details for the locations where the website will be used.
