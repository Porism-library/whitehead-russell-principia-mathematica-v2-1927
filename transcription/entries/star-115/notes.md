# Notes: star-115 (*115. Multiplicative classes and arithmetical classes)

Printed pages 130–137, PDF 166–173. File `source/entries/star-115.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page; every formula read from 300–600 dpi zooms
  (`zoom/`). The entry begins at the heading on PDF 166 (the upper part of that page is blank after
  *114) and ends at the foot of PDF 173 (*115·63); *116 begins on PDF 174.
- Structure follows star-110: the summary is a `paragraphs` "Summary of *115"
  (`star-115-summary`); each proposition is a display beginning with its bold printed number, with
  `xml:id` `star-115-NNN` (e.g. `star-115-502`, which note-cardinal-correlators cites); proofs are
  `<em>Dem.</em>` plus a display with hand tags (1), (2), …; references inside mathematics carry an
  XREF comment after the display (Volume I numbers marked "not in this book").
- Pass 3: `./scan validate` is clean; every reference has its target. Displays counted page by page
  against the scan: all present.

## Macro added

- `\tpldescf` = `\mathord{\text{‘‘‘}}`, the triple inverted comma of D‘‘‘λ, T‘‘‘λ (PDF 167, 171).
  It needs a check in the built PDF (three ‘ characters in `\text`).

## Conventions to add

- Triple inverted comma: `\tpldescf` (above).
- ε standing as a relation, not as the membership sign (R ⊂̇ ε in *115·17 Dem., PDF 168; ε ↾ κ in
  *115·24, PDF 169; ε ⇃‘‘κ in *115·153–154, PDF 168): written `\epsilon`; membership stays `\in`.
- Barred down arrow of *85 (P ⇃‘‘α, ε ⇃‘‘κ; *115·152–154, PDF 168): the page shows a downward arrow
  with a bar across its top (like ↧). Written `\downharpoonleft`, following note-cardinal-correlators,
  which already uses it for the same sign. A reviewer may prefer another rendering for the whole book.
- Domain-limiting sign of *35, (R‘‘γ) ↿ R (*115·6–·63, PDF 167, 173): `\upharpoonleft` (a stroke with
  a barb at the top on the left), against ↾ `\upharpoonright`.
- Relational inclusion (⊂ with a dot inside, R ⊂̇ ε, PDF 168): `\mathrel{\dot{\subset}}`, as other
  entries already do.
- D_ε, T_ε, T̆_ε: `\mathrm{D}_{\epsilon}`, `T_{\epsilon}`, `\breve{T}_{\epsilon}` (as star-11x entries).

## Looks wrong in the original (kept as printed)

- PDF 173, *115·61: "R‘‘γ ∈ Cls³ excl" (superscript 3 clear at 600 dpi) where *115·601/·602/·62/·63
  have Cls².
- PDF 172, *115·502 Dem. line (3): "T ↾ ṡ‘Prod‘λ", a clearly dotted s, where the proposition and
  line (1) have s.

## Faint marks (sensible reading kept, comment in the file)

- Missing raised point in printed numbers: "*115 51" (summary, PDF 167), "*115 01" (PDF 167),
  "*115 131" (PDF 168), "*37 321·231" (PDF 171), "[*30 37]" (PDF 173, *115·601), "*115 601"
  (PDF 173, *115·602 and *115·61), "*84 25" (PDF 173), "*115 63" (PDF 173). The point is supplied.
- PDF 170, *115·34: a small stray mark after "Cls³" ("Cls³'arithm"); not transcribed.
- PDF 171, *115·35: "[*115·34·33·32]", the 4 slightly broken.
- PDF 173, *115·61: "sm" worn (looks like "sın").
- PDF 166: a speck under "denote"; ignored.

## Judgments for the reviewer

- PDF 166, the four summary lines (*115·141, ·142, ·143, ·16 with "by *83·66," etc.) are one display
  of four rows; they carry no `xml:id` (the ids are on the propositions themselves, PDF 168).
- PDF 166 and PDF 168, *115·16 is printed "Prod‘κ ⊂ Nc‘κ" (no Π) both times; kept.
- PDF 169: the display "α, β ∈ κ . ∃! s‘α ∩ s‘β . ⊃_{α,β} . α = β," is printed inside quotation
  marks. A display cannot sit in a `<q>`, so the marks are typed characters in `\text{“}`/`\text{,”}`
  inside the display (a comment says so). The other quoted formulas on that page are inline and use `<q>`.
- PDF 170, "Now Prod‘‘κ = D_ε‘‘ε_Δ‘‘κ.": "Now" stands at the left of the display line; it is set as
  the paragraph's words before the display.
- PDF 171, "… namely κ ∈ Cls³ arithm … / and κ ∈ Cls³ arithm …": one display of two rows, "and" in
  the first column.
- PDF 171, *115·41: the substitution "*115·4 D/T" in large brackets is
  `\left[{\ast}115{\cdot}4\,\frac{\mathrm{D}}{T} … \right]`.
- PDF 172, *115·45 Dem. line (7): the bracket "[*71·55 . *72·13·161]" stands at the left margin
  with "⊃ :." after it, so it is set in the second column rather than as a reference column.
- Prose references: own propositions are `xref`s; *113 (whole entry) is an `xref` to star-113;
  *83, *84, *85, *85·44 are Volume I, *250·5 Volume III (comments); *114·51, ·52, ·601, ·64·65 and
  *174·42 are XREF comments to star-114 / star-174 (placeholders now).

## Renumbered divisions

None.

## Unreadable

Nothing.
