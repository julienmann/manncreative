---
name: Julien Mann — Photography
description: Editorial photography portfolio for a Montréal-based photographer — a gallery wall in four cool tones, where emphasis is a value, not a hue.
colors:
  ground: "#d8e6e8"
  plate: "#c3d5d8"
  ink: "#0d1e21"
  ink-soft: "#2d464b"
  mute: "#899da0"
  signal: "#0d1e21"
  rule: "rgba(13,30,33,0.16)"
  rule-firm: "rgba(13,30,33,0.32)"
  shadow: "rgba(13,30,33,0.4)"
typography:
  display:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "clamp(3.1rem, 9vw, 10.5rem)"
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "clamp(2.1rem, 5vw, 4.4rem)"
    fontWeight: 400
    lineHeight: 0.98
  title:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "clamp(1.6rem, 2.8vw, 2.6rem)"
    fontWeight: 400
    lineHeight: 1.05
  body:
    fontFamily: "Archivo, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 400
    lineHeight: 1.72
  lede:
    fontFamily: "Archivo, sans-serif"
    fontSize: "clamp(1rem, 1.25vw, 1.15rem)"
    lineHeight: 1.65
  label:
    fontFamily: "Archivo, sans-serif"
    fontSize: "0.66rem"
    fontWeight: 500
    letterSpacing: "0.18em"
    textTransform: "uppercase"
rounded:
  none: "0px"
  circle: "50%"
spacing:
  xs: "0.5rem"
  sm: "1rem"
  md: "2rem"
  lg: "clamp(3rem, 7vw, 6rem)"
  pad: "clamp(1.25rem, 4vw, 3.5rem)"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    rounded: "{rounded.none}"
    padding: "0.85rem 2.4rem"
  button-primary-hover:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    border: "1px solid {colors.ink}"
    padding: "0.55rem 1.1rem"
  button-outline-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
  link-underline:
    textColor: "{colors.ink}"
    border: "1px solid {colors.rule-firm}"
  link-underline-hover:
    textColor: "{colors.signal}"
    border: "1px solid {colors.signal}"
  input:
    backgroundColor: "transparent"
    border: "0 0 1px 0 solid {colors.rule-firm}"
    rounded: "{rounded.none}"
    padding: "0.55rem 0"
  input-focus:
    border: "0 0 1px 0 solid {colors.signal}"
---

# Design System: Julien Mann — Photography

## 1. Overview

A gallery wall in four cool tones. Pale blue ground, deep cyan type, hairline
rules. The photographs are the only saturated thing on the page; everything
else steps back so they can be looked at.

The language is editorial rather than technical: a high-contrast serif carries
every piece of display type, a neutral grotesque carries everything the visitor
has to read or operate. Nothing is rounded. Nothing glows.

**Emphasis is a value, not a hue.** The palette is four steps of one cold
blue-green, so there is no accent colour to reach for — the accent is simply
the darkest tone against a lighter one. A display line sits in Soft teal and
its one italic word steps down to Deep cyan; a list is Cool Gray with its
current item in Deep cyan. This holds the whole system together: every
emphasis in the design is the same move, one step darker.

**There is one theme.** No light/dark toggle. The site is paper, always.

**Centrepiece.** Selected work is a *works wheel*: at rest the photographs sit
in a ring around a title; as the page scrolls the ring opens into a vertical
drum and carries one frame at a time to the front. Adapted from crafterui's
Works Wheel (21st.dev/@crafterui/components/works-wheel), ported to plain DOM
and driven by page scroll rather than by trapping the wheel event — the stage
is sticky inside a tall wrapper, so the page never fights the visitor.

## 2. Colour

Four tones, named as given.

| Token | Value | Name | Use |
|---|---|---|---|
| `ground` | `#d8e6e8` | Pale Blue | The page. |
| `mute` | `#899da0` | Cool Gray | Labels, captions, meta, anything inactive. |
| `ink-soft` | `#2d464b` | Soft teal | Body copy, display type, the arms in the hero drawing. |
| `ink` | `#0d1e21` | Deep cyan | Headings, buttons, the camera and lens, and every accent. |

Two values are derived, because the palette gives four and the page needs six:
`plate` (`#c3d5d8`), a tint of the ground used behind photographs while they
load, and the two rule alphas, which are Deep cyan at 16% and 32%.

`signal` is kept as a token and set to Deep cyan. It marks the same three
things it always did — the italic in a display line, the current item in a
list, the state of a live control — but it does so by being the darkest tone
present, not by changing hue. Should a hue ever be reintroduced, that is the
one token to change.

### Named rules
- **Emphasis is one step darker, never a different colour.** Cool Gray → Soft
  teal → Deep cyan. Nothing in the system jumps two steps.
- **Display type sits in Soft teal so the accent has somewhere to go.** A
  heading in the darkest tone leaves its italic word nowhere to step.
- **Watch the contrast, not the palette.** Cool Gray on Pale Blue is the
  weakest pair in the system; it is for labels, never for anything the visitor
  has to read closely.
- **Rules are hairlines.** `rule` for structure inside a section, `rule-firm`
  for the line that opens one.

## 3. Typography

Two faces, no third.

| Role | Face | Notes |
|---|---|---|
| Display, headings, the wheel's titles | **Instrument Serif** | 400 only; italic reserved for the accented word. |
| Body, labels, navigation, forms | **Archivo** | 300–600. |

### Hierarchy
1. `display` — the hero line and the contact headline. One per screen, at most.
2. `headline` — a service plate's name.
3. `title` — a process step.
4. `lede` — the one paragraph that is allowed to be larger than body.
5. `body` — everything else.
6. `label` — uppercase, tracked, muted. Section names, captions, meta keys.

### Named rules
- **Italic is a highlight, not a style.** One italic word per display line,
  in `signal`.
- **Labels are tracked and tiny.** `0.18em`, uppercase, `mute`. They name a
  region; they never explain it.
- **Negative tracking on display type.** `-0.025em`. The serif is tight.
- **No all-caps body copy.** Caps belong to labels and buttons only.

## 4. Elevation

Almost none. The page is flat paper; depth belongs to the photographs.

| Use | Shadow |
|---|---|
| Wheel frame | `0 26px 60px -30px shadow` — a print lifted off the wall |
| Lightbox image | `0 40px 90px -40px shadow` |
| Everything else | none |

### Named rules
- **Rules do the work shadows would.** Sections are separated by hairlines, not
  by cards and drop shadows.
- **Nothing is rounded.** `rounded.none` everywhere except the availability dot
  and the focus ring on a round control.

## 5. Components

### Nav
Fixed, paper at 86% with a blur behind it, one hairline under. Hides on scroll
down, returns on scroll up. Links are grotesque, `ink-soft`, with a `signal`
underline that wipes in from the left on hover. The wordmark is serif with a
vermilion full stop.

### Hero
A two-column grid. On the left the studio wordmark sits at the top and the
display line, lede and a one-line availability indicator at the bottom, pushed
apart so the column is held open. The indicator is the label style with the
pulsing dot — the only piece of live state above the fold, and the only reason
the hero needs a second voice.
On the right, a *nuage de points*: a photographer in profile, camera to the
eye, drawn on a canvas as a scatter of dots. The figure is built part by part
— head, hair, neck, torso, arms, camera, lens — and each part is rasterised on
its own so it keeps its own contour; union them into one silhouette and the
whole thing reads as a blob. A part's contour is dropped where a part in front
covers it. The dots settle into place once, on first view, and then hold still.

The drawing carries the colour hierarchy in its purest form — it is the page's
statement of it:

| | Tone | Density |
|---|---|---|
| Lens | Deep cyan | densest, largest dots |
| Camera body | Deep cyan | dense |
| Arms, hands | Soft teal | medium |
| Head, body | Cool Gray | sparse |

Density and dot size follow the colour, so the hierarchy survives in greyscale
and at thumbnail size.

### Works wheel
Full-viewport sticky stage. Ring at rest with the year label at the centre; the
drum opens as the page scrolls. The front frame's category sits large and serif
on the left with `nn / nn` above it; an index of every frame runs down the right,
the current one in `ink` with a vermilion dash. Click the front frame to enlarge
it; click any other to turn the wheel to it. Drag with a mouse, arrow keys when
focused.

### Service plate
Two columns, the left one sticky: numeral, name, description, an includes list
ruled top and bottom, and an enquire link. The right column is a mosaic — one
wide frame over a two-up grid. Captions appear on hover over a soft gradient.

### Process ledger
A ruled list. Numeral, serif title, a `+` that rotates to `×`. One step open at
a time; the body expands on `grid-template-rows`.

### Inputs
Underline only, transparent ground, label floating up and shrinking into
`signal` on focus. No boxes, no fills, no rounded corners.

### Lightbox
The paper ground at 94% with a heavy blur, the photograph centred with its one
shadow, three square outline buttons. Escape and arrow keys work.

## 6. Do's and Don'ts

### Do
- Let a section be mostly empty. White space is the material.
- Use one italic word to carry a line, one step darker than the rest of it.
- Keep every rule a hairline.
- Size the wheel off the stage, so it keeps its proportions at any viewport.
- Write labels as names, not sentences.
- Respect `prefers-reduced-motion`: reveals, eases and hovers all drop out.
- Keep EN and FR equal — both are written, neither is a fallback.

### Don't
- Don't add a dark mode. There is one theme.
- Don't introduce a third typeface, or a fifth colour.
- Don't round a corner.
- Don't put a drop shadow on anything that is not a photograph.
- Don't animate text on entry — no scrambles, no typewriters, no letter stagger.
- Don't trap the page scroll. The wheel reads the scroll; it never steals it.
- Don't let a UI element out-contrast a photograph.
