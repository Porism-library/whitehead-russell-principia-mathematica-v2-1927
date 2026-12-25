# Notes: *231. Limiting sections and ultimate oscillation of a function

Entry `star-231`, printed pages 699-707, PDF 735-743. File `source/entries/star-231.ptx`.

## What was done

- Pass 1: read the job, the conventions, the skill (SKILL.md, scans.md, pitfalls.md), the finished entry *207 for the book's markup of propositions and proofs; looked at every page and its OCR (`./scan pagetext`, `./scan lines`); wrote `manifest.md`.
- Pass 2: prose from the OCR checked against 300-dpi zooms; every formula read from zooms (each page in 3-5 boxes, single lines at 450-600 dpi where a mark was in doubt). Markup follows *207: summary as a titled `paragraphs`; each proposition a `md` (or an `mrow` with the id when the bracketed reference is on its own line) with `xml:id` star-231-NNN and an `<!-- Original: -->` comment; proofs as `<em>Dem.</em>` plus an aligned `md`, the step references in the left column, steps (1)-(5) as `\tag`s. Page comments at every printed page.
- Pass 3: `./scan validate` — clean; every reference has its target.
- Displays counted page by page against the file (PDF 735: 1; 736: summary list, 3 propositions, *231·24, 8 propositions; 737-743: every proposition, proof and unnumbered display has its `md`). The summary's list of propositions on PDF 736 is one `md` with an `mrow` per line (as *207 does for its summary lists), and likewise *231·202-·22 in the summary.

## References

- Cross-references inside the mathematics (bracketed citations) cannot be links; each display that cites a proposition outside this entry is followed by an `<!-- XREF: ... -->` comment: star-230 (*230·1, ·11, ·151, ·171, ·211, ·253, ·4, ·42, ·53), star-211 (*211·13, ·131, ·16, ·302, ·56, ·631, ·7, ·711), star-202 (*202·13, ·137, ·501, ·521, ·523), star-215 (*215·16, ·165, ·166, ·54, ·541, ·543); Volume I propositions are marked "Volume I, not in this book".
- There are no references in the prose to other entries or pages.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 738, *231·133: "⊢ : C‘P ∩ Ɑ‘R = Λ . ⊃ . PR̄_scQ = C‘P" — C‘P where C‘Q is expected (read at 600 dpi).
- PDF 740, *231·18, Dem., line (1): "βQ_cnR" where "RQ_cnβ" is expected (read at 450 dpi).
- PDF 735, summary: "We will call the limiting section of P̆, i.e. P̆R̄_scQ, the "limiting upper section."" — printed with breves.

## Judgments for the reviewer

- Notation (all PDF 735-743): R̄_sc, R̄_os as `\overline{R}_{\mathrm{sc}}`, `\overline{R}_{\mathrm{os}}`; the arrow of Q⃖_cn, Q⃖_*, P⃖_*, P⃗_*, R⃗, B⃗ is printed over the letter only, so it is set over the letter and the suffix outside (`\overleftarrow{Q}_{\mathrm{cn}}`). The triple inverted comma (P_*‘‘‘, R‘‘‘) is `\tpldescf`, as in *205-*207.
- PDF 740, *231·181 Dem.: the arrow over P in "p‘P⃖“α" (twice) and in "C‘P ∩ p‘P⃖“α" read as leftward at 314 dpi; the arrows of "P⃗“C‘P" and "P⃗‘z" as rightward.
- PDF 739, *231·153 Dem., fifth line: the dots after "⊢" are blotted (a speck among them); read ":." to match the ":." that closes the proof.
- PDF 742, *231·2 Dem., eleventh line: before "x ∈ C‘P" a blotted group of three points, read at 600 dpi as ":." and kept (":" might be expected). The colons ending the fourth and tenth lines carry specks; read as ":".
- PDF 741, *231·182 Dem. (4): "⊃ ⊢ . Hp . ⊃ ." printed with single points; kept.
- PDF 741, *231·19: the point after the number is printed like a comma; read as a full stop.
- Specks left out, each noted in a comment: the bullet before "We will call" (PDF 735); specks around *231·113, the remark after it (PDF 737), *231·121 (737), *231·141 proof margins (738), *231·153 (739), *231·155 number (739), *231·18 proof (740), *231·182 proof (741), *231·25 number and "R̄_sc!Q" (743), the dot over Q of "max_Q" in *231·4 (743).
- "This proposition is frequently used in the present section" (PDF 736) and "This proposition is fundamental in the theory of limiting segments" (PDF 742) kept as printed.

## Renumbered divisions

None.

## Conventions to add

- The notation of *230-*234: P R̄_sc Q = `P\overline{R}_{\mathrm{sc}}Q`, P R̄_os Q = `P\overline{R}_{\mathrm{os}}Q`, Q_cn = `Q_{\mathrm{cn}}` (with arrow over Q only, `\overleftarrow{Q}_{\mathrm{cn}}`), R Q̄_cn α = `R\overline{Q}_{\mathrm{cn}}\alpha`. Neighbouring entries (*230, *232-*234) should use the same.
- An arrow or breve printed over a letter with a suffix (P⃗_*, Q⃖_*, Q̆_*) covers the letter only: `\overrightarrow{P}_{\ast}`, `\breve{Q}_{\ast}`.

## Unreadable

Nothing.
