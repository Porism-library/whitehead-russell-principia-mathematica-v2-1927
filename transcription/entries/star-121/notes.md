# Notes: *121 Intervals (printed pp. 226–244, PDF 262–280)

## What was done
- Read the skill's SKILL.md, scans.md, pitfalls.md and the book's conventions.md. Followed the layout of
  the reviewed entry star-119: the summary is a titled `paragraphs` (`star-121-summary`). Each proposition
  is a display that starts with its bold printed number and has the `xml:id` star-121-NNN. Each proof is a
  `<em>Dem.</em>` paragraph with `mrow`s, the bracketed hint before the `&amp;`, and its steps tagged
  `\tag{n}`. A multi-line proposition carries its id on its first `mrow`.
- Took the prose from the OCR (`./scan pagetext`) and checked it against 300-dpi zooms. Read all the
  mathematics from 300-dpi zooms covering every band of all 19 pages; zoomed to 600 dpi for the doubtful
  marks on PDF 265 and 275.
- Page comments for pp. 226–244. The entry begins at the top of PDF 262 and ends at the foot of PDF 280.
  Neither page holds anything from *120 or *122.
- Added three macros to `source/main.ptx`: `\intoc` (`\mathrel{\dashv}`, P(x ⊣ y)), `\intco`
  (`\mathrel{\vdash}`, P(x ⊢ y)) and `\intoo` (`\mathrel{-}`, P(x − y)). The existing `\intcc` is used for
  P(x ⊢⊣ y), as the prefatory statement already uses it.
- One figure, the cycle on PDF 272, cropped as `assets/star-121-figure-1` (box 105,193,150,92 pt). It is set
  as a `figure` with an empty caption (the page prints none) and a description.
- `./scan validate`: clean; every reference has a target.

## Display count
Each proposition and definition is one `md`, and so is each Dem., with one `mrow` per printed line.
Proposition lines that run on without prose between them are separate `md`s, one per proposition, except
in the summary (PDF 264), where a run of labelled lines is one `md` with an `mrow` per line, as in star-119.
The displayed formulas in the prose are separate `md`s. I checked each page against the file:
- PDF 262: (1)/(2), the four interval signs (three `md`), and the four definitions (one `md`).
- PDF 263: P_ν Df, finid‘P Df, ν_P Df.
- PDF 264: ·302/·305/·31, ·321/·333/·35·351·352, ·47, ·481, ·601/·602/·634.
- PDF 265: ·7 in the summary; then ·01 to ·21 with the Dem. of ·21.
- PDF 266–280: one display per proposition and per Dem., plus the prose displays after *121·33 (PDF 269,
  three), before *121·4 (PDF 271, two), on PDF 272 (two) and after *121·52 (PDF 276, four).

## Judgments for the reviewer
- **Interval signs.** The printed bar-ended signs are written as follows: ⊢⊣ `\intcc`, ⊣ `\intoc`,
  ⊢ `\intco`, − `\intoo`. The definitions *121·01–·013 (PDF 265) confirm which sign is which: P(x ⊣ y)
  excludes x and includes y. `\intoc` and `\intco` are plain `\dashv`, `\vdash`, so their horizontal stroke
  is shorter than the printed one (typography).
- **Arrows over relation letters** (PDF 262 onward) cover the letter only, with the suffix after it, as
  printed: `\overleftarrow{P}_{\ast}`, `\overrightarrow{P}_{\mathrm{po}}`. The double arrow of *121·71–·72
  (PDF 280) is `\overleftrightarrow{R}_{\ast}`. The breve is `\breve{P}_{\nu -_{\mathrm{c}} 1}`.
- **B‘P** is written with an italic B, as printed (`B\descf P`). No other entry had fixed this.
- **α set heavier** (PDF 272, 273, 274: α = R(z ⊢⊣ z) − ι‘a, S = α↿R, z ∈ α). It looks bolder than the
  usual α; read as α (conventions). S = α↿R uses `\upharpoonleft`.
- **I ↾ C‘P** (PDF 263, 264, 267, 275): `I \upharpoonright C\descf P`.
- **R_po £ R*‘x** in *121·72 (PDF 280): the sign is the field-limiting sign, `\fieldlim`.
- **Dotted signs read on zooms:** ∃̇! (*121·272, ·273, ·324, ·325, ·327, ·501, ·635; PDF 266–278); Λ̇
  (*121·271, ·32 remark, ·502); ∩̇ (*121·325, PDF 268; ∃̇! P ∩̇ I, PDF 276); ∸ (P ∸ P², PDF 264); ṡ
  (ṡ‘finid‘P, PDF 264, 276, 277); ⊂̇ between relations (P_po ⊂̇ J, P_ν ⊂̇ P_po, P_0 ⊂̇ I↾C‘P).
- **A dot over a minus, PDF 275**, *121·48 Dem., first line: "R(x ⊢⊣ z) − R(x ⊢⊣ y)" shows a small dot
  above and to the right of the minus. I read it as the plain minus, as in the proposition and in line (2),
  since a dotted minus (relation difference) between two classes would not make sense. A comment in the
  file says what the page shows. **Reviewer: please confirm.**
- **Missing points in star numbers** (supplied, each with a comment):
  - "*121 305" in the summary (PDF 264)
  - "*121 251", "*121 252" (PDF 266)
  - "*121 306·307·11", "*121 12·121" (PDF 268)
  - "*121 11·32", "*121 332" (PDF 269)
  - "*113 671" (PDF 270)
  - "*121·43·432 433", "*121 45" (PDF 274)
  - "*120 7", "*121 45", "*91 341", "*120·13 47" (PDF 275)

  The PDF 275 "*120 7" is supplied as *120·7. Only a space shows between 120 and 7.
- **The figure** (PDF 272) stands in the middle of a sentence ("Hence [figure] in R(z ⊢⊣ z), z has ...").
  The paragraph is split around the figure, because a figure cannot stand inside a `p`.
- **Footnote** "* Cf. *122, below." (PDF 277) is attached to "progression" at the top of PDF 277, where its
  mark stands.
- **Substitution notation** (5)(z, y / y, z) on PDF 271, *90·112 (R̆ / R) on PDF 273 and (1)(y / w) on PDF 274
  are written as `\frac`.
- **References inside the text.** Prose references to this entry's propositions are xrefs. These include the
  ranges *121·4—·47, ·5—·52, ·6—·638 and ·7—·72, each as two xrefs. Pairs such as "*121·33·331" and
  "*121·632·633" stay as printed text, with a comment naming both targets. *204, *122 and the footnote's *122
  are xrefs to the whole entries. *122·35 and *122·38·381 have XREF comments. *96, *96·453, *96·33, *65·01
  and *91 are in Volume I; *301 is in Volume III.
- **Specks, no effect on meaning** (recorded in comments):
  - a dot over the x of "P(ẋ ⊢⊣ y)" (PDF 263)
  - a speck between "of" and "the process" (PDF 263)
  - under the "1" of *121·304 (PDF 267)
  - under the last ⊂ of *121·324 (1) and before "*33·241" (PDF 268)
  - over the "l" of "Cls" (PDF 271)
  - after the colon in *121·4 Dem. (PDF 272)
  - to the right of (2) in *121·433 Dem. (PDF 274)
  - a stray dot before Λ̇ in *121·502 Dem. (PDF 276)
  - over the ε of "ν_P ~ε D‘P" (PDF 278)
  - a faint speck above the dot after (∃ν) in *121·03 (PDF 265), read as a single dot
- **Worn letters:** the ε of "R ε 1" and the i of "induct" in *121·46; the a of "zR*a" in *121·43 and
  ·433 Dem.; the bracket of "(Cls → 1)" in *121·47 (PDF 274). Read in the evident way.
- The summary sentence "A similar result holds for (P_μ)_ν, which = P_{μ×cν} in the same circumstances"
  (PDF 264) ends without a full stop on the page; kept.

## Looks wrong in the original (kept as printed)
- PDF 262: "the class R*‘x" (with arrow) in a passage about P. Probably P*‘x, but R is printed.
- PDF 268, *121·321 Dem., third line: "zR*y" where the argument is about P. Printed R.
- The missing points listed above are lost type, not misprints; they are supplied.

## Renumbered divisions
None.

## Conventions to add
- Interval signs: P(x ⊢⊣ y) `\intcc`, P(x ⊣ y) `\intoc`, P(x ⊢ y) `\intco`, P(x − y) `\intoo` (macros in
  main.ptx). Write the space as `P\,(x \intcc y)`.
- Arrows and breves over a relation letter cover the letter only; the suffix follows:
  `\overleftarrow{P}_{\ast}\descf x`, `\overrightarrow{R}_{\mathrm{po}}`, `\overleftrightarrow{R}_{\ast}`,
  `\breve{P}_{\nu -_{\mathrm{c}} 1}`.
- Suffixes po and * of a relation: `P_{\mathrm{po}}`, `P_{\ast}`.
- B‘P (the first term) with an italic B: `B\descf P`. ν_P is `\nu_P`.
- NC induct, Cls induct: `\mathrm{NC}\,\mathrm{induct}`, `\mathrm{Cls}\,\mathrm{induct}`.
- finid‘P, fin‘P, Potid‘P, Pot‘P, s‘gen‘P are roman: `\mathrm{finid}\descf P` etc. The dotted s is
  `\dot{s}`.
- Dotted existence ∃̇! is `\dot{\exists} !\,`, dotted ∩ is `\mathbin{\dot{\cap}}` and dotted minus is
  `\mathbin{\dot{-}}`.
- A substitution in a proof, (5)(z, y over y, z), is written `(5) \frac{z, y}{y, z}`.
- Not-equal, printed as = with a stroke, is `\neq`.
