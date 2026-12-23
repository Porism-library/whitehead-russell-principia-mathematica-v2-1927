# Notes: Summary of Part III (part3-summary)

PDF page 39 (printed page 3). One page, heading and two paragraphs of prose; no
mathematics displays, footnotes or figures.

## What was done
- Pass 1: read the page image and OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR text, checked line by line against the 150-dpi page and two
  300-dpi zooms (the opening lines, and the line with *63, *64, *65). The OCR text agreed
  with the page; no corrections were needed beyond joining "con-/sistently".
- Pass 3: `./scan validate` clean; every reference has its target.

## Judgments for the reviewer (all PDF 39)
- The opening "IN" in small capitals is transcribed "In" (typography).
- "Section A" and "Section B" link to the chapters `part3-section-a` and
  `part3-section-b` with `text="custom"`, keeping the printed words.
- "Part V, Section E" is not in this volume (Volume III): printed words plus
  `<!-- XREF: ... -->`.
- "*63, *64, and *65" are numbers of Volume I: printed words plus `<!-- XREF: ... -->`.
- "of 0 and 1 and 2" is left as plain prose digits (it echoes the title of *101), not math.
- "finite," keeps the comma inside the closing quotation mark, as printed, inside `<q>`.

## Unsettled
Nothing.

## What looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- **Star numbers cited in prose** (*63, *120·4501 in running text, where there is no
  target in the book): written `<m>{\ast}63</m>`, the asterisk-star as `\ast` in math so
  that it is the same glyph in every output and never a missing character in the PDF.
