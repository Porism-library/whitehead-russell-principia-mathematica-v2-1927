# Notes: *182. On separated relations (star-182)

Printed pages 472–480, PDF pages 508–516.  From the heading at the top of PDF 508 to *182·54
on PDF 516 (the rest of that page is blank; *183 begins on PDF 517).

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms at 300 dpi; every formula
  transcribed from zooms.  Where the marks under a circumflexed arrow, a dot over an s, Λ or ∃, or a
  breve were in doubt, re-zoomed at 450–600 dpi.  The layout follows star-171 (summary as a titled
  `paragraphs`; each proposition a display that begins with its bold printed number, with an
  `xml:id` `star-182-NNN`; `Dem.` as an italic word before an aligned display; proof steps as
  `\tag{n}`; cited propositions of other entries in `<!-- XREF -->` comments after each display).
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays counted on each page against the file: PDF 508: 7; PDF 509: 9; PDF 510: 2 in the summary
  and 12 propositions; PDF 511–516: one display per proposition and one per `Dem.`, as printed.

## Macros added to `source/main.ptx`

- `\hrdown` = `\mathord{\hat{\underset{.,}{\downarrow}}}`: the down arrow with ".," beneath and a
  circumflex over it (the ↓̂ of this number applied to the relational arrow `\rdown`).
- `\hddown` = `\mathord{\hat{\underset{,,}{\downarrow}}}`: the same with ",," beneath (applied to the
  class arrow `\ddown`; *182·04, ·5–·53).

Render risk for the worker/reviewer: a circumflex over an `\underset` box, and `\hat{\fsign}` (a
circumflex over the ♀ character).  Check both in HTML and PDF.

## Conventions to add

- The circumflex of *182 (a descriptive double function made into a relation, *182·01) is `\hat{...}`:
  `\hat{\fsign}`, `\hat{\downarrow}`, `\hat{\uparrow}`, `\hat{|}`; on the arrows with marks beneath,
  `\hrdown` (".,") and `\hddown` (",,").  The page itself calls the sign a "circumflex" (PDF 510).
- Three arrows are told apart in this number and should be read on a zoom each time: ↓̂ with ".,"
  beneath, ↓̂ with ",," beneath, and ↓̂ with nothing beneath.  The page uses all three on purpose
  (*182·2, ·21, ·22 have ↓̂ with marks on the left and plain ↓̂ on the right; *182·411–·415 use the
  plain one throughout).

## Judgments for the reviewer

- **Plain circumflexed arrow** (`\hat{\downarrow}`, nothing beneath), each read at 450–600 dpi:
  the summary's ↓̂‘x and ↓̂“α (PDF 508); the second arrow of *182·2 and ·21, the last arrow of
  *182·42, and the two displays below it (PDF 509); *182·032, ·033 and the paragraph after *182·04
  (PDF 510); the right-hand arrows of *182·2, ·21, ·22 (PDF 512); *182·411–·414 (PDF 514); *182·415,
  the paragraph after it, the last arrow of *182·42, and the Π;↓̂ arrows in its proof and in *182·43's
  (PDF 515).  Everywhere else in *182·1–·54 the arrow has ".," beneath, and in *182·04, ·5–·53 ",,".
- **s and ṡ**: dotted in the summary's Π‘P = ṡ;Prod‘… (PDF 508), *182·42 (PDF 509 and 515),
  *182·18, ·411, ·43, ·431; plain in the display "s;D;Π‘↓̂;P = Π‘Σ‘↓̂;P" of the summary (PDF 509,
  read at 500 dpi, though it restates part of *182·42 where the s is dotted), and in s‘D“, s‘ꓷ“
  (*182·19, ·3, ·53) and s‘↓̂“κ (PDF 510, *182·52).  Kept as printed.
- PDF 509: the paragraph "We introduce the notation generally…" begins at the margin without an
  indent, so it is kept in the same paragraph as "We put … whence …" of PDF 508.  Likewise "We have
  (*182·5·51·52)…" at the top of PDF 510 continues the last paragraph of PDF 509.
- "Now" and "and" before the two displays on PDF 509 are printed beside the displays, in the margin;
  they are set as words before each display.
- References to several propositions of this entry ("*182·26·27", "*182·5·51·52") are one `xref`
  for each number, the first with the full number and the rest with "·27" and so on.
- The substitution signs after *74·775 (PDF 513) and *55·581 (PDF 516) are written `\frac{…}{…}`, as
  other entries write them.  The bar under C̆ after *55·581 is very short but present (600 dpi).

## Faint or broken marks (kept at their sensible reading, with a comment in the file)

- PDF 508: the x after ∃ in the first P̂{(∃x)…} has a speck above it.  The same class two lines
  lower has a plain x.
- PDF 509, *182·34 in the summary, and PDF 512, *182·25: the semicolon after the first arrow has
  lost its upper dot and looks like a comma.  Read as ";".
- Point missing in the number: "*182 15" (PDF 511, 600 dpi), "*182 17" (PDF 511), "*71 166" in the
  reference of *182·023 (PDF 510, 540 dpi).  Read as *182·15, *182·17, *71·166.
- Specks: below the first 1 of *182·3 and above the last 1 of its line (1) (PDF 513); below the
  last C‘ of *182·53 (PDF 516); an ink blot on "done" (PDF 515).

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 509: "Thus "♀" in this number corresponds to "♀" in *38": both signs are printed as a plain
  ♀, without a circumflex (570 dpi).  One would expect the first to carry the circumflex.
- PDF 513, *182·3 Dem. line (1): "(T ∥ Cnv‘T̆)", with a breve over the T (590 dpi), where the
  proposition and the rest of the proof have Cnv‘T†.
- PDF 514, *182·32 Dem., last line: "↓̂;T†;S = (T∥Cnv‘T†)†;↓̂;Q": S on the left where the
  proposition has Q (600 dpi).
- PDF 511, *182·14 Dem. line (3): all three Λ are printed with a dot, including the last one
  (↓R“C‘R = Λ̇) (570 dpi).  Kept as printed.

## Renumbered divisions

None.

## Unreadable

Nothing.
