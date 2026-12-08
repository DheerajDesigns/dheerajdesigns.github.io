# dheerajdesigns.github.io

The **dmagical apps** developer site, by Dheeraj Designs —, served at <https://dheerajdesigns.github.io>.

The mark is the dmagical logo from `brand/dmagical-icon.html` in the
`dream-home-budget-calculator` repo, inlined as an SVG symbol. The page's colours,
type, spacing and elevation all come from the token scales at the top of
`index.html` — add to those scales rather than hand-picking a value.

It exists for two reasons:

1. **A developer website** to list on the Google Play store listing.
2. **`app-ads.txt` at the domain root** — AdMob crawls
   `<developer website>/app-ads.txt` to verify authorised sellers. It must be at
   the root, which is why this is a GitHub Pages *user* site and not a project
   site like `dream-home-privacy`.

`app-ads.txt` declares publisher `pub-7736139837876672`. If the AdMob account
ever changes, this file must change with it or ad demand drops.

Verify after any change:

```bash
curl -sS https://dheerajdesigns.github.io/app-ads.txt
```
