# iTech — Safety Cabinets / خزائن أمان

Bilingual static site for iTech's Sysbel chemical safety cabinets in Egypt.

- `index.html` — Arabic (RTL), the default page.
- `en.html` — English version.
- The language switch in the header links between the two pages; `hreflang` tags tell search engines they are translations of each other.
- `robots.txt`, `sitemap.xml`, `llms.txt` — crawler and AI-assistant metadata.
- Product, company and FAQ structured data (JSON-LD) is embedded in each page.

## Publish

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
The site then lives at `https://<username>.github.io/<repo>/`.

## Edit

Open a page on GitHub, press the pencil, edit, commit. Every translatable line carries `data-ar="…"` and `data-en="…"`; change both to keep the languages in sync.

If the repository is renamed or moved to a custom domain, update the absolute URLs in the `<head>` of both pages (`canonical`, `hreflang`, `og:*`, JSON-LD), plus `robots.txt`, `sitemap.xml` and `llms.txt`.

<!-- pages rebuild 2026-11-29 -->
