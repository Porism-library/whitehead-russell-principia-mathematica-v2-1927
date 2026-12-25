# Notes: part3-section-a (Section A, printed pages 4–12, PDF 40–48)

## What was done

- Pass 1: read the OCR of PDF 40–48 and each page image; line positions from `./scan lines`; manifest written.
- Pass 2: wrote `source/entries/part3-section-a.ptx`. Prose from the OCR, checked line by line against
  zooms of every paragraph; all mathematics read from zooms (300 dpi, 400–600 dpi for the dense
  definitions on PDF 47 and for single glyphs). Page comments `<!-- page N (PDF M) -->` at every
  printed page start, including mid-paragraph ones (PDF 43, 44, 45, 46, 47).
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count checked against the page on every page (PDF 40: 2, 41: 4, 42: 4, 43: 10, 44: 6,
  45: 11, 46: 13, 47: 8, 48: 3).

## Structure

- The whole entry is the Section's summary. The italic subheading "Summary of Section A." (PDF 40) is the
  title of one `paragraphs` (`part3-section-a-summary`) holding all 28 paragraphs, as star-100 does for its
  summary. The chapter title is kept from the placeholder (the scan prints it in capitals on two lines,
  recorded in a comment).
- Displays with a word set at the left margin on the same line ("Hence", "But", "and", "Also", "whence",
  "Similarly", "Consequently", "We have obviously"): the word ends the preceding prose, the formula is the
  `md`. On PDF 45 the word "and" stands at the left of the fourth line of a six-line block of definitions;
  the block is split into two three-line displays with "and" between them.
- Aligned blocks of definitions are one `md` with `mrow`s aligned at "=" and at "Df".
- No renumbered divisions.

## References

- *63, *64, *65, *65·01, *65·1, *65·2, *70·01 (all Volume I): printed words in math plus
  `<!-- XREF: ... (Volume I, not in this book) -->`.
- "*100" (PDF 48): `xref` to `star-100`, text custom.
- Footnote titles *Grundlagen der Arithmetik*, *Grundgesetze der Arithmetik*, *Principles of
  Mathematics*: `pubtitle`. "Part II" of the Principles is outside the book; no XREF.

## Judgments for the reviewer

1. **ι with a breve** (PDF 47, display Nc‘ε_Δ‘κ = Nc‘ῐ‘κ): the mark over ι is a cup (breve), written
   `\breve{\iota}` (the converse of ι).
2. **ε_Δ** (PDF 46, 47): written `\epsilon_{\Delta}`, following star-114's choice, although the glyph is the
   same small epsilon that conventions.md transcribes as `\in` for membership.
3. **↓** (PDF 47, ↓α“α, ↓x“α): `\downarrow`, as in star-104/105.
4. **"Df" punctuation** kept as printed on each line: "Df." (PDF 40, 41, second line on 44), "Df ;" (42),
   "Df," (43, first line on 44), bare "Df" elsewhere.
5. **Quotation marks around the two displays on PDF 48** ("⊢ . α ε Nc‘α" and "∃ ! Nc‘α."): they are printed,
   and inside an `md` they cannot be `<q>`; written `\text{“}` … `\text{”}`. A reviewer may prefer another form.
6. **"i.e." inside the display on PDF 47** (↓α“α ⊂ t₀¹‘α, *i.e.* ↓α“α ε t‘t₀¹‘α): kept in the display
   as `\textit{i.e.}`, since the page sets both formulas on one display line.
7. **x ≠ y** (PDF 40), printed as = with a vertical stroke: `\neq` (as star-114).
8. In the text, the bare symbols Nc, NC, sm when standing alone in quotation or as names ("the relation Nc")
   are plain text, as in star-100; anything with an argument, subscript or superscript is math.

## Faint or damaged marks (kept at their sensible reading, with a comment)

- PDF 45, "This leads to": the t is broken in the print and reads "co"; transcribed "to".
- PDF 45, "the same cardinal·in the next type": a raised speck between the words; ignored.
- PDF 47, display ε_Δ‘κ = ↓α“α: the κ is damaged (looks like a script ϰ); read as κ.
- PDF 47, b₀‘R = t₀‘Ɑ‘R: a dot under the converse-domain sign, taken for a speck.
- PDF 44, a dot over the W of "We will call cardinals": speck, ignored.

## What looks wrong in the original

Nothing confirmed. OCR errors not in the print (checked on zooms): "scen", "cither", "vreatest",
"nuinbered", "1t", "1s".

## Conventions to add

- Printed quotation marks around a displayed formula: `\text{“}` … `\text{”}` inside the `md`.
- ι with a breve (converse of ι): `\breve{\iota}`.
- ε_Δ: `\epsilon_{\Delta}` (already used by star-114, not yet in conventions.md; it departs from the
  membership rule `\in` for the same glyph).
