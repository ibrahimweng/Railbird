# RailBird landing page

One static page. No framework and no build step. The page itself is about 102 KB (about 30 KB gzipped). Fonts are self-hosted, photos load lazily, and the video loads only once you scroll.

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

## Chalkboard: make a post

Open `/chalkboard` on the site (http://localhost:8000/chalkboard/ on your Mac). Pick a design, write the lines, choose the size and light or dark, then download the PNG. The logo, date, mode and site fill the corners on their own, so every post stays on brand.

- 14 designs in three groups: match day, feed, and profile and articles (X header, article cover, profile picture).
- Sizes: post 1080×1350, square 1080×1080, story 1080×1920, wide 1600×900, article cover 1500×600, X header 1500×500, profile picture 800×800.
- Photos go inside a ball or the O of a word. Four hall photos come with it; your own photo stays in the browser and is never uploaded.
- What you type is kept in this browser, so you can come back to it. "Start this design over" clears it.
- It is not linked from the landing page and asks search engines not to list it. Share the link with whoever makes your posts.

## Files

- `index.html`: the whole page, with its CSS and the small script inline.
- `chalkboard/index.html`: the post tool, one file with its CSS and script inline.
- `fonts/`: Geist (variable) and Geist Mono 500, plus the `-ext` files with accented letters (Ł, ğ, ş) for Chalkboard.
- `img/`: snapshots from the hall, the video poster, social post previews and the Chalkboard photos `chalk-*` (WebP).
- `video/`: the montage for "Hundreds of millions play", in two sizes (MP4).
- `og.png`, `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`.
- `vercel.json`: long caching for fonts, images and video.
- `CREDITS.md`: photo, video and font credits.
