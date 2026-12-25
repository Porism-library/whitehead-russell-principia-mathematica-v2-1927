# Notes: *173, The product of the relations of a field (continued)

PDF 466–469, printed pages 430–433. File `source/entries/star-173.ptx`.

## What was done

- Pass 1: read the four page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the image; all mathematics read from 300–600 dpi
  zooms (in `zoom/`). Layout follows the finished entry star-163: summary as a `paragraphs`,
  each proposition a display beginning with its bold printed number and carrying an `xml:id`
  `star-173-NNN` (on the `md`, or on the first `mrow` when the statement takes two lines),
  "Dem." in italic followed by an aligned display with `\tag{n}` for the proof steps.
  Page comments for pages 430–433.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- No macros added to `main.ptx`; no figures.

## Display count (checked against the pages)

- PDF 466: 7 summary displays (*173·14, ·16, ·2, ·22, ·23, ·3, ·31) + 6 propositions (·01 to ·13).
- PDF 467: 10 propositions (·14 to ·23) + 5 proofs (·14, ·16, ·17, ·22, ·23).
- PDF 468: 4 propositions (·24 to ·27) + 4 proofs.
- PDF 469: 4 propositions (·3, ·31, ·32, ·33) + 2 proofs (·3, ·32).

## Looks wrong in the original (kept as printed)

- PDF 466, *173·1: "[(*175·01)]", confirmed at 600 dpi; presumably for *173·01. Kept, with a comment.

## Faint or broken marks (read at their sensible reading, with comments)

- PDF 466, summary *173·3: a speck over the "d" of the last "Prod". Left out.
- PDF 467, *173·22 Dem.: a stray dot after "[*150·4]". Left out.
- PDF 468, *173·26 Dem.: "*173 16" printed without its raised point. Written *173·16.
- PDF 468, *173·27 Dem.: a speck over the P in "{Prod‘(P↓Q)} × R". Left out.
- PDF 469, *173·3: the "m" of the second barred smor is broken ("snior"). Read as smor.
- PDF 466, *173·121: a speck below "Π‘P". Left out (no comment needed).

## Judgments for the reviewer

- Proof lines in the original indent their brackets and continuations freely. The alignment
  (`&`) and the `\qquad` indents only approximate the layout.
- The relational product sign of *150 (D;Π‘P, ι;P, R†;Q, T_ε;Prod‘Q) is written `\rsemi`, as in
  star-152 and star-163. (star-151 writes `{;}` instead: the book has no single rule yet.)
- The double barred "smor smor" (*164) is `\mathrel{\overline{\mathrm{smor}}\,\overline{\mathrm{smor}}}`
  (two separate bars, as printed), and the plain one is `\mathrel{\mathrm{smor}\,\mathrm{smor}}`.
- The arrow with a vertical stroke (P ⇸ Z, Z ⇷ P, *161) is `\addtermr`/`\addterml`, and the upward
  arrow with a cross-stroke (P ⇞ Q, *160) is `\sumrelup`, both as in star-163. Both read on
  300-dpi zooms of PDF 468.
- The existential sign in "∃ ! P" carries a small dot over it in this font (as everywhere in the
  volume). Written `\exists !\,` as in the other entries.
- ε_Δ in the summary and in *173·14's proof is `{\in}_{\Delta}`, and T_ε, R_ε, D_ε are `T_{\in}` and
  so on, following conventions.md (membership-epsilon as `\in`). star-114 uses `\epsilon_{\Delta}`.
- Cross-references to propositions in other entries are XREF comments after each display
  (star-150, -151, -153, -162, -163, -164, -166, -172, -111, -113, -115). Volume I references
  (*33, *37, *41, *55, *72, *80, *81, *85) are marked "Volume I, not in this book". The closing
  "(*174·401)" is an XREF comment to star-174.

## Renumbered divisions

None.

## Conventions to add

- The relational product sign of *150: `\rsemi` (used in star-152, star-163 and here) vs `{;}` (star-151).
  Worth fixing one form for the book.
