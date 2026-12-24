# Besa's Dusk Garden

The gift opens as a dark garden at dusk. A curtain of type and one line of
dedication waits while the first bloom is grown, then lifts away to reveal the
lily already opening. Seven chapters follow, each arriving as a warm paper sheet
that slides up over the dark stage while its heading rises word by word. The
seventh sheet turns to midnight, and its button opens the letter: a sheet of
cream paper that rises from the bottom edge on a phone and opens centred on a
larger screen, with a wax seal, a gold hairline, a drop cap, and the seven
thank-yous set as a ruled list.

The story is a progression of affection, not a set of flower facts: a quiet
beginning, ordinary days, a private language, hard days, listening, an ordinary
future, and always. Never invent a shared memory or a detail about Besa.

## Visual language

- **Stage:** deep aubergine night with a warm rose glow behind the flower,
  drifting petals, dust motes, fine grain, and a soft vignette. The point-line
  flowers are the only saturated color.
- **Sheets:** cream paper with a faint fiber texture, a thin highlight along the
  top edge, large soft top corners, and a long shadow that separates them from
  the garden. Text is dark ink on cream. The finale inverts to midnight paper
  with cream type and gold accents.
- **Type:** GFS Didot for names, headings, narrative, and letter copy. The
  Avenir/Segoe UI system stack is reserved for small uppercase labels, counters,
  and controls, always with wide letter-spacing.
- **Controls:** a frosted capsule at the bottom center with two 44px round
  arrows and seven progress ticks; a single frosted circle at the top right for
  pause. No decorative gradients competing with the flowers.
- **Nostalgia:** warm paper, gold hairlines, grain, a wax-seal monogram, and a
  photographic keepsake rather than illustration. Avoid glossy cards, pill
  stacks, and greeting-card layouts.

## Tokens

The source of truth is the `:root` block in `besa-garden.html`.

| Role | Token | Value |
|---|---|---|
| Garden base | body gradient | `#140d13` to `#0a060b` |
| Ink (on paper) | `--ink` | `#2b1a20` |
| Supporting ink | `--ink-soft` | `#5b434a` |
| Paper | `--cream` | `#fbf1e6` |
| Paper deep | `--cream-deep` | `#f0dfcd` |
| Gold | `--gold` | `#dcae76` |
| Gold ink | `--gold-deep` | `#a1713c` |
| Keyboard focus | `--focus` | `#ffe6bd` |
| Sheet radius | `.sheet` | `30px 30px 0 0` |
| Live flower tint | `--flower-tint` | set per chapter |

Use the existing `--safe-*` insets on every fixed edge. Do not add one-off
colors; extend the token block instead.

## Layout and interaction

- Design for a 320px minimum and an iPhone-sized viewport first (390×844 is the
  reference): flower above, sheet below. The chapter navigation capsule has
  been removed: chapters move by swipe/scroll, the arrow keys, and number keys
  1–7.
- Chapters are full-height scroll-snap sections; the sheet sits at the bottom on
  phones and becomes a floating card on the left at 48em and wider, with the
  flower shifted right.
- Every control is keyboard-operable, visibly focused, and at least 44 CSS
  pixels. Chapter changes work by swipe/scroll, the arrow keys, and number keys
  1–7.
- The intro is a real readiness gate: it announces preparation, enables entry
  only when the first flower exists, slides up as a curtain on entry, and offers
  recovery if generation fails. It never fakes progress.
- Keep the manual pause control and honour `prefers-reduced-motion` (no drifting
  petals, word reveals, or unfurl; chapters remain readable).
- The letter is a real dialog: it traps focus, closes from the top-right close
  control, the "Keep it" button, the backdrop, or Escape, and returns focus to
  the button that opened it. Its blocks settle onto the page in sequence. Only
  "Keep it" triggers the heart burst described under Motion.
- No autoplay audio, no external network requests.

## Motion

- Scene geometry is built in a Web Worker. Phones use reduced sampling, a 2×
  pixel-ratio cap, no preserved drawing buffer, and a ~31 fps budget; desktop
  raises detail and frames. Rendering stops while paused or hidden.
- Flower changes unfurl from a bud anchor with a staggered, damped bloom in the
  vertex shader; the camera sways slowly and the flower drifts upward with the
  scroll position for parallax.
- The flower answers the scroll: velocity tips it back like a gust of wind and
  it springs to rest, and it turns slowly through the seven chapters so the
  story feels like it is walking around the bloom. A sheen travels up the
  flower, its points twinkle, and the glow behind it breathes. Lean, turn, and
  wind are disabled under `prefers-reduced-motion`.
- Sheets slide up and settle from a slight scale with
  `cubic-bezier(0.16, 1, 0.3, 1)`; the ghost chapter number trails behind the
  sheet on a slower curve for depth; headings reveal word by word (62ms
  stagger); labels and body copy fade up behind them.
- Ambient petals and dust are drawn on a separate 2D canvas at low cost and
  pick up a breeze from the scroll. Keep the letter paper animation short and
  single-shot.
- "Keep it" is the affirming close: the sheet settles down into the garden,
  then a one-shot burst rises from where it was — a warm flash, a fountain of
  glowing hearts arcing under gravity, and one or two gold-ringed hero hearts
  that ease in, beat twice, and pop into a ring of small hearts. It is drawn
  on the same 2D canvas, keeps the render loop alive until it finishes, and
  runs even if the ambient motion is paused. Under `prefers-reduced-motion`
  it becomes a still ring of hearts that only fades. The top-right close
  control and Escape stay quiet.

## Copy

Voice: first-person, plainspoken, warm, a little nostalgic. No pet names in
quotes, no invented anecdotes, no claims about Besa's traits. The seven chapter
notes build toward "I love you." The letter thanks her for staying, for the
quiet, for listening, for ordinary days, and for being exactly who she is. Keep
the signature unnamed ("always, yours") unless the creator supplies a name.

## Assets

- Display face: `assets/fonts/GFSDidot-Regular.woff2`, a Greek+Latin subset of
  GFS Didot (27 KB; SIL Open Font License at `assets/fonts/OFL.txt`).
- `assets/puzzle.jpg` is her photograph, cut into the final puzzle; the
  home-screen icons in `assets/icons/` are a square crop of the same photo.
- `assets/theme.mp3` is trimmed to begin at the song's 1:04 moment and loops
  from the top.
- Flower artwork is generated locally by the WebGL renderer in
  `besa-garden.html`; no remote images, fonts, or scripts are loaded.
