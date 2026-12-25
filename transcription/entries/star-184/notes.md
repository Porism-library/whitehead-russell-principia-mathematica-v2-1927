# Notes: *184. The product of two relation-numbers

Printed pages 486–489, PDF 522–525. The entry fills these pages from the heading (top of
PDF 522) to the end of the proof of *184·5 (PDF 525, the rest of which is blank).

## What was done

- Pass 1: read the four page images and the OCR. Wrote `manifest.md`.
- Pass 2: wrote `source/entries/star-184.ptx`. Prose comes from the OCR, checked against the
  image. All the mathematics comes from 300-dpi zooms, with 600-dpi zooms for the sums of
  relations and the arrows on PDF 524 and line (5) on PDF 525. The structure follows
  star-166 and star-177. The summary is a titled `paragraphs`. Each proposition is a
  display that begins with its bold printed number and has the `xml:id` star-184-NNN,
  given only where the proposition appears in the main text (the summary repeats
  *184·01–03, ·33, ·35, ·41, ·42 and ·5, without ids). "Dem." is an `em` that opens the
  proof paragraph, and the proof steps are `\tag{n}`.
- Pass 3: `./scan validate` reports "validation: clean". Every reference has its target.
- Display count: PDF 522 has 17 displays (8 in the summary, 9 after the rule), PDF 523 has
  10, and PDF 524 has 9. The proof of *184·41 runs from PDF 524 onto PDF 525, and PDF 525
  adds 3 more. The file has the same counts. The page comment for PDF 525 sits between two
  `mrow`s of the *184·41 proof.
- No macros added. No figures.

## References

- References in prose are links: *113 and *166 link to the chapters star-113 and star-166,
  and *184·16, ·31 (twice) and ·4 link to their ids in this entry.
- References inside the mathematics cannot be links. Each display that cites outside this
  entry is followed by `<!-- XREF: ... -->` comments, naming star-150, 152, 153, 155, 162,
  165, 166, 180, 181, 183 and 113. *13·13 and *10·11·21·23 are in Volume I, which is not in
  this book.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 524, the last line of the proof of *184·34 prints "(Nr‘P ×̇ Nr‘Q) +̇ (Nr‘Q ×̇ Nr‘R)".
  The proposition has (Nr‘P ×̇ Nr‘R) as its first bracket.
- PDF 525, step (5) of the proof of *184·41 prints "(ν +̇ 1) ×̇ μ". The + has its dot but
  the 1 does not; everywhere else this entry prints 1̇.

## Faint marks (kept at the sensible reading, with a comment)

- PDF 525, proof of *184·5: "[*152 7.*113·25]" has no point printed in *152·7. Read as
  *152·7.
- PDF 523, proof of *184·31, step (4): there is a speck after "N₀R", before the dot. It is
  ignored.

## Judgments for the reviewer

- PDF 524, proof of *184·4: the arrow in Σ‘P ↓ ;(Λ ↓ ι‘x) and in (P ↓ Λ), (P ↓ ι‘x) has a
  dot and a comma (".,") under it on a 600-dpi zoom. I wrote it with the book's existing
  macro `\rdown` (`\underset{.,}{\downarrow}`). star-166 writes the same ditto-arrow of
  *166·01 as `\ddown` (",,"). If the book wants one form for this sign, `\ddown` is the
  other choice.
- The sum of two relations, printed as an arrow with a cross-bar (PDF 524, proofs of
  *184·34 and *184·4), is `\relsum`. The + in "Nr‘{(P + Q) × R}" (proof of *184·34) is
  printed as a plain +, and I wrote it as a plain +.
- "~ε" (y ~ε C‘Q, μ ~ε N₀R) is written `\mathrel{\sim\in}`.
- The summary's *184·01 is one display. In the main text it is broken into two lines,
  because it is too wide for one; the page prints it on one line. *184·1, *184·2 and
  *184·13 follow the page's own line breaks.
- The cardinal product ×_c (μ ×_c ν, C“μ ×_c C“ν) is `\times_{\mathrm{c}}`, as other
  entries write it.
- The relation-arithmetic signs ×̇ and +̇ are written `\mathbin{\dot{\times}}` and
  `\mathbin{\dot{+}}`, and the dotted one is `\dot{1}`. ϖ (the variable in *184·31, ·32,
  ·35) is `\varpi`.

## Renumbered divisions

None.

## Conventions to add

- Dotted relation-arithmetic signs: ×̇ as `\mathbin{\dot{\times}}`, +̇ as
  `\mathbin{\dot{+}}`, 1̇ as `\dot{1}`; 0_r, 2_r with a subscript r.
- ϖ as `\varpi`.
- ~ε as `\mathrel{\sim\in}`.
