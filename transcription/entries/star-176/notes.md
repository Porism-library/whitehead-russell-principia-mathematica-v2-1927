# Notes: *176. Exponentiation

Entry `star-176`, printed pages 444–455, PDF pages 480–491. The heading opens PDF 480; the entry
ends at the foot of PDF 491. *177 begins at the top of PDF 492.

## What was done

- Pass 1: read the OCR text and every page image; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/star-176.ptx`, following the finished star-171 and
  star-166. The summary is a `paragraphs` titled "Summary of *176" (PDF 480–483). It holds the figure and
  ends with the list of principal propositions, which are repeated as displays without ids. Each
  proposition is a display headed by its bold printed number, with xml:id `star-176-NNN`
  (51 propositions, *176·01 to *176·57). "Dem." is italic, followed by one aligned display with
  the margin references in the left column and the steps (1), (2), … as `\tag`s. All
  mathematics was read from 300–600 dpi zooms (900 dpi for one punctuation mark). Page comments
  are in for pages 444–455.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted against the page: PDF 480: 6, PDF 481: 12, PDF 482: 15 (3 in the prose plus 12
  summary propositions), PDF 483: 5 summary propositions, then every proposition and every Dem.
  of PDF 483–491 as a display. They agree.
- No macros added. Existing ones reused: `\ddown`, `\rsemi`, `\relsum`, `\descf`, `\pldescf`,
  `\convdom`.
- Figure: PDF 480, the unlabelled diagram of two rows of dots, cropped with
  `./scan crop 480 228 281 99 56 1` → `assets/star-176-figure-1.{pdf,svg}`. It has an empty
  caption, as in star-116 and star-121, and is placed after the paragraph it stands beside.

## References

- *116·131 (prose, PDF 480) is an `xref` to `star-116-131`. *153 (whole entry) is an `xref` to
  `star-153`. *176·19 and *176·42 in the prose are `xref`s to this entry's ids.
- Prose references to *174·43, *162·35, *165·361, *172·3: printed words with an `XREF` comment
  (those entries are still placeholders). *261·64 is Volume III, not in this book.
- References inside the mathematics (margin references, "*176·1·11", etc.) are plain text. After
  each display that cites other entries there is one `XREF` comment listing them; star numbers
  below *100 are marked "Volume I, not in this book".

## Looks wrong in the original (zoomed at 600 dpi; kept as printed, with a comment in the source)

- PDF 484, *176·18 Dem. line (3): "Q = Λ" has a plain Λ. The statement and *176·151 have the dotted
  Λ̇ of the null relation.
- PDF 485, *176·21 Dem. line (1): "(Ŭ ‖ W) ↾ ṡ“C‘(R exp S)" has the breve over U. The statement and the
  line above have (U ‖ W̆).
- PDF 488, *176·43: the s of "s ↾ C‘Prod‘(P exp);S" (statement and proof) has no dot, where
  *176·18 has ṡ ↾ C‘(P exp Q).
- PDF 488, *176·43 Dem. line (7): "s ↾ C‘(P exp);S" lacks the "Prod‘" of the two lines above.
- PDF 488, *176·5 Dem.: the margin reference "*33·43.Hp]" has no opening bracket.
- PDF 490, *176·53 Dem.: "z ∈ C‘R . ⊃ . ꓷ‘M‘z = C‘Q" has no subscript z on ⊃. The lines around it have ⊃_z.
- PDF 490, *176·541 Dem., line before (3): "T = (P ↓„);Q ↓„ z . T′ = (P ↓„);Q ↓„ z′" has no dagger.
  The other lines have (P ↓„)†;Q ↓„ ;R.
- PDF 491, *176·55 Dem.: "(∃R) . ꓷ‘R = C‘Q ↓„ z . ꓷ‘R = C‘Q ↓„ w" has the reversed D in both clauses.
  One would expect D‘R in the first.
- PDF 482/483 summary *176·34, and PDF 486 *176·34 statement: "B‘(P exp Q)", "B‘(P^Q)" are printed
  without arrows, while the proof has the arrowed B. The same holds in *176·31 Dem. for "B ↾ C‘P ↓„ ;Q"
  and "B_Δ‘C‘P ↓„ ;Q". All are transcribed as printed.

## Unreadable / supplied

- PDF 487, *176·42: the Q of the exponent in "P^{Q ⤉ R}" is not printed. There is an empty space before
  ⤉R, with no trace of ink at 600 dpi. It is supplied from the same proposition in the summary
  (PDF 483) and from line (3) of the proof, and an `UNREADABLE` comment marks it. **Reviewer: confirm
  that supplying it is wanted.** The alternative is a blank exponent.

## Faint or broken marks (sensible reading kept, comment in source)

- PDF 491, last line: the final mark of "…law of exponentiation" is a point with a small tail,
  between a full stop and a comma (900 dpi). It is read as the full stop that ends the entry. The OCR reads ",".
- PDF 483: a speck after "We have" (no colon printed); not transcribed.
- PDF 491, *176·57 Dem. line (2): a speck under the e of "exp"; not transcribed.

## Judgments for the reviewer

- The relation P^Q of *176·02 is "ṡ;(P exp Q)" (PDF 480, 483): the dotted s followed by the relative-product
  semicolon, written `\dot{s} \rsemi (P \exp Q)`.
- "P ↓„ ;Q" (arrow with ditto marks beneath, then the semicolon) is `P \ddown \rsemi Q`, as star-166
  writes Σ‘P ↓„ ;Q. Arrows without ditto marks (x ↓ y, ↓ y“C‘P, (B‘P) ↓ “C‘Q in *176·34) are plain
  `\downarrow`. Each arrow was checked for the marks on the zooms.
- "Prod;(P ↓„)†;Q ↓„ ;R" is `\mathrm{Prod} \rsemi (P \ddown){\dagger} \rsemi Q \ddown \rsemi R`. "T†;…" is
  `T{\dagger} \rsemi …`, and "†Q;M;R" is `{\dagger}Q \rsemi M \rsemi R`.
- "smor smor" (double likeness, *164) is `\mathrel{\mathrm{smor}\,\mathrm{smor}}`, and the barred pair is
  `\mathrel{\overline{\mathrm{smor}}\,\overline{\mathrm{smor}}}`. "sm" with a bar (*176·18 Dem.) is
  `\overline{\mathrm{sm}}`.
- The dotted inclusion (R ⋐ J, P ⋐ Q, S ⋐ J) is `\mathrel{\dot{\subset}}`, as star-151, star-166, star-171.
- The ∃ was read on each zoom. The dotted ∃̇! is used before relations (Q, R, P, P exp Q, P^Q,
  Π‘P ↓„ ;Q, Q ↓„ z). The plain ∃! is used before classes (D‘M‘z ∩ D‘M‘w, B‘(P exp Q) in *176·33,
  C‘P‘z ∩ C‘P‘z′, C‘Prod‘… in *176·55).
- The cups in "ι‘a1 ↑ (ι‘b1 ∪ ι‘b2 ∪ ι‘b3) ⊍ ι‘a2 ↑ ι‘b4" (PDF 480) are plain inside the bracket and
  dotted outside. The two following lines also have the dotted cup.
- Breves: "B‘Q̆" (PDF 480), "ῐ‘(μ ∩ ↓ y“C‘P)" (the converse of ι, *176·12 Dem., PDF 483), "(S ‖ T̆)_ε",
  "(U ‖ W̆)_ε". The ε subscript is `_{\epsilon}`, as star-171 and star-116 write T_ε.
- "{|(Cnv‘ ↓ z)}_ε" (PDF 482, 490) is written `\{|(\mathrm{Cnv}\descf {\downarrow}\, z)\}_{\epsilon}`, as
  printed. In *176·54 Dem. line before (3) it is printed without the ε. "ṡ | C ↾ …" (*176·4) is
  `\dot{s} \mathbin{|} C \upharpoonright …`.
- "T‘ ↓ (M‘z)‘u" (*176·502 Dem., PDF 489) is transcribed as printed: `T\descf {\downarrow}\,(M\descf z)\descf u`.
- "M = Ẑẑ[…]" (*176·54) is `\hat{Z}\hat{z}\, […]`. "T = x̂X̂{…}" (*176·5) is `\hat{x}\hat{X}\,\{…\}`.
- The substitution signs "*176·41 (P ↓„)/P" (PDF 487) and the two-part one in *176·55 Dem. (PDF 491)
  are `\dfrac`. The second has a dashed bar in print.
- "Rel³ arithm" (*176·43 Dem. (4), *176·541) has a superscript 3, and "Rel² excl" a 2.
- *176·21 and *176·311·32·321 in the summary are worded propositions. They are displays with the words in
  `\text{}`, the bold number first, as the page sets them.
- "Belegungen" (PDF 480) is printed in roman between double quotes, with the comma inside: `<q>Belegungen,</q>`.

## Renumbered divisions

None.

## Conventions to add

- "P ↓„ ;Q" (the arrow of *165 with ditto marks beneath) is `P \ddown \rsemi Q`. "ṡ;R" is `\dot{s} \rsemi R`.
- "smor smor" is `\mathrel{\mathrm{smor}\,\mathrm{smor}}` (barred: each smor overlined).
- The dotted ∃ (∃̇!) is `\dot{\exists}!\,`, and the plain one `\exists!\,`.
- The converse of ι, printed with a breve, is `\breve{\iota}`.
