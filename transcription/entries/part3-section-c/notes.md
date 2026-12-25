# Notes: part3-section-c (Section C: Finite and infinite)

Printed pages 181-186, PDF 217-222. The entry runs from the heading "SECTION C / FINITE AND
INFINITE" (PDF 217, after a blank upper third of the page) to the foot of PDF 222. The next
entry (*118) begins on PDF 223, so no page is shared with a neighbour.

## What was done

- Pass 1: read the six pages with their OCR (`./scan pagetext 217 222`), and line positions
  (`./scan lines`); manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms; every formula, inline
  or displayed, read from 300-600 dpi zooms (`zoom/`). Notation follows the entries
  already transcribed (star-120, star-121, star-124, star-125) and `conventions.md`.
  No macros added to `main.ptx`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Structure: one `paragraphs` titled "Summary of Section C" (the italic run-in heading on
PDF 217) holding the whole text, as star-120 and others hold their summaries. 22 displays
(PDF 217: 2, 218: 5, 219: 3, 220: 6, 221: 4, 222: 2), each counted against the page; the
three interval definitions on PDF 221 are one `md` of three `mrow`s. 3 footnotes.

## References

- To whole entries, `xref` with the printed words: Section B, *120, *121, *122, *123,
  *124, *125, *126.
- Into other entries: *123·01 (footnote, PDF 218) → `star-123-01`; *120·57 (twice, PDF
  222) → `star-120-57`. Both targets exist.
- Page reference: "p. 186 of this summary" (footnote, PDF 218) → `part3-section-c-p15`,
  the paragraph on p. 186 that defines ℵ₀.
- Outside this book, printed words with an XREF comment: *38·02, *90, *91 (Volume I);
  *263, *265, *301 (Volume III).

## Judgments for the reviewer

- PDF 218, 219: the "=" with a vertical stroke (0 ≠ 1, α ≠ α +c 1, ꓷ‘R ≠ α on PDF 220, with ꓷ the reversed D `\convdom`) is
  `\neq`, as in star-120 and star-125.
- PDF 218: Cls induct = M⃖*‘Λ: the arrow covers the M only (star-121's convention), so
  `\overleftarrow{M}_{\ast}`. The same for P⃖po, P⃗*, R⃖* on PDF 220-222.
- PDF 220: the second definition of Cls refl prints an arrow pointing right over the B in
  "∃ ! B⃗‘R"; written `\overrightarrow{B}\descf R`.
- PDF 220: "N₀c“Cls refl" — the subscript is a zero, as in star-124.
- PDF 221: the definition of Pν prints "Nc‘P(x ⊢⊣ y)" (Nc, not N₀c as star-121's summary
  has it); checked at 600 dpi, kept as printed.
- PDF 221: "P_po ⊂ J" is the inclusion sign with a dot inside: `\mathrel{\dot{\subset}}`
  (star-121). "P ∸ P²" is the dotted minus `\mathbin{\dot{-}}`. "x < y" read on a zoom: <.
- PDF 220, 221: the class sum in "(1 → Cls) ∪ (Cls → 1)" is `\cup`; the product in the
  interval definitions is `\cap`.
- PDF 221: the footnote mark is printed after the last "Df" of the three-line display
  ("Df*."). A footnote cannot sit inside a display, so the `fn` follows the display at once.
- PDF 221 footnote: "Vol. iv." is set in small capitals, transcribed as lower case "iv";
  *Formulaire* is a `pubtitle`, *Algèbre* (a part of it) an `em`.
- PDF 219: "a priori" is roman on the page, so it is not `em`.

## What looks wrong in the original (kept as printed)

- PDF 217, "classes and cardinals The division": no full stop after "cardinals".
- PDF 218, "starting from 0 It follows": no full stop after "0".
- PDF 219, "on empirical grounds When": no full stop after "grounds".
  In all three the page has a space but no point (zoomed at 500 dpi); kept without it, with
  a comment, as note-cardinal-correlators did for its missing stop. A reviewer may prefer
  to supply the stops as lost sorts.
- PDF 222, "for a higher type, than that": a small comma is printed after "type"; kept.

## Faint marks (read at their sensible reading, with a comment)

- PDF 219, "any other," — the page shows a comma; it may be a semicolon whose upper point
  did not print. Kept as a comma.
- PDF 219, "Owing, however," — the mark after "Owing" is a low point; read as a comma.
- PDF 219, "I.e. if α is" — the page shows "I e." with no point after the I; written
  *I.e.*
- Specks on PDF 219 ("fact", "it exists") and PDF 220 (above "a series", at the foot) and
  PDF 221 (below "including") are not transcribed.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- The "Summary of Section X" run-in heading of a Section entry is a `paragraphs` with that
  title (without the full stop), holding the whole summary.
- Cls refl, NC refl written `\mathrm{Cls\ refl}`, `\mathrm{NC\ refl}` (to match
  `\mathrm{NC\ induct}` of star-120; star-124 writes `\mathrm{NC}\,\mathrm{refl}` — the book
  may want one form).
