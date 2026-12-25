# Notes: *120. Inductive cardinals (star-120)

PDF pages 236–261 (printed 200–225). Transcribed into `source/entries/star-120.ptx`.

## What was done

- Read the job, `conventions.md`, the skill (SKILL.md, scans.md, pitfalls.md) and an existing entry
  (star-115) for the book's markup of propositions, proofs and references, and followed it.
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page looked at once whole, then read from 300-dpi zooms in bands of 8–12 lines
  (600 dpi where a sign was in doubt). Prose from the OCR text checked against the image; all
  mathematics from the zooms.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts in the file: 136 propositions and definitions with ids `star-120-NNN`, 237 `md`
  displays (statements, proofs, and displays in the prose), 26 page comments (PDF 236–261).
- Macro added to `source/main.ptx`: `\riota` (`\mathord{\text{℩}}`), the inverted iota of
  description, used once in the summary and once in *120·412 (PDF 237, 246).

## Structure and markup decisions (for the reviewer)

- Summary (PDF 236–238) is a `paragraphs` titled "Summary of *120", as in star-115. The propositions
  it quotes are displays without ids; the ids are on the propositions themselves.
- Each proposition is a `p` holding an `md` with the bold printed number; the proof is a separate
  `p` beginning `<em>Dem.</em>` and an `md` whose left column (`[*…]` references) is before the `&`,
  as in star-115. Steps (1), (2)… are `\tag{n}`. The horizontal indentation of continuation lines
  is approximated with `\qquad`.
- Page breaks inside a proof (*120·4622, PDF 251→252) and inside a paragraph (PDF 253→254) carry the
  page comment at the break, inside the `md` / `p`.
- Summary reference "(*120·45·450)" (PDF 238): the page prints ·450, but the proposition is printed
  *120·4501 (PDF 250); the printed text is kept and the second link goes to `star-120-4501`, with a
  comment.
- "the prefatory statement" (PDF 240) is an `xref` to the entry `prefatory-statement`.
- References to propositions in other entries are printed text plus `<!-- XREF: … -->`; in
  proofs, one comment after each `md` lists all the outside references of that proof
  (star-100 … star-119 by entry id; Volume I numbers marked "not in this book").
  References to Part II Section E, *38, *90, *83·9·904, *62·231 are Volume I; Part V Section E is
  Volume III.

## What looks wrong in the original (kept as printed; each confirmed on a 300/600-dpi zoom)

- PDF 245, *120·41 Dem., line after (9): "sm_ξ“ν = N_ξC induct", with a two-bar "="
  where "∈" is meant. Kept, comment in the file.
- PDF 246, *120·417: hypothesis "μ ∈ N0C − ι‘0", while the rest of the proposition is about γ.
- PDF 244, *120·32 Dem. (3): "(α +c 1)ξ = Λ" without the subscript ξ that (4) and (5) have.
- PDF 250, *120·451 Dem., line after (1): "(α′ + β′)ξ" three times with a plain "+" (no subscript c).
- PDF 261: no *120·763 is printed (762 → 764). Not an error necessarily; noted.

## Faint or broken marks (kept at the sensible reading, comment in the file)

- PDF 236 (summary *120·11) and PDF 240 (*120·101): the point after the last ⊃ has a faint mark
  above it; read as ".".
- PDF 237, *120·4232 in the summary: first subscript of N broken (open n); read η, as in the second
  and as on PDF 247.
- PDF 237, *120·414 in the summary: speck over μ.
- PDF 243 (*120·23 Dem. (1), *120·251 reference), PDF 249 (*120·434), PDF 254 (*120·5 Dem.),
  PDF 258 (*88·2), PDF 261 (*120·766): stray specks, not transcribed.
- PDF 245 *120·33, *120·41; PDF 253 "*120 13": point of the number not visible; supplied.
- PDF 245, *120·41 Dem.: "*110 6·4" read as *110·6·4 (first point not visible).
- PDF 254, *120·493: second ≡ faintly printed with a broken bar; read ≡.
- PDF 255, *120·512 Dem. (2): membership sign heavy and damaged; read ε (\in).

## Judgments a reviewer should check

- Inverted iota (℩) written with the new macro `\riota` (PDF 237, 246). The PDF build needs a font
  with U+2129; if it is missing, the macro may need a LaTeX-side definition (e.g. a rotated ι) in the
  book's preamble, which this job may not edit.
- "~ε" written `\mathrel{\sim\in}`; "~∃!" written `\sim \exists !\,`.
- "(+c 1)*" as `(+_{\mathrm{c}} 1)_{\ast}`, and the relation used between its terms with thin
  spaces: `\alpha \, (+_{\mathrm{c}} 1)_{\ast} \, 0`.
- Arrowed relations: M with a left arrow and asterisk (*120·25, PDF 243) as `\overleftarrow{M}_{\ast}`;
  ε with left arrow (*120·63, PDF 258) as `\overleftarrow{\epsilon}`.
- Dotted signs in *120·762 (PDF 260): `\dot{\cap}`, `\dot{\cup}`, `\dot{\Lambda}`.
- t³‘x, t²‘x (*120·61, PDF 257) as superscripts `t^{3}\descf x`.
- *120·424 Dem. (4), PDF 248: the reference [*110·56] stands inside the proof's indent, not in the left
  column; it is placed after the `&`.
- "Similarly" lines in proofs (PDF 250, 255, 256) are `\text{Similarly}` in the formula column.

## Conventions to add

- Inverted iota of description: `\riota` (macro added).
- "NC induct", "Cls induct", "N_ηC induct", "Cls_ξ induct": `\mathrm{NC\ induct}` etc. (star-126 already
  writes `\mathrm{Nc\ induct}` this way).
- Not-a-member "~ε": `\mathrel{\sim\in}`.
- Ancestral of a relation, R*: subscript `_{\ast}`; R_po: `_{\mathrm{po}}`.
- Relation with a left arrow over it: `\overleftarrow{…}`.
- Dotted cup and cap (relations): `\dot{\cup}`, `\dot{\cap}`.

## Renumbered divisions

None.

## Unreadable

Nothing.
