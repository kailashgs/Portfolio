# Portfolio

A personal portfolio website built with plain HTML, CSS and JavaScript, hosted on GitHub Pages.

**Live site:** https://kailashgs.github.io/Portfolio/

---

## Overview

This repository contains the source for my personal portfolio page. It is a static site with no build step and no dependencies, so it loads fast and is easy to edit.

## Tech Stack

- **HTML5** for structure
- **CSS3** for styling, layout and animations
- **Vanilla JavaScript** for interactivity
- **GitHub Pages** for hosting and deployment

## Project Structure

```
Portfolio/
├── proof/           # Supporting files and screenshots
├── OIP.webp         # Image asset
├── favicon.svg      # Site favicon
├── index.html       # Entry point of the site
├── portfolio.html   # Portfolio page
└── README.md        # Project documentation
```

## Run Locally

No installation is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/kailashgs/Portfolio.git
   ```
2. Move into the project folder:
   ```bash
   cd Portfolio
   ```
3. Open `index.html` in your browser.

To serve it on a local server instead, run this from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

The site is deployed automatically with GitHub Pages. Every push to the `main` branch publishes a new version.

To set it up on your own fork:

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.

## Customization

- Edit the text, links and sections directly in `index.html` or `portfolio.html`.
- Replace `favicon.svg` to change the browser tab icon.
- Add or swap images in the repository root, and update the file paths in the HTML.

## Contact

- GitHub: [@kailashgs](https://github.com/kailashgs)

---

If you like this project, consider giving it a star.
