# Notes: *153. The relation-numbers 0_r, 2_r and 1_s (star-153)

Printed pages 324-328, PDF 360-364.  The entry runs from the heading at the top of PDF 360
to the end of *153·36 on PDF 364; the rest of PDF 364 is blank, and *154 begins on PDF 365.

## What was done

- Pass 1: read the five pages and the OCR; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against zooms; every formula read from zooms (263-300
  dpi for each block, 600-1200 dpi for dots on Λ, unions, breves, the t-superscript in
  *153·22, and doubtful citation numbers).  The markup follows star-101 (the finished model
  entry): the summary is a titled `paragraphs`; each proposition is an `md` with its bold
  printed number and an `xml:id` `star-153-NNN`; proofs are `<em>Dem.</em>` plus an `md` with
  one `mrow` per printed line, bracketed references to the left of `&`, steps `\tag{n}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, checked page by page: PDF 360, 3; PDF 361, 2 in the summary + 8
  propositions + 2 proofs; PDF 362, 13 propositions + 5 proofs + the display after
  *153·23; PDF 363, 13 propositions + 4 proofs; PDF 364, 6 propositions + 3 proofs.  The
  file has the same.

## Identifiers

`star-153-summary`; `star-153-01-summary` and `star-153-26-262-summary` for the two
propositions the summary displays; `star-153-01`, `-1`, `-101`, `-11`, `-111`, `-12`, `-13`,
`-14`, `-15`, `-16`, `-17`, `-18`, `-2`, `-201`, `-202`, `-203`, `-21`, `-211`, `-212`, `-22`,
`-23`, `-24`, `-25`, `-251`, `-26`, `-261`, `-262`, `-27`, `-28`, `-281`, `-3`, `-301`, `-31`,
`-311`, `-32`, `-33`, `-34`, `-341`, `-35`, `-36` for the propositions themselves.  A later
"*153·01" link should point to `star-153-01`, not to the copy in the summary.

## References

- Within the entry: the summary's citations (*153·11, ·24, ·32, ·18, ·212, ·36, ·301, ·12,
  ·34) are `xref`s.  Citations inside formulas cannot be links and are left as printed.
- Whole entries: *180, *101, *161, *181 are `xref`s to `star-180`, `star-101`, `star-161`,
  `star-181`.
- Inside other entries of this book (not yet linked): *151·1, ·11, ·13, ·32, ·63
  (star-151); *152·1, ·3, ·35, ·41, ·42, ·44, ·51, ·53, ·7 (star-152); *150·1, ·71
  (star-150); *113·123 (star-113); *101·4, ·34·35, ·35 (star-101); *204·48 (star-204).
  Each has an `XREF` comment after its display or in the text.
- Volume I (not in this book): *56, *54·411 in the prose, and many in the proofs, each
  listed in an `XREF` comment.

## Renumbered divisions

None.

## What looks wrong in the original (kept as printed)

- PDF 361, *153·13 and *153·14: the Λ in "Λ ∈ 0_r ∩ Rl‘R" and in "P = Λ" (the statement of
  *153·14) has no dot, checked at 600 dpi, although the proof of *153·14 ends "P = Λ̇" and
  *153·1, ·101, ·17 have the dot.  Possibly a dot lost in printing; kept undotted.
- PDF 361, proof of *153·14: the second line cites "[*152·1]" (checked at 600 dpi); *153·1
  is the proposition the step seems to need.  Kept.
- PDF 363, proof of *153·31, third line: "(x↓y);(y↓y) = x↓y | y↓x", checked at 600 dpi.
  It reads like the earlier line already applied; kept as printed.
- PDF 363, proof of *153·251: it ends "⊃ ⊢ . 2_r ≠ 0_r . 2_r ∩ 0_r = Λ" with no
  "⊃ ⊢ . Prop".  As printed.
- PDF 362, proof of *153·203: line (1) has "S ∈ 1 → Cls" twice, the later lines
  "S ∈ 1 → 1".  As printed.

## Judgments for the reviewer

1. **Title** (PDF 360): the heading prints "0_r, 2_r AND 1_s" with no comma before AND (the
   running heads agree); the title follows the heading, so it differs from the survey's
   "0r, 2r, and 1s".  The `shorttitle` (required by validation for a title with math) is
   "The relation-numbers 0r, 2r and 1s" in plain text.
2. **t″ in *153·22** (PDF 362): the t carries two small slanted strokes and then the
   inverted comma.  At 1200 dpi they look like primes, not upright digits, so the
   transcription has `t^{\prime\prime}\descf z`.  If PM's notation here is the t with
   superscript 11 of Volume I's *64, it should be `t^{11}`.  Please check.
3. **"individuals"** (PDF 361, last paragraph of the summary): the OCR reads "indjviduals",
   and the page shows a blot under the first i that makes it look like a j.  Read as a
   damaged i, so the text has "individuals", with a comment.
4. **Dotted unions**: every ∪ between ordinal couples (PDF 360, 361) has a dot inside, read
   at 600 dpi, and is written `\mathbin{\dot{\cup}}`.  The ∪ in *153·23 ("0_r ∪ 2_r", class
   union) has no dot, and is written `\cup`.
5. **Specks and blots not transcribed** (each with a comment): after "z ↓ z" (PDF 361); after
   "NR" in *153·111 (PDF 361); under *153·202 (PDF 362); on the bracket of *153·21 (PDF 362);
   after *153·251, before the ⊢ of *153·28, two in the proof of *153·311 (PDF 363); above the
   star in *153·33 (PDF 364).  The OCR's sideways line on PDF 362 is noise from the facing
   page.
6. **Bracketed references printed on their own line** under *153·17 and *153·27 (PDF 362,
   363) are set at the end of the display's single line: a display with an `xml:id` did not
   validate with `mrow`s here.  Layout only.

## Conventions to add

- Ordinal couple x↓y: `x \downarrow y`.  Relational sum (dotted cup): `\mathbin{\dot{\cup}}`.
  Relational addition sign of the summary (dotted +): `\dotplus`.  Dotted 2 (*153·3):
  `\dot{2}`.  Dotted existence sign (∃̇ !, *153·101, ·16): `\dot{\exists}!`.
- Relational transform S;P (*150): `S{;}P`, with braces so that no space is added around it.
- Converse breve: `\breve{C}`, `\breve{P}`, `\breve{\iota}` (ῐ‘D‘P in *153·281).
- Arrowed descriptive function: `\overrightarrow{B}`.  Barred smor (*153·31):
  `\mathrel{\overline{\mathrm{smor}}}`, like s̄m̄.
- Relation-number subscripts as plain subscripts: `0_r`, `2_r`, `1_s`, `\nu_r`.
- `1 \rightarrow 1`, `1 \rightarrow \mathrm{Cls}`; `\mathrm{Rl}\descf R`, `\mathrm{Rel}^2`, `\hat{R}`.

## Unreadable

None.
