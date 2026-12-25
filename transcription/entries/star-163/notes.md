# Notes: *163. Relations of mutually exclusive relations

PDF 394–400 (printed 358–364). File `source/entries/star-163.ptx`; three macros added to
`source/main.ptx`.

## What was done

- Pass 1: I read every page image next to the OCR (`./scan pagetext 394 400`) and wrote the manifest.
- Pass 2: prose from the OCR, checked against 300-dpi zooms. All mathematics read from zooms,
  with 600-dpi zooms for the unusual signs (PDF 396, 399). Layout follows star-121 (the
  transcribed entry used as a model): a `paragraphs` summary, then one `md` per proposition with
  the bold printed number, the proofs as `Dem.` paragraphs holding aligned `md`s with the bracketed
  references in the first column, and the proof steps as `\tag`s.
- The schema refuses an `xml:id` on an `md` that has `mrow`s. So for propositions printed on
  two or more lines, the id `star-163-NNN` is on the first `mrow`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (PDF 394: 9; PDF 395: 8, one of them three
  lines; PDF 396–400: every proposition and every Dem.).

## Looks wrong in the original (kept as printed)

- PDF 394, the display after "this is equivalent to": "Q ≠ P" where every parallel display
  has "Q ≠ R". Confirmed on a zoom. Kept, with a comment.

## Faint marks (kept at their sensible reading, with comments)

- PDF 399: the number "*163 451" is printed without a visible point. Read as *163·451.
- PDF 399, *163·44 Dem., line 1: a speck above the dot after "Cls → 1". Read as one dot.
- PDF 398, *163·4 Dem.: a speck above the first ⊢.

## Judgments for the reviewer

- **New signs (PDF 396, 398–400).** The sum of two relations (P ⤉ Q, *160) is printed as an upward arrow with a
  horizontal cross-stroke: `\sumrelup`. The addition of a term (P ⇸ R, R ⇷ P, *161) is printed as
  a horizontal arrow with a vertical stroke: `\addtermr` and `\addterml`. All three are built
  from TeX arrows overlaid with `\mkern`, since MathJax and LaTeX share no such glyph. I could not
  build, so their look is unchecked: please check the built output. If the entries for *160 and
  *161 define these signs with other macros, one choice should be made for the book.
- **ε as a relation (PDF 395, 396).** "ε ↾ κ ∈ Cls → 1" (summary), "(ε | D)" and the
  arrow over "ε | D" (*163·15), and "ε_Δ" (*163·21) are written with `\in`, following the
  convention for ε (`{\in} \upharpoonright \kappa`, `{\in}_{\Delta}`).
- **S†;Q (PDF 396, 397).** Written as `S{\dagger} \rsemi Q`, and S†M as `S{\dagger}M`.
- **F;P (PDF 394)** is written as `F \rsemi P`.
- **Arrow over "ε | D" (PDF 396, *163·15 Dem.).** The arrow spans both letters and the bar:
  `\overrightarrow{{\in} \mid \mathrm{D}}`.
- **The arrow over F in *163·21 Dem. (PDF 396)** is taken to cover F only: `\overrightarrow{F}\pldescf`.
- **Substitution in *163·21 Dem.** "*85·1 (F, C‘P over Q, λ)" is written with `\frac`.
- **Q ⊂̇ P (PDF 399, *163·43)** is printed as ⊂ with a dot inside it: `\mathrel{\dot{\subset}}`,
  as in star-121. Rl‘P ⊂ Rel² excl (*163·431) is the plain ⊂.
- **Placement in the summary.** "or when" is printed at the left margin on the same line as its
  display. It is set as text before the display.
- **Hyphenated "rela-/tions" (PDF 395)** is joined as "relations".

## References

- The whole entry: `*164` (PDF 394) is an `xref` to `star-164`.
- In prose, *163·12 (PDF 395) is an `xref` to `star-163-12`.
- Other entries of this book, as XREF comments: star-162 (*162·22, *162·23·213, *162·2),
  star-160 (*160·14), star-161 (*161·14, *161·2, *161·14·2·201), star-150 (*150·202,
  *150·22·12), star-151 (*151·6·5), star-115 (*115·1), star-173 (*173·26, *173·25).
- Volume I (*5–*93) and Volume III (*251·22): printed words with an XREF comment.
- References inside formulas, including those to this entry's own propositions, are left as
  printed text (as in star-121). A comment after each display lists its references to other entries.

## Renumbered divisions

None.

## Conventions to add

- The sum of two relations (*160) is written `\sumrelup`, and the addition of a term (*161)
  `\addtermr` / `\addterml`. Each is defined in main.ptx by overlaying a TeX arrow and a stroke
  with `\mkern`.
- A multi-line proposition carries its `xml:id` on its first `mrow`, because the schema allows no
  `mrow` in an `md` with an `xml:id`.
- ≠ printed as = with a vertical stroke: `\neq`. The dotted cap: `\mathbin{\dot{\cap}}`.
