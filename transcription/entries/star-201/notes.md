# Notes: *201. Transitive relations (star-201)

Printed pages 508-515, PDF 544-551. The entry starts at the heading at the top of PDF 544
and ends at the foot of PDF 551 ("This proposition is first used in *253·521."); *202
begins on PDF 552, so no page is shared with a neighbouring entry.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 544 551`) and every page image; manifest in
  `manifest.md` (44 propositions, the summary, no figures, no footnotes).
- Pass 2: transcribed into `source/entries/star-201.ptx`. Prose from the OCR checked
  against 300-dpi zooms of every paragraph; all mathematics read from the zooms (600 dpi
  for the restriction signs, the interval sign, the arrows of *201·6 (5), the reference
  of *201·5, the hypothesis of *201·66 and the faint dot groups on PDF 549).
  Structure follows the entries already reviewed (star-183): the summary is a titled
  `paragraphs` (`star-201-summary`); each proposition is a display with the bold
  printed number by hand and `xml:id` `star-201-NNN`; each "Dem." is an `<em>Dem.</em>`
  paragraph with an aligned `md` (bracketed references in the left column), proof-line
  labels as `\tag{N}`. A statement printed on two lines (with its "[Proof as in ...]"
  or its bracket on the second line, or broken after "⊃ .") is an `md` of two `mrow`s,
  the id on the first `mrow`.
- Pass 3: `./scan validate` is clean, every reference has its target.
- No macros added; no figures.

Displays per page (counted against the scan): PDF 544: 6 (the definition and five
propositions in the summary); 545: 16 (5 in the summary, 8 propositions, 3 Dem.);
546: 12; 547: 13; 548: 6; 549: 11; 550: 9; 551: 5. Each proposition and each Dem. is
one display; 44 propositions in all (8, 8, 7, 4, 8, 6, 3 on PDF 545-551).

## References

- In-entry references in prose are `xref`s to the proposition ids (text custom, the
  printed number). Ranges "*201·4—·42" are two `xref`s joined by `<mdash/>`; "*201·3·31"
  and "*201·6·61·62" are one `xref` per number.
- Whole entries: *200, *121, *122, *216 are `xref`s to `star-200`, `star-121`,
  `star-122`, `star-216`.
- Propositions of other entries of this volume (in prose and in the brackets of proofs):
  XREF comments (*200·4, *200·42, *200·22, *121·01, *121·32, *121·242, *121·321,
  *121·11, *121·26, *150·1, ·31, ·36, ·52, *151·1, *160·1, ·5, ·51, *161·1, *162·1,
  *163·11, ·12, *205·192, *206·24). Volume I (*96·421, *96·23) and Volume III
  (*253·521, twice) references in prose are marked "not in this book"; Volume I
  numbers inside proof brackets are left uncommented, as in the other entries.

## Readings a reviewer should check

- PDF 544, 547, 546: the sign in "P ⥏ α" (summary and *201·33) and in "Q ⥏ Ɑ‘S",
  "(P² ∪̇ Q²) ⥏ C‘P" (*201·21, *201·401) has a barb at the top and at the foot, so it
  is the field-limiting sign `\fieldlim`; in "I ↾ C‘P" (*201·18) it has one barb and
  is `\upharpoonright`.
- PDF 544-551: dotted against undotted signs. Relational inclusion (⊂ with a dot) is
  `\dot{\subset}` throughout; plain ⊂ in class inclusions (P→‘x ⊂ P→‘y, Rl‘I ⊂ trans,
  Nr‘P ⊂ trans, α ⊂ C‘P, ...). Cups between relations are dotted (*201·18, ·4, ·401,
  ·41, ·42), between classes undotted (*201·52, ·521, ·55, ·56, ·6, ·61, ·66). The cap
  in "P ∩̇ P̆ = Λ̇" (summary, *201·12) and "P² ∩̇ (C‘P ↑ ι‘x)" (*201·41 (3)) is dotted;
  the minus in "P ∸ P²" is dotted throughout; Λ is dotted in *201·3, the remark after
  *201·31, *201·12, ·41, ·64, ·65, the text on PDF 551 and the summary, undotted in C‘P ∩ C‘Q = Λ (*201·4, ·401) and
  P←‘x ∩ P→‘y = Λ (*201·6, ·61).
- PDF 550: the intervals of *201·6 and ·61 are "P(x ⊢⊣ y)" (closed, `\intcc`) and
  "P(x — y)" (open, `\intoo`), as in *121. Line (5) of *201·6 has a left arrow over
  the first P and a right arrow over the second (the arrows are faint; settled at
  600 dpi).
- PDF 551: in the hypothesis of *201·66, "E ! P‘x . P‘x ≠ x" and "(P‘x) P₁ x", the
  P has neither arrow nor breve (600 dpi); *201·661 has P̆‘y.
- PDF 549: "P→_*‘x" (*201·521, also on PDF 545): the arrow stands over the P only,
  written `\overrightarrow{P}_{\ast}`.

## Faint marks (kept at their sensible reading, with a comment in the file)

- PDF 544: a speck below the line after "be" in "as will be useful" (OCR "be,") is not
  a comma.
- PDF 548, *201·41 Dem.: the second dotted cup of the [*161·1] line ("∪·P") has its dot
  low and to the right; read as a dotted cup. In the [*35·432·82] line the ≡ has a
  speck above it; read as ≡.
- PDF 549, *201·521: a speck over the ι.
- PDF 549, *201·56 Dem.: faint specks above the dot in "⊢ . *37·2" and above the dot
  after "(α ∩ C‘P)" in the "⊢ :: Hp" line; both read as single dots.

## Looks wrong in the original (kept as printed)

- Nothing confirmed as a misprint. The bracket of *201·5 (PDF 548) reads
  "[*37·33·201]" at 600 dpi (i.e. *37·33 and *37·201); kept as printed.
- *201·201 (PDF 546) has the hypothesis "D‘Q ⊂ Ɑ‘S" where *201·2 has "Ɑ‘Q ⊂ Ɑ‘S";
  that is the difference between the two propositions, not an error, and is noted only
  because a reader may look for it.

## Judgments

- The summary's display of the definition keeps its "Df." with a full stop; *201·01
  prints "Df" without one.
- *201·212 follows "Hence" without a paragraph break; it is a display inside that
  paragraph.
- "likeness-transformations" is printed with a hyphen mid-line (PDF 546) and once
  broken at the hyphen at a line end; both kept hyphenated. "simplifica-tion" and
  "con-cerning" are joined.
- The heading's capitals are typography; the title is in ordinary case.

## Renumbered divisions

None.

## Conventions to add

- Field-limiting sign (barb at top and foot, *36) `\fieldlim` against the single-barbed
  `\upharpoonright` (*35): settled per glyph at 600 dpi (PDF 544, 546).
- Dotted relational union, intersection and difference as `\mathbin{\dot{\cup}}`,
  `\mathbin{\dot{\cap}}`, `\mathbin{\dot{-}}`; relational inclusion
  `\mathrel{\dot{\subset}}` (already the majority usage in the book).
