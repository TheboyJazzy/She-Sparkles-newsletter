# She Sparkles Community Newsletter — December 2026

A mobile reader for the December 2026 newsletter, *The Harvest of Our Becoming*. Twelve
pages you swipe through, rebuilt from the Canva/PDF original in the same burgundy-and-cream
design, with the original print page available behind the **Original** button.

Plain static files. No build step, no framework CLI, no dependencies to install.

---

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The whole app — markup, styles and logic in one file |
| `img/` | 27 photos and botanicals lifted out of the PDF, as WebP |
| `pages/` | The 12 original pages as scans, for the **Original** view |
| `vendor/` | React 18.3.1 and htm 3.1.1, served locally so nothing depends on a CDN |
| `icons/` | App icons for the home screen and browser tab |
| `og-cover.jpg` | The 1200×630 card shown when the link is shared |
| `site.webmanifest` | Makes it installable as an app on a phone |
| `netlify.toml` | Publish directory and cache headers |

About 2.4 MB in total. The first screen pulls roughly 870 KB; the page scans load only
when someone opens the **Original** view.

---

## Put it on GitHub

1. Create a new repository on GitHub — `shesparkles-newsletter` is a reasonable name.
   Leave "Add a README" unticked, since there's one here already.
2. In a terminal, from inside this folder:

   ```bash
   git init
   git add .
   git commit -m "She Sparkles newsletter — December 2026"
   git branch -M main
   git remote add origin https://github.com/TheboyJazzy/shesparkles-newsletter.git
   git push -u origin main
   ```

   Swap in your own repository URL if you named it differently.

If you'd rather not touch the terminal, use GitHub's **Add file → Upload files** and drag
the whole folder in. Keep the folder structure — `img/`, `pages/` and `vendor/` must stay
as they are or the images and scripts won't resolve.

---

## Host it on Netlify

1. Go to [app.netlify.com](https://app.netlify.com) and sign in with GitHub.
2. **Add new site → Import an existing project → GitHub**, then pick the repository.
3. Netlify reads `netlify.toml`, so leave the build settings alone:
   - Build command: *empty*
   - Publish directory: `.`
4. **Deploy**. It takes a few seconds — there's nothing to compile.
5. Under **Site configuration → Change site name**, set something readable, so the address
   becomes `shesparkles-newsletter.netlify.app` rather than a random name.

### Your own domain

If She Sparkles wants it on `newsletter.shesparkles.org`:

1. In Netlify: **Domain management → Add a domain → Add a custom domain**.
2. Enter `newsletter.shesparkles.org`.
3. At whoever hosts the `shesparkles.org` DNS, add a **CNAME** record pointing
   `newsletter` at the Netlify address Netlify shows you.
4. Wait for DNS to propagate, then turn on **HTTPS** in Netlify — the certificate is free
   and automatic.

### No GitHub at all

Netlify's **Sites** page has a drag-and-drop box. Drop this folder straight onto it and
it's live. Quick, but you lose version history and you'd re-drag for every update.

---

## The link preview

Shared on WhatsApp, Facebook, LinkedIn, X or Slack, the link shows `og-cover.jpg` —
the portrait December cover standing beside the masthead — above the title and strapline.

### Why the card is landscape

The sharing apps, not the site, decide the shape. WhatsApp, Facebook and LinkedIn fit a
link preview into roughly a 1.91:1 landscape frame. A portrait image handed to them is
either centre-cropped — losing the masthead at the top and the wreath at the bottom — or
demoted from the big banner to a small square thumbnail beside the text.

So `og-cover.jpg` is 1200×630, with the portrait page shown *inside* it. The newsletter
still reads as a newsletter, and nothing gets cropped on any platform.

`og-cover-portrait.jpg` is the plain portrait cover, included if you want it. Telegram and
iMessage render tall images well, so it is a reasonable choice if those are where the
newsletter mostly gets shared. To use it, point the `og:image` and `twitter:image` tags at
that filename and change `og:image:width`/`og:image:height` to `1000` and `1414`. Expect
WhatsApp and Facebook to show it smaller.

The tags use relative paths, which WhatsApp and most crawlers resolve on their own. To
make it certain, once you know your address open `index.html`, find the commented block
near the top, and:

1. Change `content="og-cover.jpg"` to the full address, in **both** the `og:image` and
   `twitter:image` tags, e.g.
   `content="https://shesparkles-newsletter.netlify.app/og-cover.jpg"`.
2. Uncomment the `og:url` line and put the same address in it.

Then push. Two things to know about how these previews behave:

- **WhatsApp and Facebook cache aggressively.** If you share the link before the image
  is in place, the preview stays blank for a while. Clear it with Facebook's
  [Sharing Debugger](https://developers.facebook.com/tools/debug/) — paste the address
  and press **Scrape Again**.
- **WhatsApp only fetches a preview for the first person** who sends a given link; after
  that it reuses what it cached. So test with the final address, not a draft one.

For next month's issue, rebuild `og-cover.jpg` at 1200×630 from the new cover. Keep the
filename, since the address is baked into the tags.

---

## Adding it to a phone's home screen

Once it's hosted, it installs like an app — the manifest and icons are already set up.

- **Android (Chrome):** open the site → menu → *Add to Home screen*.
- **iPhone (Safari):** open the site → Share → *Add to Home Screen*.

It then opens full-screen with the She Sparkles icon and no browser bars.

---

## Updating it for next month's issue

1. Replace the photos in `img/` and the scans in `pages/`.
2. Edit the text in `index.html` — each page is its own function, `P1()` through `P12()`,
   near the bottom of the file. They read as plain HTML.
3. Commit and push. Netlify rebuilds on its own.

Keep image filenames unique when the content changes (`tanya-dec.webp` rather than reusing
`tanya.webp`). The cache headers in `netlify.toml` tell browsers to hold onto `img/` and
`pages/` for a year, so a reused filename can serve the old picture to anyone who has
already visited.

---

## Notes

- Fonts (Cormorant Garamond, Cormorant SC, Libre Baskerville, DM Sans) come from Google
  Fonts. Everything else is served from your own domain. If Google Fonts is unreachable,
  the page falls back to Georgia and Arial and stays perfectly readable.
- The reflection notes on page 11 save to `localStorage` — they live in that one reader's
  browser, are never uploaded, and nobody else can see them.
- There is no offline mode. If you want one, a small service worker caching `img/`,
  `pages/` and `vendor/` would do it — worth it for readers on patchy mobile data, but
  remember to version the cache whenever you publish new content.
