# Juntos

Website for **Juntos** — a private-pay concierge psychotherapy practice for adults in Massachusetts.

Static single-page site (HTML + CSS), ready to host on GitHub Pages or Cloudflare Pages.

## Files
- `index.html` — the site
- `styles.css` — styling
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Publish on GitHub Pages
1. Go to the repository **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then **Save**.
4. Your site publishes at `https://kathrynmann17-design.github.io/juntoswebsite/`.

## Publish on Cloudflare Pages
1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Authorize GitHub and select the `juntoswebsite` repository.
3. Build settings: leave the **build command empty** and set the **build output directory** to `/` (root). This is a static site with no build step.
4. Deploy. Cloudflare gives you a `*.pages.dev` URL and lets you attach a custom domain.

## Before you go live
- Replace the placeholder email in `index.html` (`hello@juntostherapy.com`) with your real practice address.
- Consider adding your own domain in either GitHub Pages or Cloudflare Pages settings.
