# Manifest: Prefatory statement of symbolic conventions

Entry `prefatory-statement`, a `preface` in the front matter of *Principia Mathematica*,
Volume II (2nd ed., 1927). Printed pages vii–xxxi = PDF 11–35 (PDF n = page n−4 in
roman numerals). It begins at the heading on PDF 11 and ends at the foot of PDF 35; the next
entry (Part III) begins on PDF 37.

## 1. Front matter

- Title as printed (capitals): PREFATORY STATEMENT OF SYMBOLIC CONVENTIONS. No byline,
  no date. Running head "PREFATORY STATEMENT" on every page after the first, and the
  signature marks "R &amp; W II", "b" (PDF 21) and "b 2" (PDF 23): left out.

## 2. Divisions

The opening paragraph (PDF 11) has no heading. Then come seven sections, each printed with
a Roman numeral and an italic title. A `preface` admits neither `introduction` nor
`section`, so each section is a titled `paragraphs` with its numeral in the title, and
the opening paragraph is a plain `p` (see notes.md):

| printed | title | PDF | xml:id |
|---|---|---|---|
| I. | General Observations on Types | 11 | prefatory-statement-general-observations |
| II. | Formal Numbers | 17 | prefatory-statement-formal-numbers |
| III. | Classification of Occurrences of Formal Numbers | 22 | prefatory-statement-classification |
| IV. | The Conventions IT and IIT | 25 | prefatory-statement-conventions-it-iit |
| V. | Some Important Principles | 28 | prefatory-statement-principles |
| VI. | Conventions AT and Infin T | 32 | prefatory-statement-conventions-at-infin |
| VII. | Final Working Rule in Arithmetic | 35 | prefatory-statement-final-rule |

Run-in italic heads (italic opening words of their `p`, each with an id): Principle of Arithmetical Substitution
(PDF 28), Principle of Identification of Types (PDF 30), Recognition of Particular Cases
(PDF 31), Ambiguity of NC (PDF 32), General Arithmetical Convention (PDF 32); the small
capitals run-in head Rule of Indefinite Numbers (PDF 35).

## 3. Numbered items

The entry has no numbered items of its own. It names its conventions IT, IIT, AT, Infin T
(paragraphs with ids `prefatory-statement-conv-it`, `-conv-iit`, `-conv-at`,
`-conv-infin`, `-rule-indefinite`). It quotes propositions of Part III by their star
numbers (*100·35, *100·42, *100·44, *100·511, *100·521, *101·28, *101·38, *110·54,
*116·63, *117·108, *120·53 twice, *100·42 again, *110·402, *110·41, *100·35 again,
*126·01): each a display with the star number written by hand, as the sibling entry
`note-cardinal-correlators` does, with an `Original` comment and an `XREF` comment.
Proof lines labelled (1), (2), (3), (4) (PDF 29, 30, 32, 34) use `\tag{}` in their
`mrow`s; they are cited only inside the same demonstration.

One footnote (PDF 14, "But cf. next page ..."), whose "next page" is an `xref` to the
paragraph on PDF 15 that states the principle more exactly.

## 4. Numbering

No numbering of its own; the book keeps PM's printed numbers (conventions.md).

## 5. Macros and notation

Existing macros used: `\descf` (‘), `\pldescf` (“). Added: `\intcc` for the interval
sign with a bar at each end, R(x ⊢—⊣ y) (*121·02, PDF 34).

Written out: `\vdash`; dots `\mathrel{.}`, `:`, `\mathrel{:.}`; `\supset`, `\equiv`,
`\vee`, `\sim`; `\exists\,!\,`, `\mathrm{E}!\,`; `\in` for ε; `\cap`, `\cup`;
`\mathrm{Nc}`, `\mathrm{NC}`, `\mathrm{N}_0\mathrm{c}`, `\mathrm{sm}`, `\mathrm{Cl}`,
`\mathrm{Kl}`, `\mathrm{Rl}`, `\mathrm{Indiv}`, `\mathrm{Prog}`, `\mathrm{Hp}`,
`\mathrm{Df}`; `+_{\mathrm{c}}`, `-_{\mathrm{c}}`, `\times_{\mathrm{c}}`; `\aleph_0`;
`\varpi` for the curly pi ϖ; `\overrightarrow{\mathrm{sm}}` (PDF 17); `\hat{x}`,
`\hat{\phi}`; `\breve{R}`; `\neq` for the old not-equal sign; `\geqslant`, `\leqslant`;
star numbers `{\ast}100{\cdot}35`.

## 6. Bibliography

None.

## 7. Figures and tables

None.

## 8. Render risks

`\overrightarrow{\mathrm{sm}}`, `\intcc` (built from `\vdash` and `\dashv`), `\varpi`.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept as printed)

- PDF 12: no full stop after "difficult points".
- PDF 14: no full stop after "(*20, *21)".
- PDF 22: "*106 21·211·212·213", the point after 106 missing.
- PDF 25: "‘meaning.”", an opening single mark with a closing double.
- PDF 30: no full stop after "arithmetical" before "These".
- PDF 32: *100·35 quoted with "⊢ :" where PDF 23 has "⊢ :.".
- PDF 35: "Nc ind = Nc induct" in *126·01 and "Nc ind" in the next line, against "NC ind"
  elsewhere.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a book of 1927).
