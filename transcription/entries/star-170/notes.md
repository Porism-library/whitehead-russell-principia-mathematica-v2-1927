# Notes: *170 (star-170), printed pp. 399-410, PDF 435-446

## What was done

- Pass 1: read the OCR of PDF 435-446 and every page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/star-170.ptx`, from the heading at
  the top of PDF 435 to the end of *170·69 at the foot of PDF 446 (*171 starts on PDF 447).
  Prose from the OCR checked against the page zooms; all mathematics read from zooms at
  roughly 280 dpi, with 450-600 dpi zooms where a mark was in doubt.
  Style follows the finished entry star-161: each proposition is an `md` (or its first `mrow`) that begins
  with the bold printed number, with `xml:id="star-170-NNN"`; proofs are `<em>Dem.</em>` with
  a multi-line `md`, bracketed references to the left of `&amp;`, proof steps `\tag{n}`.
  The propositions quoted in the Summary have no ids; only the body propositions do.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Notation choices (reviewer, please check; "Conventions to add")

- P_cl, P_lc: `P_{\mathrm{cl}}`, `P_{\mathrm{lc}}` (also `Q_{\mathrm{cl}}`, `\dot{\Lambda}_{\mathrm{cl}}`, `(\breve{P})_{\mathrm{cl}}`).
- Inclusion between relations (horseshoe with a dot inside, *170·17, PDF 436, 438): `\mathrel{\dot{\subset}}`.
- Negated relation "α ∸P_cl β" (minus with a dot over it, *170·14, *170·141, PDF 438): `\alpha \mathrel{\dot{-}P_{\mathrm{cl}}} \beta`.
- y min_P (α − β): `y \mathbin{\mathrm{min}_P} (\alpha - \beta)`.
- Cl ex‘: `\mathrm{Cl}\,\mathrm{ex}\descf`; Cl‘: `\mathrm{Cl}\descf`.
- P with an arrow over it: `\overrightarrow{P}\descf y`; the arrow over a compound (`\overrightarrow{x \downarrow y}`, `\overrightarrow{P \relsum Q}`).
- S with a subscript epsilon (*150), *170·4 to *170·43 (PDF 440-441): `S_{\epsilon}`. The conventions
  file writes membership ε as `\in`, but this is a subscript that is part of a name, so I wrote `\epsilon`. If the book has already
  settled on a form (star-150/151), use that one.
- The semicolon-like relative-product sign (*150) in (S;Q), S_ε;Q_cl, (ι‘x ∪);P_cl, and s;C;(P_cl × Q_cl)
  (PDF 436, 440-446): `\rsemi`, as in star-161. In *170·67 the page prints "s;C;" with these signs,
  but in the proofs of *170·67 and *170·68 it prints "s‘C‘R" with ordinary inverted commas (`\descf`). Both are kept as printed.
- (s | C) in *170·68: `(s \mathbin{|} C)`. S ↾ C‘Q (limited converse domain): `\upharpoonright`.
- Dotted cup between relations (*170·51, *170·52 proof): `\mathbin{\dot{\cup}}`; the plain cup between classes is `\cup`.
- `\overline{\mathrm{smor}}` with `\mathrel` (*170·43, *170·68); `2_r` (PDF 436); `2^{\aleph_0}` (PDF 435).
- Not-equal (printed as an = with a vertical stroke): `\neq`.

## What looks wrong in the original (kept as printed; each checked on a zoom)

- PDF 442, *170·52 Dem. line (1): the second term is "(ι‘x ∪ ι‘y) ↓ ι‘Λ", where the other terms (and *170·51) suggest "↓ Λ".
- PDF 442, *170·61 Dem.: after "*170·11 . *161·101·14", the next line has "⊃_z" where the rest of the proof has ⊃_y.
- PDF 443, *170·63 Dem.: "α, β ∈ Cl‘(x ↤+ P)" has no C‘ (line (1) has Cl‘C‘(x ↤+ P)).
- PDF 443, *170·64 Dem.: line (2) has "(ι‘x ∪);P" without "cl", and line (6) ends with a plain Λ, not the dotted Λ̇ of (7).
- PDF 445, *170·653 Dem.: "Q‘y ∩ δ ⊂ β" where *170·652 has "⊂ γ".
- PDF 445, *170·66 (statement) and *170·67 Dem. (first line): "ρ (P ⇞ Q) σ" without the subscript cl.
- PDF 435, 437: *170·102 has "P‘‘(α − β)" with no breve, in both places it is printed. This is
  probably right (the converse of a converse), so it is noted only.

## Faint marks and specks (sensible reading, a comment in the file)

- The point in "170 44" (PDF 436), "*22 69" (PDF 437) and "170 63" (PDF 443) is faint: read as ·.
- PDF 437: there is a small mark over the 5 of "*37·105", under the breve of the line above. Not transcribed.
- PDF 442, *170·61 Dem. first line ends "y ∈ α .: ≡ :". It is printed as a dot followed by a colon, and kept that way.
- PDF 439, *170·23 Dem.: "Hp ⊃ :" is printed with no dot between Hp and ⊃. Kept.
- PDF 446, *170·68: the inverted comma in "C‘(P_cl × Q_cl)" is a little wider than the others. I read it as a single comma.
- I left out the specks on PDF 435, 436, 438, 439 and 441, each with a comment in the file.

## Cross-references

- Whole entries: *171 → `star-171`, *177 → `star-177` (xref, text custom).
- Inside the entry: *170·1, ·16, ·44, ·67, ·69 in the prose are xrefs. References inside the mathematics cannot be links.
  This includes "(*170·64)", which is printed on the line of a display on PDF 442.
- Other entries in the book (*150, *151, *160, *161, *166): an XREF comment after each display, in the form
  `star-150, *150·4`. Everything below *100 is marked as Volume I, not in this book. Part V Section F, *274 and *276 are marked as
  Volume III, not in this book.

## Renumbered divisions

None.

## Unreadable

Nothing.
