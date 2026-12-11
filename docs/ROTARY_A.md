# Rotary A toolpath viewer

This feature extends FigUI's existing incremental G-code parser, compact segment
arrays and WebGL renderer. It does not add a separate machine-control engine.
It is developed in dannab/FigUI for a focused contribution to figamore/FigUI.
The current integration is based on upstream commit
`96861b1b2812517b55c70ff5977fc5cec99128e8` (`v1.5.1` plus 10 commits).

## Using the viewer

1. Open a local or controller G-code file as usual.
2. A program containing A words automatically opens **Rotary A**. Use that button
   to return to the original XYZ view.
3. Select whether the rotary axis is parallel to X or Y.
4. Set the transverse center and center Z in millimeters. With Z0 at the rotary
   center, leave center Z at zero. Reverse A direction if the machine uses the
   opposite angular convention.
5. Drag to orbit, use the wheel to zoom, and Shift-drag to pan. **Fit** restores
   the framing. Settings are saved in the browser separately for each controller.
6. Use the slider or **Play** to inspect the path. Playback takes about 30 seconds
   for a complete traversal; it does not represent machine feed or runtime.

The part is stationary. The toolpath uses the inverse table rotation to display
wrapped paths, circles and helices. This is a path preview without material
removal simulation or an assumed stock cylinder.

## Coordinates and supported motion

A stays in degrees, including in G20 programs. The parser preserves full turns,
A-only moves, G90/G91, G92 resets, G10 L2/L20, WCS offsets, G53 and simultaneous
XYZ/A moves, including G17/G18/G19 arcs. Geometry is sampled at no more than five
angular degrees per line. Programs exceeding one million rendered lines show an
error instead of silently dropping turns or allocating unbounded geometry.

The `docs/examples/colonnona40.nc` fixture produces six moves. Its first cutting
pass travels from Y-4 to Y415 while A advances 160,000 degrees. `G10 L20 P0 A0`
changes the reference without motion; the next pass adds 20,000 degrees, reaching
180,000 physical degrees.

## Following the controller

**Follow machine** uses machine XYZ/A positions in the work frame captured when
the file was parsed. Later zero changes do not move the preview. Matching uses
unwrapped A to distinguish repeated turns. The displayed live A value uses the
current work coordinate.

If A is missing or the reported position does not match the loaded path, the
viewer displays **Machine position not matched** and hides the tool marker.
Cached previews preserve their original reference. Live matching still needs
hardware validation on both X-parallel and Y-parallel installations.

## Limits and contribution scope

- The original parser assumes initial XYZ/A positions are zero. Programs that
  depend on an unspecified initial position need separate verification.
- B/C axes and additional kinematic transformations are not visualized.
- The original runtime estimator only models XYZ. Rotary programs intentionally
  have no runtime estimate, XYZ framing, or original time-based simulation.
- Transport, command execution, jogging, probing and file management remain the
  original upstream implementations.
- New strings use the upstream translation system. English and Italian are
  provided; other catalogs currently use explicit English defaults for these
  new messages and need translation review.
- Production builds reference a content-addressed Config Studio bundle. Changes
  to locale catalogs change its build ID; deploy the matching Studio assets
  before distributing a controller installation.

## Validation

Use Node 24 and the revision's lockfile:

```text
npm ci
npm test
npm run build:esp32
```

`scripts/test-gcode-rotary.ts` is discovered by the general runner. It checks the
fixture, A-only moves, multiple turns, offsets, units, all arc planes, both axis
orientations, live matching, cancellation and rendering limits.

For a hardware-free UI check:

```text
npm run dev -- --mode demo --host 127.0.0.1
```

Compare the final `dist/index.html.gz` against upstream using the same Node/npm
versions. Include both byte counts in any proposed pull request. Preserve GPLv3
and the original project attribution.
