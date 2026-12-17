# Prince — Professional Portfolio

A lightweight, responsive portfolio for remote opportunities in animation and media distribution, YouTube content operations, digital content management, subtitle and localization support, and AI-assisted content creation.

## Run locally

Open `index.html` in a browser. The site uses plain HTML, CSS, and JavaScript and has no build step or external runtime dependencies.

## Publish with GitHub Pages

This portfolio is hosted from the `princeop06/Prince` repository. Its GitHub Pages project-site URL is `https://princeop06.github.io/Prince/`.

1. Keep the site files at the repository root and push them to the `main` branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Open **Actions** and allow workflows if GitHub prompts you. The `Deploy portfolio to GitHub Pages` workflow runs on pushes to `main` and can also be started manually.
5. After the workflow succeeds, the site should be available at `https://princeop06.github.io/Prince/`.

The workflow in `.github/workflows/pages.yml` builds directly from the repository root and publishes it as a static Pages artifact.

## Personalize before publishing

- Replace `assets/cv-placeholder.txt` with your final CV PDF and update the download link in `index.html`.
- The contact button currently links to the public GitHub profile because no email address or other contact channel was provided.
- Portfolio cards are labelled as conceptual sample work; they are not presented as client projects.

## Files

- `index.html` — page content and metadata
- `styles.css` — responsive visual design and motion
- `script.js` — mobile navigation and accessible reveal effects
- `assets/` — favicon and temporary CV download placeholder
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow
