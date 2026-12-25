# Notes: star-162 (*162. The sum of the relations of a field)

Printed pages 352-357, PDF 388-393. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read the six pages and their OCR; wrote `manifest.md`. The entry fills its pages
  alone: it begins at the heading at the top of PDF 388 and ends with "The above
  proposition is used in *174·162." on PDF 393; *163 begins on PDF 394.
- Pass 2: wrote `source/entries/star-162.ptx`. Prose from the OCR checked against 300-dpi
  zooms; all the mathematics read from zooms (600 dpi for the new signs, the dotted signs,
  the existence signs, and the citations listed below). The layout follows the finished
  *155 and *120: an italic summary as a titled `paragraphs`, each proposition an `md` with
  the bold printed number and an `xml:id` `star-162-NNN`, each *Dem.* a `p` with an `md` of
  `mrow`s (bracketed citations at the left of the `&`, proof steps `\tag{1}` ...), and an
  `XREF` comment after each display that cites propositions.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Macros added to `source/main.ptx`

- `\relsum`: the relational sum of *160 (P ⤉ Q, an upward arrow crossed by a bar).
- `\addtermr`: the sign of *161 for adding a term at the end (P ⇸ R, a rightward arrow crossed
  by a vertical stroke).
- `\addterml`: the same at the beginning (R ⇷ P, a leftward arrow crossed by a vertical stroke).

Each one is built by laying a `+` over the arrow with negative `\mkern`, from pieces that
MathJax and LaTeX both have, because the print preamble (which an entry job may not change)
gives no glyph for U+2909, U+21F8 or U+21F7, and the text font probably has none of them.
**Render risk:** check in both outputs that the + sits centred on the arrow's shaft.
**Possible collision:** the jobs for *160 and *161, which define these signs, may add
macros of their own for the same glyphs. The book should keep one name for each (see
Conventions to add).

## Conventions to add

- Relational sum (*160, ⤉): `\relsum`. Addition of a term (*161, ⇸ / ⇷): `\addtermr`, `\addterml`.
- Relational union, a cup with a dot (∪̇): `\mathbin{\dot{\cup}}`, as other entries write it;
  the plain cup of classes is `\cup`. In this entry the dotted cup joins relations
  (Σ‘P ∪̇ Σ‘Q, ṡ‘C‘P ∪̇ F⁏P) and the plain cup joins classes (s‘D“C‘P ∪ s‘C“D‘P,
  ι‘Q ∪ ι‘R, λ ∪ μ, C‘P ∪ C‘Q). Each was read on a zoom, PDF 390, at 600 dpi.
- The semicolon of *150 (R⁏P, F⁏P, Σ⁏P) is `\rsemi`, as in *152. R† (*150) is `R{\dagger}`,
  as in *113 and *116.
- F⃗²‘P (*162·22·23, *162·23): the arrow spans F and its index, so it is written
  `\overrightarrow{F^{2}}\descf P` (PDF 388, 390, 600 dpi).

## Judgments for the reviewer

- PDF 389, *162·21 and *162·212: the headings print "*162 21." and "*162 212.", with the
  raised point faint or missing, and a stray mark after "21.". Transcribed as *162·21 and
  *162·212, with a comment.
- PDF 389-393: the existence sign. It is dotted (∃̇!, `\dot{\exists}`) before relations
  (∃̇!R, ∃̇!Σ‘P, ∃̇!ṡ‘C‘P, ∃̇!P), and undotted before classes (∃!λ, ∃!μ, ∃!α, ∃!β in
  *162·37·371·372; ∃!C‘P − ι‘Λ̇; ∃!D‘P, ∃!Ɑ‘P). Each was read at 600 dpi.
- PDF 389, *162·21·211·22: "P↾ − ι‘Λ̇" uses the converse-domain hook (`\upharpoonright`),
  and "(−ι‘Λ̇)↿P" uses the domain hook (`\upharpoonleft`), as each prints.
- PDF 391: R_ε in the closing display and on PDF 392 is written `R_{\epsilon}`. A speck
  under the “ of R_ε“κ in the display is not transcribed.
- "As explained in the introduction to this Section" (PDF 388) is an `xref` to
  `part4-section-b`, with the printed words as its text.

## Looks wrong in the original (kept as printed)

Each one was confirmed on a zoom.

- PDF 390, *162·3 Dem.: the first step cites "*160·1" (600 dpi). Since *162·1 defines Σ,
  *162·1 may be what is meant.
- PDF 390, *162·31 Dem.: the second step cites "[*162·123]", and there is no *162·123. It is
  probably *162·1·23.
- PDF 389, *162·13 and *162·14: both cite "[*161·12 . *33·51]", as printed.
- PDF 392, *162·372: "Σ‘(ι‘P) ↑ β = P ⤉ ṡ‘β". The bracket closes after ι‘P, though the
  analogue *162·371 has Σ‘(α ↑ ι‘Q). Kept, with a comment.
- PDF 392, *162·42 Dem.: the proof ends at "≡ . ∃ ! C‘P − ι‘Λ̇" without "⊃ ⊢ . Prop". Kept,
  with a comment.
- PDF 391, closing prose: "R ↾ Σ‘Q is a correlator of Σ‘R†⁏Q and Σ‘Q". It prints Σ‘Q
  where C‘Σ‘Q might be expected. This is not marked in the file, since the reading is clear.

## Unreadable

Nothing.

## References

- Whole entries: *160 → `star-160` (xref); the Section's introduction → `part4-section-b` (xref).
- Within this entry: every *162·NN in the prose is an `xref` to `star-162-NN`. References
  inside displays are listed in the `XREF` comments.
- Other entries in this book (comments only): *150 (star-150), *160 (star-160), *161 (star-161),
  *163·22 (star-163), *174·162 (star-174).
- Volume I, not in this book: *25, *32, *33, *35, *37, *40, *41, *42, *51, *53, *55, *71, *93.

## Renumbered divisions

None.

## Display count

Page 388: 10 (the Df display and 9 summary propositions). Page 389: 12 (the Df and the
propositions) and 4 proofs (*162·2, ·21, ·212, ·22). Page 390: 8 propositions and 6 proofs.
Page 391: 6 propositions, 5 proofs and 1 display in the prose. Page 392: 7 propositions and
5 proofs. Page 393: 4 propositions and 3 proofs. Each matches the file.

## Macros, settled when main was merged in

The macros `\addtermr` and `\addterml` this entry first added are now the book's `\plusrarr` and `\pluslarr` (from *161), and `\relsum` is the book's own. This entry adds no macro. The names in the notes above and in the manifest are the ones first used.
