# Can we build Baymax? 2026 — page status

Repo: `baymaxdotorg` · Page: `website/workshop/2026/` · Started 2026-09-10 from a copy of the 2025 page.
Older pages (2025, 2024, and earlier) were **not** modified.

> Ported into the repo 2026-11-11 from the claude.ai Project doc of the same name, so that local
> Claude Code sessions can read it. The operational sections (images, previewing, git) have been
> **rewritten for a local checkout** — the originals described a sandboxed session reaching this
> folder over a bridge, and most of those limits do not apply when running on Alex's own Mac.
> Everything else is carried over as written.

## Workshop identity

- Title: **Can We Build Baymax? Part 11: Humanoids for Characters, Performance & Creative Applications**
  (the banner shows the big "11" and the theme line; there is no separate "Part 11:" text line)
- Venue: Humanoids 2026 (25th IEEE-RAS Int. Conf. on Humanoid Robots), **Santa Clara, California, USA**
  (Santa Clara Convention Center, 5001 Great America Pkwy).
- Conference dates: December 7–9, 2026 · https://2026.ieee-humanoids.org/
- **Workshop date: Monday, December 7, 2026** — locked in 2026-10-20. Dec 7 is the conference's
  workshops-and-tutorials day.
- **Room: Great America Meeting Room 3 (Second Floor)**, Santa Clara Convention Center. From Alex,
  2026-12-06.

## Page structure (top to bottom)

Banner → **Speakers** → **Objectives** → Schedule → Organizers → Related Links → Contact. Nav matches.

**Speakers and Objectives were swapped on 2026-10-29** so the confirmed speakers lead the page. The
*section wrappers and their background colours stay in their original order* and only the content
moved. So the first slot is still `<section id="one" class="wrapper style2">` (default teal) and the
second is still the same section with `style="background-color: #120935;"` (dark) — Speakers now
occupies the teal slot and Objectives the dark one. Side effect: this restores the 2025 pairing, where
speakers sat on the default style2 background. The `<span class="anchor">` targets moved with their
content, so `#speakers` and `#objectives` still land correctly.

## Organizers (2026)

Chris Atkeson (CMU) · Joohyung Kim (Illinois) · Jinoh Lee (DLR) · Aykut Onol (TRI) · Katsu Yamane (Path
Robotics) · Alex Alspach (Walden Robotics). Gordon Cheng and Yunsoo Seo were removed.

## Speakers (added 2026-10-29)

Three **confirmed** speakers are live, as cards in `#speaker_face_flex_grid`, built from the 2025 markup
pattern (circular `.speaker_face` photo → name link → credentials `<br>` block → `.text-content short-text`
bio → "More Info" toggle). Ordered alphabetically by surname, as 2025 was. Source: the
`CWBB_2026_Invited_Speakers_-_Invites.csv` invite sheet; each card's link is that row's "Website Links" URL.

| Speaker | Credentials block | Photo | Link |
|---|---|---|---|
| Eric Allard | Special Effects Supervisor / Founder, Allfx, Inc. / Creator of Johnny 5 | `Allard_Eric.jpg` 380² | allfx.com |
| Will Knight | Designer, Animator & Illustrator / Figment Ltd | `Knight_Will.jpg` 600² | willknight.com |
| Moshe Mahler | Faculty at the Entertainment Technology Center at Carnegie Mellon University / Principal and Owner, BIG eMotion Technologies | `Mahler_Moshe.jpg` 480² | momahler.com |

Section heading changed from "Speakers to be announced!" to "**Confirmed Speakers**" plus a "more being
confirmed" line. The ⚡Speakers⚡ stamp title stays commented out (see Known issues).

Judgement calls worth revisiting:

- **Eric Allard's bio was written by Claude**, from the "About Eric Allard" and company sections of
  https://www.allfx.com/ — his invite row had no bio text. An HTML comment above the bio says so. Replace
  if he sends his own. His sheet row also had no "Website Links" value; the `https://www.allfx.com/` in the
  sheet sits one row down, in **Jin Kim's** row. Alex confirmed 2026-10-29 that it is Eric's. **The sheet
  cell is still misplaced** and should be fixed at the source.
- **Eric's photo** is the only image on allfx.com showing his face: a black-and-white 1980s publicity shot of
  him with Johnny 5 (`images/J5/Eric_with_J5.jpg`), cropped to his head. It reads differently from the other
  two. Worth asking him for a current headshot.
- **Will Knight's bio** is his own copy from willknight.com, **converted to third person** at Alex's request
  on 2026-10-29. British spellings (organisations, visualising) were kept deliberately.
- **Will Knight's photo** is cropped from `WillKnightProfile.JPG` on his MA-show page
  (https://www.cambridgemashow.com/will-knight) — a selfie holding two guinea pigs; willknight.com has no
  portrait at all. Cropped tight to his face; the remaining tuft of fur falls outside the circular mask. The
  full guinea-pig version is a one-line change if that's ever wanted.
- **Will's affiliation** was blank in the sheet's "Website Affiliation" column. Alex chose **Figment Ltd**
  (his site footer reads "© FIGMENT LTD"; the sheet's Notes column said "Figment, Stealth startup").
- **Moshe's affiliation** — Alex asked for "Faculty at the Entertainment Technology Center at Carnegie Mellon
  University" on a single line (2026-10-29). The BIG eMotion Technologies line was **kept** as a second line
  since he didn't say to drop it; confirm if he wants it gone.

Not added: Rob Cochran and David Hanson (DECLINED); the seven INVITED rows (Jin Kim, Moritz Bächer,
Cheng Chi, Marc Theermann, Kawada, Figure AI, Galaxy Corporation) and the three no-status rows (Elon Musk,
Colin Angle, Scott LaValley).

## Logos in this repo — what is actually there

**`website/workshop/2026/images/logos/web/logos.png`** (1450×679) carries **six** logos in two rows:
CMU Robotics Institute · **Walden Robotics** · Illinois / DLR · Path Robotics · Toyota Research Institute.

**`photoshop/logos/logos11.psd`** (1.5 MB, canvas 1450×679) is the editable source for that strip and has
one named layer per logo. Visible: `RI`, `walden_fulllockup_black`, `UIUC`, `DLR_Logo`, `Path Logo`, `TRI`.
Hidden spares sit in the same file: `HRI`, `DR`, `Eurobench_logo_high_res`, `Bosch Logo`, `IIT`, and a
`Group 1` of placeholder frames. **`psd-tools` reads it fine** (`pip install psd-tools`, then
`PSDImage.open(...)`, iterate, `layer.composite()`), which is how the TRI logo was extracted — so
individual logos can be pulled out of the strip without opening Photoshop.

The PSD canvas is the same size as the exported PNG, so **the PSD holds no more resolution than the strip**.
For anything that needs to be larger than ~330px, get an official file from the organisation.

Also in the repo: `website/workshop/2023/images/speakers/logos/toyota.png` is the **Toyota corporate**
logo (the three-ellipse mark), *not* TRI. Don't reach for it when TRI is what's wanted.

## The Baymax gutter — responsive fix, 2026-11-06

**This is the one styling change that touches both pages**, and the only thing added to the shared
`workshop/2026/assets/css/override.css` (at the very end of the file, in a commented block). The 2025 and
earlier folders have their own copies of that file and are untouched.

**The problem.** `#baymax` is `position: absolute` at the left of the page while the banner text is centred,
and his size was set in steps — 900 / 800 / 600 / 500 px at the 1300 / 1280 / 980 breakpoints, then
`display: none` at 736. Between those steps the picture and the text collided. A width sweep on 2026-11-06
measured text running **up to 200px into him, continuously from 740px to 1540px, on the workshop page and
the mixer page alike**. This was pre-existing, not introduced by the mixer work.

**The trap.** `#baymax` had no `left`, so it sat at its static position — which is `#banner`'s *padding*
edge. Padding the banner to make room would simply have pushed him along with the text and fixed nothing.
`left: 0` has to come first. (The `margin-left: -45px` in the old 1300px rule was what put his left edge at
x=3 rather than x=48; that margin is now zeroed.)

**The fix**, three parts:

1. `left: 0` on `#baymax`, pinning him to the page edge independent of the banner's padding.
2. A **continuous** height, `clamp(300px, 47vw, 900px)`, and a continuous `top`,
   `clamp(200px, calc(950px - 38vw), 560px)`, replacing the stepped values. Continuous matters: with steps
   there is always a width where the step and the reserved gutter disagree.
3. **Symmetric** padding on `#banner` equal to his width plus air. Symmetric rather than left-only so the
   text stays centred on the page as it always has; on wide screens the lines are narrower than the content
   box anyway, so it costs nothing to look at. Below about 1000px the text simply wraps more.

Everything derives from one custom property so the picture and the gutter cannot drift apart:

```
--baymax-ratio: 0.5043          /* baymax.png is 470 x 932 */
--baymax-h:      clamp(300px, 47vw, 900px)
--baymax-w:      calc(var(--baymax-ratio) * var(--baymax-h))
--baymax-gap:    1.5rem
--baymax-gutter: calc(var(--baymax-w) + var(--baymax-gap))
--banner-content: calc(100vw - 2 * var(--baymax-gutter))
```

**Change `--baymax-h` and the gutter follows.** `--banner-content` is the real usable width of `#banner`'s
content box; it is redefined to `calc(100vw - 6em)` below 736px and `calc(100vw - 4em)` below 480px, where
Baymax is hidden and `#banner`'s own padding is what's left. Page type that must not wrap sizes itself off
`--banner-content` rather than off raw `vw` — see the mixer's `.mixer-word` and `.invite-line` — which is
what keeps those words clear of Baymax as well as of the viewport edge.

The gutter is applied under `@media (min-width: 736px)`, matching (and deliberately overlapping by 1px) the
`max-width: 736px` rule that hides him, so a fractional viewport width can't fall between the two.

**Verified** by sweeping both pages from 280px to 2560px in 10px steps, intersecting `#baymax`'s box against
the client rects of every visible text node in the document: **zero overlaps**, and no horizontal overflow
above 320px. Re-run that sweep after any banner or Baymax change.

Known floor: below ~323px the document is wider than the viewport by up to 43px. That is
`html { min-width: 320px }` in the vendor template (`main_orig.css`, lines 1565 and 3737), it applies to
every page on the site including earlier years, and 320px is the narrowest real device. Baymax is hidden
there, so it is not an overlap — left alone rather than patching the vendor file.

## Mixer page (added 2026-11-06)

New page at **`website/workshop/2026/mixer/index.html`** → `https://baymax.org/workshop/2026/mixer`.
It is a **folder**, not a sibling file like 2025's `mixer-vip.html`, so every shared asset is referenced one
level up (`../assets/…`, `../images/…`).

Built on the 2025 mixer invite's structure (header → `#banner` / `#WSTitle` → `#baymax` → `#redbar`), then
taken further over several rounds of Alex's notes the same afternoon.

Copy on the page, top to bottom:

- "Can we build Baymax?" in `.bighero-font`, then **MIXER!** as the hero word
- **You're Invited**, then "Mention you're a **"friend of Baymax"** at the door."
- 📅 TIME and LOCATION 📅 · **Mon. Dec. 7 · 7:00 – 11:00 PM**
- **Clara's Junction** · the street address, **linked** (see below) · 0.8 mi / ~17 min walk ·
  `[google maps]` `[venue site]`
- 🍻 Drinks and small bites 🍻 · On the house.
- **MIXER SPONSORED BY** + the TRI logo card (see below)
- ⚠️❗ FIRST COME, FIRST SERVED ❗⚠️ · space limited, entrance not guaranteed, arrive on time
- ✍️ RSVP ✍️ · "An RSVP helps us plan, but it is not a ticket." · the form

Removed at Alex's request: the big yellow **"11"** (`.number-11`); the **"Humanoids 2026 / Santa Clara,
California, USA"** `.workshop_year` stack; and, on 2026-11-06, the **"Designed by Alex Alspach" footer** —
the page now ends on the `#redbar`, which reads clean. The workshop page keeps its footer.

Worth knowing: the page never names the conference in its visible copy — the date, the Santa Clara address
and the header link to baymax.org carry it. The `<title>` and the og/twitter descriptions still say
"Humanoids 2026".

**It is deliberately not linked from the workshop page** — the `MIXER🍺` button in `index.html`'s
`<ul class="actions">` is still inside the "TBD: re-enable" comment block, and that comment was left alone.
Note the commented-out button points at `https://baymax.org/mixer` (the root mixer page), not
`/workshop/2026/mixer`, so the href needs updating when it is re-enabled.

### Share image (og / twitter)

The mixer has **its own** share image, `images/banner/mixer-banner.jpg` — 1200×630, 109 KB (111,716 bytes).
The workshop page and the site homepage both still use `images/banner/banner.jpg`; the mixer's `og:image`
and `twitter:image` point at the new file.

It was built from full-bleed artwork Alex supplied on 2026-11-06 (1888×1244, ratio 1.52:1). It was **not**
dropped in at native size: 1200×630 (1.905:1) is what og and `summary_large_image` expect, and at 1.52:1
every platform would have cropped it for you, each differently. It was centre-cropped to the right ratio
first, after checking the crop against the artwork's actual ink bounds — text runs from 16.6% to 86.3% of
the height, and the crop window leaves **78px clearance above the title and 43px below the last line**, so
nothing is clipped anywhere. If the artwork is ever re-cut, redo that check rather than assuming.

Link previews cache hard: after deploying, re-scrape via the Facebook debugger / LinkedIn post inspector —
the URLs are already in the page head comments.

### Three different map links

Easy to conflate, so: the **street address** links to the venue's Google Maps *place* page
(`https://www.google.com/maps/search/?api=1&query=Clara%27s+Junction%2C+2221+Tasman+Dr%2C…` — the venue
name is in the query on purpose, so it resolves to the business rather than the lot). **`[google maps]`**
is *walking directions* from the convention center. **`[venue site]`** is clarasjunction.com.

### Sponsor block (added 2026-11-06)

Alex asked for a prominent "Mixer sponsored by Toyota Research Institute" with their logo. It sits directly
under the "Drinks and small bites / On the house" lines, since TRI are the reason the drinks are free:
a yellow `MIXER SPONSORED BY` label over a **white card** holding the TRI logo, linked to
https://www.tri.global/.

The card is white because **the TRI artwork is red/black/grey on transparency and would all but vanish on
the dark banner**; white is also how TRI themselves present it, so inverting or recolouring was not an
option. It is bordered in the page's `#E3E653` so it reads as part of the design rather than a pasted-in
image, and uses `hvr-grow` from the site's existing hover.css.

`website/workshop/2026/images/logos/tri.png` was **extracted at native size (333×261) from the `TRI` layer
of `photoshop/logos/logos11.psd`** with `psd-tools`, then trimmed to its alpha bbox. That is the largest
copy of the TRI logo anywhere in the repo (the flattened strip is the same resolution). **If TRI supply an
official high-res or SVG file, swap it in.**

Sizing, after Alex asked for "a tad smaller … a bit more padding": logo `width: 250px`, card
`padding: 1.6rem 2.4rem` — 41px of air at the sides, 29px top and bottom, card 333×253 overall.

### Page-specific styling lives in a scoped `<style>` block

The background, the type treatments, the sponsor card and the RSVP form styling sit in a `<style>` block in
the mixer page's own `<head>`, placed after the stylesheet links so it wins on source order. They were kept
out of `override.css` because that file is shared with the workshop page — a `#banner` background or
`.bighero-font` change there would repaint the workshop page too. (The Baymax gutter is the deliberate
exception: it is a fix both pages needed, so it does live in `override.css`.)

### Title treatment

`MIXER!` is a `.mixer-word` div **nested inside** the `.bighero-font` div, not a sibling. That is
deliberate: its `font-size` is in `em`, so it resolves against the hero's own font-size and keeps its
proportion through `override.css`'s 600px hero breakpoint (`#banner .bighero-font {font-size: 3.5em}`)
without needing a breakpoint of its own. As a sibling it would have needed one, because the page's own
rule would out-specify the breakpoint rule.

It takes the old "11"'s colours — `-webkit-text-fill-color: #E3E653` with a whitesmoke
`-webkit-text-stroke`, stroke width in `em` so it scales with the word.

Size: `min(1.97em, calc(var(--banner-content) / 4.45))`. Alex asked for it to span nearly the width of
"Can we build" above it; measured in the browser, 1.97em lands at **97%** of that line on desktop. The cap
exists because MIXER! never wraps — at 1.97em alone it pushed the document 104px wider than a 390px
viewport. The word measures about **4.25× its font-size**; keep that ratio in mind if the text changes.

"You're Invited" is `.invite-line`, **Permanent Marker** (already in the page's Google Fonts request and in
`assets/fonts/`), rotated −2.2° so it reads scrawled rather than set, at
`min(3.2em, calc(var(--banner-content) / 7.3))` — it measures ~6.9× its font-size and would otherwise break
to two lines on a phone. Spicy Rice and Rubik Vinyl are the other fun faces the site already loads.

Both caps are divided out of `--banner-content`, not raw `vw`, so they account for the Baymax gutter too.

### Party background

Alex asked for a rainbow gradient overlay on the background image — "more party but still readable text" —
and then, seeing it, for it to be "more amorphous / blobby, less linear". Three layers on `#banner`,
topmost first:

1. **eleven rainbow blobs** — overlapping elliptical `radial-gradient`s that fade to fully transparent, so
   there is no straight edge anywhere in the wash. Both each blob's size and its centre are percentages of
   the banner box, so they stay spread over the whole page however tall it gets and however narrow the
   viewport is. The warm/yellow blobs were nudged off the title band so the yellow MIXER! sits on a cool
   backdrop; magenta sits behind it instead.
2. **dark scrim** — `radial-gradient(ellipse at 50% 28%, …)`, rgba(6,2,26) from 0.50 to 0.86. It sits
   *under* the blobs so their colour stays saturated while the photo beneath goes dark.
3. **`bg10.jpg`** — the circuit-board photo, as on the other pages. `url()` here is `../images/bg/bg10.jpg`
   because it resolves from the HTML file; `override.css`'s own copy is `../../images/…` because it
   resolves from `assets/css/`.

An earlier version used a diagonal `repeating-linear-gradient`; it is gone, but the reason it was written
that way is worth keeping: a `repeating-linear-gradient` repeats *along the gradient line* rather than
tiling as an image, so with matching first and last stops it has no seam on a tall page. A tiled diagonal
gradient would.

`#WSTitle` gets a heavier `text-shadow` to compensate for the brighter backdrop, and the RSVP inputs were
darkened (rgba(0,0,0,0.35) → 0.55, focus 0.7) with `text-shadow: none` so typed values stay crisp.

**Readability was measured, not eyeballed**: the page was rendered with the text hidden and the bare
backdrop sampled in 14 horizontal bands. Worst-case (brightest) pixel under the text column gives
**5.1:1 to 9.6:1** against whitesmoke — clears WCAG AA (4.5:1) everywhere. Re-run that check if the alphas
are ever raised.

No animation. A drifting rainbow was considered and dropped: animating `background-position` on a ~2500px
banner repaints the whole section each frame, and the obvious pseudo-element alternative needs
`position: relative` on `#banner`, which would change `#baymax`'s containing block.

### The embedded RSVP form

Alex asked for the Google Form's questions and submit button stripped out and rebuilt in the page rather
than iframed. The form is **"Baymax Mixer RSVP"**, id
`1FAIpQLSextDHvYHQteZroQgRb2tM-VIwvODXUw18CK2Ednm98jn_Rbg`. Native inputs styled to match the site POST
directly to that form's `/formResponse` endpoint, so answers still land in the same responses sheet.

| Question | Field name | Type | Required |
|---|---|---|---|
| Name | `entry.273577412` | short answer | yes |
| Affiliation | `entry.456834614` | short answer | no |
| Email Address | `entry.900075940` | short answer | yes |
| Questions and Comments | `entry.1252299877` | paragraph | no |

The `entry.*` names **are** the field ids — if the Google Form's questions are ever edited, re-read them
before touching the page. The structure was pulled from `window.FB_PUBLIC_LOAD_DATA_` on the live viewform
and cross-checked against the rendered `<input name>` attributes.

Mechanics: the form `target`s a hidden iframe so the page never navigates away; a small inline script swaps
the form for a thank-you panel on the iframe's `load`, with a 2.5 s timeout fallback in case Google refuses
to render its confirmation page in a frame (the POST still goes through either way).

**Not yet live-tested.** A real submission would put a row in the responses sheet, so it was left for Alex.
Verified structurally: field names, action URL, method, and the rendered page across the width range.

### Still open on the mixer page

- **No venue photo.** The `<img>` for a Clara's Junction shot is in the page as a commented-out line
  pointing at `../images/mixer/clarasjunction.jpeg` — uncomment once the file exists. `images/mixer/` is now
  empty.
- An **official TRI logo file** would be better than the 333px one pulled out of the PSD.
- No WhatsApp group link (2025's mixer page had one).
- "On the house." is a line Claude wrote. Alex's note gave only "🍻 Drinks and small bites 🍻", but dropping
  "on the house" would lose the fact that the drinks are free, so it was kept as the line beneath. Confirm.
- The `<meta description>` / og / twitter *text* does **not** mention the TRI sponsorship (the share
  *image* is the new banner). Add it if the sponsorship should show up in link previews.

## Phones and small tablets (2026-12-05)

Alex reviewed the live site on a 393pt-wide iPhone (about 650pt of page visible) and asked for a mobile pass
on the 2026 page and the homepage. All of it is in each page's own `<style>` block; nothing in either
`override.css` changed. Desktop is untouched from 1280px up: every element's box was compared before and after
and matched exactly on the 2026 page at 1280, 1440, 1920 and 2560px (on the homepage the only difference is
the shorter tagline, below). Between 737 and 1279px the 2026 banner changed on purpose in a later pass the
same day (see "Tablets beside Baymax"); the schedule and everything below it are box-identical there too,
apart from moving up with the shorter banner.

**Banner, 736px and below (both pages).** Baymax is hidden at these widths, so the banner is only type, and at
the template's sizes it was taller than the phone. Sizes and spacing are reduced so the whole banner fits one
screen. Measured heights, before -> after:

| width | 2026 page | homepage |
|---|---|---|
| 320 | 872 -> 481 | 797 -> 459 |
| 393 | 921 -> 556 | 769 -> 513 |
| 430 | 959 -> 577 | 738 -> 539 |
| 480 | 991 -> 592 | 760 -> 576 |
| 600 | ~1134 -> 550 | 869 -> 618 |

- The title is always two lines, "Can we build" / "Baymax?". "Can we build" measures 8.5x its font-size,
  hence the `/ 8.7` divisor.
- 36px of banner shows between the top bar and the title (40px from 481px). Alex asked for more room there
  than the first prototype had.
- 2026 theme is three lines on phones ("Humanoids for Characters," / "Performance &" / "Creative
  Applications"); the first `phone_br` was removed from the markup.
- Homepage only: "Baymax?" now uses the same `title_nb` nowrap span as the 2026 pages (the "?" used to drop to
  its own line on phones), and the tagline reads "Our Fun & Growing / Annual Workshop / at Humanoids!" at
  every width. Alex asked for "International Conference on Humanoid Robots" to become just "Humanoids"; "the"
  went with it, and the break was moved so "at" does not dangle.
- **No Mixer or Schedule button in the banner** (Alex, 2026-12-05). It stays Contact only.
- From 737px up (tablets, where Baymax appears) see "Tablets beside Baymax" below.
- Homepage: "Upcoming!" has its closing bolt back on phones, where bolt and word share a line
  ("⚡Upcoming!⚡"). The second bolt is a `.bolt_end` span, hidden from 737px up, where the single bolt sits
  above the word as before.

**Schedule, 743px and below: stacked cards.** Each slot is its own `<tbody class="sched_slot sched_slot_talk|
muted|gap|mixer">` (a talk's abstract row shares its talk's). At these widths the table, the tbodies and the
cells become blocks and the rows are `display: contents`, so a slot's cells are children of its tbody. The
talk's time is a pale strip across the top of its card with `position: sticky; top: 44px` (the top bar's
height at every width up to 743), so it stays pinned while the slot, open abstract included, scrolls past.
Measured pinned at 44px at 320, 393, 600 and 743px.

- Headshots are back at these widths (they were dropped below 744px when the text column was narrow):
  `clamp(3em, 14.5vw, 5em)`, so 48px at 320, 57px at 393, 80px from about 550px.
- Conference-run items are single quiet lines; the mixer card has "7:00 pm" above its title.
- When adding a slot: give it its own `<tbody>` with the right `sched_slot_*` class, or it will not stack.
- The three `!important`s in that block undo the desktop card rules, which paint the white cards on the
  cells through a long `:not()` chain. Deliberate, to leave the desktop rules alone.

**Talk titles, 736px and below (one column of cards): one size.** Titles used to shrink to keep their written
line breaks, which left Will's at 12-15px on phones. Now every title is 20.8px (17.9px at 320, 20.2px at 360)
and wraps instead; the box may run wider than its card (to the screen less 1.75rem) and stays centred.
Written lines are `.tt_seg` blocks instead of `<br>`s, so each is balanced on its own, and `tightenTitles`
reads line boxes from text nodes. **Alex accepted Will's title on three lines here** (below about 480px); the
"never three lines" rule held where cards sit side by side (737px up) by setting the title smaller, until
2026-12-06 (see "Talk titles are never set smaller" below).

**Top bar: frosted once scrolled, at every width** (`backdrop-filter: blur(14px) saturate(1.3)` over a 12%
grey tint, on `#header.alt.scrolled`). White at the very top of the page; once scrolled it is nearly
see-through and blurs what is behind it, so page text no longer shows sharply through BAYMAX.ORG and TOP.
History: it started on phones only (743px and below), went to 980px when the iPad mini (744px) showed the
schedule's times running under BAYMAX.ORG, then to touch screens of any width for 13-inch and landscape
iPads, and on 2026-12-06 **Alex asked for it everywhere, desktop included**, so the rule now has no media
query at all. Before that, desktop had a plain see-through bar. The ink still flips black or white by the
section behind it. Below 350px the bar text is slightly smaller so BAYMAX.ORG and TOP do not touch. The same
day Alex asked for it on **the mixer page and the homepage too**: each carries its own copy of the CSS (in
its page `<style>` block) and of the script (at the foot of the page), so a change to the bar has to be made
in three files. Checked in desktop Chrome at 1440px down each page and in Safari on iPhone 13 mini, 17 Pro
Max and iPad mini. On the mixer page the whole page is the banner, so the ink stays white except over the
white sponsor cards. Known limit, all three pages: the ink is chosen from the section's background colour
and ignores photos, so over a dark photo on a light section (homepage organizer photos) the ink is black on
a dark blur for a moment.

**Tablets beside Baymax (737px up), 2026 page.** From 737px Baymax takes a gutter on each side, and the
column left for the banner is narrower than a phone's on a small tablet: about 345px at 744px wide, 490px at
1024px. The committed page broke "Can we / build / Baymax?" over three lines from 737 to about 1065px (the
title divided `--banner-content` by 6.1, enough for "Baymax?" only), ran the theme to five lines, and left the
date's "·" dangling. Now, in the page's own `<style>`:

- Title divides by 8.7 at every width, so "Can we build" holds one line. Unchanged from 1066px up.
- "11", the theme, the date and the location line are each `min(template size, --banner-content / ratio)`.
  Measured ratios (width / font-size): "Humanoids for Characters," 12.3; "Performance & Creative
  Applications" 17.2; date with room 18.7; date alone 13.0; location line 18.1.
- 737-1279px: the theme takes the phone's three lines (the `phone_br` in it is shown). 737-1149px: the date
  drops the room to its own line and hides the dot. These two are line-arrangement switches only; sizes
  still come off `--banner-content`.
- Banner height at 744px: 1277 -> about 955px. From 1280px up every element box is identical to before.

**The room, 2026-12-06 (supersedes the date/room arrangement above).** Under the theme the banner is now
four lines, as Alex specified:

    Monday 9AM PT, December 7, 2026
    Great America Meeting Room 3 (Second Floor)
    Santa Clara Convention Center      -> Google Maps place search, 5001 Great America Pkwy
    Humanoids 2026                     -> https://2026.ieee-humanoids.org/

"Room TBD" and "at Humanoids 2026 in Santa Clara, CA" are gone. Alex gave the room in capitals ("GREAT
AMERICA MEETING ROOM 3"); it is set in title case like the rest of the banner. "9AM" is his spelling, and the
time sits after the weekday at his request (it was first tried at the end of the line).

- The room is too long to share a line with the date at any width, so it is its own element,
  `.workshop_room`, under the date: the date's weight and colour, always one line,
  `min(1.75em, --banner-content / 22.6)` from 737px and `min(1.2rem, ... / 22.6)` below.
- The 737-1149px switch that dropped the room under the date is gone. The date with its time and "PT"
  is `--banner-content / 17.1` at every width from 737px, and at 480px and below.
- The two location lines are `.loc_line` blocks inside the banner's `<p>`. They divide by the room's 22.6,
  not their own ratio, so they are never set larger than the room above them. The `<br><br>` that padded
  the paragraph is replaced by `margin-bottom: 2.75em`, which keeps 1440x900 inside one screen.
- Measured ratios: date with time and "PT" 16.6, room 22.1, "Santa Clara Convention Center" 14.7.
- Sizes (date / room / location): 375px 20.3 / 14.8 / 14.8px; 402px 21.6 / 16.0 / 16.0; 744px
  21.6 / 15.2 / 15.2; 1024px 29.3 / 21.7 / 21.7; 1440px 29.3 / 25.7 / 22.0; 1920px 34.7 / 30.3 / 26.0.
- Banner height against the "Room TBD" page: 375x629 537 -> 551px, 744px 958 -> 941, 1440x900
  844 -> 898, 1920x1080 997 -> 1061. All of those still fit one screen; 1280x720 was already too tall
  and is now about 1000px.
- Swept 280-2560px (125 widths) in headless Chrome: no Baymax overlap, no overflow, every line one line.
  Not checked in Safari.
- The two `ad_screenshot` pages still say "Room TBD". They are snapshots and were left alone.

**Pacific time and the public calendar, 2026-12-06 (Alex: "Public gcal on work account. make sure its
pacific time. Worth clarifying pacific on the website too").**

- The banner date says "9AM PT", the mixer page's time line says "7:00 - 11:00 PM PT", and a note above the
  schedule table (`.sched_note`, page `<style>`) says "All times are Pacific Time (PT)." The mixer page's
  meta descriptions were left alone.
- The same note carries two subscribe links to a public Google Calendar, **"Can we build Baymax?
  Workshop"**, owned by Alex's work Google account, time zone America/Los_Angeles, public with event
  details visible. Calendar ID:
  `c_fce04b6e028b88517fed3f3028b45b47345b3dde822a3d93048727efa346b3ff@group.calendar.google.com`.
  "Google Calendar" is `calendar.google.com/calendar/render?cid=<id>`; "Apple / Outlook" is the
  `webcal://calendar.google.com/calendar/ical/<id>/public/basic.ics` feed.
- It holds 12 events for Monday: one per schedule row except "Registration opens", "Buses to the Welcome
  Reception" and the Welcome Reception, which Alex asked to keep off it (2026-12-06; they were created,
  then deleted). The coffee and lunch breaks are on it. Each
  event ends when the next row on the page begins, **except the three breaks, which are shorter on the
  calendar on purpose**: both coffee breaks are 30 minutes (10:30-11:00 and 3:00-3:30; the page's rows
  run to 11:10 and 3:40) and lunch ends at 1:30 (the next talk is at 1:35). Alex, 2026-12-06: "on ONLY
  the google calendar, adjust the coffee breaks to be just 30 minutes long, and the lunch to end at
  1:30". The page's times were not changed; do not "fix" the calendar back to match. Talks are
  "Speaker: title" in the workshop room; the mixer is 7-11 PM at Clara's Junction. Events are marked free
  and carry no reminders.
- **The calendar is kept by hand, and it must be kept.** A change to the schedule table has to be made in
  the calendar in the same pass; nothing generates one from the other. Alex, 2026-12-06: "if I ask you to
  change the schedule at all on the website, you must also update the events on the shared calendar so
  that others subscribed have the latest info." Google subscribers see calendar edits almost at once; Apple and
  Outlook re-fetch the feed on their own schedule.
- Checked: the public feed returns 200 with 12 events and `X-WR-TIMEZONE:America/Los_Angeles` when
  fetched signed out. The Google link was opened only as the owner, so the "add this calendar" prompt a
  visitor gets was not seen.

**Homepage forwards to the 2026 page: TEMPORARY, 2026-12-06 (Alex: "temporarily (for the next ten days at
least, I want the main index page baymax.org to forward directly to the 2026 workshop page").** A marked
block at the top of `website/index.html`'s `<head>` (a zero-delay meta refresh plus
`location.replace('/workshop/2026/' + location.search)`) sends every visit to the homepage on to the 2026
page. Nothing else on the homepage changed. **Keep it until at least 2026-12-16 and ask Alex before taking
it out**; removing it means deleting from the "TEMPORARY" comment to "END TEMPORARY". While it is in, every
"baymax.org" link (the 2026 menu's included, and the past years' home links) lands on the 2026 page, and
the homepage's own content cannot be reached. Link previews of baymax.org still come from the homepage's
own meta tags. Checked in Chrome against the local server.

**Larger Schedule stamp, 2026-12-06 (Alex: "Make the schedule stamp bigger on all sized screens").** The
Schedule stamp alone, in the page `<style>`: `font-size: clamp(2.1rem, 11vw, 4.4rem)`, 5.2rem from 1681px;
border `clamp(4px, 0.9vw, 6px)`; a little more margin under it. The other section stamps are unchanged.
Measured stamp width, before -> after: 320px 175 -> 260; 375px 204 -> 303; 744px 352 -> 516; 1440px
323 -> 516; 1920px 380 -> 608. "Schedule" is 7.4x its font-size with padding, so 11vw fits the narrowest
phone. 29-33px clear between the tilted stamp and the card at every width; no overflow.
A yellow (`#E3E653`) border was tried on the stamp on 2026-12-06 and reverted the same day at Alex's
request; border and lettering are both dark teal, `#224e63`.

**Conference-run rows as outline cards, 2026-12-06 (Alex: "give registration and breaks just a white
boarder so they still look like cards, just less attention grabbing").** Registration, coffee, lunch, buses
and the reception keep their grey italic type but now sit in a 4px white outline (2px at first, then 3px; Alex
asked for "a touch thicker" and then "thicker still" the same day) with the talk cards'
0.7rem corners and no fill.

- 744px up (table): the muted cells take the same 5px transparent top and bottom border as the white
  cards, and the outline is one `::before` box on the row's first cell, `width: 100cqw` of `.sched_wrap`,
  the same way the mixer ring is drawn (a row takes no border-radius; Safari will not position against a
  row). It sits inside `@supports (width: 1cqw)`; without container units the rows are as before, plus
  the 10px of border. Measured: outline 664px at 744px wide and 938.7px at 1440px, the table's width both
  times. Each muted row is 10px taller than before.
- 743px down (stacked): the border is on `.sched_slot_muted` itself; its side padding is the talk card's
  0.9rem less the 4px, so the times stay in one column, and its vertical padding went from 0.3rem to 0.5rem.
- Headless Chrome only; not checked in Safari.

**Mixer card in Safari (the schedule's party row), 744px up.** The ring, the bubble layer and (744-799px)
the sponsor strip were positioned against the mixer's `<tr>` with `position: relative`. Chrome and Firefox
honour that; **Safari does not treat a table row as a containing block**, so in Safari (iPad and Mac) the
ring was drawn around the whole Schedule section and the strip sat outside the card. This was in the
committed page and had only ever been checked in Chrome. Fix: each piece is anchored to its own table cell
(a containing block in every browser), which gives it the row's top, bottom and one side, and takes the
row's width from `100cqw`, the width of a new `.sched_wrap` div around the table
(`container-type: inline-size`). Wrapped in `@supports (width: 1cqw)`. In Chrome the ring, layer and strip
boxes are pixel-identical to before; in Safari on the iPad mini simulator the ring now wraps the card and
the strip is inside it. Below 744px the slots are blocks and none of this applies.
**Rule of thumb from this: never position against a `<tr>` or `<tbody>`; use a cell.**

**Mixer page (`mixer/index.html`) on phones and tablets.**

- **RSVP button regression, fixed.** Since commit `0843677` the title rule `#banner #WSTitle .bighero-font`
  also matched the RSVP button (a `.bighero-font` inside `#WSTitle`), which made it about 528x191px and
  wider than its form at every width, desktop included. The rule now uses a child combinator; the button is
  211x76 on desktop and 230x83 on phones, inside the form.
- Title divides by 8.7 here too ("Can we / build" from 737 to about 1040px before).
- 736px and below: same banner padding and title size as the 2026 page.
- Section headings (`.workshop_part_n`) stay on one line and body lines (`.workshop_theme_byob2`) are sized
  off `--banner-content` at every width, with the template's sizes as caps. Emoji are tied to their heading
  with `&nbsp;`; the address is two `.nb` spans so it breaks after "Dr," or not at all; the warning is three
  `.ln` blocks and its first line (emoji included, about 19.6x its font-size) never wraps.
- 350px and below: bar text slightly smaller so BAYMAX.ORG and WORKSHOP do not touch (they overlapped by
  25px at 320px).
- Desktop, 1024px up, compared box by box against the committed page: the only differences are the button
  and everything below it moving up by its old extra height (about 121px), plus the title 2px smaller at
  1024-1065px.

**Checked:** no horizontal overflow, no banner text off-screen, no Baymax/text overlap and "?" on Baymax's
line at 130 widths from 280 to 2560px on both pages (Chrome, phone emulation). **Safari:** checked by eye the
same day in the iOS 26.5 Simulator (iPhone 17, 402pt wide): both banners, the stacked schedule, the time
strip pinned through an open abstract (`display: contents` on table rows works there), the blurred bar, the
mixer card and the talk titles all render as in Chrome. Not checked on a physical phone or an older iOS.
(In the Simulator use `http://127.0.0.1:8000/`; `localhost` hangs there.)

**Second pass, same day (tablets, mixer page, Safari).** Re-swept after the tablet and mixer changes: 121
widths from 280 to 2560px on the 2026 page, the mixer page and the homepage, all clean from 296px up (no
overflow, no text off-screen, no Baymax/text overlap, "Can we build" on one line, "?" on Baymax's line).

**Safari, all fifteen simulators (iOS 26.5), 2026-12-06.** A measuring script loaded in the Simulator's
Safari ran the 2026 page, the mixer page and the homepage on every device, with the same checks and the same
numbers as Chrome. Portrait, every check passing on all three pages: iPhone SE 3 (375x549 visible), 13 mini
(375x664), 17e (390x699), 16 (393x695), 17 and 17 Pro (402x714), Air (420x746), 16 Plus (430x775), 17 Pro
Max (440x796); iPad mini A17 Pro (744x1001), iPad A16 and Air 11 (820x1094), Pro 11 (834x1124), Air 13
(1024x1280), Pro 13 (1032x1290). Landscape: all six iPads on all three pages (1133x612 to 1376x900) and
spot checks on phones (16 Plus 814x320, 17 Pro 750x292, Air 776x310) - no overflow, no overlap, mixer card
ring and bubbles on the card at every tier. The one check that does not pass in landscape is "the banner
fits one screen": on the 2026 page the Contact button is below the fold on landscape phones and on 11-inch
and smaller iPads in landscape (banner 987-1016px tall against 612-702px of screen). It fits on 13-inch
iPads in landscape (840px against 892-900px). Left as is: it is the desktop layout at those widths, and a
laptop window of that height behaves the same. The iPad runs produced two changes: the stray "&middot;"
after "[map]" on the mixer card (left at the end of a line when the card text was split into lines) is
gone, and the frosted bar was extended past 980px (above). On the mixer page,
"friend of Baymax" is kept on one line. Not checked on a physical device or an older iOS.

**Second pass after the top bar went to every width, 2026-12-06.** All three pages, same checks plus a
top-bar check (white at the top; `blur(14px)` and the 12% tint once scrolled; links inside the screen and
not touching; each link pure black or white). Safari portrait: iPhone 13 mini, 17 Pro, 17 Pro Max, iPad
mini, iPad A16 - all pass on all three pages. Safari landscape: iPad mini (1133x612) and iPad A16
(1180x688) pass on the mixer page and homepage; on the 2026 page only "the banner fits one screen" fails,
as before (17 Pro Max landscape, 832x330, the same). Chrome: 1440x900, 1920x1080, 2560x1440 and 3440x1440
pass on all three pages; at 1280x720 the 2026 banner is taller than the window (Contact button at 781px),
again the same known limit. Width sweep, 169 widths from 280 to 2560 plus 3440, per page: no overflow
beyond the vendor `min-width` below 320px, no Baymax/text overlap, no text off-screen, no header links
touching, mixer sponsor strip inside its card. Nothing needed changing. Two things seen and left: where
cards sit two to a row (737 to about 980px) Will Knight's title shrinks to stay on two lines (15.2px on
an iPad, 13.9px on an iPad mini, against about 19px for its neighbours) while Eric Allard's one-piece
title wraps to three (the shrinking was removed later the same day, see the next paragraph); and the
bar's ink ignores photos, so an icon can be black over a dark photo that
sits on a light section.

**Talk titles are never set smaller (2026-12-06, Alex: "dont shrink talk titles").** After seeing Will
Knight's title at 13.9px beside 20.8px neighbours on an iPad mini, Alex asked for no shrinking. The
font-size loop is gone from `tightenTitles`; every title is its tier's size (20.8px at 737-980, 19.1px at
981-1680, 22.5px above). To keep a two-line title on two lines without it, where cards sit side by side:
(1) a `.tt_seg` title that would need an extra line may run wider than its card, centred on it (negative
side margins), by as much as there is room for: never into the next card's box, never within 12px of the
next card's title box, never within 8px of the screen edge; the titles needing least go first; if widening
saves no line it is undone. (2) Three cards to a row starts at 1311px on this page, not override.css's
1281px (a scoped rule keeps 45% cards for 1281-1310), because at 1281-1305 a 30% card is too narrow even
with the overhang. Measured in Chrome at 23 widths from 737 to 1920 and in Safari on iPad mini and iPad
(A16): from 981px up every two-line title is on two lines (Will's overhangs by at most 19px a side, at
1311, where it clears Joohyung's box by 12px). **737-980px (two cards to a row): three lines, accepted.** A card is 286 to
384px wide and Will's second line needs 426px, so his title is on three lines there; at 737-768 "Face,
Body, Interaction" and "The Robot Fashion Show" are on three lines too. Alex was shown this and the
alternative (one card per row up to 980px, with a cap on photo size) and chose to keep three lines
(2026-12-06). So "never three lines" for Will's title now holds from 981px up only.

**Phone schedule: larger times, mixer card centred (2026-12-06, Alex).** In the stacked schedule (743px
and below) the times were 0.8rem (12.8px) beside 16px text. Alex asked for them a little bigger on phones,
saw 0.95rem (15.2px) and asked for bigger still. Talk strips and conference-item times are now 1.1rem
(17.6px); the mixer card's time is 1.3rem (20.8px), and its time and text are centred over the
already-centred sponsor strip. 744px up (iPad) is unchanged: 16px times, 21.6px on the mixer card, so the
phone times are now slightly larger than the tablet ones. To give the labels back most of the width the
larger times took, the conference-item time column is 4.85em (the longest time is 4.8em) instead of 5.1em
and its gap 0.6em instead of 0.75em. Measured in Chrome at 320 to 743px (no overflow) and looked at in
Safari on iPhone 13 mini. Side effect: "Buses to the Welcome Reception" (236px) takes two lines up to
about 416px wide instead of about 397px, which adds iPhone 17 and 17 Pro (402px) to the phones where it
wraps.

**Headless Chrome needs a window at least as large as the emulated viewport.** With a 1440x900 window
and a 1920px or wider emulated viewport, `requestAnimationFrame` stalls: the top bar never gets
`.scrolled` and measurements time out. That is the tool, not the page; pass `--window-size` to match.
`--screenshot` with `--virtual-time-budget` also freezes transitions mid-way; drive Chrome over CDP in
real time instead.

**Boot three simulators at a time.** Fifteen at once exhausted this Mac's memory and process table (24 GB
RAM, 26 GB swap used, forks failing) and needed a restart; the simulator tool now refuses a fourth.

## Working locally (rewritten 2026-11-11)

The original version of this section described a sandboxed session reaching this folder over a bridge.
Running locally in a checkout, most of those limits are gone. What still holds:

**Images.** Fetching from the web works normally here. Still worth doing first: **look inside the repo.**
The TRI logo turned out to already be here, inside a PSD — see the Logos section. `psd-tools` will pull
an individual layer out at native size without opening Photoshop.

**Previewing.** `./startServer.sh` from the repo root (port 8000, `--directory website`). The 2026 page is
at `http://localhost:8000/workshop/2026/`, the mixer at `http://localhost:8000/workshop/2026/mixer/`.
Drive it with Playwright against `localhost` — no file staging, no `file://` workarounds, and Google Fonts
load for real, so the live faces render without injecting `@font-face`.

**Measure rather than guess.** Every number in this doc came from a Playwright pass:

- *text width* — a `Range` over the text node, `getBoundingClientRect().width`; `getClientRects().length`
  tells you how many lines it broke into.
- *horizontal overflow* — `document.documentElement.scrollWidth - innerWidth`, swept across widths with
  `setViewportSize` on one page object (far faster than reloading) plus ~100ms for reflow.
- *overlap* — intersect one element's page-space box against the client rects of every visible text node
  from a `TreeWalker(SHOW_TEXT)`, skipping nodes inside that element. This is what caught the Baymax
  collisions; it checks the whole document, so it also catches an absolutely positioned element straying
  into the section below.
- *contrast* — screenshot with the text hidden via `addStyleTag`, then sample bands with PIL.
- *where artwork's content actually is* — threshold the luminance and take the row sums; that is how the
  share banner's crop was checked.

A `clip` passed to `page.screenshot` without `fullPage` is **viewport**-relative, so an element far down the
page needs `scrollIntoViewIfNeeded()` first or the clip lands outside the image and throws.

**Git.** Locally the SSH remote (`git@github.com:alexalspach/baymaxdotorg.git`) works, LFS is installed and
functioning (34 objects / 548 MB in `.git/lfs/objects`; GitHub Free gives 10 GiB), and PSDs commit through
the clean filter correctly. Deletes work. None of the bridge-session workarounds are needed.

## Key files and edits

- `assets/css/override.css` — `.number-11` (clone of the 10th-anniversary `.number-10`) for the big yellow "11";
  `.workshop_theme` uses **Fredoka** (Google font, 600, 2.45em — deliberately larger than `.workshop_year`'s 2em)
  instead of Permanent Marker; `.workshop_year` margin-top 1.1em for air above the conference block.
  `.speaker_face` is `width: 65%` with `border-radius: 50%` and a 0.3rem #E3E653 border, so **photos must be
  square** with the head centred and a little headroom; corners are clipped by the circle. The **Baymax
  gutter** block at the end of the file is the newest addition — see its own section above.
- Banner: one stack — Humanoids 2026 / Santa Clara, California, USA / December 7–9 — then `[conference site]`,
  then **"Monday 9AM PT, December 7, 2026"** over **"Great America Meeting Room 3 (Second Floor)"**, then the
  convention center (Google Maps link) over "Humanoids 2026" (conference site link).
- Objectives: 2026 intro plus the 11 topic bullets. Now in the dark slot (see Page structure).
- Speakers: see above. Now in the first, teal slot.
- Schedule: intro line only, no table.
- `mixer/index.html` — the 2026 mixer invite (see Mixer page above).
- `images/logos/tri.png` — the TRI logo for the mixer's sponsor card.
- `images/banner/` — share images (renamed from `images/facebook/` on 2026-11-06). `banner.jpg` is the
  workshop page's **and the site homepage's**; `mixer-banner.jpg` is the mixer's. The Photoshop source
  folder is **still** `photoshop/facebook/` — only the published `website/` folder was renamed.
- `templates-from-2025.html` — the full 2025 speaker grid and schedule table, kept as copy/paste source.
  The speaker grid half has now served its purpose; keep it for the **schedule table**, delete once 2026's
  schedule is filled in.
- `images/logos/web/logos.png` — the six-logo organizer strip; see the Logos section for what is on it.
- `website/assets/images/banners/2026banner.jpg` — new banner art (1200×627), circuit-board + Baymax like
  2024/2025. Also at `images/banner/banner.jpg`. The art still carries a "PART 11:" line the page no longer
  has — regenerate if they should match.
- `website/index.html` — "Upcoming!" hero points at /workshop/2026; 2025 moved into Past Workshops; og/twitter
  image points into `workshop/2026/images/banner/`. **The homepage borrows the 2026 share image** — a future
  year's rollover breaks it unless updated in the same pass.

## Still TBD

- The conference's workshop code.
- The rest of the speakers, and the schedule.
- **Aykut Onol's photo and bio.** TRI publishes no individual researcher pages, so the bio is a draft from
  public sources (Google Scholar, his Northeastern RIVeR Lab publication history), marked with an HTML
  comment. `images/organizers/Onol_Aykut.jpg` is a generated placeholder.
- **Linking the mixer** from the workshop page — the button is written and commented out, but its href points
  at `/mixer` and needs to be `/workshop/2026/mixer`. Alex asked on 2026-11-06 for it to stay unlinked.
  Confirmed again 2026-12-05: no mixer button in the banner (the schedule's mixer card links to it).
- Should the **TRI sponsorship** also appear on the workshop page, or only on the mixer page? Only the mixer
  page carries it as of 2026-11-06, which is what Alex asked for.
- Poster-session / demo links are commented out in the banner section.
- **`photoshop/facebook/banner.psd` has an uncommitted edit from 2026-09-13.** The exported JPGs
  (`2026banner.jpg` and the OG copy) are from 09-11 and the last commit touching the PSD is 09-10, so whatever
  changed on 09-13 was never exported and is not live. Open it, decide whether to re-export and commit or revert.

## Known issues

- **`.stamp` section titles (⚡Speakers⚡, ⚡Past⚡ Workshops) render as blank space.** The rule in
  `override.css` applies `-webkit-mask-image` from an old CodePen S3 asset
  (`s3-us-west-2.amazonaws.com/s.cdpn.io/8399/grunge.png`); when that URL fails the masked element disappears in
  Chrome/Safari but keeps its box. Affects the homepage and earlier years too. Fix: self-host the grunge texture
  under `assets/` and repoint the mask, or drop the mask.
- The **Objectives content has one unclosed `<p>` and one unclosed `<li>`** (9 open / 8 closed, 16 / 15).
  Pre-existing, inherited from the 2025 copy — browsers auto-close both, so nothing renders wrong, but it is
  worth tidying. Verified unchanged by the 2026-10-29 section swap.
- **The same Baymax/text collision exists on the 2025 and earlier pages**, which have their own copies of
  `override.css` and were left alone per the project's no-older-pages rule. The fix block is
  self-contained and could be pasted into those copies if it is ever wanted.
- `html { min-width: 320px }` in the vendor template means every page on the site is wider than the
  viewport below ~323px. See the gutter section above; left alone.
- The 2026 `images/speakers/` folder still holds the **2025 speakers' photos**, inherited when the page was
  copied (Bergamin ×2, Cheng, Cousineau ×2, Kim_Joohyung, Kim_Yongjae ×2, Mohajerani, Park ×2, Pollard).
  They are unreferenced by the 2026 page and can simply be deleted from a local checkout.
