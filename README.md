# dheerajdesigns.github.io

The **dmagical apps** website, served at <https://dheerajdesigns.github.io>. It shows the apps and
introduces Dheeraj Gangwani, product designer and owner. Plain HTML and CSS, no build step.

| Path | What it is |
| --- | --- |
| `index.html` | Home: hero, one stage per app, about, contact |
| `homecost/index.html` | HomeCost page |
| `404.html` | Not-found page (uses root-relative links) |
| `css/site.css` | All styles. Pick from the scales at the top |
| `fonts/` | Poppins 400 and 600, self-hosted (`OFL.txt` is the licence) |
| `img/og.png` | 1200×630 link preview |
| `app-ads.txt` | AdMob seller file. **Must stay at the root** |

The header and footer are repeated in all three pages. Change them together.

## Add or launch an app

1. Add its colours in `css/site.css`: `.app-name { --stage-a; --stage-b; --stage-text; --stage-muted; }`.
   Text must reach 4.5:1 on both ends of the gradient.
2. Add an icon and screenshots to `img/` (WebP, 360 and 720 wide).
3. In `index.html`, add a `.tile` in the hero and a `<section class="stage app-name">` in `#apps`.
   Use the HomeCost section for a live app and the Astro Numero one for an app in development.
4. Copy `homecost/index.html` for its own page, then add that page to `sitemap.xml` and the footer.

The hero sentence is about the company, not an app, so it should not need to change much.

## Rules

- Keep HomeCost's "not affiliated with any government entity" notice and its CBIC and NGDRS links on
  both pages. This is the developer website on Google Play, and reviewers read it.
- Only claim what the store listing claims. No invented ratings, download counts or dates.
- The logo comes from `brand/dmagical-icon.html` in the `dream-home-budget-calculator` repo. Change
  both together. The Google Play icon is Google's own artwork; do not recolour it.

## app-ads.txt

It declares publisher `pub-7736139837876672`. If the AdMob account changes, change this file or ad
demand drops. Check it after any change:

```bash
curl -sS https://dheerajdesigns.github.io/app-ads.txt
```
