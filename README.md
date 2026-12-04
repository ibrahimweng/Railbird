# RailBird landing page

One static page. No framework and no build step. The page itself is about 49 KB (about 13 KB gzipped). Fonts are self-hosted and photos load lazily.

## See it on your Mac

```bash
cd ~/Downloads/railbird-landing
python3 -m http.server 8000
```

Open http://localhost:8000. Press Ctrl+C to stop.

## Put it on Vercel

You need Node. If `node -v` fails, run `brew install node` first.

```bash
cd ~/Downloads/railbird-landing
npx vercel          # log in, accept the defaults: gives you a preview URL
npx vercel --prod   # when you're happy: gives you the live URL
```

## Before launch

1. **Links.** Open `index.html`, search for `var LINKS`, and paste the app, X and GitHub URLs. While a link is empty, its buttons show a small "coming soon" message instead of a dead link.
2. **Share image.** Search for `og:image` and change `og.png` to the full URL, e.g. `https://your-site.vercel.app/og.png`. X and WhatsApp need the full URL to show the preview.
3. **Stats.** The four numbers in "Hundreds of millions play" come from the old landing page, with their sources. Check them before launch.

## Files

- `index.html`: the whole page, with its CSS and the small script inline.
- `fonts/`: Geist (variable), Geist Mono 500 and a small Caveat subset for the chalk note.
- `img/`: hall photos and social post previews (WebP).
- `og.png`, `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`.
- `vercel.json`: long caching for fonts and images.
- `CREDITS.md`: photo credits.
