# Notes: star-117 (*117. Greater and less)

Printed pages 165–178, PDF 201–214. File `source/entries/star-117.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page; every formula read from 300 dpi zooms (600 dpi
  for single signs), kept in `zoom/`. The entry runs from its heading on PDF 201 to the last line of
  PDF 214; nothing of the neighbouring entries is included.
- Structure follows star-110 and star-115: the summary is a `paragraphs` "Summary of *117"
  (`star-117-summary`); each of the 92 propositions is a display beginning with its bold printed
  number, `xml:id` `star-117-NNN`; proofs are `<em>Dem.</em>` and a display with hand tags (1), (2), ….
  Page comments sit where each printed page begins (page 175 begins inside the proof of *117·582,
  so its comment is between two `mrow`s of that display).
- References: own propositions in the prose are `xref`s; whole entries (*110, *123) are `xref`s to
  star-110 and star-123; *110·72 and *102·72 are `xref`s to `star-110-72` and `star-102-72`, which exist.
  References inside the mathematics cannot be links: each display that cites outside this entry has an
  `XREF` comment after it, naming the entry (star-100, star-101, star-103, star-110, star-112, star-113,
  star-114, star-115, star-116) or "Volume I, not in this book" (*5–*88). In prose: *73·88, *10·55
  (Volume I); *116·72, *120·53, *120·765 (XREF comments to star-116 and star-120, still placeholders);
  "the Introduction to the second edition" (PDF 213) is marked as Volume I, not in this book.
- Pass 3: `./scan validate` is clean; every reference has its target. Displays counted page by page
  against the scan (e.g. PDF 201: 6, PDF 202: 7, PDF 203: 16): all present. 151 `md` elements in all.

## Conventions to add

- Dotted relation operators (PDF 213–214, *117·68–·684): R ∩̇ S `\mathbin{\dot{\cap}}`, R ∪̇ S and
  (∪̇S) `\mathbin{\dot{\cup}}`, (R ∪̇ S) ∸ S `\mathbin{\dot{-}}`. No other entry had used them yet.
- The arrow of *38 with ",," beneath (γ↓“ρ, α↓“β; PDF 210, 211, 213): `\underset{,,}{\downarrow}`,
  as star-115/star-116 already write it; the arrow without the mark ({\downarrow}) where the page
  prints none (↓Λ_γ“ι“α, x↓“(β − ι‘y), ↓y“α).
- (∪ σ) of *117·582 (PDF 210–211), the relation "union with σ": `(\cup\, \sigma)`.
- Relational inclusion ρ↑γ ⊂̇ α↑γ (PDF 210, *117·58, a ⊂ with a dot inside, confirmed at 600 dpi):
  `\mathrel{\dot{\subset}}`, as star-115.
- The restriction sign in (∪σ)↾(γ exp β), R↾−ι‘ρ, S↾ι‘ρ (PDF 210, 213, 214): barb at the top right at
  600 dpi, `\upharpoonright`.
- ϖ (the cardinal variable of *117·3–·591): `\varpi`.

## Looks wrong in the original (kept as printed)

- PDF 212, *117·632 Dem., the line before (7): "(ρ − α − β) ∪ (σ ∩ α) ∪ ι‘x = (ρ − α′ − β′) ∩
  (σ ∩ α′) ∪ ι‘x′": the second ∩ (where the left side has ∪) is clear at 600 dpi.
- PDF 204, *117·121: the statement has "⊃_α" where the proof's corresponding line has "⊃_γ"; that is
  a change of variable, not necessarily a misprint, and is kept.
- PDF 206, *117·242: "μ, ν ε NC" (not N₀C), clear on the zoom.
- PDF 210, *117·571: the assertion sign is followed by one dot ("⊢ . μ ⩾ ν . …") where its neighbours
  have ":"; kept.
- PDF 213, *117·651 Dem. (2): "x↓“β, y↓“β" printed without the ",," that α↓“β has in (3); kept.

## Faint marks (sensible reading kept, comment in the file)

- Raised point missing in printed numbers: "*117 01", "*117 03" (PDF 203); "*117 29" (207);
  "*117 41", "*117 43" (208); "*117 561", "*117 57", "*117 571", "*117 581" (210); "*117 681" (213);
  "*117 684" (214); and in references "[*117 22 …]" (206), "[*110 72]", "[*103 16.*110·42]" (207),
  "*101 2", "[*51 31]", "[*103 2·5·51]", "[*54 26.*51·2]" (209), "*110 12" (210), "[*117·6 45]" (211),
  "[*24 37.*30·37]", "*21 33", "[*24 48.Hp]" (212), "*116 25", "*117 13", "*115 16 11", "*21 33",
  "*23 631", "*80 36" (213), "*80 65" (214). The point is supplied.
- No full stop after the number: "*117·104" (PDF 203), "*117·291" (PDF 207); supplied.
- PDF 208, *117·41: a speck over the first μ; *117·42: the second μ of "~(μ > μ)" damaged.
- PDF 209, *117·531 Dem. (2): a speck after "μ ≠ 0"; PDF 214, a speck left of line (2) of *117·682.
- PDF 213, *117·67 Dem.: "*115 16 11 ..⊃", two dots; transcribed with one.

## Judgments for the reviewer

- PDF 203: *117·01 and *117·1 are each one display of two rows (the second row set to the right, as
  printed); the Df and the bracketed references stand at the end of the last row.
- PDF 204, *117·11 Dem. (4): the substitution "(3) α′, α / α, α′" is `\frac{\alpha', \alpha}{\alpha,
  \alpha'}` (the page shows the two pairs stacked with a short bar), as star-115 writes its
  substitutions.
- PDF 211, *117·592: the alpha-shaped letter in "α^δ = 1 . α ≠ 0 …" is written α, per conventions.md
  (no Latin a seen in formulas), although it stands for a cardinal here.
- PDF 212, *117·632: the class abstract T = μ̂x̂ {…} — the opening bracket is a brace on the zoom.
- PDF 213, *117·68: T = P̂ρ̂ {…}; ε_Δ (the relation of *80) is `\epsilon_{\Delta}`, not `\in`.
- PDF 201–203, summary: "(the following section, on finite and infinite)" is left as prose, not an
  xref, since it names no label.

## Renumbered divisions

None.

## Unreadable

Nothing.
