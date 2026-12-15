# Ankita & Kaushik wedding invitation

A single-page wedding invitation website: opening doors, an animated palace scene, family scrolls, a photo gallery, a date reveal, the ceremony schedule and an RSVP form.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy

It is a static site with no build step. Upload the folder to any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages).

For GitHub Pages: push this repo, then go to Settings → Pages and choose the `main` branch, root folder.

## Structure

```
index.html        page markup, styles and script
media/            template artwork (purchased Noor template assets)
media/photos/     the couple's photos, cropped for the gallery frames
```

## Editing

- Names, families, gallery captions, ceremonies and the RSVP events are arrays near the top of the `<script>` block in `index.html`.
- Gallery photos are `media/photos/p1.webp` to `p6.webp`.

## External resources

Google Fonts (Cormorant Garamond, Fraunces, Sora, Tiro Devanagari Sanskrit) and Lenis smooth scrolling load from CDNs, so the page needs an internet connection to look exactly right.

## Licence note

The artwork in `media/` comes from the purchased Noor template and stays under that template's licence. The photos in `media/photos/` belong to the couple.
