Each template comes with the same layers, bottom to top. Keeping each kind of element on its own layer makes it easy to rearrange, hide and swap things while you design, and to strip out the preview-only layers before printing.

| Layer | Use it for | Printed? |
|---|---|---|
| **Base Artwork** | Background color or texture, main illustration | Yes |
| **Accent Artwork** | Borders, frames, dividers, flourishes | Yes |
| **Logos** | Pedal name, brand mark | Yes |
| **Labels** | Knob names (GAIN, TONE, LEVEL), switch positions, IN/OUT/DC | Yes |
| **Holes** | Circles marking drill positions | **No** |
| **Knobs & Switches** | Images of the knobs, footswitch and LED to preview the finished pedal | **No** |
| **Guides** (hidden) | Artboard edge, 3 mm safe area, center lines, center mark | **No** |

## The preview-only layers

**Holes** is a reference. Draw a circle for each hole at its real size (see [[Hole Sizes]]) and position, from your drill template. That keeps labels and logos from landing where the metal will be drilled away.

**Knobs & Switches** is for seeing the finished look. Drop in photos or drawings of the actual knobs and footswitch you'll use, at real size, on top of the holes. You'll quickly see if a label disappears under a knob skirt.

**Guides** is hidden to start. Turn it on to see:
- the **artboard edge** (solid cyan),
- the **safe area**, 3 mm in from each edge (dashed); keep text and logos inside it,
- the **center lines** (dashed), for lining things up symmetrically,
- the **center mark**, a small solid X whose lines cross at the exact center of the side, labeled with its position from the top-left corner, for example `(28, 54.25) mm` on a 1590B face. Snap the ruler origin to it (see [[Designing in Affinity]]) to measure hole positions from the center.

**Hide or delete all three before you export for printing.** Anything visible is printed.

## Placeholders

Every layer starts with a hidden object named `Placeholder (delete me)`. It exists only because Affinity drops empty layers when it imports an SVG. It's hidden, so it never prints; delete it once the layer has real content.
