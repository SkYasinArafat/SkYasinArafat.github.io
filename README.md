# Sk. Yasin Arafat — academic portfolio

A static personal website: plain HTML, CSS and a small JavaScript file. There is no build step. Live at https://skyasinarafat.github.io/

## Publish on GitHub Pages

1. Create a repository named `SkYasinArafat.github.io` (or any name), and put all files in the repository root.
2. Push the files to the `main` branch.
3. Open the repository **Settings → Pages**, choose **Deploy from a branch**, and select `main` with the `/ (root)` folder.

The site is served at `https://skyasinarafat.github.io/` (or `https://skyasinarafat.github.io/<repo>/`). All links are relative, so either path works.

## Search engines

The page has a title, description, canonical link, Person structured data and profile links. `robots.txt` and `sitemap.xml` point search engines to the sitemap.

To help the page rank for "Sk. Yasin Arafat":

1. Open [Google Search Console](https://search.google.com/search-console), add the property `https://skyasinarafat.github.io/` and verify it. The easiest way is the HTML tag method: copy the tag Google gives you into the `<head>` of `index.html`, commit, then click verify.
2. In Search Console, open **Sitemaps** and submit `sitemap.xml`.
3. In Search Console, use **URL Inspection** on `https://skyasinarafat.github.io/` and click **Request indexing**.
4. Add the site URL to his Google Scholar, ResearchGate and LinkedIn profiles. Links from those pages help Google connect the name to this page.
5. Wait. A new page usually needs one to four weeks before it shows in results.

Ranking first for a name is not guaranteed. Google decides the order. A personal site with the name in the title, the page heading and the profile links is the strongest signal he controls.

## To update later

The Google Scholar, ResearchGate and LinkedIn links appear in the hero, the Profiles section and the Contact section of `index.html`. To change them, edit all three places, plus the `sameAs` list in the structured data near the top of the file.

The hero photo is `photo.svg`: a small SVG wrapper around a 200×200 square JPEG crop, so the repository holds only text files. To change the photo, rebuild that wrapper from a new square JPEG and keep the file name, or add a real `.jpg` file and point the `<img>` tag in `index.html` at it.
