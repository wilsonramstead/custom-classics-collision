# Custom Classic's Collision and Motorcycle Refinishing — Demo Site

Demo-first pitch site for **Custom Classic's Collision and Motorcycle Refinishing**, Brandon, FL.
Single self-contained `index.html` (inline CSS + minimal JS), no build step, works from `file://`
and with JavaScript disabled.

## Business

- **Name:** Custom Classic's Collision and Motorcycle Refinishing
- **Address:** 1018 W Brandon Blvd #110, Brandon, FL 33511
- **Phone:** (813) 681-9544 → `tel:+18136819544` / `sms:+18136819544`
- **Rating:** 4.8★ over 273 Google reviews
- **Niche:** the only **motorcycle-refinishing** demo in the portfolio — collision + auto paint +
  full custom bike work under one roof.

## Angle

"Don't judge it by the storefront." Multiple reviewers admit they were skeptical pulling up, then
were completely blown away by flawless paint. Honest **flat quotes** where competitors gave vague
hourly rates; the crew asks if you want anything else handled while parts are already off; chrome
deletes, headlight restoration, motorcycles **and** collision. Team framing (crew led by Tyson;
Manny referenced in a real review) — no owner-shrine section.

## Design

- **Palette:** midnight blue-graphite base (`#0C1016` / `#182029`) + candy-teal→orchid metalflake
  gradient (`#25C7BC → #B77BE0`), chrome/silver text, warm amber review stars. The candy-flake
  direction was pre-cleared as distinct from siblings **Goliath** (ink/chrome/red) and **Trinity**
  (porcelain/oxblood/brass). Hero photo (a real metalflake Ducati tank) literally embodies the
  candy-teal identity.
- **Fonts:** display **Oranienbaum** (elegant classical serif, suits "Custom Classic's"), body
  **Yantramanav** (weights 300/400/500/700). Both pre-assigned + verified unused across the
  portfolio. Note: Yantramanav has no 200 weight — the available lighter weight is 300, used here.

## Images (Unsplash — placeholders, swap for the shop's real work after sale)

All HTTP 200, viewed for topical fit, and globally unique (0 collisions across all
`websites/*/index.html`):

- Hero + og:image — `photo-1783791088594-acc82bbb7199` (metalflake blue-teal motorcycle tank)
- Angle / booth — `photo-1674632917616-051b4d6970e3` (gloved painter spraying a car hood)
- Motorcycle feature — `photo-1780853740000-441ba8208ed5` (graphite custom cruiser, chrome pipes)
- Gallery — `photo-1674632917668-6237bad1347d` (masked bare-metal fender, prep)
- Gallery — `photo-1783668992941-a52bb1f59c42` (custom flame chopper)
- Gallery — `photo-1776073455776-f6eb705a2aab` (airbrushed touring bike)
- Gallery — `photo-1515569067071-ec3b51335dd0` (restored headlight / deep red gloss)

## Reviews used (real names, real content)

- **Adolfo Rivera** 5★ — skeptical pulling up, "completely blown away… the paint job was flawless."
- **Olga Roman** 5★ — "20 out of 10," outrageous/vague hourly quotes elsewhere, Custom Classic's
  gave clarity and a fair flat price.
- **Casey Summers** 5★ — chrome delete + headlight restoration, "the quality speaks for itself."

## Domain

- `customclassicscollision.com` is **TAKEN** — it may already belong to the shop. **Verify
  ownership** before pitching; if it's theirs, the pitch is "point your domain at the new site."
- If not theirs, suggested alternative: **`customclassicsbrandon.com`** — **verify availability via
  RDAP before purchase.**

## Compliance (Wilson's Websites playbook)

- `noindex` meta + `<!-- DEMO: remove noindex when site goes live -->`
- E.164 `tel:` / `sms:` links; absolute `og:image`; `og:url` → GitHub Pages URL
- "Website by Wilson Innovations" footer → https://wilsoninnovations.net
- `AutoBodyShop` JSON-LD with `aggregateRating` (4.8 / 273)
- No fixed call bar, no owner-shrine, no contact form
- Nothing invented: no hours, emails, license numbers, founding years, "licensed/insured" or 24-7
  claims. Copyright year is the current year, not a founding date.
- Mobile guardrails: `overflow-x:clip`, brand name wraps ≤560px, longhand vertical padding,
  `min-width:0` on grid/flex children.

## Deploy (when approved — do NOT auto-deploy)

```
git init && git add -A && git commit -m "Custom Classic's demo site"
gh repo create wilsonramstead/custom-classics-collision --public --source . --push
gh api -X POST repos/wilsonramstead/custom-classics-collision/pages -f "source[branch]=master" -f "source[path]=/"
```

Live URL: https://wilsonramstead.github.io/custom-classics-collision/
