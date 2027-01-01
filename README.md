# hit-site

The marketing site for **Health Import Tool**, a static page with no build step for English.

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

## What is here

| | |
|---|---|
| `index.html` | The whole front page |
| `privacy/` | Privacy policy. The App Store requires a reachable URL for this |
| `support/` | Support page. The App Store requires one of these too |
| `assets/site.css` | All the styling. The palette and the radial lift are the app's own |
| `assets/brands/` | Strava, Garmin, Wahoo, COROS, Suunto, Polar and Zwift logos, and Apple's official App Store badge |
| `screenshots/` | Real screenshots from a real import, not composites. 1020px wide, JPEG. The phone frame round each is drawn in CSS |
| `404.html`, `robots.txt`, `sitemap.xml` | Housekeeping |
| `tools/og-source.html` | Source for the social card. Not served as a page |

## Languages

English is the source. `de`, `es`, `fr`, `it`, `ja`, `zh-Hans` and `zh-Hant` are built
from it, so never edit those folders by hand. After changing an English page:

```bash
python3 tools/i18n/build.py extract   # refresh tools/i18n/en.json
python3 tools/i18n/build.py check     # lists texts with no translation yet
python3 tools/i18n/build.py build     # writes the language folders and sitemap.xml
```

Translations are in `tools/i18n/<lang>.json`, by the id in `en.json`. The comparison,
support and privacy pages are in English only.

## Where it serves

`https://hit.enalmar.uk/`, from `main` at the repository root.

## About the screenshots

`screenshots/<lang>/` holds the app in each language, taken on HIT 3.0.1. Every one is the
real app, not a composite. If the app's interface changes, retake them.

**Never put a bare screenshot on the page.** Every capture goes inside the CSS
phone frame:

```html
<figure class="device">
  <div class="screen"><img src="screenshots/….jpg" width="1020" height="2216" alt="…"></div>
</figure>
```

The frame draws the titanium edge, the bezel, the Dynamic Island and the side
buttons, all as a share of the phone's width, so it holds at any size. The
island is always drawn because simulator captures only sometimes include it.
Add `sm` for the smaller phones in the four-step flow.

Captured at native resolution (1320px wide), then resized **by width** to
1020px and encoded as JPEG at quality 86. 1020px is 3x the largest size a
phone is displayed at, so they stay sharp on a Retina screen. The originals
live outside the repository; `_captures/` is ignored for that reason.

Two traps, both of which caught me:

- `sips -Z` fits the **longest** side. On a portrait screenshot that sets the
  height and leaves the width far too small. Use `sips --resampleWidth`.
- `sips ... --out <same file>` overwrites in place. Keep the natives somewhere
  else, or a second pass has nothing good to work from.

PNG at this size is 500 to 830KB each; JPEG is 60 to 130KB with no visible
artifacts on the dark interface or its small text. Everything below the hero is
`loading="lazy"`, so a first view fetches the two hero phones and nothing else.

## Claims on this page

Everything stated here is either verifiable in the app's repository or was
observed in a run. Specifically:

- **1,082 activities, 1,180 files, 133 MB** is the reference archive, and the
  screenshots show it being read and written.
- **£9.99** is the UK price, the base price in App Store Connect since HIT 3.0
  went live on 30 December 2026.
- **100 free** is `FreeAllowance.limit` in the app.
- No speed claim appears anywhere on the page, because no timing has been
  measured on a real iPhone.

Do not add a number here that has not been measured.

## The scroll animation is unverified

Sections fade and lift as they are scrolled to, via `IntersectionObserver` in
`index.html`. **Nobody has watched this work.** Every browser available while
the page was built ran the tab in the background, where Chrome suspends
`requestAnimationFrame` and dispatches no scroll events, so neither the
observer nor any scroll-driven alternative could be made to fire. Open the page
in a normal window and check it before relying on it.

What *is* verified is that the page cannot break because of it:

- The CSS shows every section by default. The script opts into hiding them, and
  only once it knows it can reveal them again. Rendering with JavaScript
  disabled produces a byte-identical page to rendering with it enabled.
- A backstop runs for the first fifteen seconds. If anything more than halfway
  up the viewport is still hidden, the effect is abandoned and every section
  goes back to plainly visible.

If the animation turns out not to fire in real browsers, the page still reads
correctly, which is the property worth protecting.
