---
name: mailtea-email-design
description: Design a beautiful, on-brand, deliverable email, newsletter or template in Mailtea. Use when an agent is about to build or restyle a Mailtea email — covers the structured block/ops path (fastest, email-safe by construction), hand-written email-safe HTML when you own the whole document, images, brand colour, and the render/QA loop. Pairs with the mailtea-email skill (which covers sending/managing) — this one covers how the email should LOOK.
---

# Mailtea email design

`mailtea-email` teaches you how to *send*. This teaches you how to make the email
*look good* — and survive real inboxes. Email is not the web: no flexbox, no CSS
variables, no web fonts you can rely on, and Outlook renders with Word.

## Choose your path first — one of these is much faster

| | **A. Ops (structured blocks)** — prefer this | **B. Hand-written HTML** |
|---|---|---|
| You write | Declarative blocks: `{kind:"heading",…}`, `{kind:"button",…}` | Tables, inline styles, media queries |
| Email-safety | **By construction.** The reducer only emits nodes that survive an inbox; it cannot produce `display:flex` | **Yours to get right** — see the contract in `references/hand-written-html.md` |
| Editing later | Surgical: address one block by path and change it | Re-emit the whole document |
| The operator | Keeps editing it as normal blocks in the Visual Email Designer | Opens as one "Custom HTML" block |
| Use for | Newsletters, broadcasts, anything an operator will touch again | Pixel-controlled transactional designs (receipts) where YOU own the whole layout |

**Default to A.** Reach for B only when you genuinely need a complete
`<!DOCTYPE html>` document. If you are doing B, read `references/hand-written-html.md` first.

## A. The ops path

### The loop

```
issue.create_draft  →  issue.apply_ops (compose + set_styles + set_headers)
                    →  email.lint      →  issue.preview / posts send-test
                    →  issue.apply_ops (edit_text / edit_block / arrange) to refine
```

`issue.apply_ops` takes a batch and returns a **report**: `applied`, `skipped`
(each with a reason), and — after any structural op — a fresh **outline**. Read
the report. It is the correction signal; nothing fails silently.

### Address blocks by path, from the outline

Paths are dot-joined child indexes: `0.3`, `0.12`. **Always read the outline from
the last response (or `issue.get_editor`) before addressing anything.** Never
carry paths across turns without re-reading — the tree moves when blocks are
added or removed.

```bash
mailtea call issue.get_editor --json '{"issueId":"iss_…"}'   # → outline, styles, headers
```

### Ops

| op | what it does |
|---|---|
| `compose` | Replaces the whole body. Establishes the editor's root wrapper, so paths start `0.0`, `0.1`, … and stay put. |
| `insert_blocks` | Adds blocks at `path` + `position` (`before`/`after`/`append-into`); no path = append to the end. |
| `edit_text` | Rewrites one block's copy: `{edits:[{path,text}]}`. |
| `edit_block` | Sets one block's attributes: `{path, expectType, attrs}`. |
| `set_styles` | The email's look, as flat tokens (below). |
| `arrange` | `moves` then `deletes`. Addresses resolve against the doc as it stands when this op runs, so an earlier `insert_blocks` or `arrange` in the same batch has already shifted them. Give every delete an `expectType` (`{path, expectType}`): if any address in the op is stale, the whole op is refused and nothing is deleted. |
| `set_headers` | `subject` and `previewText` (the inbox preheader). |

### Block kinds

`heading` (text, level 1-3) · `text` · `bulletList` / `numberedList` (items) ·
`quote` · `button` (label, href, alignment, variant) · `image` (src, alt,
alignment) · `divider` · `spacer` (height) · `columns` · `section` · `footer` ·
`html` · `variable` (key, fallback).

Text fields take inline markup — `**bold**`, `*italic*`, `[label](https://url)` —
and nothing else. **A `\n` inside one text block becomes a line break**; for two
visually separate lines with normal spacing, use two blocks.

### Where a block appears (`visibility`)

Any block can carry `visibility`: `all` (default), `email`, or `web`. Footers
and logos default to `email` (the site has its own); give one
`visibility: "all"` to keep it on the web page. Set it with
`edit_block` `attrs:{visibility}`, or as `visibility` on a block in `compose` or
`insert_blocks`. The outline shows it when it is not `all`. Check each version
with `issue.preview` and `channel: "email"` or `"web"`. A post where every block
is `web` has an empty email: the send is accepted, then the post is marked failed
with the reason `email_channel_empty` (in `issue.delivery_progress` and
`issue.wait_delivery`). Studio's Review warns first.

### Brand colour — `set_styles` tokens

```json
{"op":"set_styles","tokens":{
  "accentColor":"#FF6719", "linkColor":"#B23C00", "headingColor":"#1a1a1a",
  "textOnAccentColor":"#ffffff", "linkDecoration":"underline",
  "bodyFontSizePx":"18", "titleFontSizePx":"34",
  "bodyText":"#1a1a1a", "pageBackground":"#ffffff", "bodyBackground":"#ffffff",
  "fontFamily":"Georgia, 'Times New Roman', Times, serif",
  "bodyWidth":"600", "bodyPadding":"24", "pagePadding":"16",
  "bodyCornerRadius":"0", "bodyBorder":"0", "bodyBorderColor":"#e5e7eb"
}}
```

`accentColor` drives the button fill, the quote rule and section badges;
`linkColor` drives body links. **They are not the same value.** An accent chosen
to look right as a button fill is usually too light as link text — check the link
colour reaches 4.5:1 against the body background and darken it if not.

A button that was given its own colour keeps it and ignores the accent. To
recolour that one button: `edit_block` with `attrs:{buttonColor, textColor}`.

### Dark mode

Many readers open email on a phone in dark mode. Apple Mail and the Outlook apps
can use a dark theme you give them; Gmail ignores it and inverts the light
design, never touching images.

```json
{"op":"set_styles","tokens":{"darkMode":"on"}}
```

`darkMode:"on"` derives six dark colours from the light ones (a neutral dark page
and body, text, headings and links lightened until they read). Override any with
`darkPageBackground`, `darkBodyBackground`, `darkBodyText`, `darkHeadingColor`,
`darkLinkColor`, `darkBodyBorderColor` (`#rrggbb` only); setting one turns dark
mode on. `darkMode:"off"` removes them.

- A logo on a white background shows as a white box in dark mode. Give it a light
  version: `edit_block` with `attrs:{darkSrc:"https://…"}` on the `image` or
  `logo`. An empty string clears it.
- A section with its own background keeps its light design in dark mode unless
  you give it `attrs:{darkBackground:"#2a2118", darkColor:"#f5e6d3"}`; a button
  takes `darkBackground` (fill) and `darkColor` (label). These apply only while
  `darkMode` is on.
- Keep dark text and links at 4.5:1 or more on `darkBodyBackground`, and keep the
  light design readable when inverted: Gmail is where most dark-mode readers see it.

`titleFontSizePx` sets the whole heading scale — h2 and h3 derive from it, so
there is no separate token per level. Sizes are range-checked, not clamped: ask
for 9px body copy and the op is refused with the range, because a size nobody
chose is worse than an error.

**Underline your links unless something else distinguishes them.** The default
is `none` (it matches the template corpus), but colour alone fails WCAG 1.4.1 —
`"linkDecoration":"underline"` is the fix.

### Images

An image block needs an **absolute URL**, so the picture has to exist somewhere
first. Upload it — do not hot-link somebody else's host, and do not invent a URL.

```bash
mailtea assets upload --publication-id pub_123 --file ./hero.png \
  --name hero.png --width 1200 --height 452     # → JSON with the permanent `url`
mailtea assets list --publication-id pub_123    # what is already there
```

Then place it, with real alt text:

```json
{"op":"insert_blocks","path":"0.5","position":"after","blocks":[
  {"kind":"image","src":"https://…/asset_….png","alt":"What the picture shows.","alignment":"center"}]}
```

Four rules that decide whether the image works:

- **PNG or JPEG for email; 5 MB max.** GIF and WebP upload too. SVG uploads, but
  Gmail and Outlook do not show SVG images in email, so never put one in an
  email or template. The bytes are checked against the declared type, so a
  mislabelled file is rejected, not stored.
- **Size the artwork for a phone.** A 1200px-wide image lands at roughly 350px in
  a phone's mail app. Type drawn smaller than ~40px in that artwork arrives under
  12px and stops being readable. Design for the phone, then check it.
- **Never put meaning only in an image.** Many clients block images by default —
  the email must still read with them off, which is what `alt` is for.
- **Retiring an asset does not remove it from the email.** `assets delete` hides
  it from the library and the file keeps resolving (so already-sent mail stays
  intact); repoint or delete the block yourself.

### Gotchas that cost real time

- **`compose` replaces the body.** To add to an existing email use
  `insert_blocks`.
- **An HTML-backed draft cannot be addressed by ops.** `issue.get_editor` reports
  `docBacked: false` for those; `compose` first, then ops work.
- **The subject IS the issue title.** `set_headers` moves it. If an operator has
  the email open in the editor, refresh their tab after changing it.
- **Lint before you send, every time.** `email.lint` is a few seconds and it
  names the client that breaks.

## B. Hand-written HTML

**Read [references/hand-written-html.md](references/hand-written-html.md) before you write
any HTML.** It covers complete document vs newsletter fragment, the email-safe contract
(what breaks in Gmail, Outlook and Apple Mail, and what to use instead), a starter skeleton,
and recipes for social icons, two columns and cards.

## Design judgment (both paths)

Constraints handled — now make it *good*. Follow the publication's own brand; if
it hasn't got one written down, default to **precise, calm, recipient-faithful**.

Below is the rubric Mailtea's own email assistant is given and its eval harness
scores against, so it is the bar your email is measured at too.

<!-- BEGIN generated:design-rubric -->
<!-- Generated from @mailtea/contracts by scripts/sync-rubric-docs.mjs.
     Edit packages/contracts/src/design-rubric.ts, then run `pnpm rubric:sync`. -->

Every email you produce is scored on six dimensions, 0-4 each, 24 total. Aim for 4s.

### Hierarchy

One dominant idea leads and everything else supports it. Composition carries the reading order before a word is read: with detail blurred, the primary element, the secondary element and the major groups should still be identifiable in that order. Rhythm comes from deliberate contrast between tight and generous intervals, not one spacing value repeated until every block weighs the same. Group by proximity before reaching for a box, and give a heading more room above it than below.

4 — One unmistakable lead, groups that read in order, and an authored tight/generous rhythm.
2 — A lead exists but competes with a second element, or spacing is uniform throughout.
0 — No lead element — blocks of equal weight in an undifferentiated stack.

### Typography

Scale, weight and measure are chosen rather than inherited. Heading, body and fine print are distinguishable at a glance, and no two sizes sit close enough to be doing the same job. Body copy stays comfortable — 16px and up, with a line length in the 45-75 character range — and the family belongs to the product instead of being the closest available default.

4 — A deliberate role scale with obvious steps; body copy comfortable at every width.
2 — A workable scale with one collision, or a measure that runs long.
0 — Arbitrary or colliding sizes; body copy too small or too wide to read comfortably.

### Color

A restrained palette with roles, not a bag of swatches: a background, a surface, text, and one accent that owns the one action. Where the publication's design brief is present it governs — follow it strictly, and fall back to Mailtea house style only when no brief exists. The strongest color earns a deliberate region or role; spending it on decoration leaves nothing to mark the thing that matters.

4 — Every color has a role, the accent is rare and lands on the action, and the brief is honoured.
2 — Mostly coherent, but a second accent or a decorative color dilutes the action.
0 — Palette sprawl or an accent scattered everywhere; a brief, if present, is contradicted.

### Accessibility

WCAG AA, measured rather than claimed. Body text clears 4.5:1 against what sits behind it and large text 3:1. Every image carries alt text that reads on its own. Headings descend without skipping a level, links are told apart by more than color, and nothing that matters exists only inside a picture.

4 — Every measured pair passes, alt text is meaningful, structure is semantic.
2 — Mostly compliant with one measurable failure — a low-contrast secondary, a missing alt.
0 — Contrast failures on body copy, images without alt text, meaning carried only by an image.

### Clarity

Copy is concrete, active-voice and sentence case, in the publication's own language. Controls name the action they perform — a label reading "Learn more" out of context names nothing. There is one obvious next action, reachable without hunting. No hype adjectives, no exclamation marks, no invented statistics or testimonials.

4 — Every line concrete, one named primary action, nothing overstated.
2 — Readable copy, but a vague control label or a second action competing with the first.
0 — Hype copy, generic labels, and no discernible next action.

### Inbox fitness

The email survives a real client. It is a body FRAGMENT — never a full document, its own page background, or an unsubscribe footer, all three of which Mailtea's shell supplies. One column at around 600px, stacking cleanly on a phone. It still reads with images off, because many clients block them by default. Subject and preview text do different jobs and neither is empty. Shell chrome and the unsubscribe footer are outside this score.

4 — Fragment, single column at inbox width, meaningful with images off, headers doing two jobs.
2 — Deliverable but off-width, or the preview text merely restates the subject.
0 — A full document, content that collapses with images off, or empty headers.

### Named failure modes

Each of these is a defect the score looks for by name. Do not produce one.

- any.hierarchy.section-sprawl (P2) — Sections that do not earn their place — six things said vaguely instead of one thing said well.
- any.hierarchy.weak-opening (P2) — No dominant opening: nothing establishes what this is before the reader has to work it out.
- any.hierarchy.unauthored-rhythm (P2) — One spacing value repeated end to end — no tight/generous contrast, so every block weighs the same and nothing groups.
- any.hierarchy.no-lead-among-peers (P2) — Several topics set at identical weight, leaving the reader to choose the lead the composition should have named.
- any.typography.body-copy-too-small (P2) — Body copy set below 16px, which reads cramped on a phone.
- any.typography.scale-collision (P2) — Heading and body sizes sit too close to carry different jobs — one size doing two jobs.
- any.color.palette-sprawl (P2) — More colors than roles — beyond a background, a surface, text and one accent.
- any.color.brief-violation (P1) — Contradicts the publication's design brief, which governs whenever one is present.
- any.a11y.low-contrast (P1) — A text/background pair below WCAG AA — 4.5:1 for body copy, 3:1 for large text.
- any.a11y.missing-alt (P1) — An image with no alt text, or alt text that does not read on its own.
- any.a11y.meaning-in-image (P1) — Copy that exists only inside a picture — it disappears when images are blocked or unreadable.
- any.clarity.hype-copy (P2) — Hype adjectives, exclamation marks, or invented statistics and testimonials.
- any.clarity.generic-cta (P2) — A control labelled "Click here" or "Learn more" — a label that names nothing out of context.
- any.clarity.no-primary-action (P1) — No obvious next action, or several competing for the same attention.
- email.inbox.full-document (P0) — Emitted a full HTML document, its own page background, or an unsubscribe footer — Mailtea's shell supplies all three, so this double-wraps.
- email.inbox.missing-headers (P1) — Subject line or preview text left empty after composing.
- email.inbox.subject-preview-echo (P2) — Preview text restates the subject instead of saying what the subject left out.
- email.inbox.body-width-off (P2) — Body width outside 480-680px, the range inboxes render predictably.
- email.inbox.image-off-collapse (P1) — The email stops making sense with images blocked, which is how many clients open it.
- email.color.accent-two-jobs (P2) — Headings drawn in the accent, so they compete with the button for the same attention.
- email.a11y.link-color-only (P2) — Body links told apart by color alone and below 3:1 against the surrounding text — WCAG 1.4.1.

<!-- END generated:design-rubric -->

### Mailtea house specifics

- **typeset** — One serif for body (`Source Serif 4`), one sans for UI/labels
  (`Space Grotesk`); `Instrument Serif` for display moments. Body 16–19px,
  line-height ~1.6–1.75, generous paragraph spacing (margin, since `gap` is out).
  Don't mix four fonts.
- **layout** — Vertical rhythm via consistent cell padding. "One column" governs the
  *outer* frame — but faithful designs often have multi-column *regions* (a 2-up product
  grid, an image-beside-text row, a card collage). Build those as nested tables with
  fixed-percentage cells (`<td width="50%">`), and add a `@media (max-width:620px)` rule
  that stacks them (`display:block;width:100%`) on mobile. Don't flatten a genuine
  side-by-side layout into a single stacked column. Let the white canvas breathe; hairline
  dividers over boxes.
- **colorize** — Near-neutral text on a warm/white canvas. Status meaning stays
  (scheduled blue, sent green, failed red). No garish gradients (and they're
  `warn`-listed anyway).
- **polish** — The last 10%: optical alignment, consistent corner radii
  (`rounded-md`/`-lg`, not pill-everything), an underlined text link with
  `text-underline-offset` instead of a heavy button when the tone is personal,
  a real signature, a complete footer (address + unsubscribe).

## Render and compare — never ship unrendered

Never ship unrendered. The loop:

1. **Lint** — run the HTML past `email.lint`; resolve every `fail`.
2. **Render with variables** — Mailtea substitutes `{{var}}` and `{{{var}}}`
   placeholders. On the **posts** path only *passed* variables are replaced, so
   pass them all; the **transactional** send path also applies a variable's
   declared `fallback_value`.
3. **See it in a real client** — `issue.preview`, a send-test to your own
   address, or open the rendered HTML in a browser.
4. **Compare to intent** — if you were given a reference, screenshot the render and
   check fidelity (wordmark, fonts, spacing, color, footer). Fix the gaps, re-render.

## Create it in Mailtea

Once it renders right, persist it as a reusable **server template** (then any
send can reference it by id + variables):

```bash
# MCP (no code): tools template.create → template.publish
# CLI:
mailtea templates create --publication-id pub_123 --name "Review request" \
  --subject "A small favor" --html "$(cat email.html)"
mailtea templates publish <template-id> --publication-id pub_123

# Use it (substitutes server-side):
mailtea posts create --publication-id pub_123 --subject "A small favor" \
  --template-id <template-id> \
  --template-var first_name=Friend --template-var review_url=https://…
```

Declare each `{{variable}}` (with `type`, optional `fallback_value`) on create so
the template is self-documenting. REST equivalents: `POST /v1/templates`,
`POST /v1/templates/:id/publish?publication_id=…`, `POST /v1/posts`. For transactional
sends, pass a `template` object on `POST /v1/emails` instead — see `mailtea-email`.

## Don't

- Don't reach for hand-written HTML when blocks would do — the ops path is
  email-safe by construction and stays editable for the operator.
- Don't reuse a block path from an earlier turn. Re-read the outline.
- Don't put an image in without `alt`, or size its type for a desktop preview.
- Don't paste a web/marketing-page layout into an email — flex/grid/`var()` will
  collapse in Outlook and Gmail.
- Don't type social icons as font glyphs or characters — use hosted `<img>` icons.
- Don't flatten genuine side-by-side layouts into one stacked column — use a `%`-cell
  nested table with a `@media` mobile stack.
- Don't ship without rendering in a client.
- Don't leave `{{placeholders}}` unsubstituted, or a footer without an unsubscribe link.
- Don't reach for `box-shadow`/gradients/buttons by reflex; flat and typographic
  usually reads calmer and survives more clients.
