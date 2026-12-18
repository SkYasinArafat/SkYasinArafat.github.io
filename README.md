# Sk. Yasin Arafat — academic portfolio

A static personal website: plain HTML pages, four CSS files (`styles.css` for base and header, `sections.css` for the hero and section type, `components.css` for cards, timeline, profiles and contact, and `blog.css` for the blog) and a small JavaScript file. There is no build step. Each section is its own page: `index.html` (home, with milestones and a blog preview), `about.html`, `research.html`, `education.html`, `courses.html`, `experience.html`, `profiles.html`, `contact.html` and `blog.html` (blog index). Blog posts are root-level pages that start with `blog-`; the first post is `blog-cfd-axial-compressor.html`. Live at https://skyasinarafat.github.io/

## Publish on GitHub Pages

1. Create a repository named `SkYasinArafat.github.io` (or any name), and put all files in the repository root.
2. Push the files to the `main` branch.
3. Open the repository **Settings → Pages**, choose **Deploy from a branch**, and select `main` with the `/ (root)` folder.

The site is served at `https://skyasinarafat.github.io/` (or `https://skyasinarafat.github.io/<repo>/`). All links are relative, so either path works.

## Search engines

The page has a title, description, canonical link, Person structured data and profile links. `robots.txt` and `sitemap.xml` point search engines to the sitemap.

To help the page rank for "Sk. Yasin Arafat":

1. Open [Google Search Console](https://search.google.com/search-console), add the **URL prefix** property `https://skyasinarafat.github.io/` and verify it. The DNS method does not work here, because GitHub owns the `github.io` domain. Use the HTML file method: `googleb893cc5a9d4b13fe.html` is already in the repository root, so just click **Verify**. Keep that file in the repository.
2. In Search Console, open **Sitemaps** and submit `sitemap.xml`.
3. In Search Console, use **URL Inspection** on `https://skyasinarafat.github.io/` and click **Request indexing**.
4. Add the site URL to his Google Scholar, ResearchGate and LinkedIn profiles. Links from those pages help Google connect the name to this page.
5. Wait. A new page usually needs one to four weeks before it shows in results.

Ranking first for a name is not guaranteed. Google decides the order. A personal site with the name in the title, the page heading and the profile links is the strongest signal he controls.

## To update later

The Google Scholar, ResearchGate and LinkedIn links appear in the hero of `index.html`, in `profiles.html` and in `contact.html`. To change them, edit all three files, plus the `sameAs` list in the structured data near the top of `index.html`.

The navigation menu is copied into every page. If you rename or add a page, change the menu in all ten pages, add the page to `sitemap.xml`, and set `aria-current="page"` on its own menu link.

To add a blog post: copy `blog-cfd-axial-compressor.html`, rename it with the `blog-` prefix, replace the text and figures, then add a post card to `blog.html` and the new URL to `sitemap.xml`. Figures go in the repository root (`.webp`, `.jpg` or `.svg`). Mark unpublished results as preliminary. The first post uses `blog-cfd-convergence.webp`, `blog-cfd-rel-velocity.webp` and `blog-cfd-abs-velocity.webp`.

The hero photo is stored in this repository as `photo.jpg` (200 x 200 px). To change it, replace `photo.jpg` with a new square JPEG. The hero `<img>`, the `og:image` tag and the `image` field in the structured data all point to `photo.jpg`. The IBM badge on the Courses page is `badge-ibm-data-analytics-essentials.png`.
