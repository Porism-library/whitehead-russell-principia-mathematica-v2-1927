# Notes: *101. On 0 and 1 and 2 (star-101)

Printed pages 18–22, PDF 54–58.

## What was done

- Pass 1: read all five page images with `./scan pagetext 54 58`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-101.ptx`, following the form of the transcribed
  `star-100.ptx` (propositions as displays with bold printed number and `xml:id`,
  `Dem.` as an `em` followed by a multi-line `md`, justifications in brackets on the left
  of the alignment, proof steps as `\tag{n}`, an XREF comment after each display that cites
  propositions outside this entry). Every proposition and proof line was read from 300-dpi
  zooms, a few places at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, checked per page against the scan: PDF 54: 8, 55: 14, 56: 11, 57: 12, 58: 10.

The entry starts at the top of PDF 54 (the heading) and ends with *101·43 at the foot of PDF 58.
The OCR's "set sideways on the page" lines on PDF 54 and 57 are misplaced readings of
*101·14 and *101·3, which are on those pages normally; nothing is printed sideways.

## References

- Within the entry: prose references to *101 propositions are `xref`s with `text="custom"`;
  a compound reference like "(*101·12·241)" is two adjacent xrefs ("*101·12", "·241").
- "*100" (PDF 54) is an xref to `star-100`; "*100·511" in the prose to `star-100-511`.
- References inside displays cannot be links; the XREF comments name the target ids for
  *100 (star-100-…) and mark the rest as Volume I.
- No divisions renumbered.

## Conventions to add

- **≠**: printed as = with a vertical stroke (=|=); transcribed `\neq` (scans.md's rule).
  No other entry so far had used it.
- **∼ε** (not a member): `\mathrel{\sim\in}`.
- **Dotted V** (universal relation): `\dot{\mathrm{V}}`, alongside the convention's `\dot{\Lambda}`;
  plain V is `\mathrm{V}`.
- **t‘ (type of)**: a Latin italic t with a crossbar, distinct from ι (PDF 58, *101·42 Dem.,
  read at 600 dpi): `t\descf\mathrm{Cls}`.
- **Type subscripts**: 2_Cls, 2_Rel, 2_Indiv as `2_{\mathrm{Cls}}`, `2_{\mathrm{Rel}}`, `2_{\mathrm{Indiv}}`.

## Kept as printed (true misprints or oddities, confirmed on zooms)

- PDF 57, *101·3 Dem., line 1: "z ≠ w . ⊃ . (ι‘z ∪ ι‘w) sm (ι‘x ∪ ι‘y)" (z, w, not x, y
  or β); confirmed at 600 dpi.
- PDF 57, *101·34 Dem., step (4): "⊃ ⊢ . 1 ≠ 2", though the proposition states "2 ≠ 1".

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 56: the point is missing in "[*52 23]" (*101·241), "[*24 3]" (*101·27 Dem.), and
  "[*73 45]" (*101·28 Dem.); written *52·23, *24·3, *73·45.
- PDF 56: the star of "*101·241" is printed low.
- PDF 56, *101·27 Dem., last line: the three bars of ≡ are slightly out of line; three bars, ≡.
- PDF 55: a stray dot above the first line of *101·17 Dem.; two specks under α in
  "α ≠ Λ" (*101·23 Dem.). Not transcribed.
- PDF 57, *101·3 Dem.: a speck over the ‘‘ of "R‘‘(ι‘x ∪ ι‘y)" in the line before
  "[*10·11·21·23 …]". Not transcribed.
- PDF 58, *101·38 Dem.: "*54·101 . ." shows a second, smaller dot after the point; read as
  one point (a single "." is the only reading that parses).
- Stray dots in the right margin of PDF 57 and 58 (beside *101·34, *101·36, *101·41): noise.

## For the reviewer to check

- Horizontal layout of proof lines (the `\qquad` indents) imitates the page only roughly;
  justification brackets are on the left of the alignment as in star-100. In *101·4 Dem.
  (PDF 58) the brackets "[*11·11·35]", "[*10·11·23]" are set right after the indentation,
  as printed, not in the left column.
- PDF 54 summary: the inline formula "μ ∈ NC . ∃!μ . ⊃ . sm‘‘μ = μ" is in the sentence on the
  page, so it is `<m>`; the two set on their own line are displays.
