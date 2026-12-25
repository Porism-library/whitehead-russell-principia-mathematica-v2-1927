# Notes: *207. Limits (star-207)

PDF pages 611–620 (printed 575–584). Transcribed into `source/entries/star-207.ptx`;
`./scan validate` is clean, and every reference has its target.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and line positions (`./scan lines`) of all ten
  pages, viewed PDF 611 whole, and wrote `manifest.md`.
- Pass 2: every formula was read from 300-dpi zooms of the page, in strips of 3 to 12 lines,
  and doubtful glyphs again at 600 dpi (smor bars, arrow directions, a against α, triple
  inverted commas, a missing arrow). The prose came from the OCR, checked against the same
  zooms. House style follows star-186: summary as a titled `paragraphs`; each proposition a
  display opening with its bold printed number and with an `xml:id`; "*Dem.*" followed by a
  multi-line `md` whose bracketed references in the left margin sit before the `&`;
  references inside the mathematics, which cannot be links, get `<!-- XREF -->` comments.
- Pass 3: `./scan validate` is clean.
- No figures and no new macros.

## Conventions used / Conventions to add

- **Latin italic a.** *207·482 (PDF 618) and its proof print a Latin italic *a* (a term:
  `a = limax_P‘α`, `α ⊂ P⃗_*‘a`) next to Greek α (the class). At 600 dpi the shapes are
  clearly different. Transcribed as `a`. conventions.md says no Latin italic a was found
  in formulas; it should be told that one occurs here.
- Arrow over a roman operator with a suffix: `\overrightarrow{\mathrm{lt}}_P` (the page sets
  the arrow over the letters only), as star-186's neighbours do with
  `\overrightarrow{\mathrm{min}}`. Arrow over P with suffix *: `\overrightarrow{P}_{\ast}`.
- Converse-domain limitation (`seq_P ↾ (−Ɑ‘max_P)`, one barb) is `\upharpoonright`; the
  field-limiting sign (`P ⥏ D‘lt_P`, barbs at top and foot) is `\fieldlim`.
- Dotted cup in limax_P = max_P ∪̇ lt_P: `\mathbin{\dot{\cup}}`; dotted minus in
  P ∸ P²: `\mathbin{\dot{-}}`; P² with a dotted inclusion sign before J: `\mathrel{\dot{\subset}}`.

## Looks wrong in the original (kept as printed)

- PDF 613, summary *207·6: printed `P smor Q` with **no bar** over smor (600 dpi). The
  proposition itself (PDF 619) and every other correlation proposition print the barred
  smor. Kept unbarred, with a comment.
- PDF 614, proof of *207·21, the line before (2): `−p‘P“(α ∩ C‘P)` has an arrow pointing
  **right** over P (600 dpi). In step (1) and in *207·15 the arrow points left. Kept as printed.
- PDF 616, proof of *207·29, last line: `= lt_P‘P_*“α` with **no arrow** over lt (600 dpi),
  though the line above has arrows. Kept.
- PDF 613, summary *207·01: the summary's definition omits the `= lt (P)` that the proposition
  prints. That is a difference between the summary and the text, not an error; both kept.

## Faint or stray marks (sensible reading kept, with a comment in the file)

- PDF 613: the raised point of "*207·01" is faint; "*207·04." is followed by a comma-like speck
  (left out); the point of "*205·102" in *207·101's bracket is faint.
- PDF 615: "*207·25" is followed by a colon-like speck (left out); the point of "*206·24" is faint.
- PDF 616: a speck after the "=" in step (4) of *207·291.
- PDF 617: a speck between "⊢ ." and "(1)" in the proof of *207·34.
- PDF 618: the point of "[*207·13]" in the proof of *207·46 is faint.
- PDF 619: "Dem.." (a second dot) at *207·53.
- PDF 620: the point of "[*207·64]" at *207·65 is faint.

## Judgments for the reviewer

- PDF 617, *207·34 step (3): `P⃗‘x ⊂ P⃗‘x` (both arrows point right, 600 dpi). This is
  consistent with *22·42 (inclusion is reflexive), so it is not flagged as an error.
- PDF 614, *207·15: `α ∩ C‘P ⊂ P“α ∩ P⃗‘x` (summary *207·2 and *207·22 have the two parts as
  separate clauses), read as printed.
- PDF 615, end of the proof of *207·25: the OCR read "(3).(8)"; the page shows "(2) . (3)".
  Likewise "(1) . (3) . (4)" at the end of *207·291 (PDF 616), as the page shows.
- Page-break comments that fall inside a proof (PDF 615, inside *207·23's Dem.) are placed
  between `mrow`s of the display.
- The prose's "α's" (PDF 612) is typed with a plain apostrophe.
- Spacing (`\qquad`) in proofs follows the page's alignment roughly; it is not exact.

## Renumbered divisions

None.

## References

- Whole entry: *206 → `xref` to `star-206`.
- Inside other entries of this book: *205·…, *206·…, *200·53, *201·501, *201·52, *202·503,
  *202·505, *215·5·51: printed words, plus `<!-- XREF: star-NNN, *NNN·… -->` (a comment after
  each display for references inside the mathematics).
- Volume I (*4·42, *5·32, *5·63, *13·12, *13·14, *22·…, *24·12, *24·26·101, *30·32, *37·…,
  *40·…, *51·221, *51·222, *52·181, *53·3, *53·31, *71·…, *90·…, *93·103): comments saying
  "Volume I, not in this book".
- Inside this entry: in the prose, `xref text="custom"` to the proposition's id.
