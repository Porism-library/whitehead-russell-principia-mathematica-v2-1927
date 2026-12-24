# Notes: *111. Double similarity (star-111)

PDF pages 120–128, printed pages 84–92. File: `source/entries/star-111.ptx`.

## What was done

- Pass 1: read every page image with the OCR text (`./scan pagetext 120 128`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against 300-dpi zooms; all mathematics read from zooms (one or
  more per display block; 600-dpi zooms where a sign or point was in doubt). House style follows
  star-100/star-101: each proposition is a display starting `{\ast}\mathbf{111{\cdot}NN}.`, with
  `xml:id` star-111-NN on the `md` (or on the first `mrow` for a proposition of several lines, as in
  star-100 to star-106); proofs are `<em>Dem.</em>` followed by an `md` with one `mrow` per printed
  line, cited propositions in brackets before the `&amp;`, and step numbers as `\tag{n}`. Citations
  of propositions outside this book follow each display as `<!-- XREF: ... -->`.
- References in the summary's prose to *111 propositions are `xref`s with `text="custom"`.
- Page comments `<!-- page N (PDF M) -->` at each printed page.
- Pass 3: `./scan validate` is clean, every reference has its target. 49 propositions, the same as
  the list on the pages. Displays counted per page against the images.

## Macro added to main.ptx

- `\newcommand{\trdescf}{\mathord{\text{‘‘‘}}}`: the triple inverted comma of T‘‘‘λ (*111·11 Dem.,
  PDF 122; *111·47 Dem., PDF 128).

## Conventions to add

- Triple inverted comma (R‘‘‘κ): `\trdescf`.
- Domain-limiting sign (α ↿ R, *35): `\upharpoonleft`, beside `\upharpoonright` for R ↾ β
  (PDF 123, *111·132 Dem.; PDF 125, *111·3 Dem.).
- The subscript ε of T_ε and of ε_Δ is written `\epsilon` (as in note-cardinal-correlators), not
  `\in`; the conventions file prescribes `\in` only for membership. A reviewer may want to fix one
  rule for the book.
- Double correlators κ s̄m̄ s̄m̄ λ: `\mathrel{\overline{\mathrm{sm}}\,\overline{\mathrm{sm}}}`;
  double similarity "sm sm": `\mathrel{\mathrm{sm}\,\mathrm{sm}}`.
- Multiplicative axiom "Mult ax": `\mathrm{Mult\,ax}`.
- Arrow over the reversed D (←ꓷ‘s‘λ, *111·01): `\overleftarrow{\convdom}`.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed)

- PDF 128, *111·53: "… κ, λ ∈ μ ∩ Cl excl‘ν . κ sm sm λ": no ⊃ before the consequent (checked at
  600 dpi). Kept as printed, with a comment.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 121: "correlator" with a broken a ("correl ιtor"), summary.
- PDF 122: a small raised dot after s̄m̄ in the summary's statement of *111·5 ("κ s̄m̄·λ"); not
  transcribed.
- PDF 123: a stray dot below the line of *111·12; not transcribed.
- PDF 123, *111·13 Dem.: "*50 5·52" printed without the first point; written *50·5·52.
- PDF 124, *111·21: "*73 04" printed without the point; written *73·04.
- PDF 128, *111·53: a stray dot below the line under "NC ."; not transcribed.

## Judgments for the reviewer

- PDF 121 and throughout: the sign printed as a C with a dot inside (S Ɛ sm) is read as the dotted
  inclusion of relations, `\dot{\subset}`, following star-106's note; it agrees with the summary's
  restatement of the same hypothesis as S ∈ κ s̄m̄ λ ∩ Rl‘sm.
- PDF 122 and 128: T‘‘‘λ (three inverted commas) appears in two proofs where the statements have
  T_ε“λ; kept as printed in each place.
- PDF 122: the summary's statements of *111·5, ·51, ·53 are run in as prose paragraphs, each
  beginning with the bold number, since the page sets them so (not as displays).
- Spacing such as "Crp (S)" against "Crp(S)" is typographic and not followed exactly.
- The short rule after the summary (PDF 122) is recorded in a comment, not drawn.
- In the summary on PDF 120, "Moreover T_ε‘β₁ (which is T“β₁) = α₁" is written with the closing
  parenthesis inside the math, `<m>T\pldescf\beta_1) = \alpha_1</m>`, as the page puts it.

Nothing unreadable.
