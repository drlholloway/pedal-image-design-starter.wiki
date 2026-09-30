## Open a template

1. Open the SVG for your side in Affinity, for example `templates/1590B/1590B-A-face.svg`.
2. Check the Layers panel. You should see the seven layers from [[Template Layers]].
3. Save it as an Affinity document (`.afdesign`) before you start, so you're not editing the SVG.

## Set units to millimeters

The templates open at real size, but Affinity shows the rulers in pixels, and font sizes and stroke widths in points. Switch everything to millimeters so it matches [[Enclosure Sizes]] and [[Hole Sizes]]:

1. **File › Document Setup**, and set **Units** to **Millimeters**. The rulers and the Transform panel now read in mm. Check that the size is right, for example 56 × 108.5 mm for a 1590B face.
2. Open **Settings** (**Affinity › Settings** on a Mac, **Edit › Settings** on Windows) and go to **User Interface**. Turn off **Show lines in points** and **Show text in points**. Stroke widths and font sizes now follow the document units too.

The Settings change applies to every document, so you only do it once. Document Setup is per document, so you repeat step 1 for each template you open.

If you'll make several pedals in the same enclosure, save a copy as an Affinity template once the units are set. It then appears when you start a new document, already in millimeters, and you skip both the import and step 1.

## Design

- **Lay out the holes first**, measuring from the center:
  1. Turn on the **Guides** layer and make sure snapping is on.
  2. Drag from the corner where the two rulers meet onto the **Center Mark** X. The label under it shows where that is, measured from the top-left corner, so you know where to aim. It snaps to the crossing point, and the rulers now read 0, 0 at the center of the side.
  3. Draw a circle for each hole on the **Holes** layer, sized using [[Hole Sizes]], and position it by its X and Y distance from the center.

  Everything else fits around the holes. Double-click the ruler corner to put the origin back at the top-left.
- **Keep text inside the safe area.** Turn on **Guides** to see it. Background color and texture can run right to the edge; that's what the extra space is for.
- **Put each element on its layer** (see [[Template Layers]]). Select a layer before you draw, and new objects land in it.
- **Preview with knobs.** Drop knob and footswitch images on the **Knobs & Switches** layer to check nothing important is covered.

## Color

Printers can't reproduce every color you see on screen. Very bright RGB greens, blues and oranges often print duller. If color accuracy matters, order one test enclosure before a batch.

On a colored or bare-metal enclosure, anything you leave transparent shows the enclosure through it. That can be a design feature: a logo printed straight onto raw aluminum looks great.

## Export

When the design's done, hide **Holes**, **Knobs & Switches** and **Guides**, then:

- for UV printing, follow [[Printing with Tayda UV]];
- for decals, follow [[Printing at Home]].
