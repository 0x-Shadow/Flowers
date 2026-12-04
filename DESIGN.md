# Besa's Dusk Conservatory

The gift opens at a quiet glasshouse threshold. Its first bloom waits behind
the smoked glass while Besa reads a short dedication; the actual flower stays
still until she enters, once it is ready. Six blooms are discovered by touch or the labeled controls,
and the journey ends with a gathered bouquet and a letter. The six notes
should feel like one person speaking to Besa, not six interchangeable flower
captions. Ground the intimacy in the creator's many projects and stated love;
never invent memories or Besa's traits.

## Visual language

- **Atmosphere:** deep greenhouse green, soft reflected light, and thin glass
  mullions. Avoid greeting-card layouts, decorative gradients that compete with
  the flowers, and generic rounded-card grids.
- **Artwork:** the point-line flowers are the vivid focal point. Keep the
  backdrop restrained and let each flower's own palette provide contrast.
- **Glass:** use a dark, translucent green surface with a fine pale edge and
  restrained inset highlight. Avoid backdrop blur on phones; the glass should
  frame the flower and its note without taxing the moving canvas.
- **Type:** use the bundled GFS Didot for names and letter copy; use the
  Avenir/Segoe UI system stack for controls and utility text. Keep headings
  composed and body copy readable.
- **Shape:** use nearly square corners (`2px`) and thin borders. Avoid pill
  controls and oversized soft cards.

## Tokens

The source of truth is the `:root` block in `besa-garden.html`.

| Role | Token | Value |
|---|---|---|
| Garden | `--garden` | `#071915` |
| Main text | `--ink` | `#f0f3e7` |
| Supporting text | `--ink-soft` | `#d3e2d8` |
| Muted text | `--ink-muted` | `#a9c1b4` |
| Warm accent | `--accent` | `#f0c796` |
| Accent text | `--accent-ink` | `#14251e` |
| Keyboard focus | `--focus` | `#ffe2af` |
| Hairline | `--line` | `rgba(205, 235, 217, 0.34)` |
| Corner radius | `--radius` | `2px` |

Use the existing `--step-*` type scale and `--space-*` spacing scale rather
than introducing one-off values. The modal is intentionally a pale paper-like
contrast against the dark garden; preserve its dark green ink.

## Layout and interaction

- Design for a 320px-wide minimum and an iPhone-sized viewport first. Respect
  safe-area insets, keep the title in the upper-left, the flower centered, and
  the note and navigation within the lower thumb zone.
- On wider screens, give the glass nameplate and navigation room to sit apart
  while the flower remains the visual center.
- Keep every control keyboard-operable, visibly focused, and at least 44 CSS
  pixels high. Navigation must not depend on swiping alone.
- The first-load threshold is a real modal entry moment, not a timed fake
  progress bar: announce preparation, enable the entry action when the first
  flower scene is ready, and provide recovery if scene generation fails. Keep
  the flower visible as a dim preview, but hold its motion until she enters.
- Preserve the pause control and reduced-motion behavior. Do not add autoplay
  audio.
- The letter and flower notes must stay grounded in details the creator has
  actually shared.

## Motion

Build flower geometry in a Web Worker so scene creation never blocks touch,
navigation, or dialog controls. On phones, keep the generated point detail and
canvas pixel ratio conservative, disable preserved drawing buffers, and cap
motion to a stable frame budget. Stop rendering when paused or the page is
hidden. Keep the existing damped unfurl, honor `prefers-reduced-motion`, and
ensure the pause control stops ambient motion. Avoid continuous type or panel
motion. Keep the opening flower mark to one slow, reduced-motion-aware pulse.

## Copy

The welcome and six flower notes form a single progression: a personal opening,
one flower becoming a garden, an explicit "I love you", a small invitation to
pause, and the care behind the finished bouquet. Keep the closing letter
conversational and grounded in the creator's projects. Do not invent a shared
memory or a detail about Besa.

## Assets

- Display face: `assets/fonts/GFSDidot-Regular.ttf` (SIL Open Font License;
  license at `assets/fonts/OFL.txt`).
- Flower artwork is generated locally by the existing WebGL renderer in
  `besa-garden.html`; it does not depend on remote image or font services.
