# Notes: *126. On typically indefinite inductive cardinals (star-126)

PDF pages 321–326, printed pages 285–290. The entry begins at its heading at the top of PDF 321
and ends at the foot of PDF 326; Part IV begins on PDF 327.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-126.ptx`. The prose comes from the OCR, checked line by line
  against the images. All the mathematics was read from zooms at 300 dpi; the relation signs
  (≡ against ⊃, ⩾, >, <, ≠) were read at 450–600 dpi where they mattered (*126·13, *126·151 in
  the summary list and in the text, *126·33).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count for each page, checked against the file: PDF 321 0, 322 1, 323 1, 324 9,
  325 13, 326 7.
- No new macros. No figures.

## Structure and markup choices (for the reviewer)

- The summary (run-in italic heading "Recapitulation of Conventions and Summary of *126.") is a
  `paragraphs` `star-126-summary`. It runs to the short rule on PDF 324. The propositions follow
  directly in the chapter, as in star-122.
- The propositions keep their printed numbers (conventions.md). Ids are `star-126-NNN`. Where a
  proposition's display has two lines (its citation set on a second line), the id is on the
  first `mrow`, because the schema does not allow an id on an `md` that holds `mrow`s.
- The copy of *126·01 on PDF 323 and the list of important propositions on PDF 324 are
  quotations inside the summary. They have no ids, since the ids belong to the propositions
  themselves.
- The conventions IT and IIT (PDF 322) and AT (PDF 323) are paragraphs with ids
  (`star-126-conv-it`, `-conv-iit`, `-conv-at`), set in roman as printed. The later
  mentions in this entry ("convention (AT)", "convention AT", "the outcome of IT, IIT, and AT")
  link to them, not to the prefatory statement's versions.
- PDF 323, "*Definition.* An *arithmetical equation* is ...": I kept the run-in italic head
  as words of a paragraph (`star-126-def-arithmetical-equation`), as the prefatory statement
  does with its run-in heads. I did not use a `definition` block, which would print a
  PreTeXt number that the original does not have. A reviewer may prefer the block.
- "Rule of Indefinite Numbers" (italic on PDF 324, roman on PDF 325) is kept as words, with no
  link to the prefatory statement's paragraph `prefatory-statement-rule-indefinite`.
- "prefatory statement" / "Prefatory Statement" link to `prefatory-statement`. "the Summary of
  this number" (PDF 324) links to `star-126-summary`. "*102", "*100", "*101", "*110", "*113",
  "*116", "*117", "*119" in the prose link to their chapters.
- References inside the mathematics are not links. Each display that cites other entries is
  followed by an XREF comment. *60·34 and *63·661 are in Volume I.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 324: the definition *126·01 reads "NC ind = Nc induct − ι‘Λ", with a small c in
  "Nc induct". Its copy in the summary (PDF 323) reads "NC induct".
- PDF 324: in the summary's list, *126·13 is grouped with ·14·15 under ⊃. The proposition
  itself on PDF 325 has ≡. Both are kept as printed.
- PDF 322: convention IT here omits the first clause ("All logical occurrences of the same
  formal number are in the same type") that IT has in the prefatory statement. It also says
  "after the assignment of types" where the prefatory statement has "to those types which
  remain ambiguous after ...". Kept as printed.
- PDF 325, *126·23 Dem. line (2): "Hp(1) . 2^μ ⩾ ν . ⊃ . ∃! sm‘‘ν ∩ t‘t‘α", with ν, as
  printed.

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 325: the number of *126·151 is printed "*126 151", with a space and no raised point. It
  is read as *126·151 (id `star-126-151`), and a comment records what the page shows.
- PDF 322: a speck over the e of "the cases". PDF 323: a speck under "value". PDF 324: a speck
  before the tag (2) of *126·1, and a stray mark in the margin beside *126·12. PDF 325: specks
  after "con-" and beside the citation of *126·141. None of these is the book's.
- OCR errors corrected from the image without comment: "saine" (same), "isnot" (is not),
  "algo" (also), "Infinax" (Infin ax), "LIT" (IIT).

## Letters checked

- The subscript in *126·101 (μ_λ, ν_λ) is λ.
- The variable in *126·4–·53 is ϖ (`\varpi`), as in star-117.
- In the prose of PDF 321 the letters are α, κ, μ, ν, in agreement with conventions.md.

## Conventions to add

- `NC ind` is `\mathrm{NC\ ind}`, with the space, like `\mathrm{NC\ induct}` in star-122.
- A two-line proposition (the statement, then its bracketed citation on the next line) is an
  `md` of two `mrow`s, with the proposition's id on the first `mrow`.

## Renumbered divisions

None.

## Unreadable

Nothing.
