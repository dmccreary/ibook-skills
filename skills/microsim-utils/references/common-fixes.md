# Common Fixes — Symptom → Source Patch

Each entry maps a checklist FAIL to its likely cause and the smallest
edit that resolves it. The "why" line explains the underlying bug
pattern so you can recognize it next time, even if it manifests
slightly differently.

**Where the patch lives** depends on the library:

| Library | Patch file | Notes |
|---------|------------|-------|
| p5.js | `<sim-id>.js` | Canvas drawing in `draw()` / `setup()` |
| Chart.js | `<sim-id>.js` | Chart options object |
| vis-network / vis-timeline | `<sim-id>.js` | Network options / data |
| Leaflet | `<sim-id>.js` | Map config + layers |
| Mermaid | `main.html` | Inline `mermaid.initialize({...})` and graph |
| Hand-rolled HTML/SVG | `main.html` and/or CSS | DOM + styles |
| Content-driven | `data.json` or `*.mmd` | Data-shape defects |

Items below are **library-agnostic** unless their heading is tagged
with a library name (e.g. *(p5.js)*). The library-specific patterns
live in their own sections at the bottom.

---

## Clipped row/column labels on a grid

**Likely cause:** The grid drawing code reserves a fixed offset
(`axisOffset`, `gridLeft`, `marginLeft`) for axis labels, and the
reservation is smaller than the widest label's `textWidth()`.

**Find:** in the function that draws the grid, look for a constant like
`const axisOffset = 60` or `const gridX = 80`. Identify the longest
row/column label your sim renders.

**Fix:** increase the offset to at least `textWidth(longestLabel) + 8`
at the current text size. For 13-pt text and a label like
"completion: false" (~96px wide), 110 is a safe value.

**Why:** the label is right-aligned to `gridArea.x - 4`, so if the
label width exceeds `gridArea.x`, it spills off the canvas. Anchoring
to a hard-coded number assumes label widths that may not hold.

---

## Title overlaps a right-side panel

**Likely cause:** title centered at `canvasWidth/2`, but a JSON / info
panel occupies the right ~40% of the canvas. The center-x falls inside
the panel.

**Find:** look for `text(titleString, canvasWidth / 2, ...)` near the
top of `draw()`.

**Fix options (in order of preference):**
1. Move the title to top-left: `textAlign(LEFT, TOP); text(title, margin, 8);`
2. Center over the *left* panel only: `text(title, leftPanelX + leftPanelW/2, 8);`
3. Shrink the title size so it fits between the left edge and the panel.

**Why:** centering at canvas-midpoint assumes a single full-width
content region. As soon as you split into 2-column layouts, the
midpoint is no longer "above your content".

---

## Text has an ugly black outline (residual stroke) *(p5.js)*

**Likely cause:** a `stroke()` call (often inside a `rect()` or `line()`
draw) is still active when `text()` is called. p5 strokes glyphs by
default if a stroke color is set.

**Find:** scan the `draw()` function for the sequence `stroke(...) →
... → text(...)`. Find every `text()` call and check whether `noStroke()`
appears within the previous handful of lines.

**Fix:** add `noStroke();` immediately before the `text()` call.

**Why:** p5 keeps the stroke state global across draw calls. A single
missing `noStroke()` propagates through every subsequent `text()` until
another `stroke()`/`noStroke()` toggles it. The CLAUDE.md rule "Always
place a `noStroke();` before each `text()` element" exists for this
reason — it's a stateful API where the easy default is wrong.

---

## Slider extends past the right edge of the canvas *(p5.js)*

**Likely cause:** the slider's `size()` was set in `setup()` only and
not updated in `windowResized()`. When the canvas grew or shrunk, the
slider track did not match.

**Find:** look at `windowResized()`. Every horizontal slider should
have a `slider.size(canvasWidth - sliderLeftMargin - margin)` line.

**Fix:** add the missing `size()` call. Use the same formula every
slider in the sim uses (don't invent a new one).

**Why:** p5 controls are HTML elements positioned absolutely; they
don't auto-resize with the canvas. The widthresponsive pattern requires
explicitly resizing every slider whenever the canvas resizes.

---

## Slider label overlaps slider track *(p5.js)*

**Likely cause:** `sliderLeftMargin` is too small for the label width,
so the slider starts before the label ends. Or the label is being
positioned with `x` ≥ `sliderLeftMargin`.

**Find:** check the value of `sliderLeftMargin` and the `text(...)`
calls for slider labels. Measure the longest label string.

**Fix:** widen `sliderLeftMargin` until it exceeds the longest label's
right edge by at least 10px. Default is 140; for sims with verbose
labels like "Min: 0  Scaled: 0.70", bump to 220.

**Why:** every slider in the row must clear the longest label across
all rows, not just its own row's label. The constant
`sliderLeftMargin` is shared.

---

## Buttons overlap each other *(p5.js — manual positioning)*

**Likely cause:** two `button.position(x, y)` calls have the same `x`,
or `x` values that are closer than the button widths. (For HTML-based
sims, this manifests differently — usually as missing `gap` in flexbox
or insufficient column count in a grid.)

**Find:** grep for `.position(` in `setup()`. Track the `x` values for
each button and compute the gap.

**Fix:** assign each button a unique `x` based on cumulative width.
Pattern: `let px = 10; ... preset1.position(px, ...); px += preset1Width + 10;`

**Why:** p5 doesn't lay out buttons automatically — every position is
manual. A copy-paste mistake easily produces overlapping `x` values
that are not caught at compile time.

---

## Buttons run off the right edge of the canvas

**Likely cause:** total button-row width exceeds `canvasWidth` at the
test viewport (800px).

**Fix options:**
1. Shorten the button labels ("Passed Cleanly" → "Pass") if the
   shorter label is still self-explanatory.
2. Wrap buttons to a second row by increasing `controlHeight` and
   placing the second-row buttons at `drawHeight + 35 + (rowIdx × 35)`.
3. Reduce per-button width via `button.size(width, 26)`.

**Why:** the 800px viewport in `bk-capture-screenshot` is intentionally
narrower than a desktop browser window — it represents the embedded
content column in Zensical (or MkDocs). Buttons that fit in the p5 editor preview at
1200px may not fit in the embedded iframe.

---

## Title clipped or invisible

**Likely cause (a):** the background rectangle covers the title. Draw
order is wrong — `rect(...)` was called *after* `text(title, ...)`.

**Likely cause (b):** the title's `y` position is negative or above
the canvas. Check for `text(title, x, -5)` or similar.

**Fix:** confirm the draw order is: background fill → grid/axes →
title → content → controls. Move `text(title, ...)` after all
background `rect(...)` calls.

**Why:** p5 draws in z-order = call order. A background drawn last
goes on top, hiding everything underneath. The CLAUDE.md note "draw
title AFTER grid/axes" is the explicit fix.

---

## Panel content overflows panel border

**Likely cause:** the panel's height is fixed but its content (e.g.,
JSON lines) exceeds it. Content draws past the bottom edge of the
panel rectangle.

**Find:** locate the panel's height value and the loop that emits the
content. Count the lines or measure the content height.

**Fix options:**
1. Increase panel height to fit the content + padding.
2. Truncate the content (e.g., long strings → first 30 chars + "…").
3. Reduce the line-height in the rendering loop.

**Why:** p5 has no clipping by default — content drawn outside a
`rect()` boundary just renders past it. There's no scroll bar to
warn you. The footgun: `overflow: hidden` on the parent div hides the
overflow visually in the iframe (because the iframe has fixed height
and `scrolling="no"`), but the content is still rendering past the
panel — students at narrow viewports see it.

---

## Drawing area background is white instead of aliceblue *(p5.js)*

**Likely cause:** the `fill('aliceblue')` call before the drawing-area
`rect(...)` was omitted, or the wrong fill is set when the rect is
drawn.

**Find:** search for `rect(0, 0, canvasWidth, drawHeight)`. Verify
the immediately-preceding lines set the right fill and stroke.

**Fix:** add `fill('aliceblue'); stroke('silver');` before the
drawing-area rect.

**Why:** the standard color scheme (aliceblue draw / white control /
silver border) is what makes the two regions visually distinct. A
white-on-white sim looks like the control area swallowed the drawing
region.

---

## Highlight state is invisible or barely visible

**Likely cause:** highlight color is too close to the unhighlighted
fill, or only a 1px stroke change.

**Find:** the conditional that toggles highlight (`isCurrent`,
`isSelected`, etc.) and the fill/stroke values it sets.

**Fix:** make the highlight visually prominent — different fill color
(e.g., `'#fff3bf'` light yellow), thicker stroke (`strokeWeight(2)`),
or contrasting border color (`stroke('#f08c00')`).

**Why:** the whole point of highlighting is to direct attention. A
subtle highlight defeats its own purpose.

---

## 2×2 grid column header collides with row 0 of cells

**Likely cause:** the column header text is drawn at `cellArea.y - 4`
(just above the cells), but the cell rect is drawn at `cellArea.y`.
If the header text is taller than 4 px, it overlaps the cell border.

**Fix:** increase the gap. Move the header to `cellArea.y - 8` or
`cellArea.y - 10`, and either bump `cellArea.y` down by the same amount
or accept slightly less cell height.

---

## Mermaid TD subgraph title under an incoming arrow

This is documented in the project's CLAUDE.md. The fix is a small
post-render JavaScript shim that nudges the title's `transform`
attribute (not CSS `transform`). See the working reference at
`docs/sims/full-pipeline-architecture/main.html`.

---

## Sim doesn't render (blank screenshot)

**Likely cause (a):** `bk-capture-screenshot` captured before JS
finished. Increase the delay (3 → 5 seconds).

**Likely cause (b):** a JS error in the sim. Run the sim in a real
browser and check the DevTools console.

**Likely cause (c, p5.js):** the canvas was created with zero width
because `updateCanvasSize()` ran before the container existed. Confirm
`updateCanvasSize()` is the first line of `setup()`.

**Likely cause (d, library load):** the CDN script in `main.html`
points at a version that no longer exists, or the page is offline.
Check the browser console; pin the library version and re-test.

---

## Canvas is cut off on the LEFT, and controls drift off their labels

**Likely cause:** a fixed-width canvas (often 700+ px) inside
`body { display: flex; justify-content: center; }`. When the frame is
narrower than the canvas, flexbox overflows on *both* sides, and the left
part cannot be scrolled to. DOM sliders positioned relative to the page
stay put while the canvas shifts, so every slider also moves off its label.

**Find:** `createCanvas(<number>, ...)` plus `justify-content: center`, and
a frame narrower than that number.

**Fix:** put the canvas and its controls in one positioned box, and take the
width from the page:

```css
main { position: relative; width: fit-content; margin: 0 auto; }
```

Set the canvas width from `document.documentElement.clientWidth` (clamped to
the range the layout supports) and reposition every control in
`windowResized()`. CSS-scaling a canvas (`width: 100%; height: auto`) is only
safe when the sim has **no** DOM controls, because those do not scale with it.

**Why:** a chapter embed is narrower than the sim's own page. See "Which
widths to test" in `canvas-height-strategy.md`.

---

## Slider width differs between load and resize *(p5.js)*

**Likely cause:** `setup()` and `windowResized()` use different formulas, for
example `containerWidth - 140` in one and
`containerWidth - sliderLeftMargin - 20` in the other. The slider overflows
on load and looks right only after the window is resized.

**Find:** compare every `.size(` call in `setup()` with its twin in
`windowResized()`.

**Fix:** `slider.size(containerWidth - sliderLeftMargin - margin)` in both
places. The left margin must be the same variable that `position()` uses.

---

## Slider value is hidden under the slider *(p5.js)*

**Likely cause:** the value is drawn with `text()` at the right end of the
track. DOM controls always sit on top of the canvas, so the slider covers it.

**Fix:** put label and value together on the left, right-aligned to a point
10–12 px before the track: `textAlign(RIGHT, CENTER); text('Speed: ' + v, sliderLeftMargin - 12, rowY)`.

**Why:** nothing drawn on the canvas can appear in front of a DOM control.

---

## Slider row is not level with its label *(p5.js)*

**Likely cause:** the slider's `position()` and the label's `text()` use
unrelated y offsets, or `<body>` has the default 8 px margin, which moves the
canvas but not the absolutely positioned sliders.

**Fix:** define one `rowY` per row. Draw the label with
`textAlign(..., CENTER)` at `rowY` and place the slider at `rowY - 10`
(a Chrome range input is 16 px tall with a 2 px margin). Set
`body { margin: 0; }`. Keep rows at least 25 px apart.

---

## Status text never appears

**Likely cause:** it is drawn below the canvas. A block that starts with
`translate(0, 30)` and then draws at `drawHeight + 95` lands at
`drawHeight + 125`, outside a 120 px control area. No error is raised.

**Find:** add up every active `translate()` and compare the result with
`canvasHeight`.

**Fix:** draw at absolute coordinates, and increase `controlHeight` if the
row does not fit.

---

## Label is there but invisible

**Likely cause:** `fill('white')` left over from text on a dark part, now used
on the aliceblue background; or yellow / gold text on white.

**Fix:** use black, or a dark version of the color (`darkgoldenrod` or
`#8A6508` in place of `gold` / `yellow`). Aim for a 4.5:1 contrast ratio.

---

## Text jumps up or down after another element is drawn *(p5.js)*

**Likely cause:** `textAlign(LEFT)` changes only the horizontal alignment.
The vertical `CENTER` or `TOP` from an earlier call stays active, even into
the next frame.

**Fix:** always pass both arguments, for example `textAlign(LEFT, BASELINE)`.

---

## Component label sits on its own wire

**Likely cause:** the label of a part in a vertical wire is centered below the
part, exactly where the wire continues.

**Fix:** for a part in a **vertical** wire, put the label to the left or right
of the part; for a part in a **horizontal** wire, put it above or below. For a
switch, use the side the blade does not swing through.

---

## Gap between a wire and its component, or a wire through it

**Likely cause:** the wire ends at the component's nominal bounding box while
the symbol is drawn smaller, larger or off-center.

**Fix:** compute the wire end from the same constants the symbol uses. Where a
part sits in the middle of a side, draw the wires first and the part on top.
Check polarity too: a wire that joins both battery terminals is a short circuit.

---

## Component is missing, or drawn in the wrong orientation

**Likely cause:** an argument is missing or misspelled. Two real cases: a call
that omitted `lineWidth`, so the orientation landed in the wrong parameter and
no branch matched; and a call that passed `'HORIZ'` to a function that tests
`=== HORIZONTAL` (`"horizontal"`), so the vertical branch always ran.

**Find:** compare every call with the function signature. JavaScript reports
nothing.

**Fix:** pass the shared constants, never string literals.

---

## Two marker labels collide when their values get close

**Likely cause:** both labels are centered on their markers (f1 and f2, or two
cursors).

**Fix:** right-align the left label and left-align the right one, so they grow
away from each other. When the markers can be anywhere, clamp both labels to
the plot and move one to a second row if they still meet.

---

## Label on a sloped line crosses the line at some angles

**Likely cause:** the label is centered on the midpoint with a small
perpendicular offset, so a wide label still reaches the line.

**Fix:** anchor the label's *end* (LEFT or RIGHT alignment) on the outer side
of the midpoint. Check it at the flattest and steepest angles.

---

## Curve or bar leaves its plot box

**Likely cause:** the axis maximum follows a slider while the data was recorded
at an older setting, or a log axis has no floor.

**Fix:** scale to `max(sliderValue, dataMax)` and clip the curve:
`drawingContext.save(); drawingContext.beginPath(); drawingContext.rect(x, y, w, h); drawingContext.clip(); ... drawingContext.restore();`

---

## Tooltip or readout covers a heading, or is cut off by the frame

**Likely cause:** the tooltip is clamped to the canvas, or to one edge only.

**Fix:** clamp it to the *plot area*, below the heading row and above the tick
labels. For HTML tooltips clamp against `window.innerWidth` and
`window.innerHeight`, using `clientX` / `clientY` with `position: fixed`.

---

## The plot is below the fold *(HTML / SVG sims)*

**Likely cause:** page-style header, notes and a one-column control panel come
first, or the `<svg>` has a fixed pixel size wider than the frame. The iframe
does not scroll, so the reader never sees the chart.

**Fix:** use compact headings, controls in one grid row
(`repeat(auto-fit, minmax(140px, 1fr))`), and
`<svg viewBox="0 0 W H" style="width:100%; height:auto">`. Give the frame the
measured content height.

---

## Animated value flickers and cannot be read

**Likely cause:** a real 50/60 Hz signal is sampled at the display's frame rate.

**Fix:** slow the animation clock, say so on screen ("shown 100× slower"), and
print peak or RMS values, not instantaneous ones.

---

## Header bar covers the first row of a panel

**Likely cause:** a filled header bar is drawn at the top of a panel and the
first text row uses a baseline measured from the panel top, not the bar.

**Fix:** put the first baseline at `barBottom + 12` or more, and derive later
rows from it.

---

## Slider knob covers its label or value at one end *(canvas-drawn sliders)*

**Likely cause:** the gap was judged with the knob in the middle. The knob
reaches half its width past the track at the minimum and maximum.

**Fix:** leave at least `knobRadius + 6` px on both ends. Always check a
slider at both extremes.

---

## Labels pile up where vectors or values meet

**Likely cause:** each label has a fixed offset, so phasor tips, curve-end
labels or percent markers that come close together print on top of each other.

**Fix:** put the label beside its own point, not on a shared axis. If the
points move, try several candidate positions (right, left, above, below),
score each by overlap with labels already placed and by distance outside the
plot, and use the best one.

---

## Leader or dimension line runs through its own label

**Fix:** stop the line at the edge of the text box, or draw a small
background-colored patch behind the text after the line. Measure the box with
`textWidth()` **after** setting the same `textSize()` and `textStyle()` that
the label uses, otherwise bold text comes out wider than the patch.

---

## Everything drawn after a highlight changes color

**Likely cause:** a highlight sets `fill()` / `stroke()` and the component
helpers called next inherit it, or a helper resets the color and erases the
highlight.

**Fix:** draw translucent highlights **before** the circuit. Wrap each
component helper in `push()` / `pop()` and pass its color as an argument.

---

## Text overflows only in the last step or the tallest mode

**Likely cause:** a log, solution panel or table grows with each step and was
checked only on load. Related symptom: the sim changes height when the mode
changes.

**Fix:** budget rows for the **final** step and the longest message, and give
HTML panels a `min-height` for them. Step through to the end, and try every
mode, before recording `CANVAS_HEIGHT`.

---

## Numbers are too long, or read "1.00e+3"

**Likely cause:** `toPrecision(3)` switches to scientific notation when
rounding reaches 1000 (999.6 → `1.00e+3`), and unrounded arithmetic prints
`0.30000000000000004`.

**Fix:** choose the unit after rounding (switch to the next prefix at 999.5),
then format with `toFixed()`.

---

## Curve has a false flat top, or a clamped value is printed as real

**Likely cause:** data is limited with `min()` / `max()` to keep it on the
plot. Readers see a limit that the physics does not have.

**Fix:** plot true values and clip the drawing to the plot box. Chart.js clips
for you. If a marker must stay visible, label it "off scale" and print the
true value.

---

## Peak of a resonance curve is missing or changes height

**Likely cause:** the curve is sampled at fixed steps that skip the peak.

**Fix:** add the exact peak frequency to the sample list, and compute the
printed peak from the formula, not from the samples.

---

## Axis ticks do not match the curve

**Likely causes:** tick positions use a different scale function from the data;
tick text is fixed while the axis stretches; ticks are rounded (1.05 shown as
"1.1"); or a Chart.js `min` / `max` is not a multiple of `stepSize`, which
adds an extra colliding tick (−65 next to −60).

**Fix:** use one `xToPx()` / `yToPx()` for ticks, grid and data. Generate the
tick text from the tick value. Make the limits multiples of the step.

---

## Clicks land beside the drawn button or node *(canvas-drawn controls)*

**Likely cause:** drawing and hit-testing each have their own coordinates, and
only one was updated.

**Fix:** keep one table of rectangles, and have both `draw()` and
`mousePressed()` read it.

---

## Button changes its caption but nothing else

**Likely cause:** the handler toggles a variable that no drawing code reads, or
Reset restores some of the controls but not all.

**Fix:** press every button and compare the drawing before and after. Store the
defaults in one object. Reset should write them to the controls and then call
the same handler that the controls use.

---

## Default value differs from the text ("1 kΩ" shows 977 Ω)

**Likely cause:** a log slider with whole-number steps cannot reach the value.

**Fix:** set `step="any"` and start at the exact position,
`log10(value / min) / log10(max / min)`.

---

## Schematic does not match its equations

**Likely cause:** the drawing and the calculation were written separately:
a node marker on a continuous wire, a switch symbol over an unbroken wire
(an open switch looks closed), a floating resistor, or a "✓ sum = 0" that is
hard-coded.

**Fix:** trace each loop in the picture and write its equation, then compare it
with the code. Solve one setting independently and compare the printed
numbers. Compute every check mark from the displayed values. Current dots must
follow the same point list as the wires.

---

## Arc, angle or knob jumps at 180° *(p5.js)*

**Likely cause:** p5 `arc()` always draws clockwise from start to stop, so a
negative angle shows the complement; `atan2()` wraps from +π to −π, so a rotary
knob jumps to its other end.

**Fix:** for `angle < 0` swap start and stop. For a knob, accumulate the
wrapped *difference* between two mouse positions, then clamp.

---

## Time-constant animation is over before it can be seen

**Likely cause:** a circuit with τ in µs or ms is animated in real time, so it
finishes in one frame or strobes.

**Fix:** animate in units of τ (for example, 5τ in 5 seconds) and print the
real τ beside the axis.

---

## p5 constants or arguments behave strangely *(p5.js)*

**Likely causes:** a local `const TOP = 40` shadows the p5 constant, so
`textAlign(LEFT, TOP)` fails; or `describe(text, LABEL)` prints a second,
visible copy of the description under the canvas.

**Fix:** use other names (`plotTop`), and call `describe(text)` with one
argument.

---

## Extra blank band above the drawing *(p5.js)*

**Likely cause:** `main.html` has a hand-written `<canvas>` as well as the one
from `createCanvas()`.

**Fix:** delete the hand-written one.

---

## Arrowheads are missing between blocks

**Likely cause:** the tip is drawn inside the next block, which then covers it.

**Fix:** end the arrow 2–4 px before the edge of the block.

---

## Chart is shorter than its box, with a dead band below *(Chart.js)*

**Likely cause:** `maintainAspectRatio: true` inside a fixed-height wrapper.

**Fix:** set `maintainAspectRatio: false`.

---

## Decibel bars hang down, so louder looks shorter *(Chart.js)*

**Likely cause:** bars start at 0 by default, and dB values are negative.

**Fix:** set `base` on the dataset to the axis minimum.

---

## Dashed legend samples look solid or doubled *(Chart.js)*

**Likely cause:** the sample is a stroked rectangle.

**Fix:** set legend `labels: { boxHeight: 0, boxWidth: 28 }` and adjust the
width until the sample ends in the middle of a dash.

---

## Range slider sticks out of its panel *(HTML controls)*

**Likely cause:** flex and grid items keep a default minimum width.

**Fix:** `min-width: 0` on both the input and its grid or flex item.

---

## Subscript shows the wrong letter

**Likely cause:** Unicode has no subscript "c" (U+2093 is a subscript "x").

**Fix:** use `<sub>` in HTML with `sub { line-height: 0; }`, and plain "fc" on
a canvas.

---

## When in doubt

If a defect doesn't match any pattern here, do this:

1. Read the relevant section of the source file (the function or
   block that produces the affected region — for p5.js that's a
   `draw()` segment, for Mermaid it's the graph definition or
   `mermaid.initialize` config, for Chart.js it's the options object,
   etc.).
2. Look for hardcoded constants that ought to be derived (a magic
   `60` that should be `textWidth(label) + 8`; a fixed pixel offset
   that should be relative to a parent's measured size).
3. Look for missing state resets — for p5.js that's `noStroke()`,
   `textAlign()`, `textSize()` between sections; for canvas-based
   charting libraries it's `ctx.save()` / `ctx.restore()` around
   custom plugins.
4. Look for draw-order errors (background drawn after content; CSS
   `z-index` inverted; SVG element added late so it stacks on top of
   labels).

Then add a new entry to this file — labeled with the library if it's
library-specific — so the next reviewer doesn't have to rediscover
it.
