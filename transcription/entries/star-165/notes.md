# Notes: *165. Relations of relations of couples (PDF 411–419, printed 375–383)

## What was done

- Pass 1: read the nine page images with the OCR beside them; manifest in `manifest.md`.
  The OCR is useless for the symbolism, so every formula was read from 300-dpi zooms (and
  450–800 dpi for single marks).
- Pass 2: `source/entries/star-165.ptx`, written page by page, in the house style of the
  finished entries (star-151, star-152, star-155): each proposition a display beginning
  `{\ast}\mathbf{165{\cdot}NN}.`, with `xml:id` `star-165-NN` (on the first `mrow` when the
  display has several lines); proofs ("Dem.") as an `<em>Dem.</em>` paragraph and an aligned
  `md` whose first column holds the bracketed references; proof lines tagged `\tag{1}` etc.
  References inside the mathematics are followed by an `XREF` comment (this book's entries
  with their id; Volume I numbers marked "not in this book"). References in prose to
  propositions of this entry are `xref`s; to whole numbers (*113, *116, *166, *172) `xref`s to
  the chapter ids; to propositions of other entries (*113·127, *164·31, *164·48) printed
  words with `XREF` comments. Page comments at every printed page.
- Pass 3: `./scan validate` is clean, every reference has its target.

## Macro added (main.ptx)

- `\rdown` = `\mathbin{\underset{.,}{\downarrow}}`: the downward arrow with a dot and a comma
  beneath it, the relational sign of this number (P ↓ x, P ↓ ;Q, P ↓ alone). The page sets it
  apart from the arrow with two commas beneath (α ↓ “β, (C‘P) ↓ z; existing `\ddown`) in the
  same lines (e.g. *165·13, *165·14 on PDF 411 and 413), so the two are kept distinct.

## Conventions to add

- The relational arrow with ".," beneath is `\rdown`; the class arrow with ",," beneath is
  `\ddown`; the plain arrow (x ↓ z, ↓ z;P, Λ̇ ↓ Λ̇) is `\downarrow` (written `{\downarrow}\, z`
  when it stands first as a function).
- The semicolon of R;P is `\rsemi` (star-152 does this; star-151 writes `S{;}Q`, so the book
  is not yet uniform).
- "R|" followed by an inverted comma or the semicolon (R|‘S, R|;P, (R|)†;P) is written
  `R \mid\descf`, `R \mid \rsemi`, `(R \mid){\dagger} \rsemi`; R ‖ S̆ is `R \mathbin{\|} \breve{S}`.
- smor smor and s̄m̄ōr̄ s̄m̄ōr̄: `\mathrel{\mathrm{smor}\,\mathrm{smor}}`,
  `\mathrel{\overline{\mathrm{smor}}\,\overline{\mathrm{smor}}}`.
- Subscript small triangle (R_Δ‘ι‘z, *85): `_{\Delta}`, as star-114.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 412 (summary): "From *165·3 to *165·372" — the number has no *165·372.
- PDF 413, *165·17, second line of the Dem.: "N = y ↓ w" in a clause that binds only x, y, z.
- PDF 419, *165·36, Dem. line (3): "P ↓ ;Q = (‖ R)†;P′ ↓ ;Q". Two strokes are printed before R
  (the left heavier); *165·311 would give (R|)†. Transcribed `(\| R){\dagger}`. **Reviewer:
  please check this reading on the scan.**

## Faint marks read at their sensible value (comment in the source)

- PDF 415, *165·231: "[*165 23 . *30·37]" — the raised point of *165·23 not visible.
- PDF 417, *165·31 Dem.: "*165·302 01" — the second raised point not visible; read *165·302·01.
- PDF 417–419: the bar of "R|" is worn to a hairline in *165·302, *165·31, *165·311; read as |.
- PDF 417, *165·311: a speck above the last Q, ignored.
- PDF 418, *165·35 Dem.: the bar of the substitution fraction (C‘Σ‘P ↓;Q, C‘P over λ, α) is
  printed as broken dashes; written as an ordinary `\frac`.

## Judgments for the reviewer

- PDF 414, *165·206: the sign before ‘P↓ was read (at 800 dpi) as the reversed D, `\convdom`.
- PDF 413, *165·162: the s of ṡ‘C‘P carries a dot (`\dot{s}`); in *165·15 and the proofs of
  *165·35, ·351, ·352 the s is plain.
- PDF 413, *165·161: "F;P ↓ ;Q" transcribed `F \rsemi P \rdown \rsemi Q`.
- The summary's propositions are repeated as displays without ids; only the formal ones
  carry ids, and the summary's mentions of them are linked.
- *165·01 is printed with ⊢ and a reference [*150·6], not as a Df; kept.
- Line breaks and indentation of the multi-line proofs follow the page approximately with
  `\qquad`; the alignment is typographic.

## Renumbered divisions

None.
