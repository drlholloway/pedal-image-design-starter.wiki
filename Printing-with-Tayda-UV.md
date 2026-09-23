[Tayda Electronics](https://www.taydaelectronics.com) will UV-print your artwork straight onto an enclosure. The print is durable and needs no clear coat. **Tayda prints exactly what you upload and doesn't correct mistakes**, so check the file carefully.

Read Tayda's own [UV printing service guide](https://www.taydaelectronics.com/uv-printing-service-guide-v1) first. It's the final word on their requirements.

## What Tayda needs

- **One PDF per side**, with the artboard exactly the size in [[Enclosure Sizes]].
- **CMYK artwork**, not RGB.
- **A white undercoat layer** wherever you want colours to show at full strength. Printing ink is translucent, so without white underneath, colours sink into a dark enclosure. This goes in a spot colour named `RDG_WHITE`.
- **Optionally, gloss varnish** in a spot colour named `RDG_GLOSS`. This is a paid extra; you choose gloss or matte when you upload.
- The layers must be in the order **white → colour → gloss**.

## White undercoat: which kind?

| Your enclosure | Undercoat |
|---|---|
| Dark or coloured powder coat | Under all artwork, or flood the whole side |
| Raw / unfinished aluminium | Under all artwork, or flood the whole side |
| White powder coat | Usually none needed |

If you export with a **transparent background**, the undercoat can follow the shape of your artwork. The gaps then show the enclosure through, which is great for a logo on bare metal.

## Steps

1. In Affinity, hide **Holes**, **Knobs & Switches** and **Guides**.
2. Export the artwork, either as a PNG at 300 DPI or more with a transparent background, or directly as a CMYK PDF with the spot-colour layers above.
3. If you exported a PNG, convert it to a Tayda-ready PDF with [tayda-uv](#converting-with-tayda-uv), below.
4. Upload the PDF to Tayda's **PDF Analyzer** (linked from their guide) and fix anything it flags.
5. Upload each side in the **Tayda Box Tool** when ordering.
6. **Order a single enclosure first.** Check the colours and placement in person before ordering a batch.

## Converting with tayda-uv

[**tayda-uv**](https://github.com/drlholloway/tayda-uv-artwork-processor) is a free command-line tool that turns a PNG, JPEG or SVG into the PDF Tayda expects: an artboard sized exactly to the side, CMYK artwork, and the `RDG_WHITE` / `RDG_GLOSS` layers in the right order. It checks your artwork's size and resolution first and refuses to write a PDF that wouldn't print correctly.

Install it with Go:

```sh
go install github.com/drlholloway/tayda-uv-artwork-processor/cmd/tayda-uv@latest
```

Then, for a 1590B face on a dark enclosure:

```sh
tayda-uv sides 1590B                                          # artboard sizes and minimum pixels
tayda-uv convert -e 1590B -s A -white full -o face.pdf face.png
tayda-uv inspect -e 1590B -s A face.pdf                       # double-check the finished PDF
```

- `-white full` floods the whole side with white; `-white auto` (the default) follows your artwork's transparency, and `-white none` skips the undercoat for white enclosures.
- `-gloss full` or `-gloss artwork` adds varnish (remember it's a paid extra).
- Run `tayda-uv` with no arguments for an interactive version that walks you through it.

`inspect` checks the file's structure. It isn't Tayda's approval, so still run the PDF through Tayda's PDF Analyzer before ordering.

See the [tayda-uv README](https://github.com/drlholloway/tayda-uv-artwork-processor#readme) for all the options.
