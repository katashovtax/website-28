# SEO-readable URL build for Katashov Tax

This build keeps the page content and layout intact, but renames HTML files to clearer, readable URLs.

## Changed safely

- Russian pages use readable Latin transliteration with hyphens.
- English pages use clearer keyword-focused filenames.
- All internal links were rewritten to the new filenames.
- Canonical, hreflang, Open Graph/Twitter URL references and `sitemap.xml` were updated.
- `_redirects` now contains 301 redirects from the previous `.html` filenames to the new filenames for Cloudflare Pages-style hosting.

## Not changed

- Page text/body content.
- Visual layout and CSS.
- JavaScript calculator logic.
- Images and assets.

## After deployment

- Upload the full build, including `_redirects`.
- Check key pages in the browser.
- Submit `https://katashovtax.nl/sitemap.xml` in Google Search Console.
