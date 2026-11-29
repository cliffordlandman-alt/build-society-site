# Build Society landing page

Bilingual (Arabic default, English toggle, proper RTL) marketing site for Build Society.

## Brand assets

- `assets/logo.png` is the official logo file, used as-is (not redrawn or recoloured). Site background is the logo navy `#080818`, with purple–pink–orange gradient accents and orange highlights.
- `assets/profile.png` is used as the hero badge, favicon / apple touch icon source, and Open Graph image.
- `assets/promo.mp4` is a web-compressed, muted 22s vertical loop (~1.1 MB, 720p) of the official promo. Original: `/workspace/abdo/build-society-tiktok.mp4` (4.9 MB).

## Offer (as specified)

- Headlines: "Your business online in one day" / "موقعك جاهز في يوم واحد"
- Pay only when it's done
- AED 850 first year, renewal AED 425 / year
- Tagline: "Build different. Together."
- WhatsApp: +971 54 153 0878 → https://wa.me/971541530878 with a prefilled message (language follows the toggle)
- Footer: "Powered by LaunchRiot" (links to https://launchriot.online)
- Audience: Arabic-speaking UAE small business owners (salons, barbers, shops)

## Preview locally

```bash
cd /workspace/build-society-site
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/

## Deploy

Static files only (`index.html`, `styles.css`, `app.js`, `manifest.json`, `assets/`). Not deployed yet — needs a domain and Hostinger (or other) publish approval. After a live URL exists, set absolute `og:image` / `og:url` and the start URL in `manifest.json`.
