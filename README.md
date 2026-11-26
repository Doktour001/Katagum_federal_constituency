# Katagum Federal Constituency – House of Representatives Flyer Studio

A static HTML/CSS/JavaScript flyer creator designed for GitHub Pages.

## Candidate assignments
- Muhammad Kabir Baba (BMB) — APC
- Mohammed Garba Dogo (Dan Amar) — PDP
- Auwalu Abdu Gwalabe (BOSS) — APM
- Aminu Ya'u (TCN) — ADC

Candidate photos, party logos, and administrator photo are fixed assets. Visitors can upload their own supporter photo, enter their name and location, choose one of eight English/Hausa messages, choose portrait or square format, and download a PNG.

## Publish on GitHub Pages
1. Extract this ZIP file.
2. Create a GitHub repository.
3. Upload `index.html`, `README.md`, and the complete `images` folder to the repository root.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

The PNG export uses html2canvas from a CDN, so an internet connection is required when exporting. Supporter images are read locally in the visitor's browser and are not sent to a server.
