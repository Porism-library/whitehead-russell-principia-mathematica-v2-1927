# Notes: part4-section-b

Entry: Section B, "Addition of relations, and the product of two relations", the summary of
Section B of Part IV. Printed pages 337–340, PDF 373–376. Begins at the heading "SECTION B"
(PDF 373), ends at the foot of PDF 376; *160 (star-160) begins on PDF 377.

## What was done

- Pass 1: read all four pages and the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms; all mathematics read from
  zooms (300 dpi, 600 dpi for single signs). The whole text is one titled `paragraphs`
  ("Summary of Section B", the italic sub-heading), in the same way as the summaries of
  star-161, star-165 and star-166. Page comments for pages 337–340.
- Pass 3: `./scan validate`: clean; every reference has its target.
- Displays: 17 in the scan (PDF 373: 4, 374: 6, 375: 3, 376: 4), 17 `md` in the file.
- No macros added; no figures; no xml:id except the `paragraphs`.

## OCR errors corrected (the page prints the right word)

"scrics"/"seiies" → series; "toa" → "to a"; "earlter" → earlier; "inutually" → mutually;
"1s" → is; "Sis" → "S is"; "In" (PDF 375, "importance In") → in.

## Hyphenation at line ends joined

there-fore, simi-larity, when-ever, More-over, defini-tion. "one-many" is hyphenated mid-line
and kept.

## Looks wrong in the original (kept as printed)

- PDF 374, display "⊢ : R ∈ Rel² excl . ≡ . F ↾ C‘P ∈ Cls → 1": the variable is R before
  "∈ Rel² excl" but P in "C‘P" (checked at 600 dpi). The sense calls for one letter; kept as
  printed, with a comment.

## Judgments for the reviewer

- PDF 373–376: the union in P ∪ Q, C‘P ↑ C‘Q, Σ‘P etc. is printed with a dot inside the
  cup (relational union): `\mathbin{\dot{\cup}}`; the cup in "α ∪ ι‘x" (PDF 373) has no dot
  (600 dpi): `\cup`.
- PDF 374: "1̇" (the ordinal 1 as summand) is a 1 with a dot over it: `\dot{1}`. "ṡ‘C‘P" has
  the dotted s: `\dot{s}`. "s‘κ" on PDF 373 is a plain s (zoomed).
- PDF 374, 375: the limiting sign in "F ↾ C‘P", "ε ↾ κ", "S† ↾ C‘Q" has a hook at the top
  only: `\upharpoonright` (not the book's `\fieldlim`).
- PDF 374: in "ε ↾ κ ∈ Cls → 1" and "where ε appears", ε is the membership relation; written
  `\in` as conventions.md says.
- PDF 375: "S ⊂ smor" is the inclusion sign with a dot inside: `\dot{\subset}`.
- PDF 375: the converse domain with a left arrow over it: `\overleftarrow{\convdom}`, as in
  other entries.
- PDF 375: the bars: "X s̄m̄ōr̄ Y" barred; "P s̄m̄ōr̄ s̄m̄ōr̄ Q" in the first Df barred; "κ s̄m̄ s̄m̄ λ"
  barred; "smor smor" (left of the second Df, and in "P smor smor Q . ≡ .") unbarred;
  "∃ ! P s̄m̄ōr̄ Q ∩ Rl‘smor": the first smor barred, the one after Rl‘ not.
- PDF 375–376: the arrow in P ↓ ;Q, P ↓ z has ".," beneath (600 dpi): `\rdown`, as star-165
  writes it (star-166 writes the same sign `\ddown`; see "Conventions to add"). The arrow in
  α ↓ “β has ",," beneath: `\ddown`. The arrows in ↓ z ;P, x ↓ z are plain.
- PDF 374: "we shall also have" stands on the line of the display x(Σ‘P)x, at its left; set
  as text before the display.
- PDF 374 top, PDF 375 "S is a double correlator": no paragraph indent, so the paragraph
  continues.
- PDF 376: the array of couples has a third row that is a line of dots; written as a row of
  `\ldots`. Its last row ends with ";" as printed.
- PDF 376: "the next section", "the following section" are linked to part4-section-c (the
  section on the product of a relation of relations and exponentiation). Remove the links if
  only printed labels should be links.
- PDF 373: a speck in the right margin after "and put" (and one below the page number line);
  not transcribed.

## References

- *180, *111, *113, *116: xrefs to the chapters star-180, star-111, star-113, star-116.
- *150·03 (PDF 376): star-150 is still a placeholder: printed words with
  `<!-- XREF: star-150, *150·03 -->`.
- *84·14 (PDF 374): Volume I, not in this book; XREF comment.

## Renumbered divisions

None.

## Conventions to add

- The relational union (cup with a dot inside) is `\mathbin{\dot{\cup}}`, the class union `\cup`
  (as star-161 already does).
- The domain-limiting sign with a hook at the top only (R ↾ α) is `\upharpoonright`.
- The down arrow with ".," beneath (P ↓ ;Q of *150/*165) should have one macro for the
  book: star-165 and this entry use `\rdown`, star-166 uses `\ddown` (the ",," arrow of *38)
  for the same sign. A reviewer should settle it.

## Unreadable

Nothing.

A stray 20-px test zoom `zoom/dummy.png` was made while checking the tool; it can be deleted.
