# Notes: part4-section-d (Section D: Arithmetic of relation-numbers)

Printed pages 458-461, PDF 494-497.

## What was done

- Pass 1: read the four pages and the OCR; manifest in `manifest.md`.
- Pass 2: the whole entry written in `source/entries/part4-section-d.ptx`: prose from the OCR
  checked line by line on 300-dpi zooms, every formula read from zooms (600 dpi for the
  R/S display, the dotted and plain cups, the arc-capped signs, Π‘P, the +→ signs and the
  semicolon after Q). Page comments for 458-461. The entry is one `paragraphs` titled
  "Summary of Section D" (the italic run-in heading), with paragraph ids `-p1` to `-p13`.
- Display count: 1 on PDF 494, 6 on PDF 495 (the Q/R/S display is one `md` with three
  rows), 5 on PDF 496, 0 on PDF 497: 12 `md`, matching the page.
- Pass 3: `./scan validate` is clean, every reference has its target.
- No macros added to `main.ptx`; no figures.

## References

- Section A, Sections B and C (of Part IV): `xref` to `part4-section-a`, `-b`, `-c`.
- "Section B of Part III", "Part III, Section B": `xref` to `part3-section-b`.
- *110, *182, *172, *174, *176, *177: `xref` to the chapter of each (whole entries).
- *262: printed words with `<!-- XREF: *262 (Volume III, not in this book) -->`.

## Looks wrong in the original (kept as printed)

- PDF 495, last line of the series example: "the sum of the relation-numbers of Q; R, S" —
  a semicolon after Q, confirmed at 600 dpi (the same list a few lines below is "Q, R, S").
- PDF 496, paragraph on the separated relation: "replacing every member x of C‘Q, where
  Q ∈ C‘R" — the page prints C‘R (confirmed at 600 dpi); the sense seems to want C‘P.

## Faint marks (kept at the sensible reading)

- PDF 495, R/S display: a speck after the first Λ in "↓(Λ ∩ C‘Q)", absent from the second
  Λ; read as nothing.
- PDF 495: a speck below the "a" of "a ↓ b ∪̇ a ↓ c ∪̇ b ↓ c"; and a dot over the "I" of
  "In defining the sum ..."; neither transcribed.

## Judgments for the reviewer

- PDF 495-496: the arrow with ".," beneath and an arc over it (↓̂ ‘Q, ↓̂ ;P) is written
  `\arcrdown`, as star-183 does; star-182 writes the same sign `\hrdown` (circumflex). The
  page shows a rounded arc, so `\arcrdown` was chosen. The ♀ with the same arc over it
  (PDF 495, "♀̂ ‘x = x ♀ x") is `\overset{\frown}{\fsign}`; star-182, in the same sentence of
  its summary, writes `\hat{\fsign}`.
- PDF 495: in "Q = a↓b↓c (where a↓b↓c is written for a↓b ∪̇ a↓c ∪̇ b↓c)" the cups are
  dotted (relation sum), `\mathbin{\dot{\cup}}`; in "Σ‘P = (ι‘a ∪ ι‘b ∪ ι‘c) ↑ (...)" they
  are plain (class sum), `\cup`. Both read at 600 dpi.
- PDF 496: P +→ x and x ←+ P, and the +→ in Nr‘(P +→ x), have no dot over the plus:
  `\plusrarr`, `\pluslarr` (the signs of *161), not the dotted signs of *181.
- PDF 494-496: "P ⤉ Q" (plus with upward arrow) is `\relsum`; "P + Q" (the sum of *180) a
  plain +.
- The "↑" in Σ‘P = (...) ↑ (...) is `\uparrow`.
- The parenthesis "(where ... is written for ...)" is inside the display, as printed, set
  with `\text{}`.
- ϖ (pi-variant, "ϖ" in the OCR) is `\varpi`, as in star-180 and star-184.

## Conventions to add

- The arc-capped sign of *182 (↓ with ".," beneath and an arc above): `\arcrdown`, and ♀
  with the same arc `\overset{\frown}{\fsign}`; star-182 and star-183 disagree
  (`\hrdown`/`\hat{\fsign}` against `\arcrdown`), and the book should settle one.

## Renumbered divisions

None.
