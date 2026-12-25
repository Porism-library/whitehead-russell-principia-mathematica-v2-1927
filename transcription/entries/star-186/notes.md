# Notes: *186. Powers of relation-numbers (star-186)

## What was done
- Read the skill, `scans.md`, `pitfalls.md`, `transcription/conventions.md`, and the marked-up
  *180 (star-180), whose layout this entry copies (summary as titled `paragraphs`; each
  proposition a display that starts with the bold printed number and has an `xml:id`
  star-186-NNN; proof steps as `\tag{n}`; references inside mathematics followed by an
  `<!-- XREF: ... -->` comment after the display).
- Pass 1: manifest in `manifest.md`.
- Pass 2: every line read from 300 dpi zooms (600–800 dpi where a glyph was in doubt); prose from
  the OCR checked against the image. Page comments for pages 492, 493, 494 (PDF 528–530).
- Pass 3: `./scan validate` reports clean, and every reference has its target.
- Display count per page matches the scan: PDF 528, 17; PDF 529, 8; PDF 530, 8.
- No macros added to `main.ptx`. No figures.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 530, *186·22 heading: "α exp_r (β + 1̇)" has a plain + (800 dpi). The summary (PDF 528) and
  every line of the proof print the dotted + (∔).
- PDF 530, *186·3: the conclusion reads "ΠNr‘P = (Nr‘P) exp_r (Nr‘S)" (800 dpi). The hypothesis
  is about Nr‘R, so Nr‘R was probably meant.
- PDF 529, *186·14 Dem., the line after (2): the two exponents print
  "↓(Λ ∩ C‘P);ι;Q" and "(Λ ∩ C‘P)↓;ι;R" (800 dpi). Following *180·01, C‘R and C‘Q would be expected.

## Faint marks (sensible reading kept, with a comment)
- PDF 529, *186·14 heading: a speck over the "=" makes it look like "≐". At 600 dpi it is a plain
  "=", matching the summary.

## Judgments for the reviewer
- **exp_r** is written `\exp_r`, and the "exp" of *176 (P exp Q) is `\exp`, following star-116's
  `\alpha \exp \beta`.
- The ordinal product (× with a dot over it) is `\mathbin{\dot{\times}}`. *184, which defines
  it, is not transcribed yet, so check that this agrees with whatever that entry chooses.
- The arrow with ".," beneath it (P ↓ x, P ↓ ;(x ↓ y), *186·21 and *186·22) is `\rdown`, as in
  star-165. The arrows in "(x ↓ y)", "(P ↓ x) ↓ (P ↓ y)" (middle one), "↓Λ_x" and
  "(Λ ∩ C‘P) ↓ ι‘x" print with no marks, so they are plain `\downarrow`.
- "+ with an arrow" in Q ⇸ z, and the same sign before "P ↓ {…}" in step (4) of *186·22, is
  `\plusrarr`.
- "≠" is printed as "=" with a vertical stroke and is written `\neq` (as in star-113 and star-177).
- The reference "(cf. *177)" in the summary's *186·4 is inside mathematics, so it cannot be an
  `xref`. It has a comment, `<!-- XREF: star-177 ... -->`.
- "(*116)" in the summary prose is an `xref` to the chapter `star-116`.
- In *186·15's proof, "Nr‘(P^Q)^R" has the exponent R outside the parenthesis, as printed.

## Renumbered divisions
None.

## Conventions to add
- Relational exponentiation "exp_r" is `\exp_r`; "exp" between relations (*176) and between
  classes (*116) is `\exp`.
- The ordinal product (dotted ×) is `\mathbin{\dot{\times}}`, and the dotted 1 is `\dot{1}`.
