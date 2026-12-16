# Hambasy Studios website

The studio's one-page site: https://hambasy.netlify.app

Plain HTML and CSS, no build step. Netlify publishes this folder as it is (see `netlify.toml`).

## Files

| File | What it's for |
| --- | --- |
| `index.html` | The page, with its search and social-sharing tags and structured data (schema.org) |
| `404.html` | Shown for any address that doesn't exist |
| `robots.txt` | Tells search engines and AI crawlers they may read the site, and where the sitemap is |
| `sitemap.xml` | The list of pages for search engines |
| `llms.txt` | A plain summary of the studio and its apps for AI assistants |
| `site.webmanifest`, `favicon.ico`, `apple-touch-icon.png`, `img/` | Icons and the share image |

## If the address changes

The address `https://hambasy.netlify.app` appears in `index.html`, `robots.txt`, `sitemap.xml` and `llms.txt`. Replace it in all four.

## Adding an app

Copy the `<article class="app">` block in `index.html`, add the app to the structured data, and add it to `llms.txt`.
