# gregstravelsma.com

Static site for Greg's Travel San Miguel de Allende. Plain HTML and CSS with no
build step, hosted on Cloudflare (a static-assets Worker) from Greg's private GitHub repo.
Only the `site/` folder is published.

```
site/index.html       English page (the default, served at /)
site/es/index.html    Spanish page (keep in step with the English one)
site/404.html         not-found page (site/es/404.html for /es/ addresses)
site/css/site.css     all styles
site/brand/           logo, favicon, touch icon, share.jpg (link preview, 1200x630)
site/photos/          site photos
site/robots.txt       points search engines at the sitemap
site/sitemap.xml      both pages, with their language pairs
wrangler.jsonc        Cloudflare config: serve site/, use the 404 pages
incoming/             Greg's original photos (not committed, see .gitignore)
```

## Preview locally

```bash
python3 -m http.server 8769 --directory gregstravelsma.com/site
```

Then open http://localhost:8769. Run it from `~/Sites/x_other`. Paths start
with `/`, so opening the file directly won't load the CSS or logo.

## Swapping photos

Greg sends photos on WhatsApp; drop them in `incoming/`. To use one, crop it,
save it in `site/photos/` (JPEG, about 1200px wide, under 400 KB, location data
stripped) and point the `<img>` at it in **both** pages, with alt text in each
page's language:

```html
<img class="photo" src="/photos/tour-guanajuato.jpg" alt="Callejón in Guanajuato" width="1200" height="900" loading="lazy">
```

Shapes: tour cards 4:3, `photo tall` 4:5, `photo wide` 16:9, gallery squares.
For the gallery, add or remove `<img>` lines in the `.gallery` block; it looks
best with a multiple of 3 photos. If you change the hero or tour photos, check
`brand/share.jpg` still fits.

## Deploy

Hosted as a Cloudflare **Worker with static assets** (Cloudflare no longer
offers new Pages projects in the dashboard). `wrangler.jsonc` tells it to serve
`site/` and to use our 404 pages. The Worker is connected to Greg's GitHub repo
(gregstravel/website): Build command empty, Deploy command `npx wrangler deploy`.
Every push to `main` goes live in about a minute.

Custom domains (`gregstravelsma.com` and `www.`) are listed under `routes` in
`wrangler.jsonc`; Cloudflare sets up their DNS and certificates on deploy.
www redirects to the bare domain with a Redirect Rule in the dashboard. After launch, verify the domain in Google
Search Console and submit `https://gregstravelsma.com/sitemap.xml`.

## Email

The site lists greg@gregstravelsma.com. Set it up in Cloudflare → Email →
Email Routing: greg@ forwards to Greg's Gmail, and Greg clicks the verification
link Cloudflare sends to that Gmail. To reply *as* greg@, add it in Gmail →
Settings → Accounts → "Send mail as" (SMTP smtp.gmail.com, port 587, his Gmail
address and a Google app password). Add `include:_spf.google.com` to the
domain's SPF record so those replies aren't flagged as spam.

## Facts to confirm with Greg

- Airport drive times (QRO 1h15, BJX 1h30, MEX 3h30, GDL 5h). These are estimates.
- Vehicles: makes and seat counts (the site says Sienna, 6, and a passenger van, 14).
- Clients in the photos are OK being on the site.
- The Spanish copy (Claude's translation; Greg should proofread).
- The hero photo is a screenshot of someone else's picture; replace it with one
  Greg owns.
