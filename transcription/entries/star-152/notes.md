# Notes: *152, Definition and elementary properties of relation-numbers

Printed pages 320-323, PDF 356-359. File `source/entries/star-152.ptx`.

## What was done

- Pass 1: read the four page images with the OCR text beside them, and wrote
  `manifest.md`. The entry begins at its heading at the top of PDF 356 and ends with the
  paragraph "We shall show in *154·9 ..." on PDF 359, whose lower half is blank. *153 begins
  on PDF 360.
- Pass 2: prose from the OCR, checked line by line against 300-dpi zooms. All mathematics
  read from the zooms, with 600 dpi where needed. The layout follows star-100 and star-101:
  a titled `paragraphs` for the summary, then each proposition as a display that starts with
  its bold printed number and has the xml:id `star-152-NNN`, a "Dem." paragraph after it, and
  proof steps given as hand `\tag`s. Page comments mark PDF 356, 357, 358 and 359.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Count of items

30 propositions, from *152·01 to *152·72. Of these, 6 have a Dem. (·33, ·35, ·51, ·53, ·7,
·72), and *152·54 has "[Proof as in *100·53]". There are 7 unnumbered displays in the
summary (counting the three repeated statements *152·7, ·71 and ·72), 2 on PDF 357 and 1
on PDF 358. On each page, the number of displays in the file matches the number on the page.

## Looks wrong in the original (kept as printed)

- PDF 359, *152·72 Dem., second line: "C“Nr‘(I↾α) = NC‘α". A 600-dpi zoom shows a clear
  capital C, but Nc‘α is meant (the next line uses *100·45). Kept as `\mathrm{NC}\descf\alpha`,
  with a comment.
- PDF 359: the number is printed "*152 71", without its point. The number is certain, so it
  is written *152·71, and the Original comment says what the page shows.

## Faint or stray marks (not transcribed, each with a comment)

- PDF 356: a speck above "smor" in *152·11.
- PDF 358: a small mark before "The utility of ..."; a dot at the right of the last line of
  *152·7 Dem.
- PDF 359: a dot in the blank lower half of the page (no comment, since it is outside the text).

## Judgments for the reviewer

- **Reversed semicolon (PDF 358: *152·6, ·62, ·63 and the paragraph after them).** The page
  prints the reversed semicolon ⁏ of *150 (ι⁏P, x↓⁏P, ↓x⁏P). I added the macro
  `\rsemi` = `\mathbin{;}` to `main.ptx`. It prints a plain semicolon, because no construct
  that both MathJax and LaTeX handle draws the reversed glyph, and U+204F is missing from the
  usual fonts. Because it is a macro, the rendering can be changed in one place.
- **"I T, II T, A T" (PDF 357)** are written IT, IIT, AT, as links to the prefatory
  statement's conventions (`prefatory-statement-conv-it`, `-iit`, `-at`), as star-110 does.
- **↓ and ↑** (x↓x, t²‘x↑t²‘x, x↓“C‘P, ι‘x↑C‘P, P↓P) are written `\downarrow` and
  `\uparrow`, as in the other entries.
- **The reversed D** in *152·21 (PDF 357) is written `\convdom`.
- **The field C** is italic in print and written `C\descf`, as in star-122. C‘‘‘ (PDF 356,
  359) is written with `\trdescf`.
- **"*152·2. ⊢ . E ! Nr‘P"** is written `\mathrm{E}!\,`, as conventions.md says.

## Cross-references

- Links inside the entry: the summary's *152·7·71·72, the note's *152·6·62·63, and *152·72
  in the last paragraph.
- Links to other entries: star-100 (the whole entry), star-100-35, and the prefatory
  statement's conventions. Each reference to star-100-53 and star-100-45 inside a display
  has an XREF comment.
- XREF comments: star-151 (*151·13, ·14, ·15, ·17, ·18, ·19, ·61, ·64, ·65; that file is still
  a placeholder), star-154 (*154·9, twice), and Volume I numbers (not in this book).

## Renumbered divisions

None.

## Conventions to add

- **⁏ (reversed semicolon of *150, R⁏P):** `\rsemi` (defined as `\mathbin{;}` in main.ptx).
  Star-150 and star-151 will need the same sign. If either of them defines a different
  macro for it, one of the two should be chosen for the whole book.
