# Notes: *208. The correlation of series (star-208)

Printed pages 585–590, PDF 621–626. The entry starts at the heading at the top of PDF 621 and
ends at the foot of PDF 626; Section B (part5-section-b) begins on PDF 627.

## What was done

- Pass 1: read every page image with the OCR beside it. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-208.ptx` in the house style of star-200 and star-151.
  Each proposition is a display that starts with its bold printed number, with `xml:id`
  `star-208-NNN` and a `<!-- Original: *208·NNN -->` comment before it. Proofs are "*Dem.*"
  followed by a display of several rows: proof steps are `\tag{n}` and the bracketed margin
  citations are row labels before `&amp;`. I took the prose from the OCR and checked it against
  300-dpi zooms. All the mathematics comes from 286–300-dpi zooms, and I went to 600 dpi for
  the doubtful places listed below.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page (scan / file): PDF 621 4/4, 622 6/6, 623 12/12, 624 7/7,
  625 10/10, 626 9/9.
- Counts: 25 numbered propositions (*208·01 to *208·47), all with ids. Six of them are also
  restated in the summary as displays without ids.

## Looks wrong in the original (kept as printed)

- PDF 626, *208·44: the number is printed "*208·44" with no full stop after it (600 dpi).
  Kept without the stop.
- PDF 625, *208·3: only the two "max_P" carry the arrow, and the two "min_P" have none (600 dpi).
  In *208·14, ·22 and ·32 every min/max has an arrow. Kept as printed, with a comment. **A
  reviewer should check this one: it may be a printer's omission, and it changes the notation.**

## Faint or broken marks (kept at their sensible reading, commented in the source)

- PDF 621: a speck between "number" and "are" (OCR "number-are"). Read as "number are".
- PDF 621: the n of "certain" is damaged and looks like p (OCR "certaip"). Read as "certain".
- PDF 623, *208·111: the citation prints "*150·22 23" with no raised point between 22 and 23
  (600 dpi). Read as *150·22·23.
- PDF 623, *208·13: a speck after the number. Ignored.
- PDF 624, *208·22 Dem. line 2: a speck under the breve of S̆‘x. Ignored.
- PDF 625, *208·31, ·32 and *208·4 Dem.: specks, and a blotted bracket in "[*150·23]". Ignored.
- PDF 626, *208·45: a speck under "=". Ignored.
- PDF 626, *208·47 Dem. line 3: "⊢" followed by a speck and a stop. Read as "⊢ . (1)".

## Judgments for the reviewer

- ⋐ (S⁏P ⋐ P, P² ⋐ J, Q ⋐ P) is `\mathrel{\dot{\subset}}`, and the heavy ⊂ (D‘S ⊂ α,
  Cl ex‘C‘P ⊂ ..., Ɑ‘S ⊂ D‘S, Rl‘P ∩ Nr‘P ⊂ ι‘P) is `\subset`. I read each one on the zoom
  (PDF 621–626).
- P ⨡ D‘S (*208·11, ·2, ·21) is `\fieldlim`, and I ↾ C‘P / I ↾ α is `\upharpoonright`
  (PDF 621–626).
- min_P and max_P are `\mathrm{min}_P` and `\mathrm{max}_P`, with `\overrightarrow{...}_P`
  where the page prints an arrow. "Cl ex" is `\mathrm{Cl\,ex}` and "connex" is
  `\mathrm{connex}`. No finished entry has used these signs before.
- *208·461 (PDF 626) prints a dotted ∃̇ ! P, written `\dot{\exists}\,!\,`. Every other ∃ ! in
  the entry is plain.
- Breves: *208·12 prints S̆⁏S⁏P with the breve on the first S. *208·2 step (5) prints
  S⁏S̆⁏P with the breve on the second S. In *208·14 step (1) the P has a breve (P̆“). In
  *208·22 step (1) it has none (P“). Each was checked on its zoom, and both are consistent
  with the meaning.
- *208·42 in the summary (PDF 622) is printed as words plus a formula ("In the same
  circumstances, P smor P = ι‘(I↾C‘P)"). It is a display whose words are in `\text{}`.
- Propositions printed on two or three lines are a `md` with one `mrow` per line. The id goes
  on the first `mrow`, because the schema allows no `xml:id` on an `md` that holds `mrow`s.
- References: *124 is an `xref` to `star-124`. *208·NN in the prose are `xref`s to this
  entry's ids. *250 and *330 are marked "Volume III, not in this book". Citations inside the
  displays have XREF comments after the display: star-150, star-151, star-152, star-202 and
  star-205 for those in the book, and "Volume I, not in this book" for the rest.
- `\rsemi` is used for ⁏, following star-200. star-151 writes `{;}` instead.

## Renumbered divisions

None.

## Conventions to add

- ⋐ as `\mathrel{\dot{\subset}}` (as star-200 proposed).
- min_P and max_P as `\mathrm{min}_P` and `\mathrm{max}_P`, with `\overrightarrow{\mathrm{min}}_P`
  for the arrowed forms; "Cl ex" as `\mathrm{Cl\,ex}`; "connex" as `\mathrm{connex}`. *205,
  where min_P and max_P are defined, is not yet transcribed, so the book should fix these forms
  before it is.
- One form for ⁏ across the book: entries use both `\rsemi` and `{;}`.
