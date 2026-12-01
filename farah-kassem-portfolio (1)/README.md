# Farah Kassem — SEO Portfolio

Static site. No build step.

- `index.html` — the whole page (styles and scripts inline)
- `img/` — result screenshots

## Publish with GitHub Pages

1. Create a new public repository and upload `index.html` and the `img` folder to its root.
2. Go to Settings → Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute or two the site is live at `https://<username>.github.io/<repository>/`.

The page loads three.js from cdnjs and its fonts from Google Fonts, so it needs an internet connection to show the 3D mascot and the typefaces.
