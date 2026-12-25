# Notes: *205. Maximum and minimum points (entry star-205)

PDF pages 577–594, printed pages 541–558. Written in `source/entries/star-205.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) of all 18 pages and looked at each page image;
  manifest in `manifest.md`.
- Pass 2: transcribed page by page, from zooms (about 282 dpi) of each third of every
  page; doubtful marks rechecked at 600–800 dpi. Prose is from the OCR checked against the
  image; all mathematics is from the images. The layout follows the transcribed entries
  of this volume (star-186 and others): a `paragraphs` summary, then each proposition as a
  display that begins with its bold printed number, with `xml:id="star-205-NNN"`; proofs as
  `<em>Dem.</em>` followed by a display of `mrow`s, with marginal references in brackets in
  the left column and step numbers as `\tag{n}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 106 propositions with ids; 198 `md` displays in all; every page has a
  `<!-- page N (PDF M) -->` comment. I counted the displays page by page against the scan
  as I wrote each page.
- References: references to propositions of this entry are `xref`s, both in the summary
  prose and in the prose between propositions (in the mathematics they stay as text, the
  book's practice). References to *200–*204 and *150–*163 carry `<!-- XREF: star-NNN, ... -->`;
  references to Volume I (*1–*99) and Volume III (*250, *251, *257, *260, *261) are marked
  "not in this book".

## Kept as printed (each confirmed on a zoom)

- PDF 578: "min_P‘α = Λ̇ when α ∈ 1 . α ⊂ C‘P": the Λ has a dot over it, the same as in "P ⥏ α = Λ̇"
  just above, though min_P‘α is a class (600 dpi).
- PDF 581, *205·183, step (4): "min_P(ι‘x ∪ ι‘y) = y", with no inverted comma after min_P.
- PDF 583, *205·254: the arrow over "min" points **left** (every other class of minima has
  a right arrow), and "P ∸ P²" under its arrow has no brackets (600 dpi). Transcribed
  `\overleftarrow{\mathrm{min}}_P`.
- PDF 585, *205·35, step (1): the last implication is "⊃_x", where y is expected (700 dpi).
- PDF 586, *205·36: "p‘P_*“(α ∩ C‘P)", with no arrow over P_* (as printed in both the
  statement and the proof).
- PDF 587, *205·5, Dem.: "− P“β ⊂ − P“α" and "α − P“α", with no breves (430 dpi).
- PDF 591, *205·732: the proof writes α where the statement has γ.
- PDF 591, *205·742, step (1): "∃ ! min_P‘α − D‘P", with no arrow over min.
- PDF 592, *205·831: the last line has "min (P +→ z)“α" (double inverted comma) where the
  statement has ‘.
- PDF 592, *205·832, step (2): "(P̆“α ∪ ι‘z)", with a breve over P.

## Faint or broken marks read at their sensible reading (comment in the file)

- PDF 577: a blot over the o of "connection".
- PDF 581, *205·181 (1): a blot over the second ∪ (800 dpi), not a typeset dot. Plain ∪.
- PDF 583, *205·22: the e of "connex" is damaged.
- PDF 586: the last line ("⊢ . (3) . (5) . ⊃ ⊢ . Prop", end of the proof of *205·401) is
  cut through at the foot of the scan; read from the upper halves of the characters. The
  numbers (3) and (5) also follow from the proof.
- PDF 589, *205·601: a small mark like a comma after "P̆“α" before the bracket; left out.
- PDF 591: "Dem.." printed with two points; read as "Dem.".
- PDF 592, *205·82: a dot over the Q of "smor Q"; a speck, plain Q.

## Judgments for the reviewer

- "Thus min_P is a relation contained in ε" (PDF 577) and "min_P ↾ κ ⊂̇ ε" (PDF 585,
  *205·33 (2)): here ε is the membership relation used as a term, written `\epsilon`, not the
  sign `\in`. The same goes for ε_Δ (`\epsilon_{\Delta}`, as in star-115 and star-124).
- The sign in "B‘α ↿ P" (PDF 578, 579, 587) is `\upharpoonleft` (barb on the left at the
  top), as star-114 writes (R“γ) ↿ R. The sign in "P ⥏ α", "B‘P ⥏ α", "C‘P ⥏ α" is the field-limiting
  sign `\fieldlim`. "min_P ↾ κ" and "min_P ↾ Cl‘C‘Q" are `\upharpoonright`.
- For the triple inverted comma in "s‘P‘‘‘κ" (PDF 588, *205·56) I used `\tpldescf`. The book has two macros with
  the same definition (`\trdescf`, `\tpldescf`) and other entries use both.
- The substitution "*205·38 P̆/P" (PDF 586, *205·381) is `\frac{\breve{P}}{P}`.
- Where a proposition's statement runs onto a second printed line, or a bracketed
  reference stands on its own line under it, the display has an `mrow` for each printed line,
  and the `xml:id` is on the first `mrow` (star-186's practice).

## Renumbered divisions

None.

## Conventions to add

- Class of minima/maxima (min, max with an arrow over them): `\overrightarrow{\mathrm{min}}_P`,
  `\overrightarrow{\mathrm{max}}_P`; with a bracketed relation, `\overrightarrow{\mathrm{min}}\,(P_{\mathrm{po}})`.
  The relations themselves: `\mathrm{min}_P`, `\mathrm{max}_P`; as a relation between terms,
  `x \mathbin{\mathrm{min}_P} \alpha`.
- Class names of Part V: `\mathrm{Ser}`, `\mathrm{connex}`, `\mathrm{trans}`, `\mathrm{Rl}\descf J`.
- Arrow over a subscripted relation: `\overrightarrow{P_{\ast}}`, `\overleftarrow{P_{\mathrm{po}}}`
  (the arrow covers the subscript, as printed).
- The dotted existence sign ∃̇ ! P: `\dot{\exists}!\,`.
- Triple inverted comma: one of `\trdescf` / `\tpldescf` should be chosen for the book
  (this entry uses `\tpldescf`).
