# Notes: *116. Exponentiation (star-116)

PDF pages 174–200, printed pages 138–164. File: `source/entries/star-116.ptx`.
The entry begins at the heading "*116. EXPONENTIATION" at the top of PDF 174 and runs to the foot of
PDF 200 (*117 begins on PDF 201).

## What was done

- Pass 1: OCR text of every page (`./scan pagetext 174 200`) read beside the page images; manifest in
  `manifest.md` (list of all numbered items, notation, figure).
- Pass 2: prose from the OCR checked against 300-dpi zooms of every page (three or four strips per
  page); all mathematics read from those zooms, with 600-dpi zooms wherever a sign, point or
  superscript was in doubt. House style follows star-110 and star-111: each proposition is a display
  starting `{\ast}\mathbf{116{\cdot}NN}.`, `xml:id` star-116-NN on the `md` (on the first `mrow` when
  the proposition takes several lines); proofs are `<em>Dem.</em>` and an `md` with one `mrow` per
  printed line, citations in brackets before the `&amp;`, step numbers `\tag{n}`. Citations inside
  the mathematics are followed by `<!-- XREF: ... -->` comments (entry id and printed number for
  targets in this book; "Volume I, not in this book" for *1–*99). References in prose to *116
  propositions are `xref`s with `text="custom"`; to whole entries (*113, *150) `xref`s to the
  chapter id; to propositions of other entries the printed words plus an XREF comment.
- The summary (PDF 174–176) is a titled `paragraphs` (as in star-111); its restatements of
  propositions (*116·36, ·152, ·18, ·19, ·203, ·25, ·301, ·311, ·321, ·331, ·34, ·52, ·55, ·63, ·661,
  ·72) are displays with the bold number and no `xml:id`.
- The figure on PDF 183 is cropped as `assets/star-116-figure-1` (no caption printed; `<caption/>`),
  with a description.
- Page comments `<!-- page N (PDF M) -->` at each of the 27 printed pages.
- Pass 3: `./scan validate` is clean; every reference has its target. 130 `xml:id`s for
  numbered items: 4 definitions (*116·01–·04) and 126 propositions, the same list as the manifest.

## Macros added to main.ptx

- `\newcommand{\dnarr}{\mathord{\underset{,,}{\downarrow}}}`: the down arrow with a double comma
  beneath, α ↓,, “β (relational form of the couple arrow, *38 notation), used throughout.
- `\newcommand{\dnbar}{\mathord{\underline{\downarrow}}}`: a down arrow standing on a bar (⤓), printed
  in (α ↑ β) ⤓ “β (*116·13 Dem., PDF 177) and ε ⤓ β (*116·658–·66, PDF 195).

## Conventions to add

- α ↓,, “β: `\dnarr` (above). Bare "↓ y" (the function) is `{\downarrow}\, y`; the couple x ↓ y is
  `x \downarrow y`.
- ⤓ (arrow on a bar): `\dnbar` (above).
- R† (R ∥ R̆, *116·529): `R{\dagger}`; R ∥ S: `R \parallel S`.
- ϖ (pi variant, the third cardinal of the formal laws): `\varpi`.
- Cardinal product and sum signs: `\times_{\mathrm{c}}`, `+_{\mathrm{c}}` (as star-110).
- The relational forms "|R" and "↾γ" standing alone: `{\mid}(\mathrm{Cnv}\descf{\downarrow}\, z)`,
  `{\upharpoonright}\,\gamma`.
- Arrows over a relation letter: `\overrightarrow{T}`, `\overleftarrow{R}`.
- α ↿ R ↾ β: `\upharpoonleft` and `\upharpoonright` (PDF 189, *116·53 Dem. (2)), as star-111 proposed.
- Dotted inclusion of relations (R Ɛ α ↑ β): `\dot{\subset}`, as star-111.
- Substitution signs (*116·41 M“κ/λ etc.): `\frac{...}{...}`, as star-110/111.
- ΠNc, ΣNc: `\Pi\mathrm{Nc}`, `\Sigma\mathrm{Nc}`; Cl excl‘μ: `\mathrm{Cl\,excl}`; Cls³ arithm:
  `\mathrm{Cls}^3\,\mathrm{arithm}`.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed)

- PDF 180, *116·27: "(∃α β)" with no comma between α and β (600 dpi).
- PDF 183, prose: "We prove, in *116·41, that T⃗“γ, the class of rows, ..." where the preceding
  paragraph says T⃗“γ represents the columns and D“λ the rows. Kept as printed.
- PDF 184, *116·4 Dem., step before (2): "P = R ↓ z = Q ↓ w", where S ↓ w is expected (600 dpi).
- PDF 195, *116·659: no assertion sign after the number ("*116·659. T = ν̂μ̂ ..."), checked at 600 dpi.
- PDF 195, *116·661: the exponent is printed "ΣN" (600 dpi); the summary (PDF 176) has ΣNc‘κ.
- PDF 176, summary: "ΠNc‘exp γ“κ" without parentheses round "exp γ" (*116·68 itself, PDF 197, has
  (exp γ)).

## Faint or broken marks (sensible reading kept, comment in the file)

- Star numbers printed without a visible point, written with it: *116 52 (PDF 176), *115 51 (175),
  *73 611·44, *35 83 (177), *116 18 (178, 179), *116 182 (179), *116 26 (180), (*116 04), *116 205
  (181), *116 271 (182), *113 611, (*110 01) (188), *43 301, *30 37 (192), *113 27 (193), *37 6,
  *13 195·172 (196), *116 675, Hp *116 674, *114 51, *73 03, *40 38, *38 2, *116·672 675,
  *116·673 676 (197), *116 181 (198), *116 71 (198), *71 16, *116 712 (199), *116·712·713 715,
  *116 901 (200); Hp *116 412 (186).
- PDF 174 and 188: the plus of ν +c ϖ in an exponent shows only its upright stroke.
- PDF 174: the closing quotation mark after "β," is a single mark; written as a `q` pair.
- PDF 182, *116·36 Dem.: the first assertion sign is damaged.
- PDF 187, *116·45 Dem.: step labels "(1" and "(2" lack their closing parentheses; PDF 198 *116·68
  Dem.: the label (4) has a broken left parenthesis.
- PDF 189, *116·531: "Dem" without its full stop; PDF 189, *116·53 Dem. (3): the Δ of ε_Δ is faint.
- Stray specks not transcribed: PDF 179 (left of (2) in *116·183 Dem.), 193 (above ϖ in *116·64),
  199 (beside "Dem." of *116·715), 200 (above α in *116·72 and *116·901).
- PDF 193, *116·63 Dem. (2): the × of the exponent is faint.

## Judgments for the reviewer

- PDF 177 and 195: the arrow standing on a bar (⤓) is read as a sign distinct from ↓,, (it stands
  beside ↓,, in consecutive lines of *116·13 Dem.); transcribed `\dnbar` (`\underline{\downarrow}`),
  an approximation of the printed glyph. A reviewer may know the sign's PM name (*85·5 ff.).
- PDF 175, 178: "Cnv‘‘‘β ↓,, “α" (*116·16 and the summary) is read as three inverted commas
  (`\trdescf`), from the 600-dpi zoom.
- PDF 194, *116·653: "Cls² arithm" (600 dpi), though *116·6 and *116·67 have Cls³ arithm; kept.
- PDF 198, *116·68 Dem.: ι‘Λ̇ with a dot over Λ (null relation), 600 dpi.
- PDF 200: *116·91 "t₀₀‘α" (the subscript is two small zeros), *116·92 "t₀¹‘α" and "t¹¹‘α", read at
  600 dpi.
- The subscript ε of T_ε, (R ∥ S̆)_ε, U_ε and ε_Δ is written `\epsilon`, membership `\in`, as in
  star-111.
- "Dem." standing on the same line as the first step (PDF 181, 189) is set as a separate paragraph
  before the display, as elsewhere.
- PDF 183: the figure is printed inside the sentence "may be made clearer by the accompanying
  [figure] figure, in which ..."; the `figure` is placed after that paragraph.
- Spacing ("ex p", "Crp (S)") is typographic and not followed.

Nothing unreadable.
