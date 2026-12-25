# Notes: *213. Sectional relations (star-213)

Printed pp. 644–658, PDF 680–694. Written to `source/entries/star-213.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, and *208 (star-208.ptx)
  and its review as the model for the book's markup of propositions, proofs and references.
- Pass 1: manifest (`manifest.md`).
- Pass 2: every page read from its image, in 300-dpi strips, with 600–1200 dpi zooms
  wherever a glyph, a subscript or a label was in doubt; prose checked against the OCR.
  The summary is a `paragraphs` block; each proposition is a display whose first words are
  its bold printed number, with `xml:id` `star-213-NNN` (74 propositions, every printed
  number from *213·01 to *213·58). Proofs are `<em>Dem.</em>` followed by a display of
  `mrow`s, justifications in brackets set before the alignment point, step numbers as
  `\tag{n}`. A page comment marks each of the 15 printed pages.
- Pass 3: `./scan validate` is clean; every reference has its target.

## References

- References to *213's own propositions in the prose are `xref`s with `text="custom"`;
  inside mathematics they stay as text (as in *208).
- References to other entries of this book (*150, *151, *160, *161, *180, *181, *200, *202,
  *204, *210, *211, *212) are XREF comments after the display, `<!-- XREF: star-211, *211·1 -->`.
- References to Volume I (*5–*91) are XREF comments "Volume I, not in this book".

## Judgments a reviewer should check

1. **ς (PDF 680 and throughout).** The subscript of P_ς, Q_ς, R_ς and the sign of the
   series of sections ς‘P_* are the same final-sigma-shaped letter (600 dpi, PDF 680, prose
   "P_ς" and "ς‘P_*"). At 300 dpi the subscript can look like a Latin italic s; the 590-dpi
   zoom of the prose shows the descending tail. Written `\varsigma` everywhere.
2. **Reversed D (PDF 680, 681, …).** The glyph in "P⨡ꓷ‘P +→ P" (PDF 680) and "ꓷ‘P_ς"
   (PDF 681) is a bowl at the left with a stem at the right (800 dpi): the reversed D of the
   converse domain, `\convdom`.
3. **↾ against ⨡.** "(P⨡)↾C‘{…}" (summary, PDF 680) and "(P⨡)↾(sect‘P − ι‘Λ)" (*213·151,
   PDF 684, 900 dpi) have a stroke barbed at the top only: `\upharpoonright`. "(P⨣)⨡C‘Q_ς"
   (*213·561, PDF 693, 900 dpi) has barbs at top and foot: `\fieldlim`.
4. **"P⨡;" and "P⨣;"**: the raised semicolon after the sign is written `\rsemi`
   (P \fieldlim \rsemi …, P \relsum \rsemi Q_ς). "(C‘P ∪)“(…)" and "(P⨣“)ꓷ‘Q_ς" are
   written as printed with `\pldescf`.
5. **Dotted inclusion.** Every "⋐" (P_po ⋐ J, Q ⋐ R, R_ς ⋐ P_ς⨡C‘R_ς, P⨡α ⋐ P⨡β) is
   `\mathrel{\dot{\subset}}`, as in *208; plain ⊂ between classes stays `\subset`.
6. **"whenever P exists" (PDF 680, summary)** — printed so, with nothing over the P (700 dpi).
7. **Damaged letters in the prose (PDF 680):** "in this" (n broken, OCR "ird") and "if P_po"
   (f broken, OCR "ir") are read as "in" and "if", with comments.
8. **Missing raised points read as present:** "*40 69" (PDF 687, *213·18 Dem. (4)) read as
   *40·69; label "*213 25." (PDF 689) read as *213·25; label "*213·161" with a damaged point
   (PDF 685). The superscript-height subscript of "Nr‘Q_ς" in *213·58 Dem. (1) (PDF 694) is
   read as the subscript.
9. **Specks** (on labels, beside tags, before "Dem.") are ignored, each with a comment; one
   colon with an extra speck (PDF 687, last line of *213·18 Dem.) is read as ":".

## What looks wrong in the original (kept as printed)

- PDF 681, summary: the quotation of *213·243 is labelled "*218 243." — a full 8 and no
  raised point (600 and 1000 dpi). Kept as printed, `{\ast}\mathbf{218\;243}`.
- PDF 682, *213·122–·124: "ς‘P" without the asterisk (as against ς‘P_* in *213·121 and
  elsewhere); and in *213·122 "B‘(ς‘P)⨡(−ι‘Λ) = ι‘B‘P" with no arrow on either B. Kept.
- PDF 683, *213·132 (and *213·144, PDF 684): "ι‘ι‘B‘P" with no arrow on B. Kept.
- PDF 686, *213·163 Dem. (1): "C‘P = ꓷ‘P_ς", with a blank space after C‘P where a subscript
  ς may have dropped out (600 dpi). Kept as printed.
- PDF 692, *213·54 Dem.: "Q = P⨡β" in the first alternative after [*213·531] (S expected);
  "β ε sect‘Q" in the third and fourth alternatives (γ expected); and "R (P⨣;Q) S" with no
  subscript on Q. All confirmed at 600–700 dpi and kept.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- The final-sigma letter of *212–*213 (ς‘P_*, P_ς, Q_ς): `\varsigma`.
- Dotted inclusion of relations ⋐: `\mathrel{\dot{\subset}}` (already used in *208).
- Barred = (≠): `\neq` (already used in *208).
- Dotted minus ∸ (R ∸ Q): `\mathbin{\dot{-}}`.
- The domain-limiting sign ↾ (stroke barbed at the top only), distinct from ⨡ (`\fieldlim`):
  `\upharpoonright`.
- The relation "P⨡" followed by the raised semicolon: `P \fieldlim \rsemi …`.

## Macros

None added to `main.ptx`.
