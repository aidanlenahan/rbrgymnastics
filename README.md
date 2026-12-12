# RBR Gymnastics website

Source for [rbrgymnastics.com](https://rbrgymnastics.com/), the site of the Gymnastics Excellence Fund, Inc., a 501(c)(3) that pays for the Red Bank Regional High School gymnastics team.

The site started in WordPress (Astra theme with Spectra blocks). It is now a static export served by GitHub Pages, so there is no WordPress admin, database or build step. Edit the HTML files directly.

## Run it locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000. Navigation uses clean URLs (`about`, `team`), which GitHub Pages maps to `about.html`; with the plain Python server, open the `.html` file directly.

## Layout

| Path | What it is |
|---|---|
| `index.html`, `about.html`, `team.html`, `donate.html`, `contact.html`, `404.html` | One file per page |
| `wp-content/` | Theme and plugin CSS/JS, fonts and uploaded images from the WordPress export |
| `wp-content/rbr-overrides.css` | Hand-written fixes (link contrast, About page width). Loaded last on every page, so changes go here rather than in the exported CSS |
| `wp-includes/` | WordPress core CSS/JS the pages still load |
| `sitemap.xml`, `robots.txt` | SEO |
| `CNAME` | Custom domain for GitHub Pages |
| `.dnsconnect.md` | DNS records for pointing the domain at GitHub Pages |

## Common edits

- **Donor list:** `donate.html`, under "Our Donors".
- **Donation links:** the Zeffy form (home page) and GoFundMe widget (`donate.html`).
- **Team roster and photos:** `team.html`; images live in `wp-content/uploads/`.
- **Dark mode:** the toggle in the corner comes from the exported WP Dark Mode plugin (`wp-content/plugins/wp-dark-mode/`). Check new colors in both modes.

## Contact

thegymnasticsexcellencefund@gmail.com
