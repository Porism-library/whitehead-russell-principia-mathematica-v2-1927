# Notes: General note on cardinal correlators (PDF 215–216)

## What was done
- Pass 1: read both pages and the OCR text, wrote `manifest.md`.
- Pass 2: transcribed the entry into `source/entries/note-cardinal-correlators.ptx`. Prose comes from the OCR
  checked against 300–400 dpi zooms. All mathematics is read from zooms, with 1000–1200 dpi for single glyphs.
  Page comments for p. 179 (PDF 215) and p. 180 (PDF 216).
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays: PDF 215 has 5 and PDF 216 has 7. The file has the same 12 `md`.

## Macros added (source/main.ptx)
- `\descf` = `\mathord{\text{‘}}`: the single inverted comma operator (R‘y).
- `\pldescf` = `\mathord{\text{“}}`: the double inverted comma operator (R“β).
The conventions require one fixed macro for each, but no entry had defined them yet. **Conventions to add:** these two names.

## Conventions to add (choices this entry had to make)
1. **ε as a constant vs membership.** Membership between terms is `\in` (convention). Where the same glyph is part of a
   constant or a relation-name, I used `\epsilon`: ε_Δ (`\epsilon_{\Delta}`, *80), R_ε and T̆_ε (`R_{\epsilon}`),
   the relation ε in `\epsilon \mid \mathrm{D}` and `\epsilon \downharpoonleft \pldescf\kappa`. `\in` there
   would set relation spacing and read as "is a member of". The reviewer should confirm this, or switch these to `{\in}`.
2. **Dots as brackets:** single dot `\mathrel{.}`, colon `:`, assertion `\vdash`.
3. **s̄m̄ s̄m̄:** `\mathrel{\overline{\mathrm{sm}}\,\overline{\mathrm{sm}}}`, and single `\mathrel{\overline{\mathrm{sm}}}`.
4. **Converse-domain limitation ↾** (barb at the top right only, unlike the field-limiting `\fieldlim`): `\upharpoonright`.
5. **Converse (breve) over a letter:** `\breve{S}`, `\breve{\iota}`, `\breve{T}_{\epsilon}`.
6. **The J-shaped arrow in ε⇃“κ, P⇃“α** (PDF 215, five times): a vertical stroke with a short cross-bar at the top
   and the foot hooked to the left. It is visibly different from the plain ↓ of x ↓ y (*55·61) and ↓z (*113·65).
   I transcribed it as `\downharpoonleft` (⇃). The top bar is not represented. **Reviewer check** (PDF 215, the line
   "ṡ|D also correlates …", and *112·153).
7. **↓ with two low commas beneath** (α ↓„ “β, PDF 216, *113·127 and the last display): `\underset{,,}{\downarrow}`.
8. **exp** between classes: `\mathbin{\mathrm{exp}}`. **Prod, Cnv, D, Cls² excl, E!** roman.
9. **Quoted propositions** (from other numbers or from Volume I) are displays with the printed label written inside
   at the start: `{\ast}\mathbf{55{\cdot}61}.\quad …`. The label is bold as printed. There is no `xml:id`, since these
   items belong to other entries. Each is followed by an `<!-- XREF -->` comment. Star numbers in the prose are
   `<m>{\ast}112{\cdot}14</m>`, following part3-summary.

## References
- "Section B" → `xref` part3-section-b. "Part IV" → `xref` part4 (the `part` element). "(*112)" (whole number) →
  `xref` star-112.
- All other star numbers are printed words with XREF comments: Volume I (*38, *55·61, *73·63, *74·77, *85·…) or
  entries not yet transcribed.

## Faint marks (kept at the sensible reading)
- PDF 215: the point is faint in "*112·14", "*116·131" and in the first "." of "i.e." (line "double correlator is ῐ|D …").
- PDF 216: the point is faint in "*114·51".
- PDF 216, *73·63: the converse-domain sign ꓷ prints like "(I" (a broken bow with a stem). It is read as the
  reversed D, `\convdom`.

## Looks wrong in the original (kept as printed)
- PDF 215, first paragraph: there is no full stop after "(Part IV)" before "We shall therefore". Checked on a zoom:
  the line ends at ")".

## Judgments for the reviewer
- PDF 215: "usually D or ṡ or ṡ | D" and "Sometimes it is ῐ | D or ε | D". The breve sits over the ι, and the dots
  over both s.
- PDF 216, *116·192, third line: "(R‖S̆)_ε ↾ (γ exp δ) ∈ (α exp β) s̄m̄ (γ exp δ)", as printed.
- Paragraphing: after each display on PDF 215 the text continues flush left, so it stays in the same paragraph. The
  propositions *112·153 to *116·192 all sit in one paragraph, across the page turn.
- Displays are centred. The original sets the labelled propositions flush left, with continuation lines flush right.
  This is typography.
- Display line breaks follow the page (*113·127, *116·192, *73·63).

## Renumbered divisions
None.
