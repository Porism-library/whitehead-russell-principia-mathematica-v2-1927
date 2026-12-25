# Notes: *123 ℵ₀ (printed pp. 260–269, PDF 296–305)

## What was done
- Read the skill's SKILL.md, scans.md and pitfalls.md, the book's conventions.md, and star-119 (with its notes
  and review) as the model for a proposition chapter. The summary is a titled `paragraphs`. Each proposition is a
  display that begins with its bold printed number and has `xml:id` star-123-NNN. Proofs are `<em>Dem.</em>`
  paragraphs with `mrow`s, the hint in brackets before the `&amp;`, and the steps tagged `\tag{n}`.
- Prose is from the OCR, checked against 300-dpi zooms. All the mathematics was read from 300-dpi zooms of every
  part of the ten pages, and from 600-dpi zooms for the doubtful marks listed below.
- There is a page comment for each of pp. 260–269. The entry fills PDF 296–305 from the heading to the foot of
  305; nothing from *122 or *124 is on these pages.
- No macros were added and there are no figures. `./scan validate` is clean, and every reference has a target.
- The title is `<m>\aleph_0</m>`. Validation asked for a `shorttitle` because the title contains math, so one was
  added: `<shorttitle>ℵ₀</shorttitle>` (Unicode, as the placeholder had it, for running heads and the TOC). A
  reviewer should check that ℵ₀ renders in the PDF running head; the book's latex-image preamble maps ℵ and ₀,
  but that preamble may not cover the main document.

## Display count (per page, from the scan)
- PDF 296: 6 (*123·21·23; "μ, ν ∈ NC induct . … ⊃ . μ = ν."; ·25·26; ·27; ·31; ·311).
- PDF 297: summary ·321, ·322, ·34, "∃ ! ℵ₀ . ⊃ . ℵ₀ ∈ NC,", ·36, ·37, then the group ·41/·421/·422/·52/·53
  (one `md`, five `mrow`s); then the body ·01, ·02, ·1, ·101, ·11, ·12.
- PDF 298–305: one display per proposition and one per Dem. The proof of *123·5 crosses from PDF 303 to 304
  and is split into two displays at the page turn, with the page comment between them.

## Judgments for the reviewer
- *123·21 Dem, line (4) (PDF 298): "B‘N = 0" has a broken 0 with a tail, so that it looks like "Q". Read as 0,
  the value the proposition states.
- *123·361 (PDF 301) is printed "*123 361", *123·47 (PDF 303) "*123 47", and the hint in *123·44 Dem (PDF 303)
  "[*103 26]": the point is not visible in any of them. It is supplied.
- *123·43 Dem (PDF 302): after "⊢" there is a colon and then a dot set at mid-height. Written ":." because three
  dots are printed. The scope would read the same with ":".
- *123·22 (PDF 298): the sign in "(+c 1)↾NC induct" has a single barb at the top, so it is written
  `\upharpoonright`. In N⥏t³‘x (*123·24, ·25, summary) the sign has barbs at top and foot, so it is `\fieldlim`
  (conventions.md). In *123·23 Dem, "NC induct ↿ (+c 1)_*" has the barb on the left, so it is `\upharpoonleft`.
- *123·3 Dem (PDF 299): in "Nc‘R (B‘R ⊢⊣ x)" the sign is a bar with an upright stroke at each end, the closed
  interval of *121, written with the existing macro `\intcc`.
- The arrows over R_*, N_*, P_*, Q_*: written `\overleftarrow{R}_{\ast}`, with the arrow over the letter only.
  On the page the arrow is centred over the letter and reaches slightly over the asterisk.
- The specks listed here do not change the meaning and are not transcribed; each has a comment. They are after
  ℵ₀ at the end of *123·25·26 (PDF 296); after the bracket of *123·11 (PDF 297); under the 3 of the number
  *123·321 and after the number *123·322 (PDF 301); over the "=" of *123·422 (PDF 302); beside the exponent in
  "ℵ₀² = ℵ₀" (PDF 303); over the 3 of "*123·3" in *123·5 Dem (PDF 304); and in "Hp . ⊃" of *123·47 Dem, where a
  broken dot is read as a dot.
- Summary, "since Λ ∈ NC" (PDF 297): printed with ∈, not ∼∈. This is correct, since Λ is an NC.
- *123·24 Dem, line (1) (PDF 299), ends "∈ 1 → Cls"; the proposition has "∈ 1 → 1". Both are as printed, and
  the argument needs only 1 → Cls at that step.
- References in the prose to propositions of *120 and *122 have XREF comments, because those entries are still
  placeholders. "proved in *122" is an `xref` to the whole entry star-122. References to *123's own propositions
  in the prose (*123·3, ·32, ·322, ·5) are `xref`s.

## Looks wrong in the original (kept as printed)
- *123·5 Dem, line (3) (PDF 304, checked at 600 dpi): "Y = (μ +c 1)_Q ↓ (ν −c 1)_Q". Every other place has
  (μ +c 1)_P for the first member.
- *123·504 (PDF 305): the hint is "[*123·34 . *120·414]". *123·34 (ℵ₀ = Nc‘(NC induct ∩ t³‘x)) seems unrelated,
  and *122·34 may be meant. Kept as printed.

## Renumbered divisions
None.

## Conventions to add
- NC induct `\mathrm{NC\,induct}`; Cls induct `\mathrm{Cls\,induct}`; Infin ax (x) `\mathrm{Infin\,ax}\,(x)`, to
  match the book's existing `\mathrm{Mult\,ax}`.
- Prog `\mathrm{Prog}`; Cls ex² excl `\mathrm{Cls\,ex}^2\,\mathrm{excl}`.
- The ancestral with an arrow, \overleftarrow{R}_*‘x, is `\overleftarrow{R}_{\ast}\descf x`; the ancestral as a
  relation between terms is `\mathrel{R_{\ast}}`; R_po is `R_{\mathrm{po}}`; and B with a right arrow is
  `\overrightarrow{B}`.
- The ordinal couple x ↓ y (*55) is `\downarrow`; ℵ₀ is `\aleph_0`, and ℵ₀ with an exponent is `\aleph_0^{\nu}`.
- =|= is `\neq` (scans.md).
- The definition-with-scope label is "Dft [*123—4]", written `\mathrm{Dft}\ [{\ast}123\text{—}4]`.
