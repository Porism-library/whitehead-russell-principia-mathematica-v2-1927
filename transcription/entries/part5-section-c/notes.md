# Notes: part5-section-c (Section C: On convergence, and the limits of functions)

Printed pages 687-691, PDF 723-727. The entry runs from the heading at the top of PDF 723 to
the last line of PDF 727; *230 begins on PDF 728.

## What was done

- Pass 1: I read each page image beside the OCR (`./scan pagetext 723 727`) and wrote the
  manifest (`manifest.md`).
- Pass 2: I took the prose from the OCR and checked it against 300-dpi zooms of every
  paragraph. I read the mathematics from the zooms, and went to 600 dpi for the
  inverted-comma counts (*231·12 display, PDF 725), the restriction signs (PDF 726), the R
  of R(PQ)‘a (PDF 727), Q“(α ∩ ꓷ‘R) (PDF 727), and the marks after "if" (PDF 724) and above
  α (PDF 727). The whole text is one `paragraphs` titled "Summary of Section C", following
  the printed run-in italic heading (the same structure as part4-section-b). Page comments
  mark 687-691.
- Pass 3: `./scan validate` is clean and every reference has its target.
- Displays: 0 + 4 + 5 + 2 + 2 = 13 on PDF 723-727. The file has 13 `md`, page by page the
  same.

## Notation (taken from star-230 to star-234 so that the entries agree)

R\overline{Q}_{\mathrm{cn}}\alpha, \mathrel{Q_{\mathrm{cn}}}, \overleftarrow{Q}_{\ast},
\overleftarrow{Q}_{\mathrm{cn}}, P\overline{R}_{\mathrm{sc}}Q, P\overline{R}_{\mathrm{os}}Q,
(P\overline{R}Q)_{\mathrm{sc}}\descf\alpha, R\,(PQ)\descf a, \mathrm{limax}_P, \mathrm{limin}_P,
\mathrm{lt}_P, \delta_Q, R \rsemi Q, \mathrm{D} for the domain, \tpldescf for the triple
inverted comma. I added no macros.

## Cross-references

- (*230), (*231), (cf. *232), (*233), *234: each is an `xref` to the whole entry
  (star-230 … star-234), with `text="custom"`.
- (*231·12), PDF 725: an `xref` to `star-231-12`, which already exists in star-231.

## Judgments for the reviewer

1. **Field-limiting sign, PDF 723 and 726.** In P ⥏ D‘R, P ⥏ R“C‘Q, Q ⥏ α and
   Q* ⥏ α the sign has a barb at the top and another at the foot (zoomed at 600 dpi on
   PDF 726), so I wrote `\fieldlim` (conventions: *36, relation with limited field). star-232
   writes the same definition, (P R̄ Q)_sc‘α = P R̄_sc(Q* ⥏ α), with `\upharpoonright`. The
   two entries disagree here: one sign should be chosen for both.
2. **α and a, PDF 727.** Both letters occur ("if *a* is the limit of α"). I told them apart
   by shape: α has a round bowl with a tail, Latin a has the hook of the italic a. The a of
   R‘a, Q‘a and "approaches a" is Latin. The α in "the limit of α" (second sentence of the
   last paragraph but one) has a speck above it, and I read it as α.
3. **"if:" before the first display, PDF 724.** Only a raised dot shows after "if",
   probably the upper dot of a colon. I read it as a colon and left a comment. The meaning
   is the same either way.
4. **Arrows.** An arrow printed over Q* or Q_cn stands over the Q, so I wrote it over the
   letter with the suffix outside, as star-230 and star-231 do.
5. **The last display on PDF 726** has prose on the display line: "…, which we call
   (P R̄ Q)_os‘α." I kept it in the `md` with `\text{ which we call }`.

## Specks and faint marks (left out, with a comment in the file; the meaning is unchanged)

- PDF 724: a comma-like speck before "we" ("α, ,we"); a speck after "functions."; a dot in
  the right margin.
- PDF 725: a speck after y in "If y is" (it looks like y′); a speck after "term" in "a term
  x"; specks before "the smallest stretch" and after "however".
- PDF 726: a mid-height speck between "term" and "or"; a speck above α in "α ∈ 1"; a mark
  after "class α." at the end of a line.
- PDF 727: a speck above α (judgment 2); specks in the left margin beside the two
  displays; a speck in "is a continuous" and after "are" in "they are, different". None
  was transcribed.

## Line-end hyphens

- "one-valued" (PDF 723): keeps its hyphen, since it is printed hyphenated mid-line in the
  same paragraph.
- "develop-ment" (PDF 724) and "con-tinuity" (PDF 727): joined to "development" and
  "continuity".

## Looks wrong in the original

Nothing. Every apparent misprint in the OCR ("tbat", "termeor", "valués") is the OCR's
reading; the page has the right word.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- The field-limiting sign in Q ⥏ α and Q* ⥏ α (Section C and *232) should get one
  rendering. This entry uses `\fieldlim`, because of the printed barbs (judgment 1).
