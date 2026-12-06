# Portfolio

My personal portfolio: a single static page (`index.html`), no build step.

## Publish on GitHub Pages

1. Create a new **public** repository named exactly `MohamedAkramOkasha.github.io`.
2. Upload everything in this folder (`index.html`, `README.md` and the `assets/` folder) to the repository root.
   On github.com: **Add file → Upload files**, drag the files and the `assets` folder in, then **Commit changes**.
3. Open **Settings → Pages** and check that the source is **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute or two the site is live at <https://mohamedakramokasha.github.io>.

## Updating it

- **Edit text:** change `index.html` directly on GitHub (pencil icon) and commit. The site updates in about a minute.
- **New CV:** replace `assets/Mohamed_Akram_CV.pdf`, keeping the same file name.
- **New project:** copy one `<article class="project">` block (featured) or `<div class="card">` block (smaller card) and edit it.
  Put screenshots in `assets/`.
