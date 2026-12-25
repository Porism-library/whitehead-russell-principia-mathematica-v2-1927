# Notes: *161. Addition of a term to a relation

Printed pages 347–351, PDF 383–387. The entry runs from its heading at the top of PDF 383
to *161·43 at the foot of PDF 387; *162 begins on PDF 388.

## What was done

- Pass 1: read every page image and the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed `source/entries/star-161.ptx`. Prose comes from the OCR, checked against
  zooms. All mathematics comes from 300-dpi zooms of every display (and 600 dpi for one cup sign).
  Followed the layout of the finished `star-152.ptx` and `transcription/conventions.md`:
  printed star numbers written by hand at the head of each display, ids `star-161-NNN`, proof
  steps as `\tag{n}`, references inside mathematics left as printed, each followed by an
  `XREF` comment.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on each page against the file: 14 / 17 / 10 / 7 / 9 (PDF 383–387). They agree.

## Macros added to `source/main.ptx`

- `\plusrarr`: P +→ x (*161·01), an arrow with a plus across its shaft: `\mathbin{{+}\mkern-14mu{\rightarrow}}`.
- `\pluslarr`: x ←+ P (*161·02): `\mathbin{{\leftarrow}\mkern-14mu{+}}`.
- `\relsum`: the sum of two relations of *160 (P ⤉ Q, an upward arrow crossed by a bar), used
  here in *161·22 and later: `\mathbin{{+}\mkern-11.5mu{\uparrow}\mkern2.5mu}`.
  Each one is two glyphs overlapped with `\mkern`. A reviewer should look at them in the HTML
  and the PDF builds; I did not build either.

## Conventions to add

- The three macros above, to be used for these signs throughout the book. *160 (star-160,
  not yet transcribed) defines the sign `\relsum` stands for, so its transcriber should reuse it.
- The union of relations (a cup with a dot inside) is `\mathbin{\dot{\cup}}`, as other
  entries write it, and the union of classes is `\cup`. On these pages the two are told
  apart by the dot, read from the zooms. The pattern agrees with the sense everywhere
  (relations are joined by the dotted cup, classes inside brackets by the plain one).
- The not-equal sign, printed as = crossed by a slanted stroke (*161·32 Dem., PDF 387), is `\neq`.
- The prefix ↓ in "↓ y ; Q" (*161·42, ·43) is written `{\downarrow}\, y`.

## Looks wrong in the original (kept as printed)

- PDF 386, *161·3 Dem., line (2): "D‘S ∩ D‘(x↓y) = Λ . Ꮖ‘S ∪ Ꮖ‘(x↓y) = Λ". The second sign
  is a cup (∪). It shows clearly at 600 dpi. The sense, and the parallel first clause, call
  for ∩. Kept as ∪, with a comment in the source.

## Faint or broken marks (sensible reading kept, comment in source)

- PDF 385, *161·24 Dem., third line: "[*35·82 412]". The point between 82 and 412 does not show.
  It is read as *35·82·412, as in the neighbouring proofs.
- Stray specks, not transcribed: PDF 383, to the right of "about P +→ x):"; PDF 384, in the right
  margin beside "Note that x↓y ⊍ …"; PDF 385, to the right of "Dem." under *161·23; PDF 386,
  right margin below the *161·3 proof.

## Judgments for the reviewer

- The summary (PDF 383) is a titled `paragraphs` "Summary of *161", as in star-152. The
  propositions it repeats (*161·12, ·14, ·15, ·211, ·31, ·4) are displays with no `xml:id`.
  Only the numbered propositions below the rule have ids.
- "As explained in the introduction to this section" (PDF 383) is an `xref` to the whole entry
  `part4-section-b` (Section B of Part IV), with the printed words "introduction to this section"
  as its text.
- "(*202·412)" (PDF 384) is printed, followed by `<!-- XREF: star-202, *202·412 -->`.
- In *161·4 (PDF 383, 387), "S;Q" is written with the book's `\rsemi`, following star-152.
  The page prints a semicolon whose tail is hard to tell from the plain sign at this resolution.
- In *161·4 Dem., "C‘S;Q" is transcribed as printed (`C\descf S \rsemi Q`), without the
  brackets that the sense C‘(S;Q) would take.
- The relative product "|" is `\mathbin{|}`, as in other entries.
- Every ∃ before "!" in this entry has a dot over it (∃̇ ! P, ∃̇ ! Q), so it is written
  `\dot{\exists}!`. The ∃ of "(∃z, w)" in *161·32 Dem. has no dot.
- Bold numbers in the summary and in the propositions are set as `{\ast}\mathbf{161{\cdot}NN}.`,
  as in star-152.

## Renumbered divisions

None.

## Unreadable

Nothing.
