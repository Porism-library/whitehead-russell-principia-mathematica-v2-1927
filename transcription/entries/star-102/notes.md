# Notes: *102. On cardinal numbers of assigned types (star-102)

Printed pages 23–34, PDF 59–70.

## What was done

- Pass 1: read the twelve page images with `./scan pagetext 59 70`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-102.ptx` in the form of the finished `star-100.ptx` and
  `star-101.ptx`: summary as a titled `paragraphs`; each proposition an `md` beginning with the
  bold printed number, id `star-102-NNN` (on the first `mrow` when the proposition takes two
  lines, as in star-100, since an `md` with `mrow`s cannot carry the id); `Dem.` as `em` and a
  multi-line `md` with the bracketed justifications in the left column; steps (1)–(4) as
  `\tag{n}`; an XREF comment after each display that cites propositions outside this entry.
  The prose was taken from the OCR and read against 300-dpi zooms; all mathematics was read
  from 300-dpi zooms, and doubtful places at 600 dpi.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays per page, counted against the scan (a multi-line group counts once):
  PDF 59: 6, 60: 4, 61: 5, 62: 15, 63: 13, 64: 15, 65: 11, 66: 9, 67: 8, 68: 11, 69: 12, 70: 0.

The entry runs from the heading at the top of PDF 59 to the end of the note on PDF 70, which
ends partway down the page (the rest of PDF 70 is blank; *103 begins on PDF 71).
The OCR's "set sideways on the page" lines on PDF 63 and 66 are misplaced readings of lines
that are printed normally (the end of *102·31 Dem. and *102·63); nothing is printed sideways.

## Structure

- "Summary of *102." → `paragraphs` star-102-summary (PDF 59–62), ending at the short rule on
  PDF 62 (the rule is recorded in a comment).
- "Note on negative statements concerning types." (PDF 70) → `paragraphs` star-102-note, titled
  with the italic run-in words. The summary's "see the note at the end of this number" (PDF 59)
  is an `xref` to it with the printed words as link text.
- The propositions restated in the summary (*102·01, ·74 on PDF 61; ·3, ·46, ·5, ·6, ·72, ·84,
  ·85 on PDF 62) are displays without ids; the ids are on the propositions in the body.

## References

- To this entry's propositions in prose: `xref`s with `text="custom"`; the ranges
  "(*102·2—·27)" etc. are two xrefs joined by `<mdash/>`, as in star-100.
- "*100" (PDF 64) → xref to star-100. References to *63, *65 and other Volume I numbers in the
  prose keep the printed words with an XREF comment.
- No divisions renumbered.

## Renumbered divisions

None.

## Conventions to add

- **Typically definite relations (*65 notation)**: `\mathrm{Nc}\,(\alpha_\beta)`, `\mathrm{Nc}\,(\alpha)`,
  `\mathrm{NC}^{\beta}(\alpha)`; similarity with a subscript as one relation sign:
  `\mathrel{\mathrm{sm}_{(\alpha,\beta)}}`, and in sm‘‘ forms `\mathrm{sm}_\xi\pldescf\mu`.
  `R_{(x,y)}`, `R_x`, `1\,(x) \to 1\,(y)`, `1_\alpha \to 1_\beta`.
- **sm (x, y) on the line** (PDF 62–63, *102·22–·24): printed at full size, not as a subscript:
  `\mathrel{\mathrm{sm}\,(x,y)}`.
- **t‘, t₀‘, t²‘** (type of): `t\descf x`, `t_0\descf\beta`, `t^2\descf\alpha`. The t has a crossbar
  and is distinct from ι (checked at 600 dpi in "t‘t‘x", PDF 62).
- **gs** (converse of sg, PDF 62, *102·11 Dem.): `\mathrm{gs}`.
- **ϖ** (the class constructed in *102·71, PDF 67): `\varpi`.
- **Arrows over relations**: `\overrightarrow{R}`, `\overleftarrow{R}`, `\overleftarrow{\convdom}`;
  breve `\breve{R}`; circumflex abstraction `\hat{R}`, `\hat{\gamma}`, `\hat{\mu}`, `\hat{x}`.
- Dotted s and Λ in prose (PDF 59): `\dot{s}`, `\dot{\Lambda}`; dotted V (PDF 60) `\dot{\mathrm{V}}`.

## Kept as printed (confirmed on zooms; possible misprints)

- PDF 68, *102·75 Dem., third line: "ι“α ∈ Nc{(t‘α)_α}‘γ", though (1) and (2) concern ι“γ
  (600 dpi).
- PDF 69, *102·862 Dem., line [*73·37]: ends "ζ ∈ t‘α", where the line before ends "γ ∈ t‘α"
  (600 dpi).
- PDF 63, *102·34: "D‘R ∈ t‘α . Ɑ‘R ⊂ t‘β" (membership, then inclusion; 600 dpi). Perhaps
  deliberate, since Nc(α, β) is the (x, y) form; kept in any case.
- PDF 70: "it is fallacy to infer" (no "a").

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- Faint or missing points in numbers: "*102 37" (PDF 64), "*102 41" (64), "[*102 3·2" (64, *102·42),
  "*73 3" (64, *102·45 Dem.), "*73 37" (65, *102·51 Dem.), "*102 541" and "*102·54 501" (65),
  "*102 55" (65), "*102 81" and "*73·31 32" (68), "[*102 81·5]" (68), "[*10 24]" (68, *102·75 Dem.),
  "*102 863", "[*102 86]", "[*102 87]" (69). All written with the point.
- Specks, not transcribed: after the number of *102·72 in the summary list (PDF 62); after ≡ in
  *102·32 Dem. line 2 (PDF 63); over the point after "(1)" in *102·81 Dem. (PDF 68); stray dots
  beside "Dem." of *102·72 (PDF 67) and *102·862 (PDF 69); a speck over "or" (PDF 70).

## For the reviewer to check

- Horizontal placement of proof lines (the `\qquad` indents) only imitates the page; brackets
  are in the left column, as in star-100 and star-101.
- PDF 59, list of constant relations "Λ̇, sg, D, s, ṡ, I, ι, ε, Cl, Rl": the letters printed in
  italic or as symbols are in `<m>`; sg, D, Cl, Rl (roman) are text. The ε is written `\in`
  (the book's convention for membership).
- PDF 60: "R becomes R_x" and "x ∈ R⃗‘y" are as printed.
- The ≠ of PDF 59, 67 and 70 is printed as = with a stroke; `\neq` (star-101's choice).
