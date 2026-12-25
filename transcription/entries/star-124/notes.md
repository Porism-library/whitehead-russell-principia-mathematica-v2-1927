# Notes: *124. Reflexive classes and cardinals (star-124)

PDF 306–316, printed 270–280. File: `source/entries/star-124.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against 300-dpi zooms of every paragraph; every formula read from
  zooms (`zoom/` holds them, p306a … p316c). Markup follows the finished entries star-100, star-101,
  star-115, star-117: each proposition a display beginning `{\ast}\mathbf{124{\cdot}NN}.\quad`, with
  `xml:id` star-124-NN and an `<!-- Original: -->` comment; proofs as `<em>Dem.</em>` plus a
  multi-line `md`, citation brackets in the first column, proof steps as `\tag{n}`.
- References to *124 propositions in prose are `xref text="custom"`; references to other entries'
  propositions are printed text plus `<!-- XREF: star-NNN, *NNN·xx -->`; Volume I numbers are marked
  "(Volume I, not in this book)". Citations inside displays are listed in one XREF comment after
  each display.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (PDF 306: 3; 307: 7 in the summary; 308–316:
  every proposition, proof and unnumbered display has its own `md`).

## Judgments for the reviewer

- PDF 308, 309, 313, 314: the B and R with an arrow over them are written `\overrightarrow{B}\descf R`,
  `\overrightarrow{R}_{\mathrm{po}}`, `\overrightarrow{R}_{\ast}`. On PDF 309 (*124·17 Dem.) the
  arrow over R_* points **left**: `\overleftarrow{R}_{\ast}`. In each case the arrow covers only the R,
  with the subscript outside it.
- PDF 308 *124·14 Dem.: the relation sum R ∪̇ S has a dot over the cup (`\dot{\cup}`). The class sums
  ρ ∪ σ, D‘R ∪ σ have no dot.
- PDF 309 *124·151, PDF 310–311: ≥ and ≤ are printed with a slanted lower bar, so `\geqslant`/`\leqslant`
  (conventions). < in *124·3 and *124·33 has no bar.
- PDF 311 *124·28 Dem.: "ρ ∈ t‘σ" uses a Latin italic t (the type of σ, *63), not ι.
- PDF 313–314: the not-equal sign is printed as ‡ and is written `\neq` (as in star-115 and star-118).
- PDF 315 *124·57 and PDF 316: the exponent is read as 2^{2^μ} (a small 2 with a smaller μ above it).
  The 300-dpi zoom shows it clearly. A 600-dpi zoom gave no more detail.
- PDF 316: the definitions of NC med and Cls med form one two-line display, aligned at = and Df as printed.
  The words "whence" in the left margin stand as prose between displays.
- `xml:id="star-124-remarks"` marks the closing remarks (PDF 316) that the summary refers to ("see the
  remarks at the end of this number", PDF 307). The summary leaves those words as printed and does not link them.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 306: a speck after "a" in "call a reflexive class".
- PDF 307: a speck before "taken" ("is ·taken away").
- PDF 308: "*124 01" has no visible raised point. In *124·14 Dem., the final dot of the "[Hp.*13·12]" line
  is printed high, like a turned comma.
- PDF 308: "[*123·12 . *124 1]" in *124·12, with the point of the second number not visible.
- PDF 309: *124·16 Dem., a raised dot before "(∃R, σ)" at the start of the second line. It is not
  transcribed, since the line before already ends "≡ .".
- PDF 309: "*124·18、", the full stop after the number is broken.
- PDF 309: *124·182 is printed "ρ −.σ sm ρ", with a dot after the minus sign. It is transcribed as ρ − σ sm ρ,
  the same expression as in the first clause.
- PDF 311: a dot in the margin before "[*13·195]" in *124·29 Dem.
- PDF 312: "*124 512", with the point not visible. In *124·51 Dem. the comma of "μ, ν" looks like a semicolon.
- PDF 314: a speck before the tag (1) in *124·536 Dem.
- PDF 316: the left edge of the scan cuts off part of the star of "*124·61", the ⊢ at the start of Dem. lines
  (1) and (2) and of the last line, and the opening bracket of "[(1)]". These are supplied. In line (1)
  the second "Cl" is printed with a damaged C, like "Gl".

## Looks wrong in the original

Nothing confirmed as a true misprint.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- Arrowed relation letters of *32/*93 (B‘R, R‘x with an arrow): `\overrightarrow{B}`,
  `\overrightarrow{R}_{\mathrm{po}}`, `\overrightarrow{R}_{\ast}`, and `\overleftarrow{...}` for a
  left arrow, with the arrow over the letter only and the subscript outside it.
- The dotted sum of relations R ∪̇ S: `\mathbin{\dot{\cup}}`.
- Two-word class names (Cls refl, NC induct, NC mult, Cls ex² excl, Infin ax): upright, joined by a
  thin space: `\mathrm{Cls}\,\mathrm{refl}`, `\mathrm{Cls}\,\mathrm{ex}^2\,\mathrm{excl}`.
- `1 \rightarrow 1` for the class of one-one relations.
