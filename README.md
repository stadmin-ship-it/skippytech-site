# Skippy Tech LLC website

Public marketing site for [Skippy Tech LLC](https://skippytech.ai), which builds and operates focused software products across multiple domains. Pinpoint Search is one Shopify-focused product in that portfolio.

This repository is static HTML and CSS only (no build step, no secrets). It is intended for **GitHub Pages** with the custom domain `skippytech.ai`.

## Pages

| Path | File | Purpose |
| --- | --- | --- |
| `/` | `index.html` | Company home |
| `/pinpoint-search/` | `pinpoint-search/index.html` | Pinpoint Search product page |
| (any missing URL) | `404.html` | Custom not-found page |

Privacy policy is **not** stored here. Footers and the Pinpoint page link to:

`https://skippy-search-production.up.railway.app/privacy`

## Edit locally

1. Clone the repo.
2. Open `index.html` in a browser, or serve the repo root with any static server, for example:

```bash
python3 -m http.server 8080
```

3. Visit `http://localhost:8080/`.

Brand colors live in CSS variables at the top of `css/styles.css` (navy `#011B4C`, bright blue `#006FFF`, sampled from the official logo). Brand files:

| Asset | Path |
| --- | --- |
| Full logo | `assets/brand/logoFull.png` (+ `logoFullTransparent.png`) |
| ST mark only | `assets/brand/logoMark.png` (+ `logoMarkTransparent.png`) |
| Favicon | `assets/favicon.ico`, `assets/favicon-32.png`, `assets/apple-touch-icon.png` |
| Open Graph | `assets/og-image.png` (1200×630) |

### Shopify App Store CTA

On `pinpoint-search/index.html`, search for `APP STORE CTA`. Until the listing is live, the page shows a non-link “Coming soon…” badge. When the URL exists, replace that single `<span>` with the linked `<a>` example in the HTML comment.

## Deploy (GitHub Pages)

Deployment uses GitHub Actions (`.github/workflows/pages.yml`) on every push to `main` (and via **workflow_dispatch**).

### One-time repository settings (owner)

1. Open **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions** (not “Deploy from a branch”).
3. After the first successful workflow run on `main`, confirm the site URL.
4. Custom domain: the repo includes a `CNAME` file with `skippytech.ai`. Configure DNS for that domain separately (this project does not change DNS). In Pages settings, you can also enter `skippytech.ai` and enable HTTPS once DNS is ready.

Default GitHub Pages URL for this project site:

`https://stadmin-ship-it.github.io/skippytech-site/`

With the custom domain configured: `https://skippytech.ai/`

## Content boundaries

Keep this public repo limited to marketing copy. Do not add secrets, personal or residential addresses, pricing, internal plans, costs, competitor research, or draft legal terms.
