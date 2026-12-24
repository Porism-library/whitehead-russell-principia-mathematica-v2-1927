# Notes: *104. Ascending cardinals (star-104)

## What was done

- Pass 1: read PDF 77–85 (printed 41–49) with the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/star-104.ptx`, following the style of the
  finished star-103 (summary as a titled `paragraphs`; each proposition a display opening with its bold
  printed number and carrying `xml:id="star-104-NNN"`; *Dem.* as an `em` followed by a multi-line `md`
  whose bracketed references sit left of the `&`; proof steps as `\tag{n}`; references to propositions
  outside this entry as `<!-- XREF -->` comments after each display). All mathematics was read from
  300-dpi zooms (600 dpi where a mark was in doubt); prose from the OCR checked against the zooms.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays counted page by page against the scan (PDF 77: 11; 78: 17; and so on): all present.
- No macros added to `main.ptx`; no figures.

## Looks wrong in the original (kept as printed)

- PDF 80, *104·231, *Dem.* first line: the page prints "ι‘‘β ∈ N₁c‘α", with a **subscript** 1 (checked
  at 557 dpi), where every other place, including the cited *104·2, has N¹c‘α. Kept as `\mathrm{N}_1`.
- PDF 84, *104·411, *Dem.* second line: begins "*22·43 . (*65·01) ." with no "⊢ ." before it. Kept.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 77: summary "*104.25" has a low point; written ·.
- PDF 80: "*104 211" with no point visible → *104·211.
- PDF 81: "*104 263" in the *Dem.* of *104·264 → *104·263.
- PDF 82: "*104 2" in the *Dem.* of *104·3 → *104·2.
- PDF 83: "*104·1 11" (gap between digits) in the *Dem.* of *104·36 → *104·111; "*104 37" → *104·37; a
  speck like a point before ⊃ in the [*63·35·15] line, not transcribed.
- PDF 84: "*51·232 16" → *51·232·16; "[*13 17]" → *13·17; "*104 2" in the *Dem.* of *104·411 → *104·2.
- PDF 85: "*104 13·43" in the bracket of *104·44 → *104·13·43.

## Judgments for the reviewer

- PDF 84, *104·4 and later: the letters w, x, y carry a small subscript ι (iota), "w_ι = α̂û(α = ι‘w ∪ ι‘u)",
  "x_ι‘‘(α − ι‘x)". Read at 406–600 dpi as iota; written `x_{\iota}`.
- PDF 84, *104·412 *Dem.* (2): "α ∈ t²‘x"; the superscript is tiny but has the shape of the other 2s.
- PDF 84, *104·41 *Dem.*: "Hp . Hp *104·4 ." — no point printed between the second Hp and *104·4;
  written `\mathrm{Hp}\,{\ast}104{\cdot}4`.
- PDF 82–83, *104·34: the variable is ϖ (pi with a curled top, "variant pi"), written `\varpi`.
- PDF 79, 84, 85: not-equal is printed as = with a vertical stroke (old form), written `\neq`.
- PDF 79: "type is not μ⁽¹⁾." — the OCR adds a ")" that the page does not print.
- PDF 83: "primi-/tive" at a line end is written "primitive".
- The horizontal rule after the summary (PDF 78) and the signature mark at the foot of PDF 85 are left out,
  each with a comment.
- Some displays end with the bracket of references on a second line (*104·1, ·11, ·14, ·232, ·24, ·42,
  ·44–·46), as printed; the others keep it on the same line, as printed.

## Renumbered divisions

None.

## Conventions to add

- Subscript ι on a variable (x_ι, the relation of *104·4): `x_{\iota}`.
- ϖ: `\varpi`.
- Not-equal (= with a vertical stroke): `\neq`.
- Ascending cardinals: N¹c, N²C as `\mathrm{N}^1\mathrm{c}`, `\mathrm{N}^2\mathrm{C}`; μ⁽¹⁾ as `\mu^{(1)}`;
  the "same" of a raised type t²‘α as `t^2\descf\alpha`.
