# Visual breakdown

Use the same source and claim IDs throughout. For every measurement include a frame
or image region, units, evidence label and uncertainty. Separate captured pixels from
interpretations. Prefer a few measured examples per distinct state to adjectives.

## Visual style and depth

Pick a clean resting frame per scene, then compare with selected, active and result
states. Inventory back to front: backdrop, board base, cells, pieces, shadows,
feedback, HUD and overlays. Establish ordering from overlaps, not guessed layer IDs.
Note which edges are occluded, clipped or masked.

For each important layer describe silhouette, corner radius relative to width,
stroke, bevel, highlight direction, shadow offset and softness, texture and contrast.
Compare repeated pieces to separate decoration from state feedback. Record apparent
depth using converging edges, visible side faces and relative sizes, not a guessed
camera setting. Sample representative color patches away from edges if tools allow;
name the region and color variation. Captured colors are not material values.

| ID / layer / state | Shape and depth cues | Palette and lighting | Label | Source / crop |
|---|---|---|---|---|

## UI layout

Map the full game viewport, not just the board. Use top-left origin, +x right,
+y down. For viewport `(L,T,W,H)` and source box `(x,y,w,h)` give both the pixel
box and `((x-L)/W, (y-T)/H, w/W, h/H)` as percentages. If cropped, label the
visible bounds and leave full-screen proportions unknown.

Group header, counters, board, floating controls, bottom bar, tutorials and modals.
For each group record parent, alignment, edge insets, padding, gaps, overlap and
relative size. Measure board occupancy, cell pitch and gutters. Note text hierarchy,
cap height, weight, outline, wrapping, icons, badges and disabled/pressed states.
Separate the visible button from its unknown touch area. Compare matching states
across aspect ratios before inferring anchors, safe-area handling or scaling rules.

| ID / parent / element | Box px / % | Insets, gaps and alignment | Text / state | Label | Source |
|---|---|---|---|---|---|

## VFX tracks

Choose a visible event as `t0` (e.g. first contact), retaining its absolute source
time. Share that origin with animation and motion. Compare the same region before,
during and after. Split simultaneous effects into rows: contact flash, ring, sparks,
trail, glow, floating score, screen tint. Include only layers actually visible.

For each, locate the origin relative to the piece, board or screen. Track whether
it follows its target, sits behind or in front, or clips at boundaries. Note shape,
color shift, expansion, spread angle, direction, trail length, visible particle count
range and fade. Separate the last emission seen from the last visible remnant.
Record onset, peak and disappearance relative to `t0`, including overlaps with
other tracks. For a still describe appearance only; duration, spawning, blend mode
and implementation cannot be recovered from brightness or streaks alone.

| ID / event / layer | Origin and depth | Onset / peak / end | Appearance over time | Label | Source |
|---|---|---|---|---|---|

## Animation beats

Track pieces, UI and camera separately on the event timeline. Mark idle, anticipation,
launch, contact, overshoot, recoil and settle only where present. Compare width and
height to the resting pose, rotation to a stable edge, and apparent opacity to the
same background. Distinguish squash/stretch from perspective or occlusion.
Include stagger between pieces, counter pulses, panel transitions and their overlap
with VFX. Measure loop period only between equivalent poses in repeated cycles.

Bracket each change between the last unchanged and first changed sample. If onset
is in `[a,b]` and completion in `[c,d]`, report duration in `[max(0,c-b),d-a]`.
A cut or missing endpoint leaves the full duration unknown. Never label sampled
poses as recovered animation keys.

| ID / target / beat | Source time / Δt | Width × height ratios / rotation | Other changes | Label | Source |
|---|---|---|---|---|---|

## Motion and camera

Track a consistent landmark through start, intermediate samples, extrema and rest.
Compare with fixed board corners and HUD: common displacement may be camera shake
or pan; changing landmark separation may be zoom. Report screen motion separately
from board-relative motion. Do not subtract a simple translation during zoom.

Plot or list sampled positions. Compare segment distances divided by actual elapsed
seconds in px/s or cells/s. Describe straight, curved, stepped or snapping paths,
speed changes, pauses, overshoot past the resting target and oscillations. For
shake, measure peak displacement, direction and decay. A named easing curve or
spring model is `Inferred`, never recovered from a few samples. Two positions alone
give displacement, not the intervening path. For stills mark all motion `Unknown`.

| ID / target | Time / Δt | Screen and board position | Segment speed | Label | Source |
|---|---|---|---|---|---|

End with the strongest distinguishing visual details, the least certain measurement
and the specific shot that would resolve it. In a run, carry the measured values,
units, bounds and source IDs into the corresponding component rows in `visuals.md`.
