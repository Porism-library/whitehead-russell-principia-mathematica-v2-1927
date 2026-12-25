# Notes: *164. Double likeness (star-164)

## What was done

- Read job.yml, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and the finished
  neighbours star-111, star-154, star-155 for the house style (proposition displays, Dem. blocks,
  XREF comments, notation).
- Pass 1: looked at each of PDF 401–410 for its layout; manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the page images; every formula read from
  300-dpi zooms (`zoom/`), the arrows of *164·33 at 600–800 dpi.
- Pass 3: `./scan validate` is clean; every reference has its target (including
  `star-111-01`, `star-111`, `star-166`).
- Display count checked page by page against the scan (summary PDF 401: 5; PDF 402: 8; and each
  proposition, Dem. and the two displays of the note after *164·31).

## Macro added

- `\crossup` = `\mathbin{\uparrow\mkern-9.5mu{\scriptstyle -}}`: the up-arrow with a horizontal
  crossbar printed in "P ⤉ Q", "R ⤉ S" in the first line of the Dem. of *164·33 (PDF 407,
  citing *160·47). Built from shared constructs because the print preamble cannot be changed
  by an entry job and a Unicode ⤉ (U+2909) might have no glyph. The reviewer should look at it
  in the built PDF and HTML; *160 (not yet transcribed) will define the sign and may want the
  same macro.

## Conventions to add

- Double likeness: `\mathrel{\mathrm{smor}\,\mathrm{smor}}`; the class of double correlators (both
  words barred): `\mathrel{\overline{\mathrm{smor}}\,\overline{\mathrm{smor}}}` (parallel to star-111's sm sm).
- S† is `S{\dagger}`, S†;Q is `S{\dagger}{;}Q`, (S†)↾C‘Q is `(S{\dagger}) \upharpoonright C\descf Q`.
- The cup with a dot inside (M ∪̇ N, *164·33) is `\mathbin{\dot{\cup}}`.
- The sum of two relations P ↓ Q (a bold down-arrow) is `\mathbin{\downarrow}`.
- The up-arrow with a crossbar (P ⤉ Q, *160·47) is `\crossup`.

## Renumbered divisions

None.

## Faint or broken marks (kept at the sensible reading, with a comment in the source)

- PDF 403, *164·12: the dot after "1 → 1" is printed low and comma-like; read as the usual dot.
- PDF 403, *164·142: the point of "*150·32" is not visible ("*150 32").
- PDF 404, Dem. of *164·16: "*164 1" with a faint point; read as *164·1.
- PDF 405, *164·181: a small dot at the foot of the space between "C‘Σ‘Q" and "⊂"; not transcribed.
- PDF 405, *164·201 and *164·22: the point of the number is not visible ("*164 201", "*164 22").
- PDF 409, *164·431: the subscript Δ of ε_Δ is broken (open angle); read as Δ.
- PDF 409, *164·44: "excl" printed with a broken l ("exc!").
- Specks not transcribed: PDF 401 above "difficulty"; PDF 402 before "of the"; PDF 408 in the
  margin before "Dem." of *164·413; PDF 409 above the ⊃ ending the first line of *164·433.
- PDF 406, Dem. of *164·3: line (1) ends "P = S†;Q ." with a full stop before the label; kept
  as printed.

## What looks wrong in the original

Nothing found that changes the mathematics.

## Judgments for the reviewer

- PDF 402: the summary line "*164·201·211·221. Double likeness is reflexive, symmetrical and
  transitive." is a bold label followed by prose, set as a paragraph with the label in `<m>`,
  not as a display.
- PDF 402: "(Cf. note to *164·31, below.)" is linked to the paragraph after *164·31 on PDF 406
  ("This proposition has the merit…"), id `star-164-31-note`.
- PDF 407: the down-arrow of P ↓ Q (*160's sum of two relations) and the crossed up-arrow of
  *160·47 were told apart on an 800-dpi zoom; *160 is not yet transcribed, so the reading of the
  crossed arrow should be checked against *160 when it is.
- PDF 405, *164·21 step (5): the substitution "(4) S̆, Q, P / S, P, Q" is a `\frac`, as in star-154.
- PDF 409, Dem. of *164·43 step (3): the bracketed reference "[*164·42 (R|T)/R]" is set with
  `\left[ … \right]` to match the tall brackets of the print.
- Proof layouts (indentation of continuation lines) follow the print approximately with
  `\qquad`; the left column holds the bracketed references, as in star-154.
- The ⊂ with a dot inside in *164·16 and *164·47 (and Dem. of *164·413) is `\dot{\subset}`
  (relational inclusion), as in star-113/154.
- References to *150, *160, *162, *163 (entries in this book still placeholders) are XREF
  comments; Volume I numbers (*22, *30, *35, *37, *41, *60, *71, *72, *83, *88) and Volume III
  (*251·6, *251·61) are marked not in this book.

## Macros, settled when main was merged in

The macro `\crossup` this entry first added is now the book's `\relsum` (from *161), the same printed sign (PDF 377 and 407). This entry adds no macro. The names in the notes above and in the manifest are the ones first used.
