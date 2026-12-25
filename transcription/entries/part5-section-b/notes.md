# Notes: part5-section-b (Section B: On sections, segments, stretches, and derivatives)

Printed pages 591-593, PDF 627-629. The entry runs from the heading "SECTION B" (PDF 627) to
"... Section F of this Part." at the foot of PDF 629; *210 begins on PDF 630.

## What was done

- Pass 1: read the three page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against 300-dpi zooms; every formula read from
  zooms (600 dpi for the ς sign, the dots of the *211·6·17 display, the P_ς definition and
  Q ⊂̇ R). Structure as in part4-section-a: the run-in italic heading "Summary of Section B." is a
  titled `paragraphs` (`part5-section-b-summary`) holding the whole text. Page comments for
  591, 592, 593.
- Pass 3: `./scan validate` clean; every reference has its target.

Displays: PDF 627 none, PDF 628 nine (the two Df lines of ς‘P and sgm‘P form one two-line `md`),
PDF 629 one. The file has ten `md`, matching. No numbered items, no figures, no footnotes, no macro added.

## References

- Whole numbers (*170, *210, *211, *212, *213, *214, *215, *216): `xref` to the entry ids
  with `text="custom"`.
- Propositions: `xref` to the existing ids star-212-23, star-212-24, star-210-13, -14, -21, -23,
  -211, -231, star-214-32, -33, -34. The compound labels "*211·6·17" (PDF 628) and
  "*211·63·64·65" (PDF 628) are split into one `xref` per proposition: "*211·6" + "·17",
  "*211·63" + "·64" + "·65".
- "Section F of this Part" (PDF 629): in Volume III, printed words with an XREF comment.

## Judgments for the reviewer

- **The sign ς of *212 (series of segments)**, PDF 628-629: a bold, upright s-like letter with
  a short tail. Written with the existing book macro `\segser` (`\mathbf{s}`), as star-212 does.
  star-213, star-214 (and, by count, star-216, star-217) use `\varsigma` instead, so the book is
  inconsistent; see "Conventions to add". The subscript of P_ς (*213, PDF 629) is the same sign,
  written `P_{\segser}`.
- "P ↾ ; ς‘P_*" and "P ↾ ;(ς‘P_*) ↾ (−ι‘Λ)" (PDF 629): the semicolon printed hard after the
  limiting sign, written `P \fieldlim \rsemi ...` as star-213 writes *213·01.
- "Q ⊂̇ R" (PDF 629): dotted inclusion, `\mathrel{\dot{\subset}}`, as star-213.
- "insure ∃̇ ! Q" (PDF 628): dotted existential sign, `\dot{\exists}\,!`.
- "both Λ̇" / "which Λ̇" (PDF 629): dotted Λ (null relation), `\dot{\Lambda}`; the plain Λ
  elsewhere in that paragraph is the null class.
- The ‡-like sign in "α ≠ β", "Q ≠ R" is written `\neq`.
- The two-line Df display (PDF 628) is aligned on "=", with the "Df" placed by spacing.
- "here" on PDF 629 (line 4 of the second paragraph) has a damaged final letter ("herd" in the
  scan's look); read as "here", no misprint.
- A small star above the heading on PDF 627 is taken as a printer's mark and left out (comment
  in the file).

## What looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- **The sign ς of *212** (series of segments, ς‘P, ς‘P_*, P_ς): one rendering for the book.
  star-212 and this entry use the macro `\segser`; star-213, star-214, star-216, star-217 use
  `\varsigma`. Recommend `\segser` everywhere (it can be redefined to whatever glyph the
  reviewers settle on, e.g. `\varsigma`, in one place).
