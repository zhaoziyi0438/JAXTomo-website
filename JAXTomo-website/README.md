# JAXTomo Website

A responsive, static GitHub Pages landing page for **JAXTomo**, a research project on differentiable seismic travel-time tomography with JAX.

## Preview locally

Open `index.html` in a browser, or start a local server:

```bash
python -m http.server 8000
```

Visit http://localhost:8000.

## Publish on GitHub Pages

1. Create a public GitHub repository (for example, `JAXTomo-website`).
2. Upload the contents of this directory to the repository root, including `.github/workflows/deploy.yml`.
3. In the GitHub repository, select **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Push the files to `main`. The included workflow deploys the site automatically.
5. Find the public address under **Settings → Pages** (typically `https://YOUR_USERNAME.github.io/JAXTomo-website/`).

Alternatively, copy these files into a `docs/` directory in your existing JAXTomo repository, and select **Deploy from a branch → main → /docs** in Pages settings. (Do not use both deployment methods simultaneously.)

## Customize before publishing

- Replace `YOUR_USERNAME` in `index.html` with the GitHub account name.
- Replace the template clone command with **verified setup commands** from your source repository.
- Add a link to the **real JAXTomo source repository**, license, docs, and project citation.
- Confirm technical claims against the actual codebase; the source archive was not available when the site was prepared.
- Replace synthetic demo visuals with actual benchmark or research figures when available.
- Edit typography and layout in `assets/styles.css` and interactive demo graphics in `assets/main.js`.

## Important data note

All visualized velocity sections, travel-time rays, and 3D structures are **synthetic illustrations**. They are not authentic experimental results or verified output from JAXTomo.

## Files

```
index.html                 Landing page
assets/styles.css          Responsive design
assets/main.js             Navigation, demo graphics, model explorer
assets/favicon.svg         Brand icon
.github/workflows/deploy.yml  GitHub Pages automation
.nojekyll                  Disable Jekyll processing
```

No application build step or package dependencies are required. Google Fonts are used when an internet connection is available, with local fallbacks.
