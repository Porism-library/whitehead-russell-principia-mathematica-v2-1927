# Notes: star-232 (*232, printed pages 708–715, PDF 744–751)

## What was done

- Pass 1: read the OCR (`./scan pagetext 744 751`) and every page image; manifest in `manifest.md`.
  The OCR of the formulas was unusable, as expected; all mathematics was read from zooms (300 dpi, with
  600 dpi for doubtful marks). Zooms are in `zoom/`.
- Pass 2: `source/entries/star-232.ptx`, following the form of star-100 and star-207: the summary is a
  `paragraphs` "Summary of *232", each proposition a display with its bold printed number and an `xml:id`
  `star-232-NNN`, proofs as `<em>Dem.</em>` followed by a display with `\tag`ged steps, references inside
  the mathematics followed by an `<!-- XREF: ... -->` comment. Page comments at each printed page.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted per page against the scan: PDF 744: 4, 745: 6, 746: 12, 747: 12, 748: 14, 749: 12,
  750: 8, 751: 4. 43 propositions, 17 demonstrations, 12 summary displays.
- No macros were added to main.ptx.

## Looks wrong in the original (kept as printed; each confirmed on a 600-dpi zoom)

- PDF 745 (summary): "which, as we saw (*233·22), is generally the case": the proposition meant is
  evidently *232·22 (C‘P = (PR̄Q)_sc‘α ∪ (P̆R̄Q)_sc‘α), given two paragraphs earlier. Printed "233". Kept,
  with an XREF comment to star-233 marked "probably meant *232·22". A reviewer may prefer no link.
- PDF 748, *232·341: in the second half of the consequent, "(P̆RQ)_sc‘α = (P̆RQ)_sc‘Q_*“(α ∩ Ɑ‘R)" is
  printed without the bar over R, both times (the first half and the summary copy on PDF 745 have it).
- PDF 749, *232·36, fourth line: "x = max_P‘(P̆R̄Q)_sc‘α = prec_P‘(PR̄Q)_sc‘α": the breve stands over the
  P of the max term, not of the prec term (the fifth line has the symmetrical seq_P‘(PR̄Q) = min_P‘(P̆R̄Q)).
- PDF 750, *232·361 Dem., step (2): "x = seq_P‘(PR̄Q)‘α", without the suffix sc.
- PDF 750, *232·37: hypothesis "∈ 1 − Cl‘Ɑ‘P₁" (reversed C), where *232·38 has "Cl‘C‘P₁". It may be
  intended; noted only.

## Faint or broken marks (kept at the sensible reading, commented in the source)

- PDF 746, summary *232·38 last line: the final α before "=" is damaged, like an upright a.
- PDF 747: speck beside the star of *232·22; in the Dem. of *232·2, a speck over "Hp" and on "*22·621",
  and the first 1 of "*231·112" is broken.
- PDF 748: speck over the tag (1) in the Dem. of *232·33; speck at the right of *232·34.
- PDF 749: speck in the left margin by "[*232·354]" in the Dem. of *232·357.
- PDF 750: stray mark beside "sc" in *232·361 and in *232·38's third line; the last Ɑ of that line damaged;
  speck below the dot ending *232·38's second line.
- PDF 751: speck below the point of *232·52; in the Dem. of *232·53, the point of "*96·3" is blotted into
  the 3 (read *96·3, as cited at the start of the same proof), and specks around "(2)".

## Judgments for the reviewer

- The sign between P_po and J (PDF 749, *232·352, ·354, ·357, ·358) is a ⊂ with a dot inside, the dotted
  (relational) inclusion: `\mathrel{\dot{\subset}}`, as star-207 writes it.
- The ∃ in *232·151 (PDF 747) carries a dot ("∃̇ ! P"): `\dot{\exists}\,!\,P`; the other ∃ ! in the
  entry (·151 consequent, ·341) have none.
- *232·37 (PDF 750): the ι in "= ῐ‘(PR̄Q)_os‘..." has a breve: `\breve{\iota}`.
- *232·358 (PDF 749): the not-equal sign printed as = with a vertical stroke is `\neq` (scans.md).
- The arrow in "Q_*" with a left arrow (e.g. *232·11) spans the Q and its asterisk; written
  `\overleftarrow{Q_{\ast}}`; likewise `\overrightarrow{P_{\ast}}`, `\overrightarrow{P_{\mathrm{po}}}`. Over
  limax/limin (*232·38) the arrow covers the letters only, the suffix P outside it, as star-207 writes it.
  In the Dem. of *232·11 the arrow spans the whole "(Q_* ↾ α)": `\overleftarrow{(Q_{\ast} \upharpoonright \alpha)}`.
- The restriction sign after Q_* (printed like a bracket opening downward) is `\upharpoonright`, as in star-100.
- *232·39 (both copies) has limax, limin with no arrow; *232·38 has arrows. As printed.
- *232·511 (PDF 751): "E ! R‘max_Q‘(...)" and "= P⃗_*‘R‘max_Q‘(...)", single inverted commas, R with no arrow
  (unlike *232·51's P_*“R⃗‘). As printed.
- Substitution brackets "[*231·21 Q_*↾α / Q]", "*232·301 P̆/P", "[*232·352 P̆/P]" are written with `\frac`.
- Line breaks and indents of the multi-line propositions follow the page; the horizontal positions are
  approximated with `\qquad`.
- Greek/Latin: every alpha-shaped letter read as α, ν in "x_ν" as ν, ι (unit class) as ι, by conventions.md.

## Conventions to add

- "∼ε" (not a member of) written `\mathrel{\sim\in}`.
- Dotted ∃ (∃̇ !, existence of a relation) written `\dot{\exists}\,!`.
- =|= written `\neq`.
- The ultimate-section notation of *231–*232: `(P\overline{R}Q)_{\mathrm{sc}}`, `(\breve{P}\overline{R}Q)_{\mathrm{sc}}`,
  `(P\overline{R}Q)_{\mathrm{os}}`, `P\overline{R}_{\mathrm{sc}}\,Q`, with `\upharpoonright` for the restriction hook.

## Renumbered divisions

None.

## References out of the entry

All left as printed with XREF comments: star-231 (*231·22, ·112, ·21, ·131, ·192, ·191, ·13, ·4, ·193),
star-233 (*233·142, *233·22), star-202 (*202·54·541, ·101), star-205 (*205·9, ·17, ·197), star-206 (*206·172, ·5),
star-207 (*207·46), star-211 (*211·8), star-201 (*201·63), star-214 (*214·42), and Volume I numbers
(*90, *35, *37, *22, *13, *33, *40, *24, *60, *91, *96), marked not in this book. The whole-entry
reference "*231" in the summary is an xref to star-231.
