# Vinutha M V — Software Engineering / DevOps Portfolio

A responsive personal portfolio website built with plain HTML, CSS, and JavaScript.

## Files
- `index.html` — portfolio content and page structure
- `styles.css` — responsive styling
- `script.js` — mobile navigation and current-year footer
- `assets/` — place project screenshots or other images here

## Run locally
1. Download and extract the ZIP.
2. Open the extracted folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

## Update your information
Search in `index.html` and replace details as needed:
- Email and phone
- LinkedIn and GitHub URLs
- Education status, dates, and CGPA
- Project descriptions and repository URLs

The project repository URL currently points to the portfolio repository supplied by Vinutha. It is not represented as an individual source-code repository for DeepSlide or the other projects.

## Add project screenshots
1. Put your image in the `assets/` folder, for example `assets/deepslide-dashboard.png`.
2. In the DeepSlide card in `index.html`, add:
   `<img class="project-image" src="assets/deepslide-dashboard.png" alt="DeepSlide dashboard screenshot">`
3. Add this CSS rule in `styles.css`:
   `.project-image { width: 100%; border-radius: 10px; margin: 12px 0; border: 1px solid var(--line); }`

## Publish with GitHub Pages
1. Push these files to your `vinutha-portfolio` GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish the site. The Pages URL will appear in the same settings area.

Before publishing, confirm that all details are accurate and add direct links/screenshots for projects where available.
