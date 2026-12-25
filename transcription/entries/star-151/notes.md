# Notes: *151. Ordinal similarity (star-151)

PDF pages 346–355 (printed 310–319). File: `source/entries/star-151.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and each page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading on PDF 346 to *151·65 at the foot of
  PDF 355 (the next entry, *152, starts on PDF 356). The prose comes from the OCR, checked
  against the image; every formula was read from 300-dpi zooms (600 dpi for doubtful signs)
  in horizontal strips covering every page. The markup follows star-111: a summary `paragraphs`,
  then one display per proposition with its bold printed number, `<em>Dem.</em>` followed by an
  aligned display with `\tag{n}` for proof steps, and bracketed references kept in the mathematics
  with an XREF comment after each display that cites things outside this entry.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: each printed proposition is a display, each Dem. one display of several
  lines. The summary displays on PDF 346–348 are one `md` each (5 on PDF 346, 6 on PDF 347, 2 at
  the top of PDF 348).

## Notation choices (conventions to add)

The conventions file covers none of these, and this is the first relation-arithmetic entry
transcribed, so star-150 and the entries after it should agree on them:

- **Relational product S;Q** (*150: a semicolon set close to its letters): `S{;}Q`. No macro
  added. Used also for `\mathrm{D}{;}P`, `\iota{;}P`, `\mathrm{Cnv}{;}P`, `x \downarrow {;}P`.
- **Barred smor** (class of ordinal correlators): `P \mathrel{\overline{\mathrm{smor}}} Q`;
  plain `\mathrel{\mathrm{smor}}`. Following `\overline{\mathrm{sm}}` in conventions.md.
- **Dotted inclusion of relations** (C with a dot inside, ⋐): `\mathrel{\dot{\subset}}`, as in star-111.
- **S dagger** (*150): `S{\dagger}`, as in star-116; `\overleftarrow{{\dagger}Q}` on PDF 346,
  where the arrow is printed over both † and Q (600-dpi zoom).
- **Domain-limiting sign** ↿ (`(C‘P) ↿ S`): `\upharpoonleft`; converse-domain-limiting ↾:
  `\upharpoonright`; field-limiting sign (barb at top and foot, PDF 351 and 353): book macro `\fieldlim`.
- **B with arrow** (`B‘P`, *93): `\overrightarrow{B}` (italic B, as printed).
- **Arrowed powers**: `\overleftarrow{P_{\mathrm{po}}}`, `\overrightarrow{Q_{\ast}}` (PDF 354), as in earlier entries.
- **Interval sign** ⊢⊣ (*121): book macro `\intcc` (PDF 354).
- **Dotted ∃!** in *151·32 (PDF 353): `\dot{\exists} !\,`.
- Old not-equal (= with a vertical stroke), PDF 348 and 355: `\neq`.

## Marks kept or supplied (no question for a person)

- PDF 350, prose after *151·23: "Thus *e g.* by the above proposition": no point after the e
  (600 dpi). Kept as printed.
- PDF 350, *151·251: a speck above the breve on the last S; read as the breve alone.
- PDF 351, *151·27, line 3: the S of "P = S;Q" is damaged in the print; read as S.
- PDF 352, *151·281: a speck above the z of "zQw"; ignored.
- PDF 353, *151·4 Dem.: "*36 33" has no point (600 dpi); written *36·33, with a comment.

## For the reviewer to check

- PDF 351, *151·263: the sign after "C‘P ⊂ D‘S" is a heavy point with a smaller one above it.
  I read it as a colon (`D‘S : C‘Q`), since the same place in *151·27 (also PDF 351) is a clear
  colon. *151·262 has a single point there. This changes the dot bracketing, so please look at it.
- PDF 348, *151·1: the bracketed reference is printed "[(*151·02)]", as transcribed.
- PDF 346 vs 348: the summary prints smor = P̂Q̂ (∃! P smor‾ Q) with round brackets, *151·02
  with braces. Both kept as printed.
- PDF 349, *151·141 Dem.: "Ɑ‘T = C‘R" is printed on two lines in a row, as transcribed.
- B in B‘P (PDF 347, 353) looks italic and was written as an italic B. If the book treats B
  (*93) as roman elsewhere, change it to `\mathrm{B}`.

## References

- Whole entry in this book: none cited as a whole. Propositions of *150 (star-150) and *121
  (star-121) are cited inside the mathematics: XREF comments name `star-150, *150·nn` and
  `star-121, *121·nn` (both still placeholders).
- Volume I (*4–*93) and Volume III (*250·6, *263·17): printed words plus XREF comments saying
  "not in this book".
- Every reference to a proposition of this entry in prose is an `xref` with `text="custom"`.

## Renumbered divisions

None.
