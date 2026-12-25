# Notes: *154. Relation-numbers of assigned types

Entry `star-154`, printed pages 329–333, PDF 365–369. File: `source/entries/star-154.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 365 369`) and each page image; manifest in
  `manifest.md`. The entry fills its five pages, from the heading at the top of PDF 365
  to the end of the proof of *154·9 at the foot of PDF 369 (*155 starts on PDF 370).
- Pass 2: prose from the OCR checked against zooms; every formula read from 300-dpi zooms,
  with 600–1200-dpi zooms for superscripts, subscripts, worn points and look-alike signs.
  Layout and markup follow the finished entries star-102 and star-125 (bold printed number
  at the start of each display, `xml:id` star-154-NNN, `<em>Dem.</em>`, proof steps as
  `\tag{n}`, an XREF comment after each display that cites outside the entry).
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays per page (page / file): PDF 365 8/8 (3 in the summary), 366 12/12, 367 14/14,
  368 12/12, 369 22/22.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 366, *154·13: the middle term is "∃! t‘C‘P ∩ Nc‘C‘Q". The last term has t₀‘C‘P, and
  step (1) of the proof has Cl‘t₀‘C‘P. It's printed clearly, with no subscript.
- PDF 367, *154·23: the last term is "NC (C‘P)“t‘C‘Q", with a capital C. Step (1) of the
  proof has "Nc (C‘P)“t‘C‘Q".
- PDF 368, *154·331: "⊢ . ∃! Nr (t¹¹‘ṡ‘t¹¹‘P)" has no "‘P" after the bracket, although
  *154·311 and *154·321 have one.

## Faint or worn marks (sensible reading kept, comment in the file)

- PDF 367, *154·242: the label is printed "*154 242" (the point is worn). PDF 367, *154·25:
  the citation is printed "[*106 53 ." and read as *106·53, which *154·251 cites.
- PDF 369: the points are worn in the labels *154·81, *154·86 and *154·9, and in the
  citation "[*102 73]" in the proof of *154·9. The full stop is missing after the label
  *154·84 and has been supplied.
- PDF 367, proof of *154·23: there is a dot over the N of "Nc" in the [*154·14.Transp]
  line, and a speck at the right. Both are read as specks.
- PDF 367, proof of *154·251: a stray mark stands above "(C‘P)". PDF 365, proof of *154·1:
  a speck stands before ⊃ in the [*33·265] line. PDF 369, *154·41: a speck stands before
  X_Z. PDF 366, prose: a dot stands above the comma after "P ↓ P". None of these is
  transcribed.
- PDF 369, prose: "propositionsof" is set with a hairline space. It is read as
  "propositions of".

## Judgments for the reviewer

- **The index of NR in *154·242** (PDF 365, in the summary; PDF 367, the proposition): a
  small mark between ι and P. At 1200 dpi it has a dot above a tail, so it is read as the
  raised semicolon, giving NR^{ι;P}(P). This agrees with step (2) of the proof,
  "I↾t‘C‘P ∈ t‘ι;P". The other possible reading is ι‘P.
- **The raised semicolon** of S;Q (PDF 365, 368), ι;P (PDF 366–368), ↓x;P (PDF 366) and
  x↓;P (PDF 368) is written `{;}`. The page prints both orders, "↓x;P" (PDF 366 prose,
  *154·322) and "x↓;P" (PDF 368 prose, *154·32, *154·33), and each is kept where it
  appears.
- **ι or t** has been settled on zooms each time: "t‘ι‘P" in the [*55·15] line and
  "t‘t‘P" in the [*63·61] line of *154·251 (PDF 367); "t₀‘ι“C‘P" in *154·242 and *154·31.
- **The dotted s** in *154·33 and *154·331 (PDF 368) is `\dot{s}`.
- **The relational inclusion** (a C with a dot inside; *154·1, *154·242) is
  `\mathrel{\dot{\subset}}`, as in star-113. A plain ⊂ is `\subset`.
- **The limited-domain sign** of I↾t‘C‘P (PDF 367) has its barb at the top right and is
  written `\upharpoonright`, as in star-125.
- **The superscript of t** in *154·261 is read as 2 (t²‘C‘Q), and t¹¹ is read as two
  ones, as in star-125.
- **References in prose.** *102 to *106 are `xref`s to the chapters. *102·73 is an `xref`
  to star-102-73, and *154·14 and *154·9 are `xref`s within this entry. *152·72 is still a
  placeholder target, so it has an XREF comment. Citations inside the mathematics are
  listed in XREF comments; the Volume I ones (*4, *13, *20, *33, *35, *37, *55, *63, *64,
  *65, *73) are marked "not in this book".

## Conventions to add

- `smor` is `\mathrm{smor}` (`\mathrel` between relations, a plain operand before “),
  with a subscript as in `\mathrm{smor}_{Y}`; with a bar it is `\overline{\mathrm{smor}}`.
- Rl, Nr, NR are `\mathrm{Rl}`, `\mathrm{Nr}`, `\mathrm{NR}`. The typically definite forms
  are `\mathrm{Nr}\,(X_Y)\descf Q` and `\mathrm{NR}^{Y}(X)`, parallel to star-102's
  `\mathrm{Nc}\,(\alpha_\beta)` and `\mathrm{NC}^{\beta}(\alpha)`.
- The raised semicolon of *150 (S;Q, ι;P) is `{;}`, an ordinary symbol with no
  punctuation space. No earlier entry had to choose a form for it.
- The dotted s (ṡ) is `\dot{s}`.

## Renumbered divisions

None.

## Unreadable

None.
