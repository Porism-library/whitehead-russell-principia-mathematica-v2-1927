# Notes: *122 Progressions (printed pp. 245–259, PDF 281–295)

## What was done
- Read the skill's SKILL.md, scans.md and pitfalls.md, and the book's conventions.md. Followed the layout of
  star-119 (a finished proposition chapter): the summary is a titled `paragraphs`; each proposition is a display
  that begins with its bold printed number and has `xml:id` star-122-NNN; proofs are `<em>Dem.</em>`
  paragraphs with one `mrow` per line, the hint in brackets before the `&amp;`, and steps tagged `\tag{n}`.
- Prose taken from the OCR (`./scan pagetext`) and checked against zooms. All the mathematics was read from
  300–400 dpi zooms of every part of the fifteen pages, and doubtful marks at 600 dpi.
- Page comments for pp. 245–259. Where a proof runs over a page (*122·444 onto PDF 293, *122·51 onto PDF 294,
  *122·55 onto PDF 295), the page comment stands inside the display, before the first `mrow` on the new page.
- `./scan validate`: clean, and every reference has its target.
- No macros added and no figures.

## Display count (per page, from the scan)
- PDF 281: 1 (the series 1_R, 2_R, …).
- PDF 282: 4 (D‘R = …, C‘R = …, the Prog definition, case (2)).
- PDF 283: 3 (case (3), set as two `mrow`s with "or if"; case (4)).
- PDF 284: summary *122·21, ·34, ·341, the two series, ·35–·38; then ·01, ·1, ·11 with its Dem., ·12.
- PDF 285–295: one display per proposition and one per Dem., plus the illustration on PDF 286 (7 displays, the
  "so that"/"whence"/"i.e." lines set as `mrow`s of the display they belong to), the hypothesis display on
  PDF 285 (after *122·16) and the one on PDF 291 (after *122·43).

## Judgments for the reviewer
- *122·11 Dem. (PDF 284): the bound letter is a Latin italic *a*, clearly different at 600 dpi from the α of
  *122·12 just below it, so it is written `a`. conventions.md says no Latin italic a was found in formulas:
  this is one.
- PDF 284 remark after *122·11: the null sign has a dot over it, read as Λ̇ (`\dot{\Lambda}`).
- The interval sign in R(1_R ⊢⊣ ν_R), R(B‘R ⊢⊣ y) etc. (PDF 284, 287, 289, 290, 291) has a stroke at both ends
  at 600 dpi: written with the book macro `\intcc`. In *122·442 Dem. (PDF 292), "R(x − z)" is printed with a
  plain rule, with no end strokes, and is written so.
- The hook signs: (…) ↿ R (barb at the top left) is `\upharpoonleft`, and R ↾ (…) (barb at the top right) is
  `\upharpoonright`. R_po ⥏ α (PDF 290, 291, 293) has barbs at the top and the foot, so it is `\fieldlim`.
- *122·42 (PDF 291): "y = max_R‘α", with the suffix R (600 dpi), as printed.
- *122·443 (PDF 292): the statement has B‘Q without an arrow, and line (2) of the Dem. has B‘Q with an arrow.
  Both are as printed.
- *122·36 and summary (PDF 284, 290): "t^{11}‘x", with 11 raised, as printed.
- Arrow directions over R_po and Q_* in the long proof of *122·442 (PDF 292) were each read at 314–400 dpi.
- "Infin T" (PDF 281) is linked to `prefatory-statement-conv-infin`. The page sets T in italic, but it is written
  plain, as the prefatory statement writes the name.
- Within the prose, "*122·34·341" (PDF 289) and "*122·53·54·55" (PDF 294) stay as printed text, because a
  group of numbers cannot be one link. A comment names the ids.
- Specks and broken marks that do not affect the meaning are recorded in comments: an ink blot after the final x
  of *122·2 (PDF 286), left out; a speck after the display of case (2) (PDF 282); specks in the prose on PDF 283,
  286 and 290; a speck beside "Hp ." in *122·25 (4) (PDF 287); a low point like a comma after "*122·141" in
  *122·27 Dem. (PDF 288), read as a dot; "⊢′" in *122·44 Dem. (PDF 291); a raised speck after Q‘x in *122·441
  (2) (PDF 291); a speck under "1 → 1" in *122·54 (PDF 294); and faint marks in the margins on PDF 285 and 292.

## Looks wrong in the original (kept as printed)
- Summary (PDF 282) has "~(xPx)" for *122·52, but the statement of *122·52 (PDF 294) has ~(xP_po x).
- *122·151 (PDF 285) is printed "*122 151", and "[*37 311" (PDF 291) has no visible point either. The points are
  supplied, as star-119 did for its own case, with a comment at each.

## References
- Whole entries of this book are `xref`s: star-121, star-123, star-152, star-180, star-204, and the prefatory
  statement.
- Propositions in *100–*121 (star-100, -101, -110, -117, -120, -121) have XREF comments after each display.
- Volume I (*3–*97) and Volume III (*250, *261, *263, *264) are marked "not in this book".
- *122's own propositions cited in the prose are `xref`s.

## Renumbered divisions
None.

## Conventions to add
- Ancestral and powers: `R_{\ast}`, `R_{\mathrm{po}}`; arrows over the letter together with its suffix:
  `\overleftarrow{R_{\ast}}\descf x`, `\overrightarrow{R_{\mathrm{po}}}\descf z`,
  `\overleftrightarrow{P_{\ast}}\descf x`; `\overrightarrow{B}\descf P`, `\overrightarrow{\mathrm{min}}`.
- Domain limitation α ↿ P: `\upharpoonleft`; converse-domain limitation P ↾ α: `\upharpoonright` (as other
  entries already use); field limitation: `\fieldlim`.
- The interval sign ⊢⊣ of *121: `\intcc`.
- Dotted minus (P ∸ P²): `\mathbin{\dot{-}}`.
- Latin italic a does occur in formulas (*122·11 Dem., PDF 284).
