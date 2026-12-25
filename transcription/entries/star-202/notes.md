# Notes: *202. Connected relations (star-202)

PDF 552–564 (printed 516–528). The whole entry, from the heading "*202. CONNECTED
RELATIONS" near the top of PDF 552 (blank above; *201 ends on PDF 551) to the closing
paragraph at the foot of PDF 564 (*204 begins on PDF 565), is in
`source/entries/star-202.ptx`. `./scan validate`: clean, and every reference has its target.

## What was done

- Pass 1: each page looked at once, then read in zooms (300–400 dpi; 600 dpi for doubtful
  points, subscripts and letters). Manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the zooms; all mathematics from the zooms (the
  OCR of the formulas is unusable). Style follows the finished entries (star-183, star-121):
  the summary is a titled `paragraphs` (`star-202-summary`); each proposition is a display
  with its bold printed number and an `xml:id` `star-202-NNN` (on the first `mrow` when the
  display has several lines); proofs are `<em>Dem.</em>` and a display with the bracketed
  references in the left column; step labels "(1)", "(2)" are written `\qquad (n)` at the end
  of their row. Summary repeats of propositions (PDF 553) are displays without ids.
- Page comments for printed pages 516–528 (PDF 552–564).
- Displays counted per page against the scan: 5, 15, 12, 13, 12, 13, 9, 8, 8, 10, 9, 11, 5.
  The file has the same number on each page.
- No macros were added to `main.ptx`. The book's `\descf`, `\pldescf`, `\fieldlim`,
  `\convdom`, `\intcc`, `\intoc`, `\intco`, `\intoo`, `\relsum`, `\plusrarr`, `\pluslarr`
  and `\rsemi` were reused.

## Conventions to add

- `connex`, `trans`: `\mathrm{connex}`, `\mathrm{trans}` (the classes of connected and of
  transitive relations).
- The interval signs of *121 inside P(x ⊢⊣ z), P(x ⊣ z), P(x ⊢ z), P(x − z): the book's
  `\intcc`, `\intoc`, `\intco`, `\intoo`, written `P\,(x \intcc z)` as in star-121.
- `α ↑ β` (*35·8, "C‘P ↑ C‘Q" on PDF 558): `\uparrow`.
- The dotted cap between relations (P ∩̇ P², PDF 564): `\mathbin{\dot{\cap}}`.
- `P⥏` used as a function before `;` or `|` (*202·162, "P⥏;P→*;P", "P⥏|P→*↾C‘P"): written
  `P{\fieldlim} \rsemi ...`, `P{\fieldlim} \mathbin{|} ...`, the braces making the sign an
  ordinary symbol.
- Arrows over a subscripted relation (`R_*`, `P_*`, `P_po`) cover the whole symbol:
  `\overrightarrow{R_{\ast}}`, `\overleftrightarrow{P_{\mathrm{po}}}`.
- Substitution brackets, as in "[*202·14 R̆/R . *202·11]": `\frac{\breve{R}}{R}` inside
  sized brackets.

## Readings a reviewer should check

- **PDF 560, clipped right margin.** The scan cuts off the right edge of this page. Supplied,
  each with an `UNREADABLE` comment: the end of "Prop" in the proof of *202·505; the final α
  of *202·51 ("p‘P→“α", as in line (4) of its proof); and in the paragraph at the foot,
  the full stop after "B→‘P", "or", "a", "of", "only". **Doubtful:** "this still holds if only
  P_ is connected": only P and a small stroke at the start of its subscript are left. The
  stroke could begin "po" or "*". I supplied `P_{\ast}` because *202·523 (PDF 561), the
  proposition the sentence describes, has the hypothesis "P_* ∈ connex". By *202·13 the two
  are equivalent, but the reviewer should decide whether to keep P_* or mark the place
  unreadable.
- **PDF 562, also clipped:** the s of "relations" and the full stop after "series" in the
  first paragraph are partly cut off, but enough is left to read them.
- **Arrows.** The definition (*202·01, and in the summary on PDF 553) prints a double-headed
  arrow over P with no subscript (read at 600 dpi): `\overleftrightarrow{P}\descf x`. The
  arrow direction was read on each zoom: ← in "p‘P←“…" throughout the summary and *202·5–·51,
  → in *202·511 ("p‘P→“(α ∩ C‘P)"), in *202·51 (second form), *202·56, *202·71, *202·72.
- **Dotted signs.** ∪̇ in "ṡ‘C‘P ∪̇ F;P" (PDF 552), "P ∪̇ I↾C‘P" (*202·135), "P ∪̇ Q" (PDF
  558), "P⥏α ∪̇ I↾(…)" (*202·541); ∃̇ in *202·12; Λ̇ in *202·3, in the summary, and in lines
  (9)–(10) of the proof of *202·81; ∸ in *202·7, ·71, ·72; ∩̇ on PDF 564.
- **Dot groups.** *202·101 (PDF 554) prints "⊃ₓ :" (colon) where its repeat in the summary
  (PDF 553) prints "⊃ₓ ." (600 dpi). Each is kept as printed.

## Faint or broken marks (kept at their sensible reading)

- PDF 552: a speck over the 3 of "*202·503" in the summary.
- PDF 553: a speck over the s of "so is".
- PDF 554: a speck under the C of the last "C‘P" in *202·12.
- PDF 556: in *202·161 the colon after ⊢ has a speck below it (":,"); read ":".
- PDF 557: a speck under the point after "Cls" in *202·21; a speck over the 2 of "*200"; a
  round speck beside the first line of the proof of *202·31.
- PDF 558: a speck high above a point in line (1) of the proof of *202·4; the x of "yPx" in
  the proof of *202·41 is blotted.
- PDF 559: specks over "*162·13" (line (5)) and over the ∃ of line (6) in the proof of *202·42.
- PDF 560: "*202 11" in line (4) of the proof of *202·51 has no visible point; read *202·11.
- PDF 561: "*93 103" and "*33 151" in the proof of *202·524 have no visible points; read
  *93·103 and *33·151. Specks near "*24·105" and in the proof of *202·52.
- PDF 562: the e of "are" is broken; the first "(∃y)" in the proof of *202·54 has a blotted y.
- PDF 563: in the proof of *202·62 the colon at the end of the second line has a small tail
  on its lower point (a little like a semicolon at 600 dpi); read as a colon, like the one
  ending the next line. Other specks: in *202·611 the point before ≡ is printed low, like a
  comma; the proof of *202·7, lines (1) and (4); "*4·77".
- PDF 564: specks on points in the proof of *202·71.

## What looks wrong in the original (kept as printed)

- PDF 555, proof of *202·15, lines (2) and (3): both end "yR_po x . ∨ . xR_po y" (600 dpi,
  the letter clearly x, as against the z of "y ≠ z" just before). The argument needs
  "yR_po z . ∨ . zR_po y", as in lines (4)–(6).
- PDF 556, *202·172: the second line begins "P(x − y) = P(x ⊣ y) ∪ P(y − z) = …" (600 dpi).
  From the hypothesis y ∈ P(x − z) one expects "P(x − z)" at the start.

## References

- In prose: whole entries (*162, *160, *200, *201, *211) are `xref`s to their chapter ids.
  Propositions of this entry are `xref`s with the printed number as custom text. Ranges
  ("*202·4—·42") are two `xref`s joined by an em dash, and compound numbers
  ("*202·501·503·505", "*202·3·31", "*202·16·161") are one `xref` per number.
  *201·63, *232·14, *212·652, *204·52, *204·71 are printed words with XREF comments to their
  entries. *260·4 and *261·2 are marked "Volume III, not in this book", and *97·01 is
  marked "Volume I, not in this book".
- In mathematics: each display that cites other entries is followed by XREF comments, and
  Volume I references (*1–*97) are marked "Volume I, not in this book". References to this
  entry's own propositions inside mathematics are left as printed.

## Renumbered divisions

None.

## Layout choices

- Long propositions printed on one line are sometimes divided into two rows. Where the
  original divides them, the division follows the original.
- The horizontal alignment of proof lines is approximated with `\qquad`. Where the page
  puts the reference column flush left ("⊢ . *202·102 ." before an aligned "⊃ ⊢ : …"), that
  text is placed in the left column of the row.
