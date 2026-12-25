# Notes: part4-section-a (Section A: Ordinal similarity and relation-numbers)

Printed pages 295–297, PDF 331–333. The entry starts at the heading on PDF 331 and runs to the foot
of PDF 333; *150 begins on PDF 334.

## What was done
- Pass 1: manifest written (`manifest.md`) from the OCR text and the page images.
- Pass 2: prose from `./scan pagetext 331 333`, checked line by line against the page images
  and 300/600-dpi zooms; all mathematics read from the zooms. Page comments for 295, 296, 297.
- The figure on PDF 331 cropped with `./scan crop 331 96 186 177 76 1` →
  `assets/part4-section-a-figure-1.pdf/.svg`, in a `figure` with an empty caption (the original
  prints none) and a description, as star-116 does.
- Pass 3: `./scan validate` is clean; every reference has its target.

## Counts
Displays: PDF 331: 3, PDF 332: 2, PDF 333: 1; the file has 6 `md`. Figures: 1. No star-numbered
propositions, no footnotes.

## Judgments for the reviewer
- PDF 331: the figure stands between "without" and "change of order" in the print; it is set after
  that paragraph (comment in the file). Crop box should be checked against the edges in the build.
- The whole entry is one `paragraphs` titled "Summary of Section A" (the italic run-in heading, PDF 331).
- Notation follows star-151 (the neighbouring transcribed entry): `S{;}Q`, `\overline{\mathrm{smor}}`,
  `S{\dagger}`, `\breve{S}`; the relative product bar is `\mathbin{|}`, double bar `\parallel`;
  subscript epsilon in `S_\epsilon` (PDF 331, 332) is `\epsilon` as in other entries, while the
  membership relation listed with D and ι (PDF 332, last line) is `\in` per conventions.
- PDF 332: "S ‖ S̆_ε" — the breve stands over S with ε as subscript: `\breve{S}_{\epsilon}`.
- PDF 333: the ↑ in t₀‘C‘P ↑ t₀‘C‘P is the ↑ of *35, written `\uparrow` as in star-15x entries.
- References: *150, *151, *152, *153, *100, *102, *106 are `xref`s to their entries; "*102—6" is two
  xrefs joined by an em dash (link texts "*102" and "6"). *73 (PDF 332) is Volume I: printed text with
  an XREF comment. IT, IIT, AT (PDF 333) link to the prefatory statement's conventions, as star-110 does.
  "Part III, Section A" links to `part3` and `part3-section-a`.
- Line-end hyphens: "proposi-/tions", "propo-/sition" (PDF 333) joined; "relation-/number" (PDF 332)
  and "relation-/numbers" (PDF 333) keep the hyphen, as the entry prints "relation-numbers" mid-line.
- Df in the two displays of PDF 331 both end "Df." (confirmed at 600 dpi); PDF 332's first is "Df,",
  the second "Df.".

## Unreadable
Nothing.

## Looks wrong in the original
Nothing found.

## Renumbered divisions
None.

## Conventions to add
- An uncaptioned figure: `figure` with `<caption/>` (as star-116 already does).
- Relation-arithmetic notation (S;Q as `S{;}Q`, S† as `S{\dagger}`, barred smor) is not yet in
  conventions.md; star-151 and this entry agree on it. Note that main.ptx also has a `\rsemi` macro
  for the semicolon, which neither uses.
