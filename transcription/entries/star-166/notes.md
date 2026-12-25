# Notes: *166. The product of two relations

Printed pages 384–390, PDF 420–426. The entry runs from its heading at the top of PDF 420 to
*166·541 on PDF 426, after which that page is blank; Section C begins on PDF 427.

## What was done

- Pass 1: read every page image with the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed `source/entries/star-166.ptx`. Prose from the OCR checked against 300-dpi
  zooms; all mathematics from 300-dpi zooms of every display, and 600 dpi for single glyphs
  (the misprinted star numbers, arrows, dotted signs, the dagger). The layout follows the finished
  `star-161.ptx`: the bold printed number at the head of each display, ids `star-166-NNN`, proof
  steps as `\tag{n}`, references in the mathematics left as printed and followed by an `XREF` comment.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays on each page, counted against the file: 9 / 15 / 10 / 4 / 11 / 9 (+ the end of the
  *166·462 proof, carried over) / 10 (PDF 420–426). They agree.

## Macros added

None. Existing macros reused: `\ddown` for the arrow with ditto marks beneath (Σ‘P ↓„ ;Q,
P ↓„ y), `\relsum` for ⤉, `\plusrarr`/`\pluslarr` for the addition of a term, `\rsemi`, `\descf`,
`\pldescf`, `\convdom`.

## Conventions to add

- The dagger of "(P ↓„)†" (*166·44 Dem., PDF 424) is `\dagger`.
- N₀r (PDF 422) is `\mathrm{N}_0\mathrm{r}`; Rel² excl is `\mathrm{Rel}^2\,\mathrm{excl}`.
- The dotted inclusion ⊂ with a dot inside (PDF 422 "P ⋐ J"; PDF 425 *166·463, ·464 Dem.) is
  `\mathrel{\dot{\subset}}`, as star-113 proposed.

## Looks wrong in the original (zoomed; kept as printed, with a comment in the source)

- PDF 421, *166·16 Dem., the line headed [*93·103]: "(∃x, z) . x ∈ B‘P . y ∈ B‘Q . M = z ↓ x".
  The page prints y where the bound variable is z (600 dpi).
- PDF 423, *166·4 Dem.: "*116·111" (first line), "[*116·12 . *113·101]" and "[*13·22 . *116·113]".
  The propositions used are *166·111, ·12, ·113. Confirmed at 600 dpi. The XREF comment says
  "probably star-166".
- PDF 425, *166·472: the statement and line (2) of its proof end "R × (C‘P ↓ C‘Q)" with a
  downward arrow. Lines (1) and (3) have "C‘P ↑ C‘Q", and P ⤉ Q needs ↑. Both ↓ confirmed at 600 dpi.

## Faint or broken marks (sensible reading kept, comment in source)

- PDF 422, *166·4: "x. x′ ∈ C‘P": the mark after x shows as a point without a tail. It is read as
  the comma of the parallel "y, y′", "z, z′".
- Specks, not transcribed: PDF 421 above the "=" of "z = w" in *166·113; PDF 425 below the line of
  *166·47's reference, and above the gap between ")" and "×" in *166·5; PDF 426 to the right of
  "Dem." under *166·54.

## Judgments for the reviewer

- Summary (PDF 420–421) is a titled `paragraphs` "Summary of *166", as in star-161. Its repeated
  propositions are displays without ids.
- The rule between the summary and *166·01 (PDF 421) is recorded in a comment.
- Dotted and plain signs, read from zooms: ∃ before "!" is dotted (∃̇!) everywhere except in
  *166·3 and the "∃ ! C‘Q ∩ C‘Q′" / "∃ ! C‘P ∩ C‘P′" clauses of the analogous proposition (PDF 422),
  which are plain. The cups between relations on PDF 424–426 are dotted (⊍); the cup in
  "C‘P ∪ C‘Q" (*166·462 Dem.) is plain. The s of *166·31 and *166·461 is dotted (ṡ). The s of *166·311 and ·312 is plain.
- "(R|)" (*166·2) and "(|S̆)" (*166·21) are written as printed with a plain bar.
- "Σ‘ × P;Q" (*166·44) is written `\Sigma\descf \times P \rsemi Q`, as printed.
- In the summary's "*166·24" two-line display and elsewhere, line breaks follow the page.
- Prose references: "*165" is an `xref` to `star-165`; "Section D of this part" an `xref` to
  `part4-section-d` with text "Section D"; "*166·24", "*166·44", "*166·42", "*166·46—·472",
  "*166·53·531", "*166·54·541" are `xref`s to this entry's propositions. "*263·62·65" (PDF 421)
  is in Volume III: printed, with an XREF comment.
- Each display that cites another entry is followed by an XREF comment naming it (star-113,
  star-150, star-151, star-160, star-161, star-162, star-164, star-165; Volume I otherwise).

## Renumbered divisions

None.

## Unreadable

Nothing.
