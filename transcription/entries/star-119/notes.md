# Notes: *119 Subtraction (printed pp. 194–199, PDF 230–235)

## What was done
- Read the skill's SKILL.md, scans.md, pitfalls.md, and the book's conventions.md; took the layout of an
  existing proposition chapter (star-115, star-110) as the model: summary as a titled `paragraphs`, each
  proposition a display beginning with its bold printed number and carrying `xml:id` star-119-NNN, proofs
  as `<em>Dem.</em>` paragraphs with `mrow`s, the hint in brackets before the `&amp;`, steps tagged `\tag{n}`.
- Prose taken from the OCR and checked against zooms; all mathematics read from 300-dpi zooms of every
  part of the six pages (600 dpi for the doubtful mark in *119·45).
- Page comments for pp. 194–199. Nothing from star-118 or star-120 is on these pages.
- `./scan validate`: clean; every reference has a target.
- No macros added; no figures.

## Display count (per page, from the scan)
- PDF 230: 15 formula lines in the summary (the definition *119·01, γ −c ν = Λ, ·02, ·03, ·11, ·12, ·14, ·25, ·26,
  ·32, ·34, ·35, ·44, ·45, ·52), set as 7 `md`, each line its own `mrow` where a group of labelled lines runs on
  without prose between them.
- PDF 231: summary *119·54, ·541, ·61, ·62, ·64; then *119·01–·12 each a display, with the Dem. of ·12.
- PDF 232–235: one display per proposition and one per Dem., plus the equation in the remark after *119·31 (PDF 233).

## Judgments for the reviewer
- *119·04 (PDF 231): printed "*119 04", the point not visible; supplied.
- *119·531 (PDF 234): no full stop after the number; kept without it.
- *119·532 (PDF 235): first "D‘sm_{δ γ}" shows no comma (gap only); written δ, γ as everywhere else.
- *119·45 (PDF 234): after "⊃" the page shows a broken dot (two specks side by side on the base line); read as
  a single dot "⊃ .", the usual form. Does not look like ":".
- *119·43 Dem. line (1) (PDF 234): α of "Nc‘α" damaged; read α.
- Specks (no effect on meaning), recorded in comments: over "under" (PDF 231), over the last "+c" of *119·31 (1)
  and in its fourth line, over "line" in the following remark, over "Hp (1)" in *119·33 (PDF 233), under "≡" in
  *119·61 Dem. (PDF 235), after "(2)" in *119·64 Dem. (PDF 235), under the point of the chapter heading (PDF 230).
- "II T" in the prose (PDF 230, 231, 233) written "IIT", linked to `prefatory-statement-conv-iit`; "IT" to
  `prefatory-statement-conv-it`; "prefatory statement" linked to `prefatory-statement` (as star-110 does).
- Within the summary, "*119·25·26" (PDF 231) is left as printed text (one token naming two propositions); a
  comment names star-119-25 and star-119-26. "*119·64" in the remark after *119·27 is an `xref`.
- The cardinal sum of classes in *119·12, ·13, ·41, ·42, ·51 (ξ + β, (α + δ) + γ) is a plain "+" on the page
  (no suffix c), kept so.
- (Nc‘α −c Nc‘β)_α, (μ −c ν)_γ etc.: subscripted bracket (type-ambiguity notation of *65), written as a subscript.
- *119·41 Dem. (2) (PDF 233): "⊢ : Hp . ≡ . β sm (δ + γ)" as printed.

## Looks wrong in the original (kept as printed)
- Only the missing full stop after *119·531 (PDF 234). Nothing else found.

## Renumbered divisions
None.

## Conventions to add
- Cardinal subtraction −c: `-_{\mathrm{c}}` (as the prefatory statement already writes it).
- SM(δ, γ) of *119·54: `\mathrm{SM}\,(\delta, \gamma)`; sm_{δ,γ}: `\mathrm{sm}_{\delta, \gamma}`, as a relation
  `\mathrel{\mathrm{sm}_{\delta, \gamma}}` between terms (ζ sm_{δ,γ} η).
- The subscript of a bracketed formal number, (μ −c ν)_ξ, as an ordinary subscript.
