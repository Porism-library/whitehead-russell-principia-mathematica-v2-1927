# Notes: *125. The axiom of infinity (star-125)

Printed pages 281–284, PDF 317–320. Entry complete from the heading (PDF 317) to the end of
the proof of *125·36 (PDF 320); the rest of PDF 320 is blank and *126 begins on PDF 321.

## What was done

- Pass 1: read the four pages and the OCR (`./scan pagetext 317 320`), and wrote
  `manifest.md`: 20 propositions, 12 proofs, no definitions, figures, footnotes or bibliography.
- Pass 2: wrote `source/entries/star-125.ptx`. Prose from the OCR checked against 300-dpi
  zooms; all mathematics read from zooms (each page in 2–5 zooms; doubtful marks at 600–1200 dpi).
  Followed the layout of the finished entries star-118 and star-119: the summary is a
  `paragraphs` titled "Summary of *125"; each proposition is a display beginning with its bold
  printed number, with `xml:id` `star-125-N` (e.g. `star-125-24` for *125·24), and PreTeXt numbers none;
  proof steps are `\tag{1}` and so on; bracketed hints stand left of the alignment point; references
  inside mathematics are followed by an `<!-- XREF: ... -->` comment.
- The summary's "*125·24·25" is two `xref`s (to `star-125-24` and `star-125-25`).
- Page comments for 281–284 are in place; the one for page 282 is inside the *125·14 proof display, between two `mrow`s,
  because that proof runs over the page turn.
- No macros added; `\descf` and `\convdom` reused.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- Displays counted per page against the scan: PDF 317: 7; PDF 318: 7 and the end of the *125·14
  proof; PDF 319: 14; PDF 320: 4. The file has the same.

## For the reviewer to check

1. **The superscript in *125·22, PDF 319** (`t^{3}‘x ∈ Cls refl`). At the scan's resolution the small
   digit looks closed, like an 8, even at 1200 dpi. I read it as 3. The shape does not settle it, but
   the mathematics points to 3: *124·6, cited in the hint, takes Cl‘Cl‘α. Also *125·23 just below (`∃!ℵ₀(t²‘x)`,
   by *125·22 and *124·15) needs t³‘x. This is the one reading here that changes the mathematics.
2. *125·25, PDF 319: the indices are read as `t_{00}‘α`, `t_0^{1}‘α` (subscript 0, superscript 1 just
   after it) and `t^{11}‘α`.
3. *125·32, PDF 319: the minus in the statement is printed short, like a hyphen. Written as the same minus as
   in the proof.

## Faint or stray marks (kept at their sensible reading, commented in the file)

- PDF 317, *125·14 step (2): a slanted speck above the point after "∃ ! β". Kept as ".".
- PDF 317, *125·14 step 2 (the α +c 1 = β +c 1 line): the first "+" has a worn subscript c that looks like "3". Read c.
- PDF 318, top line: a stray mark above "*101·12". Not transcribed.
- PDF 318, *125·15 proof: specks above the point after "∃ ! −ρ" ([*10·28] line) and after "Cls induct"
  ([Syll] line), and below the point after "*63·101" (bracket of step (2)). All read as ordinary points.
- PDF 320, *125·36 proof: a speck before "≡" in the last line. Not transcribed.

## What looks wrong in the original

Nothing. All the doubtful marks above are wear or specks, not misprints.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- "Infin ax" (and "Infin ax (x)") is `\mathrm{Infin\,ax}`, with `\,` before an argument in brackets.
- "NC induct", "Cls induct", "Cls refl", "NC mult" are `\mathrm{NC}\,\mathrm{induct}` and so on.
- An arrow over a relation sign (*125·3, *125·32): `\overrightarrow{B}` for B with an arrow pointing right, and
  `\overleftarrow{\mathrm{D}}`, `\overleftarrow{\convdom}` for D and reversed D with an arrow pointing left.
  `\overleftarrow{\convdom}` sets an arrow over a `\text` character, which needs checking in the PDF build.
- t with type indices (t²‘x, t₀₀‘α, t₀¹‘α, t¹¹‘α) is italic Latin `t` with `^{}`/`_{}`. ι‘x is `\iota`.
