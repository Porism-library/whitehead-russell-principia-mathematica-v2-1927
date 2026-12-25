# Notes: star-113 (*113, printed pp. 101–118, PDF 137–154)

## What was done

- Pass 1: read every page of the entry with its OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/star-113.ptx`, page by page,
  prose from the OCR checked against the image, all mathematics from zooms (300 dpi, and
  600–1200 dpi for single glyphs). The layout follows star-110: each proposition is a
  display starting with its bold printed number, `xml:id` star-113-NNN; Dem. lines are
  `mrow`s with the bracketed reference in the left column and step tags as `\tag{n}`.
  Page comments `<!-- page N (PDF M) -->` at each printed page.
- Pass 3: `./scan validate` is clean; every reference has its target.

## Macros added to `source/main.ptx`

- `\ddown` = `\mathbin{\underset{,,}{\downarrow}}`: the arrow with ditto marks under it
  (α ↓„ y, α ↓„ “β), used throughout.
- `\trdescf` = `\mathord{\text{‘‘‘}}`: the triple inverted comma (D‘‘‘α ↓„ “β, PDF 141, 142, 144, 150, 151).
- `\ddcup` = `\mathbin{\underset{,,}{\dot{\cup}}}`: dotted cup with ditto marks (*113·153, PDF 144).

## Conventions to add

- Arrow with ditto marks beneath (*38 notation α ↓„ y): `\ddown`; similar signs could follow
  the same pattern (`\underset{,,}{...}`), as `\ddcup` does.
- Triple inverted comma R‘‘‘κ: `\trdescf`.
- Dotted signs: `\mathbin{\dot{\cup}}`, `\mathbin{\dot{\cap}}`, `\mathrel{\dot{\subset}}`,
  `\dot{\Lambda}`, `\dot{s}`.
- ∼ε (not a member): `\mathrel{{\sim}\!\in}`.
- ε_Δ (selections, *80) written `\epsilon_{\Delta}`, and R_ε written `R_{\epsilon}`: these are
  not the membership sign, so not `\in`.
- ≠ (= with a vertical stroke): `\neq` (as star-110).
- Restriction R↾γ `\upharpoonright`; R ∥ S̆ `\parallel`, `\breve{S}`; α ↑ β `\uparrow`.

## Judgments for the reviewer

- **PDF 140, *113·103**: the last sign of "(α ↑ β) ? “β" is printed as a capital T whose foot
  curls (like a T-shaped sign, not ↓). I could not identify it from Volume I memory with
  confidence; written `\intercal` with a comment. Please check against *85·52 in Volume I.
- **Field C and F** (*113·148, ·15, ·183 and others): printed italic, written as math italic
  C, F (not `\mathrm{C}`). Check against the book's other entries.
- **"Mult ax"** written `\mathrm{Mult\,ax}`; "Cl excl", "Cls² excl" with a thin space.
- **Under-ditto glyph**: the marks under ↓ look like a closing double quote (”); written as
  two commas in `\underset`.
- *113·153 (PDF 144) is printed on one line; broken in two `mrow`s to fit (comment there).
- Displays of several lines are broken where the page breaks them; very long single lines
  in proofs are kept as the page has them.

## Looks wrong in the original (zoomed; kept as printed)

- PDF 147, *113·191 Dem., last line: "≡ . ∃ ! α ∩ β" (the proposition has ∃ ! β ∩ γ).
- PDF 148, *113·261 Dem.: "ν⁽¹⁾ = sm_ν“μ" (one expects sm_ν“ν).
- PDF 152, *113·51 Dem.: T is defined with "P = x ↓ (y ↓ z)", where line (2) has x ↓ (z ↓ y).
- PDF 152, *113·54 Dem. (1): "μ, ν ϖ ∈ N₀C", no comma before ϖ.
- PDF 144: "*113·152" without the full stop after the number. PDF 152: "Dem" without its stop.

## Faint marks (kept at their sensible reading, commented in the source)

- Points of star numbers not visible: "*113 143" (PDF 143, note), "*113 222" (PDF 147),
  "*113 31" (PDF 149), "*113 45" (PDF 150), "*41 43·44" (PDF 141), "*55 21" (PDF 154):
  supplied.
- Specks in margins and over letters (PDF 140 over y in *113·112; PDF 141, 142, 143, 144
  over μ; 145, 148, 149, 150, 153, 154): not transcribed.

## References

- References into Volume I are printed words with `<!-- XREF: ... (Volume I, not in this book) -->`,
  one comment after each display, listing its references.
- References into other entries of this volume not yet linked by id: `<!-- XREF: star-1NN, *1NN·xx -->`
  (star-100, 101, 102, 103, 104, 110, 111, 112, 172). In prose, whole entries are `xref`s
  (*110, *112, *114, *116, *150, *165, *166); *110·4 is an `xref` to `star-110-4`.
- Ranges in the summary ("*113·14—·191") are two `xref`s joined by `<mdash/>`.

## Renumbered divisions

None.

## Display count

Every formula set on its own line is an `md`: propositions, proof blocks, and the prose
displays (PDF 137: 1; PDF 143: 4 in the note; PDF 148: 1; PDF 149: 1).
