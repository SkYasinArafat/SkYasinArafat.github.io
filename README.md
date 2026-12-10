# Sk. Yasin Arafat — academic portfolio

A static personal website: plain HTML, CSS and a small JavaScript file. There is no build step.

## Publish on GitHub Pages

1. Create a repository named `<username>.github.io` (or any name), and put `index.html`, `styles.css`, `script.js` and this README in the repository root.
2. Push the files to the `main` branch.
3. Open the repository **Settings → Pages**, choose **Deploy from a branch**, and select `main` with the `/ (root)` folder.

The site is then served at `https://<username>.github.io/` (or `https://<username>.github.io/<repo>/`). All links are relative, so either path works.

## To update later

The Google Scholar, ResearchGate and LinkedIn links appear in the hero, the Profiles section and the Contact section of `index.html`. To change them, edit all three places. The `SYA` monogram is CSS only. If you want a photo instead, replace the `.hero__monogram` element with an `<img>` tag and add the image file.
