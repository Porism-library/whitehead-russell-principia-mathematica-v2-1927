# Notes: *105. Descending cardinals (star-105)

Printed pages 50–56, PDF 86–92.

## What was done

- Pass 1: read the seven page images with `./scan pagetext 86 92`. Checked where the entry starts
  and stops: PDF 86 has nothing above the heading, and PDF 92 ends with *105·44 (*106 begins on PDF 93).
  The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/star-105.ptx` in the same form as the transcribed star-103. Each
  proposition is a display with its bold printed number and `xml:id="star-105-NNN"`. `Dem.` is an
  `em`, followed by an `md` of several lines. Justifications in brackets go in the left column, and
  proof steps are `\tag{n}`. An XREF comment after each display lists the propositions outside this
  entry that it cites. The summary is a `paragraphs` titled "Summary of *105". I read every
  proposition and proof line from 300-dpi zooms, and doubtful points at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays, counted per page against the scan: PDF 86: 12 (2 in the prose, then the two
  two-line displays, then 3 + 5 in the lists of propositions); 87: 24 (including the three in the
  prose after *105·01); 88: 25; 89: 19; 90: 16 (the Dem of *105·35 runs on to PDF 91 in one `md`,
  with the page comment between its lines); 91: 15 plus the end of that Dem; 92: 11. A Dem counts
  as one display.

## References

- "*104" (twice, PDF 86) → `xref` to `star-104` (a whole entry, still a placeholder).
- "*105·01" in the prose (PDF 87) → `xref` to `star-105-01`.
- References inside displays cannot be links. The XREF comments give the ids for *100, *102 and
  *103 (all transcribed), "star-104, not yet transcribed" for *104·1, ·11, ·2, ·24, ·26, and
  "Volume I" for the rest (*10, *13, *37, *63, *71, *73, Transp, Fact).
- No divisions renumbered.

## Conventions to add (choices this entry made)

- **Descending and ascending cardinal signs**: N₁c, N₂c, N_s c → `\mathrm{N}_1\mathrm{c}`,
  `\mathrm{N}_s\mathrm{c}`; N₁C → `\mathrm{N}_1\mathrm{C}`; N¹c, N²c, N^i c → `\mathrm{N}^1\mathrm{c}`,
  `\mathrm{N}^i\mathrm{c}` (the same pattern as `\mathrm{N}_0\mathrm{c}` in star-103).
- **μ₍₁₎, ν⁽¹⁾** (*105·03, *105·35): `\mu_{(1)}`, `\nu^{(1)}`; {μ₍₁₎}₍₁₎ → `\{\mu_{(1)}\}_{(1)}`,
  {μ₍₁₎}⁽¹⁾ → `\{\mu_{(1)}\}^{(1)}`.
- **t₀, t₁, t², t‘t₁‘α**: `t_0\descf\alpha`, `t^2\descf\beta`, `t\descf t_1\descf\alpha`.
- **Nc with a type in brackets**: `\mathrm{Nc}\,(t_1\descf\alpha)\descf\alpha`,
  `\mathrm{Nc}\,\{(t_1\descf\alpha)_{\alpha}\}\descf\alpha` (following star-103's `\mathrm{Nc}\,(\alpha)`).
- **Negation before ∃!** (*105·342 Dem, "~∃ ! μ"): `{\sim}\exists !\,`.
- **Fact, Transp** (names of Volume I propositions in proofs): `\mathrm{Fact}`, `\mathrm{Transp}`.

## Kept as printed (confirmed on zooms)

- PDF 86, the summary's two displays "β ε N₁c‘α . ≡ α ε N¹c‘β," and "β ε N₂c‘α . ≡ α ε N²c‘β,":
  the page prints one point before the ≡ and none after it. Kept, with a comment.
- PDF 90, *105·342: "⊢ . μ ε NC . ⊃ . μ₍₁₎ ε N₁C", with a single point after ⊢ where *105·343
  has a colon. Confirmed at 600 dpi. Kept, with a comment.
- PDF 88, *105·281: "N₂C = N₁C = N₀C ∪ ι‘Λ", as printed.
- PDF 91, *105·371 Dem, line 2: "t‘γ = t₂‘μ" (plain t, no suffix). Confirmed at 600 dpi.
- PDF 91, *105·354–·357: subscript (1) or (2) after the brace in ·354–·355
  ({ν⁽¹⁾}₍₁₎), superscript in ·356–·357 ({μ₍₁₎}⁽¹⁾), as printed.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- The point is not visible in the printed numbers "*105 011", "*105 02", "*105 021", "*105 031",
  "*105 14" (PDF 87), "*105 221", "*105 28" (PDF 88), "*105 36" (PDF 91); nor in "*105 1" in the
  Dem of *105·14 (PDF 87) or in "*103 2" in the Dem of *105·35 (PDF 91). All are written with the point.
- PDF 88, *105·211: a speck under the N of "N₀C"; not transcribed.
- PDF 88, *105·231 and PDF 89, *105·323: the point before ⊃ is printed low, like a comma. On a
  600-dpi zoom it is a point.
- PDF 89, *105·316 Dem, line 1: a stray dot in the margin after the closing point; not transcribed.

## For the reviewer to check

- The `\qquad` indents only roughly imitate the horizontal layout of the proof lines. The Dems on
  PDF 89 (*105·316) and PDF 92 begin at the left margin, not indented; they are set the same way as
  the others.
- In *105·326 Dem (PDF 90), the tag (1) stands on the first line, which ends in a point. It is
  kept there, as printed.
- The heading is printed in capitals; the title is in ordinary case, as in the other entries.
