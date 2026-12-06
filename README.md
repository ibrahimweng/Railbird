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

## Chalkboard: make a post for X

Open `/chalkboard` on the site (http://localhost:8000/chalkboard/ on your Mac). Pick a design, write the lines, choose the size and light or dark, then post it on X. The logo, date, mode and site fill the corners on their own, so every post stays on brand.

- 19 designs in four groups: match day, tournament (the event, the bracket, the order of play, the field), feed (including "How a rail works" for new followers), and your X profile (header, profile picture, article cover).
- Sizes, all for X: Tall 1080×1350 (4:5, takes the most room in the phone timeline), Square 1080×1080, Wide 1600×900 (16:9, shows in full on phone and web), X header 1500×500, profile picture 800×800, article cover 1500×600.
- "On X" shows the post as it looks in the timeline, with your words above the image. Headers and profile pictures show on a profile. "Image only" shows the image alone.
- Words for the post: a suggestion is written from what is on the image. "Suggest another" gives a different one, or write your own. The counter counts the way X does (a link is 23). Notes point out what the brand avoids: "bet", promising a win, exclamation marks, and a Live post without the unaudited line.
- Image description: written for you. Paste it under "Add description" on X.
- Post on X: on a phone it opens the share sheet with the image and the words; pick X. On a computer it copies the image and opens X with your words; paste the image in. Copy image and Download PNG are there too.
- The bracket: list the players in draw order, then tap a name in the preview (or pick the winner in the form) to move them on. Tap again to undo.
- Photos go inside a ball or the O of a word. Four hall photos come with it; your own photo stays in the browser and is never uploaded.
- What you type is kept in this browser, so you can come back to it. "Start this design over" clears it.
- It is not linked from the landing page and asks search engines not to list it. Share the link with whoever makes your posts.

## Files

- `index.html`: the whole page, with its CSS and the small script inline.
- `chalkboard/index.html`: the X post tool, one file with its CSS and script inline.
- `fonts/`: Geist (variable) and Geist Mono 500, plus the `-ext` files with accented letters (Ł, ğ, ş) for Chalkboard.
- `img/`: snapshots from the hall, the video poster, social post previews and the Chalkboard photos `chalk-*` (WebP).
- `video/`: the montage for "Hundreds of millions play", in two sizes (MP4).
- `og.png`, `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`.
- `vercel.json`: long caching for fonts, images and video.
- `CREDITS.md`: photo, video and font credits.
