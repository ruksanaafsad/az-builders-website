# AZ Builders website

Static website for AZ Builders, a real estate developer in Mysuru, Karnataka. Live at https://azbuilders.in

## Structure

- `index.html` holds the whole site: markup, styles and script.
- Images and videos sit beside it (`hero.*`, `cat-*`, `project-*`, `find-*`, `type-*`, `gal-*`, `founder.jpg`).
- `CNAME` points GitHub Pages at azbuilders.in. `robots.txt` and `sitemap.xml` are for search engines.

## Editing content

Open `index.html` and find the block that starts with `const SITE=`.

- **Phone, WhatsApp and email:** set the real values in `SITE` and change `placeholder:true` to `placeholder:false`. The call and WhatsApp buttons then appear across the site.
- **What we build:** the `PROJECTS` list holds the five categories, their taglines and images.
- **Map places:** the `PLACES` list holds the landmarks and their coordinates.

## Not yet connected

- The enquiry form validates input but does not send it anywhere. It needs a destination (for example a Google Sheet or a form service).
- Privacy Policy and Terms pages are not written.

## Publishing

The site is served by GitHub Pages from the `main` branch. Pushing a change to `main` updates the live site within a few minutes.
