# SnipForge - landing page

The download page for SnipForge, a screenshot and OCR tool for Windows. Plain static HTML, no build step, no dependencies.

## Files

- `index.html` - the page
- `styles.css` - all styles, self-contained, no web fonts
- `photos/` - the app screenshots and the 15 second demo GIF
- `favicon.svg` - the tab icon
- `.nojekyll` - tells GitHub Pages to serve the files as they are instead of running Jekyll

## Publish on GitHub Pages

1. Create a repository, for example `snipforge`.
2. Push these files to the `main` branch, keeping `index.html` at the root.
3. In the repository: Settings -> Pages -> Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The page appears at `https://<username>.github.io/snipforge/` within a minute or two.

Every path in the page is relative (`photos/01-start.png`, `styles.css`), so it works unchanged at `username.github.io/snipforge/`, at a custom domain, or opened straight from disk. Nothing needs a build step or a server.

## The download button

Both download buttons point at the Windows installer, `SnipForge Setup 1.0.0.exe`, hosted on Google Drive:

```
https://drive.usercontent.google.com/download?id=14HATO7rKZ1oTtVXiRGdUwmthZosFNeMB&export=download&confirm=t
```

That form starts the download directly. If the file is ever moved or replaced, change the `id=` in that URL in both places in `index.html`.

## Editing the page

The markup is plain HTML and the styles are in one file. Text lives in `index.html`; colours, spacing and the type scale are CSS variables at the top of `styles.css` under `.sf`.

The page carries no pricing language on purpose. If that changes, add it in the FAQ section rather than the hero.
