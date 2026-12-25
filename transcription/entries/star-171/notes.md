# Notes: *171. The principle of first differences (continued)

Entry `star-171`, printed pages 411–415, PDF pages 447–451. The heading opens PDF 447; the
entry ends at the foot of PDF 451 (rest of the page blank). *172 begins on PDF 452.

## What was done

- Pass 1: read the OCR text and each page image; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/star-171.ptx`, following the pattern of the finished
  entries star-161 and star-151: summary as a `paragraphs` titled "Summary of *171"; each
  proposition a display headed by its bold printed number, with xml:id `star-171-NNN`
  (31 propositions, *171·01 to *171·71); "Dem." in italic, followed by one aligned display with
  the margin references in the left column and the steps (1), (2), … as `\tag`s. Mathematics
  read from zooms at 216–600 dpi. Page comments for pages 411–415.
- Pass 3: `./scan validate` is clean, every reference has its target.
- Displays on PDF 447 (summary): 9 printed, 9 in the file. Every proposition and every Dem.
  on PDF 448–451 is a display.
- No macros added; no figures; no footnotes.

## References

- *177 (whole entry) is an `xref` to `star-177`.
- *170·… references: printed words with `<!-- XREF: star-170, *170·NN -->` (star-170 is still a
  placeholder). *160·21·22: `<!-- XREF: star-160, ... -->`. *186·4: `<!-- XREF: star-186, *186·4 -->`.
- *251·37: Volume III, not in this book. All *13, *22, *24, *32, *33, *50, *51, *55, *60
  references: Volume I, not in this book (one comment after each display listing them).
- References to propositions of this entry inside the mathematics are plain text, as in the
  other entries (no links possible inside math).

## Kept as printed (checked on zooms)

- PDF 447: "*e g.*" — no full stop after the e (zoomed at 300 dpi).
- PDF 451: "*171 69" — the point of the number is not visible; transcribed *171·69 with a
  comment (a worn mark that does not change the meaning).
- PDF 450, *171·51 step (3): the point after ⊃ is printed raised; read as the ordinary point.
- PDF 450, *171·51 step (6): no "[(1)]" in the margin, unlike (3), (4), (5).
- PDF 450, *171·51 step (7): "x↓y‘x ∩ α − ι‘y = Λ = x↓y‘y ∩ β" — the left side has y‘x where
  the right has y‘y (zoomed at 300 dpi). Both sides equal Λ under the hypothesis, so it may
  not be an error; kept as printed.
- PDF 448, *171·16: the second "Cl" of the statement has a speck over the l; read as Cl.

## Judgments for the reviewer

- PDF 447 and throughout: the subscripts df, cl, lc, fd are written `P_{\mathrm{df}}` etc. (upright,
  as printed).
- PDF 447, 449, 450: the inclusion between relations (a C with a dot inside: P ⋐ J,
  P_df ⋐ P_cl, (x↓y)_cl ⋐ (x↓y)_df) is `\mathrel{\dot{\subset}}`, as star-151 writes it.
- PDF 447, 451: the sign in (x ←+ P) is the book macro `\pluslarr` (*161), and the arrow
  crossed by a bar in (P ✝ Q) is `\relsum` (*160), as in star-161.
- PDF 448, 449: S;Q, s;C;(…) and (ι‘x ∪);P_df use `\rsemi`; S_ε is `S_{\epsilon}` (as star-111,
  star-116). In *171·68 "s | C" is `s \mathbin{|} C`.
- PDF 448: the barred equals sign (y ≠ z, α ≠ Λ, x ≠ y) is `\neq` (scans.md).
- PDF 448: "Cl ex" is `\mathrm{Cl}\,\mathrm{ex}`.
- PDF 449: *171·18's statement prints B‘P_df and B‘Cnv‘P_df without arrows, while the proof
  has the arrowed B (→); transcribed so.
- Arrows over "x ↓ x" and "x ↓ y" (PDF 450) are `\overrightarrow{x \downarrow y}\descf z`.

## Renumbered divisions

None.

## Conventions to add

- The dotted inclusion of relations is `\mathrel{\dot{\subset}}` (already used by star-151 and
  star-111; not yet in conventions.md).
- Relation subscripts df, cl, lc, fd (P_df, P_cl of *170–*171) are upright: `P_{\mathrm{cl}}`.
