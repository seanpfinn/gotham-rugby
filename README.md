# Gotham Knights RFC — redesign proposal

[![Gotham Knights social preview: a gold portcullis lifts over the Knights in full flight, the headline We are Knights lands, the club's milestones roll by and the mobile tab bar rises](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **gotham.rugby**, the website of Gotham Knights Rugby Football Club, New York City's gay and inclusive rugby club (founded 2001, a 501(c)(3), P.O. Box 30353, New York, NY 10011). The live site is a recent Squarespace build with good copy; this proposal keeps that voice and fixes what's holding it back in search, sharing and conversion.

## Concept

**The gate's open.** The club's own promise is "all bodies, all levels, zero gatekeeping," and the club is called the Knights. So the hero opens with a gilded portcullis down over the team photo. On load it ratchets up in two clanks and springs into the header, leaving its spikes as a crenellated edge under the nav. The gatekeeping literally lifts.

Around it, the page reads like a knights' hall: the free intro session as a gold **gate pass** ticket, the club's history as **heraldic banners** hanging from a gold rod (2001 → 2026), and a **position finder** where you pick what you've got ("Built like a fridge," "Fast. Really fast.") and the matching positions light up on a pitch, answering the site's own line: "a game that has a position for every body type. Yes, yours."

**Page order:** photo hero (portcullis) → stats + "I'm…" chips → Come find your pack (pillars + photos) → Intro session ticket → Next up (schedule) → A knight's legacy (banners) → Position finder → What it costs → FAQ → Donate/sponsor → footer.

**Carried over from the live brand:** the shield-and-dragon crest and wordmark (keyed from the live `Artboard 1.webp`), navy `#0D1D41`, gold `#FEC526`, cream `#FBF7EE` / `#F3ECDC`, ink `#11151F`, Hanken Grotesk for body (the live body face), a heavy geometric display (Montserrat 900, standing in for the licensed Gotham the site uses), the navy chevron cut under the hero photo, the club's own photos (hotlinked from its Squarespace library), and its phrases ("Come find your pack," "We'll teach you to tackle. And be tackled.," "Your money becomes rugby.").

## Audit summary (live site, December 3, 2026)

1. **The best recruiting content is invisible to search and link previews.** The homepage "Next up" schedule (and its "Come try it" link to the Dec 10 intro) is rendered client-side. Without JavaScript the `#schedule` section is a blank 926px block, there's no `Event` structured data, and the only JSON-LD is Squarespace's default `WebSite` with an empty description. The practice schedule otherwise lives inside Instagram graphics (text in images). → Server-rendered schedule markup, `SportsEvent` for the intro, `SportsOrganization` + `FAQPage` JSON-LD (this build).
2. **The free intro session isn't in the nav or the hero.** `/intro` is a strong page (Dec 10, The Ground NYC, what happens, what to bring) but it's reachable only from the schedule widget, via a link carrying `utm_source=homepage` (internal UTM tags overwrite real campaign attribution). The hero CTA goes to the generic Play Rugby page. → Hero CTA, chips and tab bar all point at the intro; drop internal UTMs.
3. **Social previews are small and identical on every page.** `twitter:card` is `summary` (small square), `og:image` is served over `http://`, every page shares one "Social Banner.png," and there's no `og:image:alt`. → `summary_large_image`, https, per-page images; this build ships a 60 fps OG video + image.
4. **Schedule facts conflict.** Instagram says Sunday lifting starts "December 5" (a Saturday) and its graphic lists 5/12/19 Dec; the December schedule graphic lists Sundays 12/06, 12/13, 12/20; the site's own calendar shows no lifting sessions at all. → Confirm and put lifting on the official calendar.
5. **Stale and missing pages.** The FAQ still says "Bingham Cup 2026 is in Australia" while About says the Shield was "just brought home"; Our Legacy jumps from 2016 to 2026. `/about2` duplicates `/about` (same title, description and copy) and is what the mobile "About" folder links to. `/dues` renders blank with no description, yet a "Players, it's time to pay dues!" bar shows on the recruit-facing Play Rugby page.
6. **Homepage IA buries the story.** The homepage is hero → Instagram → FAQ; the founding in Mark Bingham's memory, the 2010 Bingham Cup title, hosting the 2006 Bingham Cup and the 2026 Shield are two clicks deep. There's no cost info above the FAQ and no donate path on the homepage.
7. **Accessibility:** the hero image has empty alt; 8 links/buttons without accessible names (the Instagram grid links); 3 targets under 24px; Instagram image alt text is captions cut mid-word with raw HTML entities (`&rsquo;`) on 8 images; the empty `#schedule` section is the "Schedule" nav target for no-JS users. → This build: **0 axe violations** at 1440 and 390px.
8. **Hygiene:** a Squarespace cart link (`/cart`, "0") is in the header markup on a site with no shop; Instagram link is `http://`; contact is form-only (no role email), fine but worth a `press@`/`sponsorship@` alias for media.

## What's in the redesign

- **Portcullis hero:** gold SVG-pattern portcullis over the team photo (`AW904407`), ratchets up on load (two clanks, then a spring), spikes stay as the hero's top edge. "We are Knights." + *All bodies, all levels, zero gatekeeping.* Stats band (years computed from 2001, 60+ players, 2026 Bingham Shield) and "I'm…" chips (New to rugby / Played before / Not sure where I'd fit / Here to support) that jump to the right section.
- **Come find your pack:** three pillars from the club's copy, photo collage (post-match carry, scrum, kick, squad).
- **Intro session ticket:** gold stub (Thursday 10 December, 8–9 PM, arrive 7:30), the four "what happens" steps, where/cost/wear, reminder + directions. **Date-gated:** after 9 PM ET on Dec 10 it becomes "Every practice is open to new players" and every CTA switches to Play Rugby.
- **Next up:** the winter schedule as real markup (Tue speed at McCarren Park, Thu indoor at The Ground, Sun lifting at CrossFit Wall Street, the Dec 7 AGA), filtered by Training / Strength / Club (`aria-pressed`, `aria-live` count), past sessions drop off by New York date, "Today" badge, "Show the whole winter."
- **A knight's legacy:** founding story + the blue-and-gold quote, then eight banners (2001, 2004, 2006, 2008, 2010, 2015, 2016, 2026) that unfurl when scrolled into view; snap row with prev/next.
- **Position finder:** seven trait chips → positions light up on an SVG pitch (`role=img`, live title) with an `aria-live` readout; readout height reserved for its tallest state; plays a 1→15 light-up beat when it scrolls into view.
- **What it costs:** $0 to try / $225 a season ($450 a year) / sliding scale, plus how to start and what to bring.
- FAQ (native `<details>`, text matches `FAQPage` JSON-LD), Donate / Venmo / PayPal / Sponsor, footer with the 501(c)(3) line.
- **Mobile tab bar** (≤980px): crest · Schedule · Positions · Story · **Try it free** pill; scroll-spy on the three sections; rises after the gate finishes, visible through the footer, hidden on desktop.

## Spacing, type & performance

- Tokens 8/12/16/24/32/48/64px; section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--lh-tight:1.06`, `--track-label:.12em`.
- Fonts: Montserrat 800/900 (display), Hanken Grotesk 400–700 (body), Literata 600 italic (accents, quotes). No Playfair or hairline serifs; smallest text is 12px uppercase labels.
- Text colors checked against every background: gold text only on navy/ink (10.4:1); `--gold-ink #7A5500` for gold-toned text on cream (5.7:1); muted `#5B6170` ≥5.2:1.
- One rAF scroll handler with `getBoundingClientRect()` (banner unfurl, position beat, scroll-spy); one `drop-shadow` on the gate; no blend modes, no `backdrop-filter`.
- Load sequence: header → portcullis ratchets up → eyebrow and headline lines rise from padded masks → lede, CTAs, stats, chips → tab bar last. Gated on `load` + `fonts.ready` + 250ms (4s fallback); reduced motion shows the final state; no JS shows the gate already raised.
- Verified at 1440/390/360: no horizontal overflow, no console errors, axe 0 violations, no targets under 24px, tab bar visible at hero/mid/footer with and without reduced motion, one spy item per mapped section, readout height constant across all seven picks at every width, menu focus/Escape OK.

## Notes before launch

- **Crest/wordmark** keyed from the live 1500px webp; replace with the club's master vector (`logo.png`, `shield.png`, `favicon.svg`, icons).
- **Display font:** the live site uses a licensed "gotham" face; Montserrat stands in. Swap in the licensed file if the club has web rights.
- **Photos** are hotlinked from the Squarespace library; move them at launch and confirm rights (match photographers).
- **No invented claims.** Confirm: Sunday lifting dates (Dec 5 vs 6) and whether it belongs on the official calendar; that the winter schedule runs through Feb 21; the "60+ players" stat; the position-finder copy (general rugby descriptions written for this page); the reworded FAQ answers (competition season tense; winter practice details added to "When do you practice?").
- Reminder/RSVP still goes to the club's existing `/intro` page.

## Files

`index.html` · `logo.png` · `shield.png` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html` (+ `og/hero.jpg`)

## Social preview & metadata

Live: https://gotham-rugby.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace `https://gotham-rugby.vercel.app` with `https://www.gotham.rugby`** in `index.html`, then run it through the Facebook Sharing Debugger.
