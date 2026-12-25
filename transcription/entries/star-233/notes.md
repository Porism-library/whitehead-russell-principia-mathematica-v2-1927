# Notes: *233. On the limits of functions (PDF 752–759, printed 716–723)

## What was done

- Pass 1: read the eight page images with the OCR text; wrote `manifest.md`.
- Pass 2: wrote `source/entries/star-233.ptx` page by page. The prose comes from the OCR, checked
  against 300-dpi zooms. All the mathematics was read from zooms (300 dpi, and 600 dpi for single
  marks). House style follows `star-214.ptx`: a summary `paragraphs`, then one `p` per proposition
  holding a display that opens with the bold printed number. The proposition carries an `xml:id`,
  each proof is a separate `p` headed *Dem.*, and steps carry `\tag{n}`. References to other
  entries in the mathematics get an `<!-- XREF: ... -->` comment after the display. References in
  the prose to this entry's propositions are `xref text="custom"`, and the one to *234 is an xref
  to `star-234`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`. There are no figures.

## Looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

1. **PDF 756, *233·2, third line**: in both terms `(P̆RQ)_lmx‘α` and `(P̆RQ)_lmx‘Q_*“(α ∩ ꓷ‘R)`
   the R has no bar. Every other P̆R̄Q in the entry has one.
2. **PDF 756, *233·22, proof step (3)**: `max_P‘(PR̄Q)‘α P_1 x` has no suffix "sc". The same
   expression elsewhere in the proof has it.
3. **PDF 757, *233·421, hypothesis**: `R‘max_Q‘(α ∩ ꓷ‘R) ∈ C‘P` uses a Greek α with no arrow. The
   conclusion and the proof both have `max_Q‘(Q→‘a ∩ ꓷ‘R)`.
4. **PDF 757, *233·42 compared with the proof of *233·421**: in *233·42 the arrow stands over R,
   and P_* is followed by a double inverted comma (`P_*“R→‘max_Q‘…`). In the proof of ·421 the
   arrow stands over P_*, with a single comma (`P→_*‘R‘max_Q‘…`). Both are kept as printed.

## Judgments for the reviewer

- **PDF 752, dot over R**: the summary's first definition prints `Ṙ(PQ)‘a = limax_P‘(PR̄Q)_sc‘Q→‘a Df`
  with a clear, centred dot over R, transcribed `\dot{R}`. The four limits that follow, the next
  sentence, the definition on PDF 753 and *233·02 all have a plain R (checked at 600 dpi). Whether
  that dot is meant, or is a printer's mark, should be decided by a person.
- **PDF 753, definition `R(PQ)‘a = (PR̄Q)_lmx‘Q→‘a Df`**: there is a speck below and to the left of
  R, and a short dash well above it. Neither sits as a dot over the letter, so R is plain, with a
  comment in the file.
- **Latin a and Greek α**: the term a (Q→‘a, R(PQ)‘a) is an italic Latin a, and the class α
  ((PR̄Q)_lmx‘α) is a Greek alpha. The two are printed side by side throughout, with distinct
  shapes. The conventions file says no Latin italic a was found in formulas, but this entry has
  one: the prose itself says "some term *a* in the argument-series".
- **PDF 756/757, `P ⊂̇ J`** (*233·174, ·426): the inclusion sign has a dot inside its curve. It is
  transcribed `\mathrel{\dot{\subset}}`, as *214 writes the dotted inclusion.
- **PDF 758, *233·45**: the ∈ and the 1 at the end of the second line are broken in the print.
  They are read as in the same proposition in the summary (PDF 753), with a comment.
- **Specks** left out, each with a comment in the file: PDF 752 (after "the", over "limit",
  "example"), 753 (under the point of *232·34, over *233·4, below *233·433), 754 (after the arrow
  in *233·12), 755 (over *233·142, left of *233·16), 757 (below *233·4, over *233·41, margin of
  *233·42, around *233·421), 758 (in step (4) of *233·501, below *233·514), 759 (left of
  [*233·142·5], below *233·53).
- **Summary displays**: the summary repeats propositions (*233·15, ·16, ·43, ·433, ·45, ·5, ·512,
  ·514, ·53) as displays without ids. The ids are on the propositions themselves, as in *214.
- The OCR's "1s" (PDF 754) is "is" on the page. The OCR's "rationals, )" (PDF 752) is "rationals.)".

## Cross-references left as comments (targets not yet transcribed or outside the book)

star-200 (*200·12), star-201 (*201·65), star-205 (*205·197), star-207 (*207·291, ·41, ·42, ·51,
·52), star-211 (*211·41, ·727), star-214 (*214·11, ·43; that file exists, but the references sit
inside mathematics), star-215 (*215·52, ·53, ·54), star-231 (*231·13, ·193, ·252, *231·13·101),
star-232 (*232·13, ·15, ·22, ·24, ·34, ·341, ·352, ·356, ·358, ·37, ·39, and ·34–·39 in the
prose). Volume I, not in this book: *14·28, *10·28, *22·43, *37·29·265, *52·41, *90·33, *93·102,
*93·117.

## Renumbered divisions

None.

## Conventions to add

- The bar over the middle relation, as in "PR̄Q" (*230 onward): `(P\overline{R}Q)`. Its roman
  suffixes are `_{\mathrm{os}}`, `_{\mathrm{sc}}`, `_{\mathrm{lmx}}`, and `P_{\mathrm{po}}` is
  written the same way.
- The inverted iota with a breve (ῐ‘): `\breve{\iota}`.
- An arrow over a suffixed letter (P→ with the asterisk suffix): `\overrightarrow{P_{\ast}}`.
- The restriction sign in "Q_* ↾ α": `\upharpoonright`, as earlier entries already write it.
- The dotted inclusion (the dot printed inside the curve): `\mathrel{\dot{\subset}}`.
