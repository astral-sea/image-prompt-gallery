---
version: alpha
name: Persimmon Clutch
description: "A look-first iOS style that treats the screen as a sheet of coloured studio paper: persimmon #F4703F, marigold, sand, blush or lilac runs edge to edge, and one softly lit specimen lies on it, tilted, casting a real shadow and picking up the paper's colour on its shaded side. Expanded bold SF Pro names it, a single brown-black ink #23110F does all the writing, and sizes are shown honestly in millimetres. No cards, no dividers."
colors:
  primary: "#23110F"
  accent: "#F4703F"
  light:
    persimmon: "#F4703F"
    persimmon-glow: "#FF9A63"
    persimmon-deep: "#DD5527"
    marigold: "#F8B936"
    sand: "#D3BD95"
    blush: "#F5BCC6"
    lilac: "#C4B5EC"
    ink: "#23110F"
    secondary: "#23110FBF"
    missed: "#23110F21"
    upcoming: "#23110F59"
    on-ink: "#FFFFFF"
    on-ink-secondary: "#FFFFFFBF"
    ring-track: "#FFFFFF40"
typography:
  display: { fontFamily: SF Pro Expanded, fontSize: 42px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.8px }
  page-title: { fontFamily: SF Pro Expanded, fontSize: 36px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  detail-title: { fontFamily: SF Pro Expanded, fontSize: 31px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  band-title: { fontFamily: SF Pro Expanded, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro Expanded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  reading: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.45 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  label: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  band-text: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.3 }
  button-note: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.0 }
  measure: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.2 }
  tray-label: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  band: 0px
  pill: 9999px
  glass-circle: 9999px
spacing:
  margin: 22px
  button-height: 54px
  button-padding: 18px
  glass-circle: 44px
  hero-specimen: 392px
  detail-specimen: 428px
  ruler-stroke: 1.5px
  ruler-cap: 13px
  ruler-gap: 20px
  band-top: 24px
  band-bottom: 32px
  band-inner-gap: 18px
  fact-column: 104px
  fact-gap: 20px
  tray-cell-height: 47px
  tray-row-gap: 5px
  tray-label-width: 50px
---

# Design System: Persimmon Clutch (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the only look. Translucent tokens are written as `#RRGGBBAA`. "Expanded" is the SF Pro width variant (`Font.width(.expanded)`). `lineHeight` values are approximate ratios; the source sets line spacing as noted in §3.

## 1. Visual Theme & Atmosphere

Persimmon Clutch works like a museum photographer's table. The background is a sheet of saturated coloured paper, and a single specimen lies on it. Light comes from the upper left, the object throws a soft shadow to the lower right, and a little of the paper's colour bounces back onto its dark side. That bounce is what makes the object belong to the page.

The order of attention is fixed: **look first, read second**. On the opening screen the object is more than 390pt tall, the words are few, and the button first asks you to keep looking. Names are set in wide bold letters with the calm of an exhibition label; facts are short; the story is a screen away.

Structure comes from colour, not containers. A new paper colour means a new section, a new screen or a new subject. There are no cards, borders, dividers or grey surfaces, and one ink writes on all of it.

**Key Characteristics:**
- Full-bleed paper colours: persimmon, marigold, sand, blush, lilac — one per screen or one per band
- One large object, tilted 12–17°, with form shadow, contact shadow, cast shadow and paper-coloured bounce light
- Drawn dimension line in 1.5pt ink with a millimetre label, tilted together with the object
- Expanded bold SF Pro for names and headings; regular SF Pro for text
- One brown-black ink `#23110F` for all type, icons and buttons; no accent-coloured controls
- Honest scale: specimens in one row share one points-per-millimetre factor
- Ink capsule buttons 54pt high; Liquid Glass only for round buttons and the tab bar

## 2. Color Palette & Roles

### Papers
- **Persimmon** `#F4703F`: the daily opening screen. It is lit: a radial glow `#FF9A63` from 20% / 16% fading over 460pt, and `#DD5527` at 55% rising from the lower half.
- **Marigold** `#F8B936`: first section of the collection; also the progress arc on ink.
- **Sand** `#D3BD95`: natural or camouflaged groups.
- **Blush** `#F5BCC6`: glossy groups and their detail pages.
- **Lilac** `#C4B5EC`: history and comparison screens.

A specimen owns a paper: its detail page uses the same colour as the band it came from. Detail pages add a white 35% radial light from 25% / 10%, fading over 420pt.

### Ink
- **Ink** `#23110F`: all text, icons, ruler lines, solid buttons, selected tab.
- **Secondary** — ink at 75%, for captions beneath a semibold value.
- **Missed** — ink at 13%, a flat silhouette. **Upcoming** — ink at 35%, a 4pt dot.
- **On ink** `#FFFFFF`; supporting text inside a button is white at 75%.

### Specimen colours
Objects bring their own colours, such as turquoise, bottle green, brick, bone or sky blue. Choose the paper for contrast in hue or in value: turquoise on persimmon, green on blush, blue on marigold. Match object and paper only when hiding is the point.

Contrast: Ink on Blush 11.1:1, Marigold 10.3:1, Sand 9.9:1, Lilac 9.6:1, Persimmon 6.2:1 (8.7:1 in the glow, about 5.3:1 at the darkest bottom edge). White on Ink 18.1:1; white 75% on Ink 10.5:1. Secondary holds 5.6–6.1:1 on the four paler papers but 4.2:1 on persimmon, so use full ink there. White text on any flat paper stays below 3:1 and is not allowed.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Expanded | 42pt | 700 | −0.8 | Name of the day's object |
| Page title | SF Pro Expanded | 36pt | 700 | −0.6 | Collection title; a two-line spoken total, line spacing −2 |
| Detail title | SF Pro Expanded | 31pt | 700 | −0.5 | Object name above its story |
| Band title | SF Pro Expanded | 21pt | 700 | 0 | Section headings on paper bands |
| Section | SF Pro Expanded | 19pt | 700 | 0 | Heading above a comparison row |
| Reading | SF Pro | 18pt | 400 | 0 | Story paragraphs, line spacing 5, 12pt apart |
| Body | SF Pro | 17pt | 400 | 0 | One or two sentences under a title, line spacing 3 |
| Label | SF Pro | 17pt | 600 | 0 | Date, button text, fact values |
| Band text | SF Pro | 16pt | 400 | 0 | Section note, up to 300pt wide, line spacing 2 |
| Button note | SF Pro | 15pt | 500 | 0 | Trailing text in a button, monospaced digits |
| Measure | SF Pro | 13–14pt | 600 | 0 | Millimetre labels |
| Caption / tray label | SF Pro | 14pt / 13pt | 400 / 500 | 0 | Fact captions, week labels |

Principles: only names and headings are Expanded, always bold, slightly tightened from 31pt up. Totals are written as a phrase in the page title rather than as a separate figure. Sentence case, no capitals, no italics.

## 4. Component & Surface Craft

- **Specimen**: a closed silhouette filled in this order, with `h` = object height and light from the upper left.
  1. Base colour, then about 14 blurred patches (6–16% of `h`; white 14% or marking colour 10%) and fine pores at 16%.
  2. Surface marks from a seeded random generator, so each object is unique yet stable. Compress marks horizontally toward the edges to suggest roundness.
  3. Form shadow: a multiply radial gradient centred toward the light, radius `0.8h`, white to 30%, then `#CFC6CC`, `#8A7C88`, `#5C4C5A`.
  4. Bounce: a blurred inner stroke, 5% of `h`, in the paper colour at 75%, only on the side away from the light.
  5. Highlight: white 50% → 12% → clear, radius `0.34h`.
  6. For glossy objects, a curved four-pane window reflection in white at up to 86%, plus a soft paper-coloured patch low on the far side.
- **Shadows**: two copies of the silhouette in ink at 42% — offset about 10% of `h` with blur 5.5%, and offset 2.5% with blur 1.4%. Use 32% on small trays. Keep the direction fixed on the page when the object is tilted.
- **Dimension line**: a 1.5pt ink line as long as the object, 13pt end caps, broken for a 14pt semibold label rotated 90°, 20pt from the object, the whole group tilted together.
- **Ink button**: 54pt ink capsule, 18pt side padding. White 17pt semibold label with a leading glyph, or left-aligned with trailing note.
- **Look-first button**: the same capsule with a 22pt ring (3pt stroke, white 25% track, marigold arc) that fills over 20 seconds. The label changes from an invitation to look to an invitation to read. It works at any time; the timer is a suggestion.
- **Paper band**: full width, square, 22pt side padding, 24pt top, about 28–32pt bottom. Title and note 4pt apart, then a row of objects.
- **Fact column**: three value and caption pairs, 104pt wide and 20pt apart, set directly on the paper.
- **Chrome**: 44pt Liquid Glass circles and the system tab bar tinted ink. The tab bar is hidden on detail pages.

## 5. Layout, Spacing & Rhythm

- One 22pt text margin throughout.
- Opening screen: date and round button at the top, the object (392pt tall, tilted 17°) with its ruler centred in the free space, then name, sentence (6pt below) and button (18pt below). Nothing scrolls.
- Collection: page title on the first paper, then bands meeting edge to edge with no gap. Three or four objects per band, spread to the margins; align to the baseline when size matters, to the centre otherwise.
- Detail: a 412pt stage. The object is 428pt tall, tilted 12° and pushed right so that about a quarter of a wide object leaves the screen; the fact column stands in the space at the left. Title, two short paragraphs and the button follow.
- History: two-line total, one sentence, the tray 20pt below, comparison heading 30pt below that.
- Tilts vary inside a row (about −24° to +18°), so objects look placed by hand.

## 6. Data, Media & Interactive States

- **Shared scale**: height in points = real length × one factor per row (1.75–2.3 in bands, 1.38 in the comparison). Never enlarge a small item to match its neighbours.
- **Size line-up**: five items from smallest to largest on a common baseline, upright, each with a millimetre label 10pt below. This replaces a bar chart.
- **Tray calendar**: seven columns, one row per week, 47pt cells, 13pt week label at the left. A seen day shows a miniature of that day's object at 14° tilt; a missed day is a flat silhouette at ink 13%; a coming day is a 4pt dot. Miniature heights are softened to `min(43, 23 + 0.24 × mm)` so the smallest stays visible.
- **Actual size**: a button resizes the object to its physical size (length ÷ 25.4 × 153.33pt on a 460ppi, 3× screen; adjust per device) with a 0.6s spring and slight bounce. The fact column fades out meanwhile.
- **Camouflage band**: objects hidden in a drawn field of their own surroundings, here 430 shaded pebbles in eight sand tones that grow toward the bottom and fade in at the top.
- **Small sizes**: below 60pt drop the patches and pores and reduce the marks; keep light, bounce and shadow.
- **Silhouette formula used here**: half-width `√(1 − c²) × (1 − k·c)`, normalised, with `c` from +1 at the narrow end to −1 at the wide end and taper `k` 0.02–0.27.
- **Reuse in other subjects**: shells, stones, seeds, coins, watches, pottery, fruit, pills or small tools. Swap the silhouette and marks; keep the light, the paper bounce and the ruler. Photographs work if they are cut out, lit from the upper left and given a paper-tinted shadow side.

## 7. Do's & Don'ts

**Do**
- Fill the whole screen or band with one paper colour.
- Let the object be the largest thing on the page, and give it room.
- Carry the paper colour into the object's shaded edge.
- Show real dimensions, and keep one scale per row.
- Write with one ink, and make buttons solid ink.

**Don't**
- Don't place objects in cards, circles or frames.
- Don't use white text on paper, or paper colours for buttons.
- Don't separate sections with lines or gaps; change the paper.
- Don't set paragraphs in the Expanded width.
- Don't mix light directions or leave an object without a shadow.
