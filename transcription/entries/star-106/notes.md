# Notes: *106. Cardinals of relational types (star-106)

Printed pages 57-62, PDF 93-98. File `source/entries/star-106.ptx`.

## What was done

- Pass 1: read the six page images and the OCR text; wrote `manifest.md`.
- Pass 2: prose from the OCR checked against the image; every formula read from 300-dpi
  zooms (600 dpi for scripts, prefixed indices, dotted signs, missing points and doubtful
  letters). The layout follows the finished star-104 entry: the summary is a `paragraphs`
  (`star-106-summary`); each proposition is a display beginning with its bold printed
  number, with `xml:id` `star-106-NNN`; proofs are `<em>Dem.</em>` followed by an aligned `md`
  with the bracketed references in the left column and hand tags (1), (2), ...; references
  in the mathematics are not links, and an XREF comment after each display names those
  outside the entry.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on each page against the file: PDF 93: 11, 94: 14, 95: 16, 96: 17,
  97: 14, 98: 10. They agree.

## Kept as printed (what looks wrong in the original)

Each was zoomed to confirm that it is the printer's, not the OCR's:

- PDF 96, *106·31: the last clause is "↓x“α ∩ ↓x“β = Λ"; one expects ↓y“β in the second
  term (as in the clause before it). Kept, with a comment.
- PDF 96, *106·23 Dem.: the second line cites "(1)", but the first line carries no label.
- PDF 94, remark after *106·13: "Similar propositions hold for N¹¹C‘α etc." (C with ‘α).
- PDF 93, summary: "such as x ↓ x. where x ∈ α" has a full point where a comma is expected.
- PDF 97, *106·4 Dem.: "β ∈ μ₀₀" without the brackets of μ₍₀₀₎ used elsewhere.

## Faint or broken marks, kept at their sensible reading (with comments in the file)

- Missing raised points in printed numbers: "*106 02", "*106 03" (PDF 94), "*106 43" (PDF 97),
  and in references "*100 321" (PDF 96), "*10 11·23·35" (PDF 97). Written with the point.
- PDF 95, *106·22 Dem., last line: the dot group after ≡ looks like a semicolon; read as a
  colon, like the lines above it.

## Judgments for the reviewer

- Dotted inclusion of relations (a ⊂ with a dot inside the curve), PDF 95 (*106·2 Dem.,
  *106·22 Dem.) and PDF 98 (*106·5 and its Dem.): written `\mathrel{\dot{\subset}}`, which
  puts the dot above the sign. Plain ⊂ (classes) is kept wherever no dot is printed.
- ι versus t: read on 600-dpi zooms in *106·2 Dem. (ι‘x, PDF 95), *106·204 (ι“α, PDF 95),
  *106·25, ·251, ·312 (PDF 96), *106·32 Dem. (1 ∪ ι‘Λ, PDF 97). All are the dotless short ι.
- Prefixed indices (¹N₀c, ²N₀c, ᵐN₀c, ¹μ₀, ¹t₀, ⁿt_m, ᵘt_ν) are written `{}^{1}\mathrm{N}_0\mathrm{c}`
  and so on; stacked indices (N₀¹c, t₀¹, μ₀¹, t_mⁿ, t^μ_ν) as subscript plus superscript.
- "Df etc." on *106·012 to ·041 is written `\mathrm{Df\ etc.}` inside the display.
- "whence" on PDF 96 is printed at the left margin on the line of its display; it is set
  as prose before the display.
- The short rule printed between the summary and *106·01 (PDF 94) is recorded in a comment.
- The summary's Df lines on PDF 93 (three lines, aligned on =) are one display with three `mrow`s.

## References

- Whole entries, as `xref`s: *105 (`star-105`), *110 (`star-110`), on PDF 94.
- Own entry, as `xref`s: *106·21 (PDF 94), *106·12 (PDF 95).
- Printed words with XREF comments: *63 (Volume I), *154·25·251·262 (star-154), *102·71
  ff. (star-102-71), and the references inside the mathematics.

## Renumbered divisions

None.

## Conventions to add

- Dotted inclusion ⊂̇ (relation inclusion, *23): `\mathrel{\dot{\subset}}` (PDF 95, 98).
- ↑ (*35) `\uparrow` and ↓ (*55) `\downarrow`, as in the note on cardinal correlators.
- Prefixed indices: `{}^{1}\mathrm{N}_0\mathrm{c}`.
- Rl‘ (relations of): `\mathrm{Rl}`; Cls → 1: `\mathrm{Cls} \to 1`.

## Unreadable

Nothing.
