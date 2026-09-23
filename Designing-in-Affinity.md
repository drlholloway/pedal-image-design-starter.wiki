## Open a template

1. Open the SVG for your side in Affinity, for example `templates/1590B/1590B-A-face.svg`.
2. Check the Layers panel. You should see the seven layers from [[Template Layers]].
3. Save it as an Affinity document (`.afdesign`) before you start, so you're not editing the SVG.

If you'll make several pedals in the same enclosure, save one copy as an Affinity template. Then it appears when you start a new document and you skip the import step.

## Design

- **Lay out the holes first**, measuring from the center:
  1. Turn on the **Guides** layer and make sure snapping is on.
  2. Drag from the corner where the two rulers meet onto the **Center Mark** X. The label under it shows where that is, measured from the top-left corner, so you know where to aim. It snaps to the crossing point, and the rulers now read 0, 0 at the center of the side.
  3. Draw a circle for each hole on the **Holes** layer, sized using [[Hole Sizes]], and position it by its X and Y distance from the center.

  Everything else fits around the holes. Double-click the ruler corner to put the origin back at the top-left.
- **Keep text inside the safe area.** Turn on **Guides** to see it. Background color and texture can run right to the edge; that's what the extra space is for.
- **Work in millimeters.** The document is already set up at real size, so a 24 mm knob is 24 mm across.
- **Put each element on its layer** (see [[Template Layers]]). Select a layer before you draw, and new objects land in it.
- **Preview with knobs.** Drop knob and footswitch images on the **Knobs & Switches** layer to check nothing important is covered.

## Color

Printers can't reproduce every color you see on screen. Very bright RGB greens, blues and oranges often print duller. If color accuracy matters, order one test enclosure before a batch.

On a colored or bare-metal enclosure, anything you leave transparent shows the enclosure through it. That can be a design feature: a logo printed straight onto raw aluminum looks great.

## Export

When the design's done, hide **Holes**, **Knobs & Switches** and **Guides**, then:

- for UV printing, follow [[Printing with Tayda UV]];
- for decals, follow [[Printing at Home]].
