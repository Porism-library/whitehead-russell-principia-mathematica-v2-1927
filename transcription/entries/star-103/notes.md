# Notes: *103. Homogeneous cardinals (star-103)

Printed pages 35–40, PDF 71–76.

## What was done

- Pass 1: read the six page images with `./scan pagetext 70 77`; checked the boundaries (PDF 70 is
  the end of *102, PDF 77 begins *104). Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-103.ptx` in the form of the transcribed star-100 and star-101:
  propositions as displays with the bold printed number and `xml:id="star-103-NNN"`; `Dem.` as an
  `em` followed by a multi-line `md`; justifications in brackets in the left column; proof steps
  as `\tag{n}`; an XREF comment after each display that cites propositions outside this entry.
  The summary is a `paragraphs` titled "Summary of *103", as in star-101. Every proposition and
  proof line was read from 300-dpi zooms; the summary's "Cls³" and "i e." at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays, checked per page against the scan: PDF 71: 8 (the summary's list), 72: 12, 73: 14,
  74: 10 (including the two unnumbered displays in the prose after *103·32), 75: 9, 76: 8.

## References

- Prose references to *103 propositions are `xref`s with `text="custom"`; "(*103·13·22)" is two
  adjacent xrefs ("*103·13", "·22").
- "Section B" (PDF 71) → `xref` to `part3-section-b`; "(cf. *104)" → `xref` to `star-104`;
  "*100·2" (PDF 73) → `star-100-2`.
- "(cf. *258)" (PDF 75) is in Volume III: printed words with an XREF comment.
- References inside displays cannot be links; XREF comments give the ids for *100 and *101,
  "star-102, not yet transcribed" for *102·5, ·52, ·55, ·6, ·61, ·37, ·84, and "Volume I" for the rest.
- No divisions renumbered.

## Conventions to add (choices this entry made)

- **N₀c, N₀C** (homogeneous cardinal, *103·01·02): `\mathrm{N}_0\mathrm{c}`, `\mathrm{N}_0\mathrm{C}`
  (the form already used in prefatory-statement.ptx).
- **NC with a superscript** (NC^α(α), NC^β(α), PDF 71, 74, 75): `\mathrm{NC}^{\alpha}\,(\alpha)`;
  plain NC(α) as `\mathrm{NC}\,(\alpha)`, following star-100's `\mathrm{Nc}\,(\alpha)`.
- **Subscripted types** in Nc(α_β)‘δ, Nc(α_α)‘β, (Nc‘α)_α: `\mathrm{Nc}\,(\alpha_{\beta})\descf\delta`,
  `(\mathrm{Nc}\descf\alpha)_{\alpha}`.
- **t², t₀**: `t^2\descf\alpha`, `t_0\descf\mu`.
- **Cls ex² excl**: `\mathrm{Cls\,ex}^2\,\mathrm{excl}` (star-100 has `\mathrm{Cls}^2\,\mathrm{excl}` for
  the different class Cls² excl). **Cls³**: `\mathrm{Cls}^3`.
- **sm as a relation**: `\mathrel{\mathrm{sm}}` (as star-101).
- **Substitution sign** "(3) β,α / α,β" (*103·14 Dem., PDF 72): `(3)\frac{\beta, \alpha}{\alpha, \beta}`,
  as star-100 did.
- **Rl‘(τ ↑ τ)** (PDF 75): `\mathrm{Rl}\descf(\tau \uparrow \tau)`.
- **≡ with a subscript** (≡_γ, *103·14 Dem.): `\equiv_{\gamma}`.
- **A two-line proposition** (the citation bracket printed on a second line, *103·11 PDF 72,
  *103·2 PDF 73): the schema allows no `xml:id` on an `md` with `mrow`s, so the id is on the first
  `mrow`. The build should be checked to see that PreTeXt does not number that line.

## Kept as printed (confirmed on zooms)

- PDF 71, summary, line 3: "similiar".
- PDF 72, *103·16: the proposition, the note after it, and line (2) of the Dem. all print
  "N₀c‘α = Nc‘β" (Nc‘β, not N₀c‘β). It is the same in all three places, so I kept it and made no
  comment in the file.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 71: "i e." with the first point not visible; written <em>i.e.</em>.
- PDF 71: the point is not visible in "*103 26" and "*103 4" (summary list); PDF 75 likewise
  "*103 35". Written with the point.
- PDF 72: the point is not visible in "*73 32" (*103·14 Dem.) or in the first place of
  "*14 131·144" (*103·15 Dem.). Written *73·32, *14·131·144.
- PDF 73: a stray dot in the left margin beside *103·21; not transcribed.
- PDF 75: a raised dot between "i.e." and "if" in the paragraph after *103·35; not transcribed.
- PDF 75, *103·42 Dem., line 2: a comma-like mark after "⊃ ."; read as the point alone.
- Stray dots in the right margin of PDF 73 (beside *103·28) and below *103·42 on PDF 75: noise.

## For the reviewer to check

- Horizontal layout of proof lines (the `\qquad` indents) imitates the page only roughly. As in
  star-101, a bracket that the page sets at the very start of a line, followed directly by "⊃ ⊢"
  (*103·15 Dem., "[*10·11·23]"), is in the left column like the others.
- The ">" in "N₀c‘t‘β > Nc(β)‘t‘α" (PDF 75) is printed rather heavy; it is plain greater-than
  per conventions.md (`\gt`).
- The heading "*103. HOMOGENEOUS CARDINALS" is in capitals; the title is in ordinary case, as in
  the other entries.
