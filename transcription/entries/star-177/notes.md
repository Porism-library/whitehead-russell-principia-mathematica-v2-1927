# Notes: *177. Propositions connecting P_df with products and powers

Entry `star-177`, printed pages 456–457, PDF pages 492–493. The heading opens PDF 492; the
entry ends partway down PDF 493 (the rest of the page is blank). Section D begins on PDF 494.

## What was done

- Pass 1: read the OCR text and both page images; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/star-177.ptx` on the pattern of star-171 and star-166:
  the summary is a `paragraphs` titled "Summary of *177"; each proposition is a display headed
  by its bold printed number, with xml:id `star-177-NNN` (7 propositions, *177·1 to *177·22);
  "Dem." in italic, then one aligned display with the margin references in the left column.
  All mathematics read from 300-dpi zooms. Page comments for pages 456 and 457.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays: PDF 492 has 6 (3 in the summary, *177·1, *177·11, its Dem.), and the file has 6;
  PDF 493 has 8, and the file has 8.
- No macros added; no figures; no footnotes.
- A `shorttitle` ("Propositions connecting Pdf with products and powers") was added because
  validation warns about math in a title with no shorttitle; other entries with math in the title do the same (e.g. "The relation-numbers 0r, 2r and 1s").

## References

- *116·72 (twice), *171·69, *177·13 in the prose: `xref`s to `star-116-72`, `star-171-69`,
  `star-177-13`. "*116" (whole entry) is an `xref` to `star-116`.
- *174·24 (PDF 493, prose): printed words + `<!-- XREF: star-174, *174·24 -->` (star-174 is a placeholder).
- References inside the mathematics are plain text, followed by XREF comments: *116·712·713·715
  (star-116), *176·19 (star-176), *171·11 (star-171), *151·191 (star-151); *55·13 and *71·36 are
  Volume I, not in this book. References to this entry's own propositions inside math are plain.

## Kept as printed / faint marks

- PDF 492, last paragraph of the summary: "arranged ın a series": the i of "in" has no visible
  dot; read as "in" (comment in the file).
- PDF 492, *177·11 Dem., line [*55·13]: the comma in "R, S" is printed low and hooked; read
  as the comma (comment in the file).
- The summary's copies of *177·13 and *177·22 omit the bracketed references that the
  propositions carry on PDF 493; transcribed so.

## Judgments for the reviewer

- PDF 492–493: the barred equals sign (x ≠ y, w ≠ z, Λ ≠ V) is `\neq`, as in the other entries.
- PDF 492–493: "P ⋐ J" (a C with a dot inside) is `\mathrel{\dot{\subset}}`, as star-151 and star-171.
- PDF 492–493: "df;P" and "T;(x↓y)^P" use the book macro `\rsemi` (the semicolon of *150).
- PDF 493, *177·21: "s ↾ C‘Prod‘df;P" — the sign is a vertical stroke with a barb at the top
  right only, written `\upharpoonright` as star-166 writes "D ↾ F_Δ‘C‘P"; it is not the
  two-barbed `\fieldlim`.
- PDF 492: in *177·1 and the Dem. of *177·11 the arrow inside the braces is a plain upward arrow
  `\uparrow` (the sign of *35·8); the subscript Δ after the closing brace is `\{…\}_{\Delta}`.
- PDF 492: "μ̂R̂" in *177·1 is `\hat{\mu}\hat{R}`; the arrows over R and S in R⃖‘x, S⃖‘x point left
  (`\overleftarrow`).
- PDF 493: "Dft" in *177·2 is upright `\mathrm{Dft}`, as star-166 writes it.
- PDF 492: ≡ and = in the Dem. of *177·11 were counted from the zoom: each "≡ :." and "xRw . ≡ ."
  has three bars; R‘w = S‘w, μ = R⃖‘x, R‘z = x have two.

## Renumbered divisions

None.

## Conventions to add

- The single-barbed restriction sign ↾ (s ↾ C‘…, D ↾ F_Δ‘…) is `\upharpoonright`, distinct from
  `\fieldlim` (already the practice of star-166; not yet in conventions.md).
