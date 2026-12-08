# DropZone website

Static official landing page for DropZone, published at <https://yaserzarifi.github.io/Dropzone/> through GitHub Pages.

## Deploy

The `Deploy website` workflow builds the static site from `main` and publishes it to GitHub Pages on every push. In the repository settings, ensure Pages uses **GitHub Actions** as its build and deployment source. The workflow needs no secrets.

## Google Search Console

The canonical URL, crawlable `robots.txt`, and `sitemap.xml` are prepared for the GitHub Pages project URL. The page explains recursive scanning and preserving the parent folders of extracted files. To verify ownership:

1. Add the URL-prefix property `https://yaserzarifi.github.io/Dropzone/` in Google Search Console.
2. Select HTML tag verification. Add Google's exact `google-site-verification` meta tag to `index.html` inside `<head>`.
3. Push to `main`, wait for the Pages deployment, then complete verification in Search Console.
4. Submit `https://yaserzarifi.github.io/Dropzone/sitemap.xml` under Sitemaps.

No verification token has been fabricated. Revisit canonical, sitemap, and structured-data URLs if the repository is renamed or a custom domain is configured.

## Files

- `index.html`: semantic landing page and SEO metadata
- `styles.css`: responsive visual design
- `assets/`: original SVG identity and social preview artwork
- `robots.txt`, `sitemap.xml`: crawler support
