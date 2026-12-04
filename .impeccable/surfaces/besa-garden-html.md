---
version: 1
slug: "besa-garden-html"
primary_target: "besa-garden.html"
related_targets: []
---

Scope: Replace the visual world of `besa-garden.html`; visitor mode is Experience.

Audience and job: Besa opens a one-off flower gift on her phone, is welcomed through a personal glasshouse threshold while the first bloom prepares, then explores six blooms before gathering them and opening a letter.

Content and proof: Keep the six existing botanical forms and flower-by-flower notes; make the creator's effort in making many things for her part of the closing letter. No shared memory or personal trait is assumed.

Constraints: Standalone HTML, existing generative flower renderer, phone-first, touch and keyboard use, reduced-motion support, no autoplay sound or external assets.

Grounded directions, ordered from least to most resonant: stitched floral sampler (thread), pressed botanical album (paper), bouquet tissue and ribbon (paper/textile), botanical cyanotype (paper/light), flower shadow through a window (light/architecture), handblown flower bottle (glass), and a rain-dark conservatory window at blue hour (glass/architecture). Assigned direction seven is the strongest fit: the conservatory turns touch into a quiet encounter with a living flower and makes glass a real material rather than a generic overlay.

Unresolved: The exact phone model, flower preference, private memories, inside jokes, and final letter wording are unknown; avoid invented specifics.

## Direction contract

THESIS: Make the garden feel like a private visit to a conservatory after dusk. Reject the category-default greeting-card hero followed by equal feature cards.

OWN-WORLD: A single rain-dark greenhouse bay, layered with smoked glass, visible mullions, condensation traces, and leaf shadow. Let the flowers carry vivid color; controls read as small etched labels held to a measured pane rhythm.

STORY: Besa begins with one flower already opening, explores all six by touch or labeled controls, gathers the blooms into one bouquet, then opens a letter that acknowledges the care spent making this gift without claiming a particular shared memory.

FIRST VIEWPORT: At 390×844, begin with a centered smoked-glass threshold: a drawn flower seal, “For Besa,” one short dedication, a live preparation status, and an entry button enabled only when the first flower is ready. Keep the lily dimly visible behind the modal backdrop. After she enters, place “Besa” and the welcome in the upper-left safe area, the flower in the center, the glass nameplate and navigation in the lower thumb zone, and motion control at the top-right.

FORM: Assigned direction, candidate 7 of 7 ordered least-to-most resonant, from the direction roll with seed key a08ecdc1. Raise the glasshouse with the Swiss poster wall's disciplined repeated slots for navigation and the one-bit desktop's unmistakable active/inactive states; take the aircraft gauges' damped movement without importing cockpit chrome.

## Finish review

The welcome, six flower notes, bouquet message, and closing letter now read as
one affectionate progression, grounded in the creator's love for Besa and the
many things he makes for her. Flower notes stay on the glass nameplate instead
of opening a repeated modal; the final letter is the only dialog.

Flower geometry now builds in a Web Worker. Mobile generation uses reduced
sampling, a lower canvas pixel ratio, no preserved drawing buffer, a 45 fps
render budget, and no backdrop blur on the moving canvas. Paused and hidden
states stop unnecessary rendering. A 390×844 browser-emulated view shows the
flower, glass note, progress, and navigation together. The complete worker
journey was exercised in the browser: all six flowers and notes, gathering the
bouquet, opening the letter, Escape handling with focus return, and restarting
at the lily. A 1440×900 viewport also reported a full-size canvas and loaded
the first flower. These are browser-emulation checks, not physical iPhone
Safari measurements.

The restart control reveals navigation before moving focus back to the next
flower button. Source diagnostics report no problems, and no garden error was
visible during the flow. Reduced-motion preference was also checked in the
browser; the pause state followed the system setting. Visible control targets
meet 44px, names and landmarks are present, and the sampled text colors exceed
WCAG AA contrast against the garden base. Escape focus restoration was verified
by dispatching a keyboard event; a physical keypress and screen-reader pass
remain unverified in this environment. `DESIGN.md` records the revised visual
and motion system.

The first-load glasshouse threshold waits on the actual first-flower worker
result, then enables “Open the garden”; it shows no fabricated percentage and
imposes no timed delay. A dimmed flower waits behind the glass, held still
until she enters. In a 390×844 browser session, the opening dialog began
with a “Preparing…” status and disabled action, then changed to a ready
message and enabled entry. The entry and Escape-cancel paths both revealed
the garden and returned focus to flower navigation. Reduced-motion mode was
checked; the open action closes without its transition. The error recovery
copy and reload control were checked by invoking the opening error handler
with a simulated failure, not by forcing the worker itself to crash.

At 1440×900, computed dialog bounds remained inside the viewport; neither
viewport had horizontal page overflow. The responsive screenshots and worker
checks remain browser-emulated and do not establish physical iPhone Safari
performance or screen-reader behavior.

**Verdict:** ready for a real-device Safari check. Emulation is not a phone
performance benchmark.
