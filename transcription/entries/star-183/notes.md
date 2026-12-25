# Notes: *183. The sum of the relation-numbers of a field (star-183)

PDF 517–521 (printed 481–485). The whole entry, from its heading to the end of PDF 521
(blank below *183·5; *184 begins on PDF 522), is in `source/entries/star-183.ptx`.
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: every page looked at once, then read in zooms (300 dpi; 600 dpi for the signs
  listed below). Manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the zooms; all mathematics from the zooms (the
  OCR of the formulas is unusable). Style follows the finished entries star-165, star-166,
  star-177: each proposition a display with its bold printed number and an `xml:id`
  `star-183-NNN`; proofs as `<em>Dem.</em>` and a display with the bracketed references in
  the left column; proof step labels "(1)", "(2)" written as `\qquad (1)` at the end of the line.
- Page comments for printed pages 481–485 (PDF 517–521).
- Displays counted per page against the scan: 9, 15, 11, 9, 6 — all present.

## Macro added to main.ptx

- `\arcrdown` = `\mathord{\overset{\frown}{\underset{.,}{\downarrow}}}`: the downward arrow
  with ".," beneath it and an arc over it (the sign of *182, "↓̂ ;P", "↓̂ ‘Q"). It is the
  book's `\rdown` with an arc over it. Not yet seen rendered; the reviewer's build should
  check it, in HTML and PDF.

## Conventions to add

- The arc-topped arrow of *182/*183: `\arcrdown` (above). star-182, when transcribed, should
  use the same macro.
- The dotted plus (sum of relation-numbers, *180), as in Nr‘P +̇ Nr‘Q: `\dotplus`.
- The dagger of "↓̂ † ;P" (*183·42, ·43): `{\dagger}` (braced, so it is an ordinary symbol
  next to the `\rsemi`).
- Proof step labels "(1)", "(2)" at the right of a proof line: `\qquad (1)` inside the row.

## Readings a reviewer should check

- **Arc or no arc over the arrow.** Read on each zoom: arc in every "↓̂ ;P", "↓̂ ‘Q",
  "Σ‘↓̂ ;P", "↓̂ † ;P"; no arc in *183·25 and its proof and in *183·26's proof
  ("P ↓ ;Q", "S ↓ ;R", `\rdown`); plain arrow without marks beneath in "↓ Q;Q", "↓ R;R",
  "P ↓ Q", "Λ̇ ↓ Λ̇", "x ↓ R" (PDF 517–521).
- **Dotted or plain ∃.** Dotted (∃̇!) in *183·33, ·331 and the proof of *183·26 ("∃̇! S");
  plain in *183·22, its proof, *183·23, and the proof of *183·32 (zoomed at 600 dpi on
  PDF 518 and 520).
- **Dotted or plain Λ.** Dotted in *183·2 and its proof, the proof of *183·26, *183·3,
  *183·301; plain in *183·32 and its proof ("C‘P ∩ C‘Q = Λ", classes). PDF 517–520.
- **Dotted plus.** Every + between relation-numbers in *183·31, ·32, ·33, ·331 and their
  proofs is dotted (600 dpi on PDF 517 and 520).
- **Rel³ arithm** in *183·42 (superscript 3), against **Rel² excl** in lines (1) and (2) of
  its proof (600 dpi, PDF 521).
- *183·23's reference is printed [*164·46 . *183·13] (the OCR's "183-18" is wrong), PDF 519.

## Faint or broken marks (kept at their sensible reading)

- PDF 517: "Hence" printed with a damaged H (OCR "Tkence"); read "Hence".
- PDF 521, *183·42, line (2) of the proof: the ".," under the arrow is worn to two dots;
  read as the sign's ".,".
- PDF 519, the "(4)" of the proof of *183·26 is slightly broken; read "(4)".

## Layout choices

- *183·22 (PDF 518) is printed on one line; it is divided into two rows here so it fits.
  *183·23 is divided as printed.
- Horizontal alignment of the proof lines is approximated with `\qquad`; the scan's exact
  indents are not reproduced.

## References

- In prose: *112 → `xref` to star-112; *183·11 → `xref` to star-183-11; *112·01, *182·52,
  *182·34 (its note), *162·4·45 → printed with XREF comments.
- In mathematics: references to other entries are followed by XREF comments; Volume I
  references (*10·5, *22·1, *55·202) are marked "Volume I, not in this book".

## Renumbered divisions

None.

## What looks wrong in the original

Nothing found.
