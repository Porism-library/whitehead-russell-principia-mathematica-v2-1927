# Notes: *234. Continuity of functions (PDF 760–778)

## What was done

- Read conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), the finished *217 entry
  for the house style and its review, and the book's macros. The house style is followed:
  each proposition is a display beginning with the bold printed number and carrying an
  `xml:id` (`star-234-462` for *234·462). Proof steps are `\tag{n}`. A bracketed reference
  stands left of the `&`. XREF comments follow each display that cites another entry.
- Pass 1: the OCR of all 19 pages, a look at each summary page, and the manifest.
- Pass 2: I transcribed every page from 300-dpi zooms in strips of four or five lines.
  Doubtful marks were zoomed at 600 dpi. Prose was taken from the OCR and checked against the
  image line by line.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- The entry has 103 numbered items (5 Df, 98 propositions), 40 demonstrations, one footnote,
  no figures. The manifest lists them by page.

## Readings a reviewer should check

- **The restriction sign in Q_* ⥏ Q‘a** (throughout, e.g. PDF 761 (D), 765 *234·03,
  774–777): a vertical stroke with a barb at the top and at the foot. Checked at 600 dpi on
  PDF 761 and written `\fieldlim`, as in *217. In *234·71 (PDF 778, twice) the sign has only
  a top barb and is written `\upharpoonright`.
- **Arrows**: arrows over a subscripted letter cover the whole letter
  (`\overrightarrow{P_{\mathrm{po}}}`, `\overleftarrow{Q_{\mathrm{cn}}}`, `\overleftarrow{Q_{\ast}}`).
  The arrow in *234·42 and ·421 covers "R(PQ)" (`\overrightarrow{R\,(PQ)}`, PDF 775, 600 dpi).
  The double arrow over Q‘a (PDF 764, 777) is `\overleftrightarrow{Q}`.
- **Intervals**: P(z − w) is `\intoo`, Q(y ⊢ a) is `\intco`, Q(y ⊢⊣ y′) is `\intcc`.
  *234·51 (summary PDF 764 and statement PDF 776) and *234·53 print (y ⊢⊣ a); their proofs
  print (y ⊢ a). This was checked at 600 dpi on PDF 764, and both are kept as printed.
- **max/min with and without arrows**: *234·182, ·2, ·201, ·21 and the summary print
  max/min/limax with an arrow. *234·203 (checked at 600 dpi), ·23, ·242 and later print them
  plain. Both are kept as printed.
- **P R̄_sc Q, P R̄_os Q, (P R̄ Q)_lmx‘α, (P R̄ Q)_sc‘α** (*233's notation): written
  `P\overline{R}_{\mathrm{sc}}Q`, `(P\overline{R}Q)_{\mathrm{lmx}}\descf\alpha`.
- **RQ_cn {P(z − w)}** and **R(Q_* ⥏ Q‘a)_cn(P_po‘w)**: written with `_{\mathrm{cn}}` as a
  subscript of Q or of the bracket, as printed.
- **P_po ∸ P_po²** (*234·107, PDF 766): the dotted minus is `\mathbin{\dot{-}}`. The dotted ∃!
  in *234·244 (PDF 772) is `\dot{\exists}!`.
- **Footnote** (PDF 760): "Chap. IV." The page prints the numeral in small capitals ("iv"),
  and I wrote it as capitals.

## Kept as printed (possible misprints, each confirmed on a zoom)

- *234·2, step (1) (PDF 770, 600 dpi): the second brace reads "{(C‘P − P̆R̄_sc Q) ∩ min_P‘(P̆R̄_sc Q)}",
  with ∩, where *234·181 would give ∪.
- *234·3 (PDF 773, 600 dpi): the arrow over Q_* points right. In *234·1 and *234·301 it
  points left.
- *234·329 (PDF 774, 600 dpi) and *234·439 (PDF 775): these numbers are printed so; they
  stand where ·323 and ·433 would be expected. *234·439 cites [*234·329]. The ids are
  `star-234-329` and `star-234-439`.
- *234·7 (PDF 778): it cites "[(*234·04)]", where the definition of P contin Q is *234·05.
- The proofs print "os(P, Q_* ⥏ Q‘a)" without a following ‘R in four places: the summary
  (PDF 763, "is a unit class"), *234·43 and *234·441 (PDF 775), and *234·521 (PDF 776).
- *234·26 (PDF 772): "sc (PQ)‘R" and "sc (P̆Q)‘R" lack the comma of "sc (P, Q)‘R".
- *234·111, step (2) (PDF 766): "⊢ : Hp . ⊃ . sc(P̆, Q)‘R", without "x ∈".
- *234·101, ·107, ·111 (PDF 765–767): RQ_cn is followed by P_po‘w with or without
  brackets, as printed.

## Faint or broken marks (each read at its sensible reading, with a comment in the source)

- PDF 761: specks over "a factor", after "(E)" and over the first P of (E).
- PDF 763: a speck over the comma in "os (P, Q_* ..." and one at the left of a line.
- PDF 764: "virtue", whose u is broken (OCR "virtile"), and a speck under the colon of the *234·64 display.
- PDF 765: the 0 of "*234·03" is broken. There are specks in the *234·101 proof and after
  "z" in step (1) of *234·104.
- PDF 766: specks over the x of step (3) of *234·107 and before the last P of *234·11.
- PDF 767: a speck under the dot in the last line of *234·12. There are specks in the *234·13
  proof and over the number of *234·131. In *234·14 the dot after "sc(P, Q)‘R" is low, like
  a comma.
- PDF 768: specks over the arrow in *234·161, and the star of [*202·103] is blotted.
- PDF 769: specks round the numbers of *234·174, ·175 and ·18.
- PDF 770: specks in the *234·182 proof.
- PDF 771: specks in the *234·21, ·23 and ·24 proofs.
- PDF 774: the closing bracket of "[*234·25" in *234·33 is not printed, and I supplied it.
  In *234·352 the dot before ⊃ is displaced, and the breve and bar of the second (P̆R̄Q) are
  broken.
- PDF 776: the ≡ and an inverted comma in *234·522 are faint.
- PDF 777–778: specks over the number of *234·56 and *234·71 and before "[*234·52·6]".

## References

- **Inside the entry**: every reference in the prose (summary and the paragraph on PDF 777)
  is an `xref` with `text="custom"`. References inside displays to the entry's own
  propositions are left as printed mathematics, as in *217.
- **To other entries**: an XREF comment after each display, e.g. `<!-- XREF: star-230, *230·211 -->`.
  The cited entries are *121, *200–*202, *204–*207, *211, *230, *231 and *233. *233·423 in the
  summary (PDF 760) has an XREF comment.
- **To Volume I** (*10–*96): XREF comments saying "Volume I, ..., not in this book".

## Renumbered divisions

None.

## Conventions to add

- **Two-barbed vs one-barbed restriction**: suggest that conventions.md say that Q_* ⥏ Q‘a
  (*233, *234) uses `\fieldlim`, while the one-barbed ↾ is `\upharpoonright`.
- **Notation of *230–*234**: suggest R̄ with a suffix as `\overline{R}_{\mathrm{sc}}`;
  Q_cn as `Q_{\mathrm{cn}}`; P contin Q (barred) as `\mathrel{\overline{\mathrm{contin}}}`;
  sc, os, ct, contin, lmx in roman with a thin space before the bracket
  (`\mathrm{sc}\,(P, Q)\descf R`).

## Display count

All mathematics set on its own line in the scan is an `md`: 170 `md` elements, counting the
summary's displays and every proposition and proof.
