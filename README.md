# Game website (Hugo)

Introduction site for **Santa's Christmas Delivery**, built with [Hugo](https://gohugo.io) (extended, 0.171 or newer).


    hugo server          # live preview at http://localhost:1313/santa-christmas-delivery/
    hugo --minify        # builds to public

## Publish on GitHub Pages

1. Repo **Settings > Pages > Build and deployment > Source: GitHub Actions** (once).
2. Push to `main`. `.github/workflows/hugo.yml` builds the site and deploys it. The workflow sets the right `baseURL`;
   change `baseURL` in `hugo.toml` only for local builds or a custom domain.
3. The site is then at `https://bachduongsolutions.github.io/santa-christmas-delivery/`. The privacy policy page (`/privacy/`) is the URL to give
   Google Play and the App Store, and to put in the game (`SceneBuilder.PrivacyPolicyUrl`).

## Edit

| What | Where |
| --- | --- |
| Store links (while empty the buttons say "Coming soon") | `hugo.toml` > `googlePlayURL`, `appStoreURL` |
| Contact email, studio, description | `hugo.toml` |
| The four play modes, the feature cards | `data/modes.yaml`, `data/features.yaml` |
| Page sections | `layouts/index.html` |
| Look and feel | `assets/css/main.css` (Lilita One, same as the game UI) |
| Privacy policy text | `content/privacy.md` (keep it in step with `docs/release/PrivacyPolicy.md`) |
| Screenshots and art | `static/images/` (web-sized copies of `docs/release/screenshots` and the game art) |
