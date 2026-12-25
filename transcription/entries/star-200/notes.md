# Notes: *200. Relations contained in diversity (star-200)

Printed pages 502–507, PDF 538–543. The entry begins at the heading on PDF 538 (the page
above it, PDF 537, ends Section A's introduction) and ends at the foot of PDF 543; *201
begins on PDF 544.

## What was done

- Pass 1: read every page image with the OCR beside it. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-200.ptx`. Prose from the OCR checked against the page
  images. All mathematics read from 300-dpi zooms of every proposition and proof (600 dpi
  for the two doubtful places below). The house style of the finished entries (star-177,
  star-121, star-181) was followed: each proposition a display starting with the bold printed
  number, `xml:id` `star-200-NNN`, preceded by `<!-- Original: *200·NNN -->`; proofs are
  "*Dem.*" plus a multi-row display, proof steps as `\tag{n}`, references cited in the margin
  as `[...] &amp;` row labels.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 31 propositions (*200·11 to *200·54), all with ids; 12 restated in the summary as
unlabelled displays. Display count checked page by page against the scan.

## Looks wrong in the original (kept as printed)

- PDF 540, *200·361, Dem. step (5): "P→‘x ∩ (ι‘x ∩ P←‘x) = Λ". The proposition and steps (2),
  (4) call for ∪ inside the brackets; the page clearly prints ∩ (zoom at 600 dpi). Kept.
- PDF 542, *200·423: "Λ ∼ε C‘P" with an undotted Λ (null class), where the null relation Λ̇
  would be expected (cf. *200·422's "ι‘Λ̇"). Confirmed undotted at 600 dpi. Kept.

## Faint or broken marks (kept at their sensible reading, commented in the source)

- PDF 542, *200·5 Dem. last line: "(3)" printed with a worn 3 (OCR "(8)").
- PDF 543, *200·53 Dem. step (2): a speck between "P“α" and "∩"; ignored.
- PDF 543, *200·54 Dem. step (1): uneven dots ".⊃·."; read as ". ⊃ .".

## Judgments for the reviewer

- Dotted inclusion ⋐ (P ⋐ J) is `\mathrel{\dot{\subset}}`, plain ⊂ (N₀r‘P ⊂ Rl‘J, C‘P ⊂ Rl‘J,
  "p‘P→“C‘P ⊂ C‘P") is `\subset`: each read on the zoom (PDF 539, 541, 542, 543).
- P ⨡ α (*200·33, ·34, ·35, ·421, ·422) is `\fieldlim`; in *200·34 the other two signs are
  P ↾ α (`\upharpoonright`) and α ↿ P (`\upharpoonleft`, barb at the top left). In *200·43 and
  *200·391 the sign is ↾ (`\upharpoonright`). PDF 540, 541, 542.
- The relation-sum sign of *200·4 (+ with an upward arrow) is the book macro `\relsum`;
  P +→ x and x ←+ P (*200·41) are `\plusrarr`, `\pluslarr`. PDF 538, 541.
- T ⁏ P, P→* ⁏ P, F ⁏ P are `\rsemi` (as star-177). PDF 539, 541, 542.
- ∃̇ ! (dotted, *200·422 Dem., *200·51, *200·54) is `\dot{\exists}\,!\,`; every other ∃ ! is
  plain (checked on each zoom). PDF 542, 543.
- Arrow over a subscripted P is written `\overrightarrow{P}_{\ast}` (the majority form in the
  book's other entries; one entry has `\overrightarrow{P_{\ast}}`).
- *200·37 Dem.: the substitution "*91·373 xSx/φS" is a `\frac`, as other entries write it.
- The prose references to *201, *202, *204, *121 are `xref`s to those chapters; *204·53 and
  *206·551 are printed words with XREF comments (those entries are placeholders); references to
  star-150, 160, 162 (placeholders) and to star-151, 155, 163, 172 inside displays are XREF
  comments after the display; Volume I references are marked "Volume I, not in this book".
- "(*200·421·422·423)" on PDF 542 is three adjacent xrefs, each to its proposition.
- The summary's "I.e." / "i.e." are italic in the scan: `<em>`.

## Renumbered divisions

None.

## Conventions to add

None needed beyond what the conventions file and the finished entries already fix. A reviewer
may wish to record, book-wide: ⋐ as `\mathrel{\dot{\subset}}`, P ⨡ α as `\fieldlim`, and the
arrow-over-subscripted-P form `\overrightarrow{P}_{\ast}`, since entries differ on the last.
