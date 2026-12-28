# Transcription conventions: Principia Mathematica, Volume II

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/whitehead-russell-principia-mathematica-v2-1927-glyphs.png`.

## Glyphs

- **printed numbers**: Keep the printed star numbers (*120·4501, with the raised point) as printed, in place of PreTeXt numbering (maintainer's decision in the catalog note).
- **groups of dots**: Groups of dots (. : :. ::) are brackets as well as 'and'; keep the exact count and arrangement as printed (catalog warning).
- **inverted commas as operators**: The single and double inverted commas in R‘y and R“β are operators, not quotation marks (catalog warning); transcribe them with one fixed macro each, never as LaTeX quotes.
- **dotted signs**: Dotted signs (∩, ∪, −, Λ, V, 1, 2, + with a dot over them) differ from the undotted ones (catalog warning); small marks on relation letters (breve, arrows, limited-domain hooks) and subscripts change the meaning.
- **ε (membership) / ∈**: Membership is printed as a small Greek-style epsilon ε, lower than a capital and without the long bar of ∈; no other epsilon was seen. Transcribe as \in. Write: `\in`. (see PDF 105, 203)
- **ν / v (and ∨)**: ν (Greek nu, the usual cardinal variable) is italic, with a rounded, curling right stroke; disjunction is a heavier upright v set between dots ('. v .'), transcribed \vee. A Latin italic v was not seen in formulas. Write: `\nu, \vee`. (see PDF 203, 105)
- **α / a**: α (italic Greek alpha, a class) is a round closed bowl with a short tail at the right; prose a is an upright roman a. A Latin italic a was not found in the formulas checked; treat every alpha-shaped letter in a formula as α. Write: `\alpha`. (see PDF 40)
- **κ / k**: κ (italic Greek kappa, a class of classes) has a short, compact form with no ascender; a Latin k has a tall ascender and was not seen in formulas. Write: `\kappa`. (see PDF 105)
- **> / ⩾ / < / ⩽**: Greater and less (*117) are printed as > and <; greater-or-equal and less-or-equal as ⩾ and ⩽, with a slanted lower bar parallel to the lower stroke. Transcribe as > < \geqslant \leqslant. Write: `>, <, \geqslant, \leqslant`. (see PDF 203)
- **∃ (reversed E)**: The existential sign is a rotated/reversed E (Ǝ), as in (∃α, β) and ∃ ! Cl‘α; transcribe as \exists, and E! (roman E with !) as \mathrm{E}!. Write: `\exists`. (see PDF 203)
- **⊃ (implication) / ⊂ (inclusion)**: Implication is the heavy horseshoe opening left (⊃) set between dots; class inclusion is the opposite curve (⊂, often printed with a short base like 'C' in OCR). Transcribe \supset and \subset. Write: `\supset, \subset`. (see PDF 105, 396)
- **Λ / Λ̇ (dotted)**: The null class is a plain capital Λ; the null relation is Λ with a dot over it. Transcribe \Lambda and \dot{\Lambda}. Write: `\Lambda, \dot{\Lambda}`. (see PDF 396)
- **sm / s̄m̄**: 'sm' (similar) is roman; with a bar over both letters it is a different sign (the class of correlators, *73·01). Transcribe \mathrm{sm} and \overline{\mathrm{sm}}. Write: `\mathrm{sm}, \overline{\mathrm{sm}}`. (see PDF 105)
- **ℵ₀**: Hebrew aleph with subscript 0, in the heading and text of *123. Write: `\aleph_0`. (see PDF 296)
- **≡ (equivalence) / = (identity, definition)**: Material equivalence in propositions and proofs is a three-bar ≡ set between dots ('. ≡ .', e.g. *101·17 on PDF 55, *117·1 on PDF 203); identity and the definitional sign of a 'Df' line are a two-bar = ('⊢ . 1 = Nc‘ι‘x', *101·2; 'μ > ν . = . (∃α, β) ...', *117·01). The OCR gives both as '='; read the number of bars from the image. Transcribe as given under latex. Write: `\equiv, =`. (see PDF 55, 203)
- **ι (unit class) / 1 / i, t**: The small dotless italic Greek iota ι (unit class: ι‘x, ι‘0, ι“α) differs from the numeral 1 (the cardinal one, 1 ∈ NC, 1→1) and from Latin i or t; it stands before the inverted comma operator, as in '⊢ . 1 = Nc‘ι‘x' (*101·2) and 'NC − ι‘0' (*101·16) on PDF 55. The OCR reads it as 't' or 'l'. Transcribe as given under latex. Write: `\iota, 1`. (see PDF 55)
- **reversed D, ♀, field-limiting sign (as in Volume I)**: Book macros, already defined in main.ptx and the same in all three volumes: `\convdom` is the reversed D (converse domain), `\fsign` the sign ♀ of *38, `\fieldlim` the upright stroke with a barb at the top and at the foot (*36, relation with limited field). MathJax has no \reflectbox and no \female.

## References

- **references to whole entries**: A printed reference to a whole entry of this book (a Section, a Part summary) is an `xref` to that entry's chapter id with `text="custom"` and the printed words, even while the entry is still a placeholder: its id is fixed and resolves now. A reference to something inside an entry not yet transcribed (a star number, a proposition) keeps the printed words with an `<!-- XREF: ... -->` comment; a reference outside this volume (Volume I, Volume III) is always printed words with an `<!-- XREF: ... -->` comment. (see PDF 39: "(Section A)", "*63")

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
