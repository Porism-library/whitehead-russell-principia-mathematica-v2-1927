# Notes: star-181 (*181. On the addition of unity to a relation-number)

Printed pages 467–471, PDF 503–507. The entry runs from its heading at the top of PDF 503 to
the foot of PDF 507 (the rest of that page is blank; *182 begins on PDF 508).

## What was done

- Pass 1: I read the five page images against the OCR and wrote `manifest.md` (34 numbered
  items, the displays counted on each page).
- Pass 2: I wrote `source/entries/star-181.ptx`, laid out as the reviewed star-171 and
  star-153 are. The summary is a titled `paragraphs`. Each proposition is a display whose
  first words are the bold printed number, with id `star-181-NNN`. Proofs are `<em>Dem.</em>`
  plus a display, with the bracketed citations in the left column and the steps written as
  `\tag{n}`. Each display that cites outside this entry is followed by an XREF comment. All
  the mathematics was read from 300-dpi zooms, and the dense lines (*181·011, *181·21,
  *181·53 Dem, *181·54 Dem, *181·62 Dem) at 600 dpi.
- Displays on each page: PDF 503: 13, 504: 18, 505: 13, 506: 6, 507: 9. The file has the
  same numbers.
- Pass 3: `./scan validate` reports the book clean, and every reference has its target.

## Macros added to main.ptx

- `\dplusrarr`: P +→ x with a dot over the plus (the sign defined in *181·01). Drawn like the
  existing `\plusrarr`, with `\dot{+}`.
- `\dpluslarr`: x ←+ P with a dot over the plus (*181·011).

Both still need to be checked in the built PDF and HTML (render risk).

## Conventions to add

- The relation-number 1 with a dot over it (*181) is `\dot{1}`.
- The dotted arrows of *181 are `\dplusrarr` and `\dpluslarr`. The undotted signs of *161
  (`\plusrarr`, `\pluslarr`) keep their own macros. The page prints both kinds side by side:
  *181·13 "Q +→ y smor P +̇→ x", and *181·32 "Nr‘(P +→ x)" is undotted.
- ↓ used as a prefix (↓Λx;ι;P) is written `{\downarrow}\Lambda_x`, and as a postfix
  (Λx↓;ι;P, *181·011) `\Lambda_x{\downarrow}`. The braces keep TeX from spacing it as a
  relation.
- The universal class V is `\mathrm{V}` (PDF 506, the prose after *181·56).

## Looks wrong in the original (kept as printed, each zoomed)

- PDF 505, *181·42 Dem: in line (1), line (2) and the line before (2), "μ ∔ 1" is printed
  with an undotted 1, where the statement has a dotted one.
- PDF 505, *181·43: "μ ∔ 1" is printed twice, both with an undotted 1.
- PDF 506, *181·54 Dem, first line: "Y ∈ (μ ∔ ν) +̇→ 1̇" is printed with the dotted arrow sign
  of *181·01 where ∔ is expected. The conclusion later in the same proof has
  "(μ ∔ ν) ∔ 1̇".
- PDF 506, *181·54 Dem, line [*180·3.*181·3]: "N₀r‘Q ∔ 1" has an undotted 1.
- PDF 507, *181·62 Dem, line (2) ("Similarly"): "C“(1 ∔ μ)" has an undotted 1.
- PDF 507, *181·6 Dem: the first line has no label "(1)", though the next line cites (1).

## Faint marks (kept at their sensible reading, with a comment in the file)

- PDF 504, *181·21: the dot after "(∃P, x)" has two small marks above it, like a broken
  inverted comma. Read as a single dot.
- PDF 507, *181·62 Dem, second line: a speck over the "=" of "μ = Nr‘P". Read as "=".
- PDF 503: a speck below "may" in the summary. Not transcribed.
- PDF 506: the OCR's line "[set sideways on the page: ...]" is noise from the scan.

## Judgments for the reviewer

- PDF 504, *181·11 Dem: the sign in "Ɑ‘Q" and "Ɑ‘(Λ ∩ C‘P)" is read as the reversed D
  (converse domain, `\convdom`). The step's sense agrees: the converse domain of
  (Λ ∩ C‘P) ↓ ι‘x is ι‘ι‘x.
- PDF 505, *181·53 Dem and PDF 506, *181·54 Dem: the sign that is a + with an arrow up
  through it is read as `\relsum`, the sum of two relations of *160.
- PDF 505–506: the plain "+" in "P + (x ↓ y)", "P + Q" and "P + (Q +̇→ x)" is undotted on the
  page (zoomed), and is kept as `+` (the sum of relations of *180).
- PDF 505, *181·53 Dem lines (1)–(3): "↓Λy‘ι‘(Λ ∩ C‘P) ↓ ι‘x" has single inverted commas
  (`\descf`), not the semicolon sign (zoomed at 600 dpi).
- None of the summary's propositions have ids. They repeat numbered propositions that have
  ids in the body (as in star-171).

## Renumbered divisions

None.

## References

- `*180` in the summary is an `xref` to star-180. Every other star number outside this entry
  is in the mathematics or in prose, followed by an XREF comment. The entries cited are
  star-110, star-150, star-151, star-152, star-153, star-154, star-155, star-160, star-161 and
  star-180. Volume I is cited at *13, *24, *30, *51, *55 and *72, and Volume III at *253·23
  and *253·571.
- Prose references to this entry's own propositions (*181·57·571, *181·54) are `xref`s with
  `text="custom"`.
