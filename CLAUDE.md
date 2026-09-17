# CLAUDE.md — Bolo Media website

Context for Claude Code sessions working in this repo. Read this before
changing anything.

## What this is

The live branding site for **Bolo Productions, LLC ("Bolo Media")**, the
production company behind *That Friend* (Official Selection, 2026 Tribeca
Festival). Pure static HTML/CSS/JS — **no frameworks, no build step, no
dependencies**. Keep it that way.

**Live at https://www.bolo.media** (bare `bolo.media` 301s there; HTTPS
enforced). Owner: Ryan Tillotson (ryan@strawhutmedia.com), Straw Hut Media.

## Critical invariants (do not break these)

1. **GitHub Pages serves the `gh-pages` branch, NOT `main`.**
   `main` is the source of truth; the two branches are kept identical.
   Every content change must land on BOTH: commit to `main`, then
   fast-forward/merge `gh-pages` and push it, or the live site won't change.
   ```
   git checkout main        # edit, commit, push
   git checkout gh-pages && git merge main && git push
   git checkout main
   ```
2. **Never delete or edit the `CNAME` file** (contains `www.bolo.media`).
   Removing it detaches the custom domain from GitHub Pages.
3. **Enforce HTTPS is ON** in Settings → Pages. Each HTML page's `<head>`
   also carries a one-line inline script bouncing plain-http visits to
   https — keep it when adding pages.
4. **Never commit secrets.** This is a public repo. API keys/tokens for
   GoDaddy, Railway, etc. do not belong here in any form.

## Hosting & DNS (stable — don't touch unless migrating hosts)

- Host: GitHub Pages from this repo (`strawhutmedia/Bolo-Site`).
  Push to `gh-pages` → live in ~30–60s.
- Registrar + DNS: **GoDaddy** (the domain lives there; do not move it).
  - `@` A records → `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`
  - `www` CNAME → `strawhutmedia.github.io`
- GitHub serves the apex and 301s it to `www`.
- Decommissioned, do not resurrect: the old **Wix** site (cancelled) and a
  **Railway** deployment (custom-domain routing was broken on Railway's
  side; the project was deleted). The `Dockerfile` in this repo is a
  leftover from Railway — unused, harmless.

## Design rules (from Ryan — these were hard-won, respect them)

- Vibe: **fun, goofy, Palm Springs pastel**. Not dark, not prestige-serious,
  not saturated candy-pop (all explicitly rejected).
- Logo charcoal/gray is **trim only** (borders, outlines, hard shadows).
- **Avoid the teal/coral/mustard family** — too close to *A Cell Phone
  Movie* (William Sterling's other film).
- No "Serious films. Unserious people."-style taglines; the design does
  the talking.
- Palette: sand `#faf4ec` (bg), flamingo `#f6b8c8`, pool sky `#a8d8ea`,
  mint `#abdec6`, butter `#f7e196`, lavender `#cdbcec`, trim `#3a3430`.
- Fonts (Google Fonts): **Oswald** (display) + **Nunito Sans** (body) —
  web stand-ins for the logo package's Alternate Gothic + Avenir.
- Motion is vanilla JS/CSS: logo sway + hover sparkles + click
  boing/confetti, scroll-driven card pop-ins (`animation-timeline:
  view()` behind `@supports`), View Transitions crossfade. Everything
  respects `prefers-reduced-motion`. Note: the boing animates the `scale`
  property (not `transform`) so it composes with the sway's rotate.
- Logo source files: Dropbox
  `/Straw Hut Team Folder/2_CLIENTS/BOLO/Branding/BoloMedia_Logo_Folder/`.

## Pages

- `index.html` — hero with swinging bolo-tie logo (click it), ticker
- `press.html` — Tribeca banner + tilted news cards (real coverage)
- `team.html` — Ryan Tillotson (Producer), Alex Wall (Writer·Director·
  Producer), William Sterling (Writer·Director·Producer). That's the whole
  team; don't add anyone without being asked.
- `style.css` — shared stylesheet, all pages

## Open TODOs (safe next tasks)

- Swap team IMDb buttons (currently `imdb.com/find/?q=…&s=nm` searches)
  for exact `imdb.com/name/nm…` profile links.
- Nav IMDb/Instagram currently point at *That Friend*'s pages
  (`imdb.com/title/tt33041195/`, `instagram.com/thatfriendmovie`) as an
  interim — swap for Bolo's own accounts when they exist.
- Add new press items as coverage lands.

## History

Built and launched Aug 2026 in a Claude Code session with Ryan.
Pre-history (design iterations, original build) lives in
`strawhutmedia/ThatFriend`, branch `claude/bolo-media-website-nei6qt`,
folder `bolo-media/` — that copy is legacy; **this repo is canonical**.
