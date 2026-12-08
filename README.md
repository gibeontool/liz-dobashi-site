# Elizabeth Dobashi: notary and officiant website

Static site for Elizabeth Dobashi, mobile notary and wedding officiant in Pierce County, WA. Built by RG Works.

- Plain HTML + CSS, no build step, no JavaScript. Edit the `.html` files directly.
- Hosting: Cloudflare Pages in Liz's own Cloudflare account. Build command: none. Output directory: `/` (leave Root directory empty).
- Fonts: Figtree (self-hosted, SIL OFL, see `assets/fonts/OFL-figtree.txt`).
- Palette and the tile motif come from Liz's illustrated portrait. Colors live at the top of `assets/site.css`.

## Preview locally

```sh
python3 -m http.server 8080   # then open http://localhost:8080
```

## Before launch

See `CONTENT-TODO.md`. In short: confirm prices and wording with Liz, swap the email placeholder, swap the draft portrait, then remove the preview noindex (`_headers`, `robots.txt`, and the `robots` meta tag in each page).

## Legal notice

Washington requires notary advertising by a non-attorney to show the notice in RCW 42.45.230(5). It's on the Notary page and in every page footer. Don't remove it.
