# Notes: *212. The series of segments (star-212)

Printed pages 628–643, PDF 664–679. The entry starts at the heading at the top of PDF 664 and ends at
the foot of PDF 679, after *212·72. *213 (star-213) begins on PDF 680.

## What was done

- Pass 1: read every page image with the OCR beside it. The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/star-212.ptx` in the house style of star-208 and star-200. Each
  proposition is a display that starts with its bold printed number, with `xml:id` `star-212-NNN` and
  a `<!-- Original: *212·NNN -->` comment. A proposition printed on two or three lines is an `md` with
  one `mrow` per line, and its id goes on the first `mrow`. Proofs are "*Dem.*" followed by a display:
  proof steps are `\tag{n}`, and the bracketed margin citations are row labels before `&amp;`. I took
  the prose from the OCR and checked it against 300-dpi zooms. All the mathematics comes from
  zooms of 290–300 dpi, and I went to 450–600 dpi for the doubtful places listed below.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 97 propositions (*212·01 to *212·72), all with ids; 167 `md` elements in all, including the
  summary's restatements of 22 propositions and its other displays. I counted the displays page by page
  as I wrote each page.
- One macro added to `source/main.ptx`: `\newcommand{\segser}{\mathbf{s}}`.

## Looks wrong in the original (kept as printed, each confirmed at 540–600 dpi)

- PDF 675, *212·621 Dem., line 6: "limax (s‘P)‘P→“β = P→‘limax_P‘α". The sense calls for P→“α
  (compare *212·62), but the page prints β.
- PDF 678, *212·664 Dem., step (1): "P→‘x = lt_P‘P→“α". *212·631, which it cites, gives
  "lt (s‘P)‘P→“α".

## Faint or broken marks (kept at their sensible reading, commented in the source)

- The raised point of the number is not printed in "*212 23" (PDF 664), "*212 602" (665), "*212 13" and
  "*212 131" (667), "*212 34" and "*212 36" (671), "*212 5" (673). It is also missing in the citations
  "(*212 71·711·712)" (666), "[*212 11]" (670), "[*212 17]" (671), "[*212 62]" (675) and "[*205 9]" (674).
  I read each as having the point.
- PDF 664: the r of "series" is broken (OCR "seiies").
- PDF 671, *212·36: "Dem" is printed without its stop, and the m is broken. Transcribed "Dem.".
- PDF 674, *212·62, third line: the P under the arrow in "P→“α" is damaged and looks like a T.
- PDF 677, *212·652 Dem., the line cited from [*211·3]: the suffix of "⊃_x" is broken and looks like an
  r (600 dpi). I read it as x, the variable of "x ∈ β" just before it.
- Specks, all ignored: before "Dem." on PDF 667 and 677; one like an apostrophe before "⊢" in *212·501
  and one after "*212 5." (673); a circumflex-like speck over the number of *212·331 (671); over the o of
  "smor" in the summary's *212·72 (666); a comma-like speck in "correlator,of" (666); on the i of "in"
  (665); and others noted where they occur.

## Judgments for the reviewer

- **The bold s of s‘P** (PDF 664 onwards). The series of segments is printed with a bold, upright s in
  a different fount (zoomed at 600 dpi on PDF 664). It is distinct from the italic s of s‘λ, s‘κ (sum of a
  class), which also appears throughout, e.g. *212·322 and *212·661. I wrote it as a new macro `\segser`
  = `\mathbf{s}` so that the book can change its form in one place. No other entry has used it yet.
  *211 and *213 will need it too.
- **P_ε, S_ε** (PDF 664 onwards): the suffix is the same small epsilon the conventions read as ∈. Here
  it is part of a relation's name, not membership, so I wrote `P_{\epsilon}`, `S_{\epsilon}`, `Q_{\epsilon}`.
- P_lc is `P_{\mathrm{lc}}`, as in star-170. P_* is `P_{\ast}`, as in star-121, star-122, star-200 and star-201.
- The dotted ⊂ in *212·2, ·21 (PDF 670) and *212·71 Dem. (PDF 679) is `\mathrel{\dot{\subset}}`. Every
  other ⊂ in the entry is plain (read on the zooms).
- The dotted ∩ in P_ε ∸ I is `\mathbin{\dot{\cap}}`. The dotted ∃̇ is `\dot{\exists}` and the dotted Λ̇
  (*212·134, ·151) is `\dot{\Lambda}`. I read the dot of every ∃ on the zoom. Plain ∃ ! occurs in
  *212·1, ·11, ·12 and in proofs, e.g. *212·17 (∃ ! sect‘P − ι‘Λ) and *212·14 Dem. (∃ ! C‘s‘P).
- The sign of limited converse domain in S_ε ↾ C‘s‘Q_* (*212·71–·712, PDF 679) is `\upharpoonright`,
  as star-208 writes I ↾ C‘P. The field-limiting sign of P_lc ⨡ D‘P_ε is `\fieldlim`.
- "tl" (lower limit: *212·331, ·411, ·42, ·43, ·511, ·52) is `\mathrm{tl}`. It is printed as tl, distinct
  from lt.
- Arrows: max, min and prec carry an arrow only where printed (*212·6, ·33 Dem., ·331 Dem.). P“α
  without an arrow (*212·602, ·61, ·632, ·63) was checked at 450–600 dpi.
- *212·35, ·44, ·54 print "(λ) . λ ∈ {...} ∩ {...}". I transcribed this as printed.
- Breves were checked on the zooms: s‘P̆_* and sect‘P̆ in *212·18; S̆“ in *212·7 Dem.; S̆_ε only in
  steps (2) and (3) of *212·71 Dem., not in its first line (600 dpi).
- References inside displays cannot be links, so each display is followed by XREF comments. Those
  comments name star-150, -151, -170, -200, -201, -202, -204, -205, -206, -207, -210 and -211 for
  propositions in the book, and "Volume I, not in this book" for *10–*93. Prose references: *210 and
  *211 are `xref`s to `star-210` and `star-211`. Propositions inside those entries are printed words
  with XREF comments. Section F, *252·43 and *271 are marked "Volume III, not in this book". Every
  *212·NN in the prose is an `xref` to this entry's id. The ranges "(*212·2—·25)", "(*212·6—·667)" and
  "(*212·7—·72)" are two `xref`s joined by `<mdash/>`. "(*212 71·711·712)" is three `xref`s.
- In the summary, the two definitions (PDF 664) and the restated propositions are displays without ids,
  so that each id belongs to the proposition itself.
- Hyphenated words: "hypo-thesis" (664) and "con-nections" (674) are joined as "hypothesis" and
  "connections". The entry prints "connection" unhyphenated elsewhere.

## Renumbered divisions

None.

## Conventions to add

- The bold s of s‘P (series of segments, *212·01) as `\segser` (`\mathbf{s}`), distinct from the italic
  s‘κ.
- Suffix ε on relation names (P_ε, S_ε, Q_ε) as `_{\epsilon}`, not `\in`.
- "tl" (lower limit), lt, limax, limin, seq, prec, sect, sgm as `\mathrm{...}`. Arrowed forms
  (max, min, prec with an arrow) as `\overrightarrow{\mathrm{...}}`, following star-208's max_P/min_P.
- Λ̇ as `\dot{\Lambda}` (already in the conventions) and ∃̇ as `\dot{\exists}` (as star-208).
- One form for ⁏: I used `\rsemi`, as star-200 and star-208 do.
