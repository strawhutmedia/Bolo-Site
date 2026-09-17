# Bolo Media — Website

**Live at [https://www.bolo.media](https://www.bolo.media)** (bare `bolo.media`
redirects there, HTTPS enforced everywhere). Fun, Palm Springs–pastel branding
site for Bolo Productions, LLC — pure static HTML/CSS/JS, no frameworks, no
build step.

## Hosting & deployment (read before editing)

- **Host:** GitHub Pages, from this repo.
- **Served branch: `gh-pages`.** `main` is the source of truth and the two
  are kept identical. **Content changes must land on BOTH branches** (edit
  `main`, then merge/fast-forward `gh-pages`) or the live site won't update.
- **`CNAME` file** (contains `www.bolo.media`) binds the custom domain —
  never delete or edit it, or the domain detaches from the site.
- **Enforce HTTPS** is enabled in Settings → Pages. Each HTML page also has
  a one-line inline script bouncing any plain-http visit to https.
- Deploys are automatic: push to `gh-pages` → live in ~30–60 seconds.

## DNS (GoDaddy is registrar and DNS host for bolo.media)

| Record | Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (GitHub Pages) |
| CNAME | `www` | `strawhutmedia.github.io` |

GitHub serves the bare domain and 301s it to `www`. Don't change these
records unless moving hosts.

## Structure

```
index.html      Home — swinging bolo-tie logo, hover sparkles,
                click = boing + confetti, ticker marquee
press.html      Press — festival banner + tilted news cards
team.html       Team — Ryan Tillotson, Alex Wall, William Sterling
style.css       Shared stylesheet (all pages)
assets/         Logo variants, favicon, team headshots (web-sized)
Dockerfile      Legacy artifact from a decommissioned Railway experiment;
                unused by GitHub Pages, harmless to keep or delete
```

## Brand

Palm Springs pastels; the logo's charcoal/gray is used as **trim only**
(borders, outlines, hard shadows). Palette deliberately avoids the
teal/coral/mustard family (too close to "A Cell Phone Movie").

- **Desert sand** `#faf4ec` — page background
- **Flamingo pink** `#f6b8c8` — hero circle, title plaques
- **Pool sky** `#a8d8ea` — ticker, accents
- **Mint** `#abdec6` / **Butter** `#f7e196` / **Lavender** `#cdbcec` — accents
- **Trim charcoal** `#3a3430` / **White** `#ffffff` — ink, borders, cards

Fonts (Google Fonts): **Oswald** (display — matches the logo's condensed
gothic letterforms) + **Nunito Sans** (body — Avenir stand-in, per the logo
package report). Logo source files: Dropbox
`/Straw Hut Team Folder/2_CLIENTS/BOLO/Branding/BoloMedia_Logo_Folder/`.

Fun & motion (all vanilla, no libraries; everything respects
`prefers-reduced-motion`):

- The logo sways; hovering makes it sway harder **and sprinkle stars**
- Clicking it does a squash-and-stretch boing + fires pastel confetti
- Cards pop in on scroll (CSS `animation-timeline: view()`, graceful no-op
  in older browsers); page navigation crossfades (View Transitions API)
- The ticker pauses on hover so it can actually be read

## Open TODOs

- **Team IMDb buttons** use IMDb name-search URLs — swap for exact
  `imdb.com/name/nm…` profile links when available.
- **Nav IMDb/Instagram** point at That Friend's pages as an interim — swap
  for Bolo's own accounts when they exist.
- **Press list** is seeded with That Friend's Tribeca 2026 coverage — add
  new items as they land.

## History

Built August 2026. Design evolved dark-prestige → saturated candy-pop →
**pastel (final)**. First deployed via Railway (custom-domain routing proved
broken on Railway's side; that project was deleted), then moved here to
GitHub Pages per the original brief. The domain previously hosted a Wix site
(cancelled); nameservers were moved from Wix back to GoDaddy during launch.
Pre-history lives in `strawhutmedia/ThatFriend`, branch
`claude/bolo-media-website-nei6qt`, folder `bolo-media/` (now legacy).
