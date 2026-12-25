# Notes: star-112, *112. The arithmetical sum of a class of classes

PDF pages 129–136 (printed 93–100). Entry written to `source/entries/star-112.ptx`;
two macros added to `source/main.ptx`. `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms; all mathematics read from
  300–600 dpi zooms (strips of every page, kept in `zoom/`). Layout follows star-110 (the model
  entry already reviewed): summary as a titled `paragraphs`, each proposition a `p` holding an
  `md` with the bold printed number and an `xml:id`, each "Dem." a paragraph with an aligned
  `md` whose left column is the bracketed citation, hand tags (1)…(7).
- Display count checked page by page against the scan: PDF 129: 2; 130: 11; 131–136: every
  proposition and every Dem. present.
- Pass 3: `./scan validate` clean.

## Macros added (main.ptx)

- `\bardownarrow` = `\mathord{\overline{\downarrow}}`: the sign of *85·5 in ε⤓α, ε⤓“κ. On the page
  it is a down arrow with a short bar at its head (the bar reaches mostly to the left; PDF 129 zoom
  p129e). An overlined ↓ is the nearest form MathJax and LaTeX share; the half-bar is a typographic
  difference. Written `{\in}\,\bardownarrow`, the ε being membership (conventions.md: `\in`).
- `\trdescf` = `\mathord{\text{‘‘‘}}`: the triple inverted comma of (T‖T̆_ε)‘‘‘ε⤓“λ and T‘‘‘λ
  (PDF 132, *112·153 proof; PDF 136, *112·41 proof), confirmed at 500 dpi as three commas.

## Conventions to add

- The arrow of *85·5 with a bar at its head (ε⤓α): `\bardownarrow`, distinct from the arrow of *55
  (`\downarrow`, x ↓ α, ↓ α“α).
- Triple inverted comma R‘‘‘κ: `\trdescf`.
- Membership used as a relation or subscript (ε⤓, ε ↾ λ, T_ε, ε_Δ): `{\in}`, `T_{\in}`, `{\in}_{\Delta}`.
- Dotted inclusion of relations (S ⊂̇ sm, printed as ⊂ with a dot inside the curve, PDF 133):
  `\mathrel{\dot{\subset}}`.
- Double similarity "κ sm sm λ": `\mathrel{\mathrm{sm}\,\mathrm{sm}}`; the barred form
  "κ s̄m̄ s̄m̄ λ" (*112·153): `\mathrel{\overline{\mathrm{sm}}\,\overline{\mathrm{sm}}}`.
- "Cls² excl": `\mathrm{Cls}^2\,\mathrm{excl}`; "Mult ax": `\mathrm{Mult\,ax}`; ↾ (limited converse
  domain): `\upharpoonright`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 131, *112·12: no full stop after the bold number (comment in the file).
- PDF 131, *112·151 and PDF 132, *112·153: no assertion sign after the number (comments).
- PDF 132, paragraph after *112·152: no full stop after "(T‘y) ↓ (T“β)" before "Thus" (comment).
- PDF 135, *112·331: "Σ‘κ ∪ ε ↓ β" with the plain arrow; *112·32 and ·33, which it cites, have
  ε⤓. Zoomed at 600 dpi: no bar at the arrow's head. Kept as `{\in}\,{\downarrow}\,\beta` with a comment.

## For the reviewer to check

- **PDF 136, proof of *112·42, last line, "Σ“λ ∈ Cls² excl"**: the superscript is misshapen; at
  1200 dpi it has a rounded lower part unlike the flat-based ² of the heading line, and could be
  read as ³. Transcribed as 2 (the proposition proved, and every other occurrence in the entry);
  a comment in the file says so. This changes the mathematics if it is really a 3.
- PDF 132, *112·153 proof step (5): the substitution under *74·775 is printed as a fraction,
  "s‘ε⤓“λ, T, T_ε" over "λ, Q, R" with a breve *below* the R (the fraction rule is above it).
  Written `\breve{R}`, since T_ε replaces R in T‖T̆_ε; a comment says where the breve stands.
- PDF 131, *112·14 proof, first line: a speck over the α of "(∃α)"; read as plain α (comment).
- PDF 132, prose: a speck under "single" in "single correlator"; not a mark of the text (comment).
- The relation glyph in "D‘S", "Ɑ‘S" etc. is the reversed D (converse domain), `\convdom`.
- *112·2 (PDF 133): "∃! ε_Δ‘Crp(S)“λ", subscript Δ under ε, as on PDF 130 "D“ε_Δ‘λ".

## References

- Whole entries: *110 → `star-110`, *111 → `star-111`, *113 → `star-113`, *112 → `star-112` (xrefs).
- *110·32 in prose → `star-110-32` (exists). Inside mathematics, references are XREF comments:
  `star-111` (*111·1, ·11, ·14, ·311, ·4, ·44, ·5, ·51, ·52; entry not yet transcribed),
  `star-110` *110·32, `star-100` *100·34, and Volume I numbers (*10–*85), marked "not in this book".
- *85·5 in the summary prose: Volume I, XREF comment.

## Renumbered divisions

None.
