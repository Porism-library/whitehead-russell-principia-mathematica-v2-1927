# Notes: *216. Derivatives (star-216)

## What was done

- Pass 1: read PDF 710–718 (printed 674–682) with the OCR beside them; manifest in
  `manifest.md`. The chapter fills its pages exactly: it begins at the head of PDF 710, and
  *217 begins on PDF 719.
- Pass 2: wrote `source/entries/star-216.ptx`, a page at a time. I took the prose from the OCR
  and checked it on the page image. All the mathematics comes from 300-dpi zooms, with
  600-dpi zooms where a mark was in doubt. The style follows star-207 and star-208: each
  proposition is a display headed by its bold printed number, with an `xml:id` star-216-NNN.
  Each "Dem." is a display of several lines, with citation brackets to the left of the `&`
  and steps tagged `\tag{n}`. References in the summary to this entry's propositions are
  `xref`s with `text="custom"`. Citations inside formulas cannot be links, so each one gets
  an XREF comment after its display.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macro was added to `main.ptx`. There are no figures.
- Display count: each proposition, each proof and each formula the summary sets on its own
  line is a display (the summary on PDF 710 has 4, on PDF 711 has 2).

## Judgments for the reviewer

- **δ_P²‘α** (PDF 710, summary; PDF 712, *216·14): the page prints a small 2 at the shoulder
  of the suffix P, so it looks like δ with suffix P², though it means the second derivative,
  δ_P applied twice. I wrote `\delta_P^2` (δ with sub P and sup 2), the plain, standard form.
  The other reading, `\delta_{P^2}`, would look like a derivative with respect to P².
- **ς‘P** is `\varsigma\descf P`. This is the first place in the book where the sign of *212
  appears, since star-211 and star-212 are not transcribed yet.
- **P‘‘‘** (PDF 711, 715, 716, 717): `\trdescf`. main.ptx has two identical macros for the
  triple comma (`\trdescf`, `\tpldescf`); I picked the first.
- **P_ε** (PDF 716, 718): `P_\epsilon`, the relation of *211. It is a suffix and not the
  membership sign, so I did not write `\in`.
- **Dotted signs**, all checked on zooms: ∃ with a dot (*216·52 ff., ·6 ff.) is `\dot{\exists}`;
  Λ with a dot (*216·5 Dem) is `\dot{\Lambda}`. The inclusion with a dot (P² ⋐ J, PDF 712;
  P ⋐ P², PDF 713) is `\mathrel{\dot{\subset}}`. The minus with a dot (P ∸ P², PDF 713) is
  `\mathbin{\dot{-}}`, and the cap with a dot in D‘(P_ε ∩̇ I) (PDF 718, 600 dpi) is
  `\mathbin{\dot{\cap}}`.
- **≠**: printed as = with a vertical stroke (PDF 713 step (4); PDF 716 *216·51 step (2));
  written `\neq`.
- **Substitution** "(1) Q, P, S̆‘‘α / P, Q, α" (PDF 715, twice): `\frac{…}{…}`, as in star-205.
  The page shows only three items on each row; transcribed so.
- Where a citation bracket stands alone on its line, with the formula on the next line
  (*216·35 Dem, PDF 714), the bracket is an `mrow` of its own.

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 711: the "perfect" in "or perfect in ς‘P" has its second e filled with ink, so it looks
  like o (600 dpi). The "segments" in "segments defined by" has a speck over the e. In
  *216·03 the point of the number is printed low.
- PDF 713: the citation in *216·21 prints "*216 2" with no point; read as *216·2.
- PDF 714: the citation in *216·34 prints "*207'24" with a tilted mark for the point
  (600 dpi); read as *207·24.
- PDF 716: in *216·52 a speck stands below the minus sign; it is not a dotted minus (600 dpi).
- PDF 717: the ∇ of *216·602 is printed thin (worn type).
- Many specks and stray dots in the margins and beside proof tags: ignored, with a comment
  at each.

## Looks wrong in the original (kept as printed)

- PDF 717, proof of *216·55: "⊢ . (1) . *212·54·32 . ⊃ ⊢ . Prop". The page prints *212
  (600 dpi). *216·54·32 may be meant. The XREF comment names star-212 as printed.

## Hyphenation

- PDF 710: "limit-" at a line end, then "points". The entry has no other instance of the
  word, so I kept the hyphen ("limit-points").

## Renumbered divisions

None.

## Conventions to add

- δ_P‘α (derivative): `\delta_P\descf\alpha`; second derivative `\delta_P^2\descf\alpha`;
  δ with a bracketed relation, `\delta\,(\varsigma\descf P)\descf`.
- ς‘P (series of segments, *212): `\varsigma\descf P`.
- ∇‘P (derivative of a series): `\nabla\descf P`.
- P_ε (the relation of *211): `P_\epsilon`.
- dense‘P, closed‘P, perf‘P, sgm: roman (`\mathrm{…}`).
- The dotted cap: `\mathbin{\dot{\cap}}`; ≠ printed as = with a vertical stroke: `\neq`.
- The triple inverted comma: `\trdescf` (main.ptx has the identical `\tpldescf` too; one of
  the two should be chosen for the book).
- The substitution sign of a proof (Q, P / P, Q): `\frac{…}{…}`, as star-205 has it.
